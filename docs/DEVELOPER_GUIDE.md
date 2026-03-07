# Stealthlette Developer Guide

This guide covers everything you need to build and run Stealthlette locally: repo structure, local dev setup, worker patterns, UI conventions, and quality gates.

For the security threat model and architectural invariants, see [`GUIDELINES.md`](./GUIDELINES.md).
For voice, copy, and UI naming, see [`STYLE_GUIDE.md`](./STYLE_GUIDE.md).
For the full architecture spec, see [`stealthlette.md`](./stealthlette.md).

---

## What This Is

Stealthlette is a secure docs + messaging workspace for small, trusted groups. The server is explicitly untrusted  -  all content is encrypted in the browser before it reaches the backend. A legal demand or seized infrastructure yields ciphertext and minimal metadata, not readable content.

The backend is a zero-ops Cloudflare stack: a React SPA on Pages, a Gateway Worker, downstream app Workers, R2 for blob storage, D1/KV for indices and key bundles, and Durable Objects for messaging.

---

## Monorepo Structure

This is an **npm workspaces** monorepo. Use `npm` throughout  -  the broader flarelette ecosystem uses npm and consistency matters. Do not introduce pnpm or bun.

```
stealthlette/
├── packages/
│   ├── app/               # React + Vite SPA (Cloudflare Pages)
│   ├── workers/
│   │   ├── gateway/       # Public entry point  -  JWT validation + routing
│   │   ├── oidc/          # Self-hosted OIDC (passkey auth, token issuance)
│   │   ├── docs-service/  # Document storage and retrieval
│   │   └── messaging/     # Durable Object conversations + WebSocket hub
├── scripts/               # Dev orchestration, token minting, setup
├── docs/                  # Architecture, guidelines, style guide
└── package.json           # Root workspace config + shared scripts
```

Root `package.json` scripts delegate to workspaces:

```json
"dev":          "node scripts/start-dev.js",
"build":        "npm run build --workspaces --if-present",
"test":         "npm run test --workspaces --if-present",
"test:coverage":"npm run test:coverage --workspaces --if-present",
"type-check":   "npm run type-check --workspaces --if-present",
"lint":         "npm run lint --workspaces --if-present",
"format":       "prettier --write \"**/*.{ts,tsx,js,json,md}\"",
"format:check": "prettier --check \"**/*.{ts,tsx,js,json,md}\"",
"api-security": "spectral lint packages/workers/gateway/openapi-*.yaml --ruleset .spectral.yaml",
"mint-token":   "node scripts/mint-token.js",
"kill-ports":   "node scripts/kill-dev-ports.js",
"check":        "npm run test --workspaces --if-present && npm run lint --workspaces --if-present && npm run api-security && npm run format:check && npm run type-check --workspaces --if-present"
```

Individual workspace: `npm run dev -w packages/workers/gateway`

---

## External flarelette Dependencies

These are separate repos consumed as npm dependencies, not workspace packages.

| Package | Purpose | Local clone |
|---|---|---|
| `flarelette-crypto` | Crypto library  -  hybrid KEM, authenticated encryption, channel binding. Double Ratchet, Sender Keys, and PQ sigs required but not yet implemented; see `docs/reqs/` | `C:\Users\chris\git\flarelette-crypto` |
| `flarelette-jwt-kit` | JWT creation and verification | `C:\Users\chris\git\flarelette-jwt-kit` |
| `flarelette-hono` | Hono auth middleware (JWT guard, policy builder) | `C:\Users\chris\git\flarelette-hono` |

For cross-repo local development, use `npm link` or `file:` references in `package.json`:

```json
"flarelette-crypto": "file:../../flarelette-crypto"
```

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React + TypeScript, Vite, Tailwind v4 |
| Workers | Hono, flarelette-hono, flarelette-jwt-kit |
| Crypto | flarelette-crypto (hybrid post-quantum  -  never import primitives directly) |
| Blob storage | Cloudflare R2 |
| Index + key bundles | Cloudflare D1 / KV |
| Messaging state | Cloudflare Durable Objects |
| Validation | Zod + `@hono/zod-validator` |
| Data fetching | TanStack Query |
| Unit tests | Vitest |
| E2E tests | Playwright |
| API linting | Spectral |

