# Internal Phishing Simulation & Security-Awareness Lab

A self-hosted infrastructure for running **authorized** internal phishing simulations and security-awareness training. Built on GoPhish for campaign management and reporting, with an nginx reverse-proxy / redirector layer, containerized with Docker on Ubuntu.

> ⚠️ **Authorized use only.** This project documents infrastructure used for *internal, written-authorization-backed* security-awareness testing. It is intended as a portfolio / reference write-up. Do not use any technique described here against systems, domains, or people you do not own or are not explicitly authorized in writing to test. Phishing without authorization is illegal in most jurisdictions.

---

## Overview

The goal of the program was to measure and improve organizational resilience to phishing through realistic, controlled simulations, followed by targeted awareness training. The lab handled the full engagement lifecycle: scoping and authorization, infrastructure standup, campaign design, execution, metrics collection, and follow-up training.

This repository documents the **architecture and methodology**. It intentionally does **not** include working credential/session-capture configurations, phishlets tuned to real services, or any data tied to a real organization. See [Sanitization](#sanitization--what-is-not-here).

---

## Architecture

```
   Target user
       │
       ▼
┌──────────────┐      ┌─────────────────┐      ┌──────────────────┐
│  nginx       │ ───► │  Reverse proxy   │ ───► │  GoPhish          │
│  redirector  │      │  (AiTM engine)   │      │  campaigns +      │
│  + TLS       │      │                  │      │  tracking +       │
└──────────────┘      └─────────────────┘      │  reporting        │
                                               └──────────────────┘
```

- **nginx** — front-facing redirector and TLS termination. Filters traffic, serves only intended paths, and forwards legitimate campaign traffic.
- **Reverse-proxy / AiTM engine** — the adversary-in-the-middle layer that, in an authorized engagement, demonstrates session/MFA-token risk. *(The well-known open-source project for combining this with GoPhish is [evilgophish](https://github.com/fin3ss3g0d/evilgophish), which wraps GoPhish + evilginx2. This repo links to it rather than re-hosting the engine.)*
- **GoPhish** — campaign creation, email/landing templates, click and submission tracking, and reporting/metrics.
- **Docker / Ubuntu** — everything runs as containers on an Ubuntu host for reproducibility and clean teardown between engagements.

---

## Tech Stack

| Component | Role |
|-----------|------|
| Ubuntu | Host OS |
| Docker / Docker Compose | Container orchestration |
| GoPhish | Campaign management, tracking, reporting |
| nginx | Reverse proxy, redirector, TLS |
| evilginx2 / evilgophish | AiTM reverse-proxy layer (referenced, not bundled) |
| Let's Encrypt | TLS certificates |

---

## Methodology / Engagement Lifecycle

1. **Authorization & scoping** — written sign-off from leadership; defined target groups, timeframe, and rules of engagement; out-of-scope list; data-handling and retention policy.
2. **Infrastructure standup** — deploy containers, configure DNS and lookalike/sending domains, provision TLS, warm up sending reputation.
3. **Campaign design** — craft scenario, email template, and landing page mapped to a realistic but ethical pretext; define success/failure criteria.
4. **Execution** — launch in controlled waves; monitor delivery and tracking; ensure no real harm and no collection beyond what scope allows.
5. **Metrics** — capture delivery, open, click, and submission rates, plus **report rate** and **time-to-report** (the metrics that actually matter for resilience).
6. **Awareness follow-up** — debrief, just-in-time training for users who interacted, and aggregate (never punitive, never individually-shaming) reporting to leadership.

---

## Example Metrics (illustrative — fabricated)

| Metric | Result |
|--------|--------|
| Emails delivered | 500 |
| Open rate | 62% |
| Click rate | 28% |
| Credential submission rate | 11% |
| **Report rate** | 34% |
| **Median time-to-report** | 9 min |

> These numbers are placeholders for illustration. Real engagement data is never published.

---

## Repository Structure

```
phishing-sim-lab/
├── README.md            # this file
├── docker-compose.yml   # generic, references public images
├── nginx/               # reverse-proxy / redirector config + TLS
├── gophish/             # config structure (no secrets, no DB)
├── docs/                # architecture diagram, workflow
├── .env.example         # placeholders only
├── .gitignore
└── LICENSE
```

---

## Sanitization — What Is *Not* Here

To keep this repo legal, ethical, and safe to publish, the following are deliberately excluded:

- ❌ Real organization, target, or lookalike **domains**
- ❌ Employee **names, emails, or any PII**
- ❌ Internal **IP addresses** or network detail
- ❌ **API keys, sending credentials, certificates, or secrets**
- ❌ The GoPhish **database** or any **captured data**
- ❌ Working **phishlets** tuned to real services (O365/Okta/Google/etc.)
- ❌ Detection-evasion / anti-analysis tuning

Everything sensitive is replaced with `example.com` and `.env.example` placeholders.

**Pre-publish checklist:**
- [ ] `git log` and history scrubbed of secrets (consider `git filter-repo`)
- [ ] No real domains/emails/IPs in any file
- [ ] `.env` excluded via `.gitignore`; only `.env.example` committed
- [ ] GoPhish DB and any captured data removed
- [ ] Authorized-use disclaimer present and prominent

---

## License

Released under the MIT License — see `LICENSE`. The license covers documentation only and does not grant permission to conduct unauthorized testing.

---

## Disclaimer

This material is for **education and authorized security testing only**. The author assumes no liability for misuse. Conducting phishing or credential-harvesting against systems or people without explicit written authorization is illegal. Always operate within the law and within a signed rules-of-engagement agreement.
