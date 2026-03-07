## Stealthlette Style Guide

This is a **product + docs + UI** style guide. It's written for end-user security: clear, calm, specific, and honest.

### Voice principles

- **Plain language, no theater.** Say what happens. Skip the vibes.
- **Specific > strong.** "Encrypted in your browser before upload" beats "military-grade."
- **Truthful boundaries.** Always include the limit when it matters (IP/timing, compromised device, coercion).
- **Actionable.** If you warn, give the next step.
- **No blame.** Users are under stress. Don't scold.
- **Be concrete about actors.** Say "your infrastructure provider can see IP + timing" instead of "the internet can see..."
- **No security swagger.** We don't dunk on other tools, and we don't promise magic.

### Default tone

- Calm, steady, helpful.
- Confident but not swaggering.
- "Here's what's true / here's what to do."

### Formatting rules (docs)

- Prefer **short paragraphs** (2->4 lines).
- Use lists for procedures and requirements.
- Use **must / should / may** consistently:
  - **must** = security invariant / requirement
  - **should** = strong recommendation
  - **may** = optional / context-dependent
- When making a claim, include:
  - the **mechanism** ("encrypted in your browser")
  - the **limit** ("IP/timing still visible")
  - the **user step** if required ("verify over Signal")

### Words to use (and avoid)

**Use**

- "encrypted," "client-side," "end-to-end"
- "untrusted server," "ciphertext," "minimal metadata"
- "verify," "confirm," "re-key," "sealed delete"
- "in scope / out of scope"

**Avoid**

- "military-grade," "unbreakable," "hack-proof," "NSA-proof"
- "trust us," "we guarantee"
- "zero knowledge" (unless you define it precisely)
- "anonymous" (unless you actually provide anonymity)
- "secure by default" (unless you specify what defaults are and what they protect)

### Standard phrases (copy patterns)

Use these consistently across README, UI, onboarding, error states.

**Core claim**

- "Stealthlette encrypts content in your browser before it reaches the server."

**Untrusted server**

- "The server stores encrypted blobs and minimal routing data. It can't read your content."

**Limits**

- "Your provider can still see connection IPs and timing."
- "A compromised device can expose content while it's open."
- "Physical coercion can defeat most systems. Duress mode is a mitigation, not a guarantee."

**Ceremonies**

- "Invites and recovery are verified over Signal. This step is part of the security model."
- "If you skip verification, you're trusting the server. Stealthlette is designed so you don't have to."

### UI microcopy rules

- **Never imply invisibility.** Don't say "no one can ever see this."
- **Don't over-explain crypto.** Explain outcomes and user responsibilities.
- **Warnings should be crisp and calm.** No alarmist language, no shame.
- **Security warnings:**
  - Title: what happened
  - One line: impact
  - One line: what to do
  - Optional: "Learn more" link

Example warning format:

- **Can't verify invite**
  - "This invite can't be confirmed. Don't proceed."
  - "Ask the admin to resend it over Signal."

### Error messages

- No stack traces for users.
- Don't leak:
  - IDs that encode relationships
  - credential IDs
  - token claims
  - raw channel IDs or conversation IDs in user-facing errors (use "this channel" / "this conversation" unless in an admin debug view)

- Prefer:
  - "We couldn't decrypt this item. It may be corrupted or you may not have the key."
  - "Try re-authenticating with your passkey."

### Naming conventions (product)

Pick one and stick with it.

- **Channels** (docs) / **Conversations** (messages)
- **Sealed delete** (always this phrase)
- **Duress mode** (user-facing) / `isDuress` (internal)

### Documentation templates

**Feature doc**

1. What it does
2. What it stores (plaintext vs encrypted)
3. Threat impact (does it add metadata?)
4. Limits and user steps
5. "What the server can see" (one paragraph, plain language)

**Procedure doc (ceremonies)**

- Goal
- Who initiates
- Steps (numbered)
- Verification step (Signal)
- Failure modes + what to do
- "What to do under pressure" (one short section for duress/recovery flows)

### UI visual style hints (Night Ops)

- **Prefer borders over heavy shadows.** Shadow is allowed, but it should feel like depth, not drama.
- **High contrast, low noise.** Avoid gradients unless they serve clarity.
- **Reserve Signal Amber for "pay attention" moments.** Verification steps, security ceremonies, irreversible actions.
- **Primary = action. Accent = attention.** Teal is your "do it" color. Amber is your "notice this" color.
- **Danger is rare.** Use Alarm Red only for destructive actions and true failure states.

### Color Scheme: Night Ops

| Sample                                                                                                                           | Name         | Hex       | Suggested role      |
| -------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------- | ------------------- |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#0B1020;border:1px solid #2b3350;"></span> | Nightfall    | `#0B1020` | Background          |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#111A2E;border:1px solid #2b3350;"></span> | Deep Slate   | `#111A2E` | Surface             |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#182544;border:1px solid #2b3350;"></span> | Harbor       | `#182544` | Surface 2           |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#E6ECFF;border:1px solid #cfd7f0;"></span> | Frost        | `#E6ECFF` | Text                |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#A7B3D6;border:1px solid #8a97bf;"></span> | Mist         | `#A7B3D6` | Muted text          |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#2EE6D6;border:1px solid #1ea79b;"></span> | Stealth Teal | `#2EE6D6` | Primary             |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#23C7BA;border:1px solid #1a9389;"></span> | Deep Teal    | `#23C7BA` | Primary hover       |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#F6C177;border:1px solid #d7a85f;"></span> | Signal Amber | `#F6C177` | Accent / highlights |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#FF4D4D;border:1px solid #d93b3b;"></span> | Alarm Red    | `#FF4D4D` | Danger              |
| <span style="display:inline-block;width:18px;height:18px;border-radius:4px;background:#4ADE80;border:1px solid #34b564;"></span> | Secure Green | `#4ADE80` | Success             |

### CSS tokens (optional)

```css
:root {
  --bg: #0B1020;
  --surface: #111A2E;
  --surface-2: #182544;
  --border: #2B3350;

  --text: #E6ECFF;
  --text-muted: #A7B3D6;

  --primary: #2EE6D6;
  --primary-hover: #23C7BA;
  --accent: #F6C177;

  --success: #4ADE80;
  --danger: #FF4D4D;

  --focus: #2EE6D6;
}
```