---

## Local Dev

A single command starts everything:

```bash
npm run dev
```

This runs `scripts/start-dev.js`, which uses `concurrently` to start all services in parallel:

| Service | Port |
|---|---|
| SPA (React + Vite) | 5173 |
| Gateway Worker | 8787 |
| OIDC Worker | 8786 |
| Docs Worker | 8788 |
| Messaging Worker | 8789 |

### How the SPA talks to Workers

The Vite dev server proxies `/api/*` to `http://localhost:8787` (gateway). The SPA never calls downstream workers directly.

```typescript
// vite.config.ts
server: {
  proxy: {
    '/api': 'http://localhost:8787',
  },
},
```

### How Workers talk to each other

In **dev**, each Worker is a separate `wrangler dev` process. The gateway routes downstream via HTTP, controlled by a flag in `.dev.vars`:

```
USE_HTTP_SERVICES=true
```

In **production**, the gateway uses Service Bindings  -  no HTTP, no public URLs on downstream workers:

```typescript
// Gateway routing
if (env.USE_HTTP_SERVICES) {
  return fetch(`http://localhost:8788${path}`, request)
} else {
  return env.DOCS_SERVICE.fetch(request)  // Service Binding
}
```

### Dev JWT

Authenticated flows require a JWT. Mint one locally:

```bash
npm run mint-token
```

Copy the output into your `.dev.vars` or browser `localStorage` as needed. See `scripts/mint-token.js` for the signing config.

### First-time setup

```bash
npm install
npm run setup:local   # initialises local D1, KV, R2 bindings
npm run dev
```

### Cleanup

```bash
npm run kill-ports    # kills all dev service processes by port
```

---

## Worker Patterns

Reference implementation: [`C:\Users\chris\git\rhs-cheer\workers\`](file:///C:/Users/chris/git/rhs-cheer/workers)

### Framework

All Workers use **Hono**. Use `flarelette-hono` for auth middleware and `flarelette-jwt-kit` for JWT operations.

### Auth middleware

Stealthlette uses a two-layer JWT system:

| Layer | Algorithm | TTL | Validated by |
|---|---|---|---|
| External JWT (OIDC) | ES512 (ECDSA P-521) | 15 min | Gateway |
| Internal JWT (Gateway) | EdDSA (Ed25519) | 60 sec | Downstream Workers |

The OIDC layer is self-hosted  -  there is no Cloudflare Access. The gateway validates the external JWT, mints a short-lived internal JWT, and forwards it via Service Binding. Downstream workers verify only the internal JWT.

```typescript
import { authGuardWithConfig, policy, type Policy } from 'flarelette-hono'
import { createConfig } from 'flarelette-jwt-kit'

function getJwtConfig(env: Env) {
  return createConfig(env.JWT_SECRET, { iss: env.JWT_ISS, aud: env.JWT_AUD })
}

const authGuard = (p?: Policy) => async (c: Context, next: Next) => {
  return authGuardWithConfig(getJwtConfig(c.env), p)(c, next)
}

app.get('/docs', authGuard(policy().needAll('read:docs').build()), handler)
```

The `isDuress` claim flows through both JWT layers. Workers must branch on `isDuress` but must never deny access or fail closed  -  a duress session must look like success. See [`GUIDELINES.md`](./GUIDELINES.md) for the full duress plumbing requirement.

### Request validation

Use Zod + `@hono/zod-validator` for all request bodies. Treat all envelope parsing as hostile input  -  validate structure, bound sizes, reject unknown fields.

```typescript
import { zValidator } from '@hono/zod-validator'
import { z } from 'zod'

const schema = z.object({
  channelId: z.string().uuid(),
  ciphertext: z.string().max(1_000_000),
})

