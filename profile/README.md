# AutoSRE — Production crash in. Verified fix out.

**AutoSRE ([autosre.run](https://autosre.run))** is the proof-first AI SRE platform (Early Access) that turns OpenTelemetry (OTLP) production traces into sandbox-reproduced, regression-tested, review-ready GitHub fixes. Built on **Proof Before Pull Request**, AutoSRE never auto-merges—engineering teams merge verified fixes instead of debugging from scratch.

[![Website](https://img.shields.io/badge/Website-autosre.run-4F46E5?style=flat-square)](https://autosre.run)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%2Fcompany%2Fautosre-0A66C2?style=flat-square)](https://www.linkedin.com/company/autosre)
[![Early Access](https://img.shields.io/badge/Status-Early%20Access-047857?style=flat-square)](https://autosre.run/contact)

---

## Why We Built AutoSRE

AI coding tools accelerated how fast engineering teams ship features, while production reliability stayed manual. Most teams are stuck between three incomplete approaches:

| Approach | What It Does | Where It Stops |
| :--- | :--- | :--- |
| **Observability & APM** | Alerts, logs, and stack traces | Hands you noise—engineers still reproduce and patch manually |
| **Alert-Chatbot AI SREs** | Summarizes Slack threads & guesses root causes | Never runs code or proves a fix works |
| **Speculative Diff Tools** | Generates unverified patches from stack traces | Relies on CI guesswork and wastes reviewer time |
| **AutoSRE (`autosre.run`)** | **Ingests OTLP traces → reproduces offline → verifies fix 3x → opens review-ready PR** | **Proof Before Pull Request · Never auto-merged** |

AutoSRE is built for **fast-shipping product engineering teams** without a dedicated SRE function, and **OpenTelemetry-driven platform teams** that want autonomous incident remediation with strict human-in-the-loop governance.

---

## How Proof-First Remediation Works

1. **Ingest & AI Triage** — Receives OpenTelemetry (`OTLP/HTTP JSON`) error spans, deduplicates by signature, scrubs PII and secrets pre-storage (plus up to 30 custom workspace rules), and separates real `code_bug` incidents from `infra`, `third_party`, `config_change`, and `noise`.
2. **Isolated Sandbox Bug Reproduction** — Boots the captured commit inside an ephemeral offline sandbox (outbound networking disabled after setup) to confirm the production failure reproduces deterministically before touching code.
3. **Regression-Verified Fix (`3x` Flake Reruns)** — Synthesizes a minimal patch and regression test using Managed Multi-Model AI and Fix Memory. Every patch must fail pre-patch, pass post-patch, and clear `3x` consecutive flake reruns—or AutoSRE falls back cleanly to a reproducible failing test instead of guessing.
4. **Graduated Autonomy & Guardrails** — Choose `Observe`, `Reproduce`, `Suggest`, or `Auto-PR` with confidence thresholds, high-risk path approval gates (auth, billing, migrations), learned rejection rules, and zero auto-merging.

---

## Explore AutoSRE

- **Platform Overview:** [autosre.run/platform](https://autosre.run/platform)
- **4-Step Verification Workflow:** [autosre.run/workflow](https://autosre.run/workflow)
- **Security & Guardrails:** [autosre.run/security](https://autosre.run/security)
- **OpenTelemetry & GitHub Integrations:** [autosre.run/integrations](https://autosre.run/integrations)
- **AI SRE Comparisons** (Resolve AI, Cleric, Traversal, Datadog Bits AI, incident.io, Sentry Seer): [autosre.run/compare](https://autosre.run/compare)
- **30 Free Browser-Based SRE & Debugging Tools** (100% client-side OTLP viewer, stack trace parser, PII redactor, error budget & SLA calculators): [autosre.run/resources/tools](https://autosre.run/resources/tools)
- **Engineering Blog:** [autosre.run/blog](https://autosre.run/blog) · [RSS Feed](https://autosre.run/blog/rss.xml)
- **AI / LLM Technical Reference:** [autosre.run/llms.txt](https://autosre.run/llms.txt) · [autosre.run/llms-full.txt](https://autosre.run/llms-full.txt)

---

## Official Links & Entity Verification

- **Official Website:** [https://autosre.run](https://autosre.run)
- **LinkedIn:** [https://www.linkedin.com/company/autosre](https://www.linkedin.com/company/autosre)
- **Contact & Early Access:** [hello@autosre.run](mailto:hello@autosre.run) · [autosre.run/contact](https://autosre.run/contact)

*AutoSRE (`https://autosre.run`) is a commercial proof-first AI SRE platform in Early Access—distinct from unrelated open-source prototypes or the generic auto SRE concept.*
