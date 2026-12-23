<p align="center">
  <img src="./assets/logo.png" alt="Tuteliq" width="200" />
</p>

<h1 align="center">Tuteliq CLI</h1>

<p align="center">
  <strong>AI-powered child safety analysis from your terminal</strong><br>
  Detect bullying, grooming, and unsafe content
</p>

## Installation

Requires Node.js 22.12 or later.

### Homebrew (macOS/Linux)

```bash
brew install tuteliq/tap/tuteliq
```

### npm

```bash
npm install -g @tuteliq/cli
```

## Quick Start

```bash
# Login with your API key
tuteliq login <your-api-key>

# Analyze text for safety
tuteliq analyze "Some text to check"

# Detect bullying
tuteliq detect-bullying "You're so stupid"

# Detect unsafe content
tuteliq detect-unsafe "I want to hurt myself"
```

## Commands

### Authentication

```bash
tuteliq login <api-key>   # Save your API key
tuteliq logout            # Remove saved API key
tuteliq whoami            # Show login status
```

### Safety Detection

```bash
# Quick analysis (bullying + unsafe)
tuteliq analyze "Text to analyze"

# Detect bullying/harassment
tuteliq detect-bullying "Text to check"
tuteliq bullying "Text to check"  # alias

# Detect unsafe content (self-harm, violence, etc.)
tuteliq detect-unsafe "Text to check"
tuteliq unsafe "Text to check"  # alias

# Detect grooming patterns in conversation
tuteliq detect-grooming -m '[{"role":"adult","content":"..."},{"role":"child","content":"..."}]'
tuteliq grooming -m '...' --age 12  # with child age
tuteliq grooming -m '...' --age 12 --age-source verified  # how the age is known: verified, estimated, self_declared, unknown
tuteliq grooming -m '...' --first-contact-at 2026-12-22T10:00:00Z  # when they first made contact (or --first-contact-elapsed-seconds)
```

### Analysis & Guidance

```bash
# Analyze emotions
tuteliq emotions "I'm feeling really sad today"

# Get action plan for a situation
tuteliq action-plan "Child is being bullied at school"
tuteliq plan "..." --age 12 --audience parent --severity high
```

### Voice & Image Analysis

```bash
# Analyze audio for safety concerns
tuteliq voice recording.mp3
tuteliq voice call.wav --type bullying --language en

# Analyze image for safety concerns
tuteliq image screenshot.png
tuteliq image photo.jpg --type unsafe
```

### More Detection

```bash
# Fraud and extended safety (each has a short alias without "detect-")
tuteliq detect-social-engineering "Text to check"
tuteliq detect-romance-scam "Text to check"
tuteliq detect-distress-signals "Text to check"
tuteliq detect-synthetic-text "Text to check"

# Common options for these commands
tuteliq romance-scam "..." --include-evidence --age-group 13-15 --external-id msg-123 --customer-id user-42

# Several detections in one request
tuteliq analyse-multi "Text to check" -e grooming,social-engineering,romance-scam

# Video
tuteliq analyze-video clip.mp4
```

### Age & Identity Verification

Verification runs in a hosted session: create a session, send the user its URL to complete on their phone, then read the result.

```bash
# Create a session (defaults to an age check)
tuteliq verify session create
tuteliq verify session create --mode identity --document-type passport
tuteliq verify session create --chip-policy required --no-auto-capture

# Check status and result (status may be pending, in_progress, document_required, completed, failed or expired)
tuteliq verify session get <session-id>

# Print the full response as JSON
tuteliq verify session get <session-id> --json

# Cancel a session
tuteliq verify session cancel <session-id>
```

| Option | Values |
|--------|--------|
| `--mode` | `age` (default), `identity` |
| `--document-type` | `passport`, `national_id`, `drivers_license` |
| `--chip-policy` | `optional` (API default), `required`, `instead_of_photo` |
| `--auto-capture` / `--no-auto-capture` | Whether the page takes the document photo itself (API default: on) |

The extracted document fields and date of birth are returned only on the first read after a session completes. Keep that output, use `--json`, or subscribe to the `verification.completed` webhook.

### Incidents

```bash
# List incidents, newest first (filters can be combined)
tuteliq incidents list
tuteliq incidents list --severity high --status new --limit 50
tuteliq incidents list --category grooming --from 2026-01-01T00:00:00Z --cursor <next-cursor>

# One incident
tuteliq incidents get <incident-id>

# Totals and trends (default window: last 30 days)
tuteliq incidents overview
tuteliq incidents trends --bucket week

# Record a moderator decision
tuteliq incidents review <incident-id> --action dismiss --reason false_positive --moderator moderator-42
tuteliq incidents review <incident-id> --action downgrade --reason insufficient_severity --moderator moderator-42 --new-level low

# Apply the same decision to up to 100 incidents
tuteliq incidents batch-review <id-1> <id-2> <id-3> --action resolve --reason confirmed_accurate --moderator moderator-42
```

### Account Data (GDPR)

```bash
tuteliq account export -o my-data.json
tuteliq account consent-status
tuteliq account audit-logs --limit 20
tuteliq account delete --confirm
```

### Webhook Management

```bash
tuteliq webhook list
tuteliq webhook create -n "Safety Alerts" -u https://example.com/webhook -e "incident.critical,grooming.detected"
tuteliq webhook update <id> --disable
tuteliq webhook test <id>
tuteliq webhook delete <id>
tuteliq webhook regenerate-secret <id>
```

### Pricing & Usage

```bash
tuteliq pricing
tuteliq pricing --details

tuteliq usage monthly
tuteliq usage history --days 14
tuteliq usage by-tool --date 2026-02-13
```