app.post('/docs', authGuard(), zValidator('json', schema), handler)
```

### wrangler.toml conventions

- `workers_dev = false` on all workers (no direct public URLs on downstream workers)
- `[env.preview]` and `[env.production]` sections for multi-environment config
- Remote D1/KV/R2 with `remote = true` in preview; local bindings in development
- `[observability] enabled = true` on all workers
- Any Worker using `authGuard` from `flarelette-hono` must bind the JTI revocation KV namespace. See `docs/stealthlette.md`  -  Gateway Pattern > JTI Revocation KV for the required config pattern.

### OpenAPI specs

The Gateway Worker must have `openapi-public.yaml` and `openapi-admin.yaml`. These are linted in CI via `npm run api-security`.

---

## UI / Design System

The SPA follows the same **approach** as the personal site at `C:\Users\chris\git\home`  -  Tailwind v4, semantic CSS variables, component utility classes in `global.css`  -  but with Stealthlette's own token names and visual identity. Do not copy token names or values from the home app.

Reference implementation: [`C:\Users\chris\git\home\src\styles\global.css`](file:///C:/Users/chris/git/home/src/styles/global.css)

### Setup

Tailwind v4 with an `@theme` block  -  no `tailwind.config` file:

```css
@import 'tailwindcss';

@theme {
  /* Stealthlette Night Ops tokens */
}
```

System fonts only. No web fonts. Define `--font-sans` and `--font-mono` in `@theme`.

### Color palette: Night Ops

Defined in [`STYLE_GUIDE.md`](./STYLE_GUIDE.md) under "Night Ops." Define these as named tokens in `@theme`. Never use raw hex values in component markup.

| Token name | Hex | Role |
|---|---|---|
| `nightfall` | `#0B1020` | Background |
| `deep-slate` | `#111A2E` | Surface |
| `harbor` | `#182544` | Surface 2 / elevated |
| `frost` | `#E6ECFF` | Primary text |
| `mist` | `#A7B3D6` | Muted text |
| `stealth-teal` | `#2EE6D6` | Primary action |
| `deep-teal` | `#23C7BA` | Primary hover |
| `signal-amber` | `#F6C177` | Accent  -  ceremonies, warnings, irreversible actions |
| `alarm-red` | `#FF4D4D` | Danger  -  destructive actions and true failures only |
| `secure-green` | `#4ADE80` | Success |

**Usage rules:**
- Primary (teal) = "do it." Accent (amber) = "notice this." Danger (red) is rare.
- Reserve Signal Amber for verification steps, security ceremonies, and irreversible actions.
- Prefer borders over heavy shadows. Avoid gradients unless they serve clarity.

### Semantic variables

Expose Night Ops tokens through `--theme-*` CSS variables. Light values on `:root`, dark overrides on `.dark`. Never use raw token names in component markup  -  always go through semantic variables.

| Group | Variables |
|---|---|
| Backgrounds | `--theme-bg-base`, `--theme-bg-surface`, `--theme-bg-elevated` |
| Text | `--theme-text-primary`, `--theme-text-secondary`, `--theme-text-muted` |
| Primary | `--theme-primary`, `--theme-primary-hover` |
| Accent | `--theme-accent`, `--theme-accent-hover` |
| Status | `--theme-success`, `--theme-danger` |
| Borders | `--theme-border-subtle`, `--theme-border-default`, `--theme-border-emphasis` |
| Cards | `--theme-card-bg`, `--theme-card-border`, `--theme-card-border-hover` |

### Component classes

Define Stealthlette-specific utility classes in `global.css` using the semantic variables above, combined with Tailwind utilities. Use the same categories as the home app (cards, buttons, badges, icon boxes, section containers, headings, prose) but styled for Stealthlette.

### Dark mode

- Dark mode is class-based: `.dark` on `<html>`
- Apply `.dark` before first paint via an inline script to avoid flash
- Persist user preference in `localStorage`
- A manual light/dark toggle is required  -  system preference (`prefers-color-scheme`) is the initial default only