### Admin Commands

`tuteliq breach ...` manages the data breach register. It needs an admin key; ordinary API keys receive a 403 error.

## Examples

### Check a message for bullying

```bash
$ tuteliq bullying "You're worthless and nobody likes you"

⚠ BULLYING DETECTED

Severity:    HIGH
Confidence:  92%
Risk Score:  85%
Types:       verbal, exclusion

Rationale:
The message contains degrading language and exclusionary statements...

Action: flag_for_moderator
```

### Analyze emotional content

```bash
$ tuteliq emotions "I don't want to go to school anymore, everyone hates me"

Emotion Analysis

Dominant:  sadness, anxiety, isolation
Trend:     📉 worsening

Summary:
The text indicates feelings of social rejection and school avoidance...

Recommended Follow-up:
Consider having a supportive conversation about their school experience...
```

## Get an API Key

Sign up at [tuteliq.ai](https://tuteliq.ai) to get your API key.

## Best Practices

### Message Batching

The `bullying` and `unsafe` commands analyze a single text input per request. If you're analyzing a conversation, concatenate a **sliding window of recent messages** into one string rather than piping each message individually. Single words or short fragments lack context for accurate detection and can be exploited to bypass safety filters.

```bash
# Bad — each line analyzed in isolation
cat messages.txt | while read line; do tuteliq bullying "$line"; done

# Good — analyze the full conversation
tuteliq bullying "$(cat messages.txt)"
```

The `grooming` command already accepts multiple messages and analyzes the full conversation in context.

### PII Redaction

Enable `PII_REDACTION_ENABLED=true` on your Tuteliq API to automatically strip emails, phone numbers, URLs, social handles, IPs, and other PII from detection summaries and webhook payloads. The original text is still analyzed in full — only stored outputs are scrubbed.

## Supported Languages

Tuteliq supports **32 languages** with automatic detection, no configuration required.

**English** (stable) and **31 beta languages**: Spanish, Portuguese, Ukrainian, Swedish, Norwegian, Danish, Finnish, German, French, Dutch, Polish, Italian, Turkish, Romanian, Greek, Czech, Hungarian, Bulgarian, Croatian, Slovak, Lithuanian, Latvian, Estonian, Slovenian, Maltese, Irish, Chinese, Japanese, Korean, Arabic, and Russian.

See the [Language Support docs](https://docs.tuteliq.ai/languages) for details.

## License

MIT

---

## Get Certified — Free

Tuteliq offers a **free certification program** for anyone who wants to deepen their understanding of online child safety. Complete a track, pass the quiz, and earn your official Tuteliq certificate — verified and shareable.

**Three tracks available:**

| Track | Who it's for | Duration |
|-------|-------------|----------|
| **Parents & Caregivers** | Parents, guardians, grandparents, teachers, coaches | ~90 min |
| **Young People (10–16)** | Young people who want to learn to spot manipulation | ~60 min |
| **Companies & Platforms** | Product managers, trust & safety teams, CTOs, compliance officers | ~120 min |

**Start here →** [tuteliq.ai/certify](https://tuteliq.ai/certify)

- 100% Free — no login required
- Verifiable certificate on completion
- Covers grooming recognition, sextortion, cyberbullying, regulatory obligations (KOSA, EU DSA), and more

---

## The Mission: Why This Matters

Before you decide to contribute or sponsor, read these numbers. They are not projections. They are not estimates from a pitch deck. They are verified statistics from the University of Edinburgh, UNICEF, NCMEC, and Interpol.

- **302 million** children are victims of online sexual exploitation and abuse every year. That is **10 children every second**. *(Childlight / University of Edinburgh, 2024)*
- **1 in 8** children globally have been victims of non-consensual sexual imagery in the past year. *(Childlight, 2024)*
- **370 million** girls and women alive today experienced rape or sexual assault in childhood. An estimated **240–310 million** boys and men experienced the same. *(UNICEF, 2024)*
- **29.2 million** incidents of suspected child sexual exploitation were reported to NCMEC's CyberTipline in 2024 alone — containing **62.9 million files** (images, videos). *(NCMEC, 2025)*
- **546,000** reports of online enticement (adults grooming children) in 2024 — a **192% increase** from the year before. *(NCMEC, 2025)*
- **1,325% increase** in AI-generated child sexual abuse material reports between 2023 and 2024. The technology that should protect children is being weaponized against them. *(NCMEC, 2025)*
- **100 sextortion reports per day** to NCMEC. Since 2021, at least **36 teenage boys** have taken their own lives because they were victimized by sextortion. *(NCMEC, 2025)*
- **84%** of reports resolve outside the United States. This is not an American problem. This is a **global emergency**. *(NCMEC, 2025)*

End-to-end encryption is making platforms blind. In 2024, platforms reported **7 million fewer incidents** than the year before — not because abuse stopped, but because they can no longer see it. The tools that catch known images are failing. The systems that rely on human moderators are overwhelmed. The technology to detect behavior — grooming patterns, escalation, manipulation — in real-time text conversations **exists right now**. It is running at [api.tuteliq.ai](https://api.tuteliq.ai).

The question is not whether this technology is possible. The question is whether we build the company to put it everywhere it needs to be.

**Every second we wait, another child is harmed.**

We have the technology. We need the support.

If this mission matters to you, consider [sponsoring our open-source work](https://github.com/sponsors/Tuteliq) so we can keep building the tools that protect children — and keep them free and accessible for everyone.

---

<p align="center">
  <sub>Built with care for child safety by the <a href="https://tuteliq.ai">Tuteliq</a> team</sub>
</p>