### UI quality targets

- Mobile-first; no layout breaks from 320px to 1920px
- Touch targets ≥ 44×44px
- Lighthouse mobile: Performance ≥ 95, Accessibility ≥ 95, Best Practices ≥ 95
- WCAG 2.1 AA contrast
- `prefers-reduced-motion` respected
- SVG icons; raster fallbacks generated via script in `scripts/`

---

## Quality Gates

All of these must pass before merging. Run the full suite with:

```bash
npm run check
```

### TypeScript

Every package uses `strict: true`. No exceptions.

Frontend packages additionally set:

```jsonc
{
  "compilerOptions": {
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noEmit": true
  }
}
```

Workers add `"types": ["@cloudflare/workers-types"]` and target `ES2022`. `noEmit: true` everywhere  -  type-check is a gate, not a build step.

```bash
npm run type-check --workspaces --if-present
```

### ESLint

Each package has its own `eslint.config.js` (flat config, ESLint 9). Core rules applied to all packages:

```javascript
'@typescript-eslint/no-explicit-any': 'error',
'@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
```

SPA packages add React rules:

```javascript
'react-hooks/rules-of-hooks': 'error',
'react-hooks/exhaustive-deps': 'warn',
```

```bash
npm run lint --workspaces --if-present
```

### Prettier

Single root `.prettierrc.json`:

```json
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100
}
```

```bash
npm run format          # fix
npm run format:check    # CI gate
```

### API security (Spectral)

The Gateway Worker requires `openapi-public.yaml` and `openapi-admin.yaml`. A `.spectral.yaml` ruleset enforces:

- No credentials in URL parameters
- Schema constraints on all input parameters
- No GET for state-mutating operations
- Valid content types
- Security scheme definitions

```bash
npm run api-security
```

### Unit tests (Vitest)

Each package has a `vitest.config.ts`. Environment varies by package type:

| Package | Vitest environment |
|---|---|
| SPA (React) | `jsdom` + `@vitejs/plugin-react` |
| Workers (no CF APIs) | `node` |
| Workers (CF APIs  -  DO, KV, R2) | `@cloudflare/vitest-pool-workers` |

Coverage uses the `v8` provider.

```bash
npm run test --workspaces --if-present
npm run test:coverage --workspaces --if-present
```

### Playwright (E2E)

Root `playwright.config.ts`:

- Test dir: `tests/e2e/`
- Browsers: Desktop Safari + Mobile Safari
- `forbidOnly: !!process.env.CI`
- `retries: 2` in CI
- `webServer` starts the full dev stack before running

```bash
npx playwright test
```

---

## Logging

Default stance: minimize, redact, don't get clever.

- Never log: JWTs, claims, `sub`, credential IDs, ciphertext, envelope contents, or channel IDs
- No stack traces or internal identifiers in user-facing responses
- If you can't debug without logging sensitive data, build better local dev tooling  -  not production logging

---

## PR Checklist

Any PR touching data, auth, or storage must include a **Security Impact** section:

1. **What new data exists?** Where stored? Any plaintext? Why?
2. **Does it create new metadata?** Can it reveal "who talked to whom," "when," or "how often"?
3. **Does it change retention?** Longer retention increases legal demand value.
4. **Does it touch identity?** Confirm `sub` is still transit-only.
5. **Does it touch keys or secrets?** Confirm keys never touch disk and are not logged.
6. **Does it weaken ceremonies?** Anything making Signal verification "optional" is suspect.
7. **Does it change duress behavior?** Confirm duress still looks like success and triggers server-side events.

---

## Dependency Policy

- Pin versions with a lockfile (`package-lock.json`)
- Use Renovate or Dependabot, but require manual review before merge
- Avoid adding dependencies for convenience
- Any dependency touching auth, crypto, or storage must document why it exists and why it is safe
- Prefer tree-shakable libraries; don't ship an entire UI kit for two components



