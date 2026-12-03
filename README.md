# AgentTrace

AgentTrace turns an AI coding agent's session log into an evidence-linked report of what the agent touched and whether it was allowed to, with a required human sign-off before anything is shared.

**Intended user:** a security or engineering lead who has to answer "what did the agent actually do?" after an AI coding agent works in a repository or cloud account.

## Open the prototype

- **[Live prototype on Replit](https://genai-practice-karitonze.replit.app/)**: no login, API key or install needed
- **Code:** [`index.html`](index.html), a single page that runs entirely in the browser
- **Run locally:** open `index.html` in a browser, or run `python3 -m http.server 5000` in this folder

**How to try it:** pick one of the three synthetic samples (or paste a log, one JSON action per line), keep the default policy, click **Analyze session**, confirm or dismiss each flag, check the review box, and download the report. To see the rules-only path, paste the custom test log from [`revision.md`](revision.md#4-evaluation). Use synthetic data only.

## Project documents

| Document | What's in it |
| --- | --- |
| [Prototype revision](revision.md) | Priority improvements, peer feedback response, five test cases, before/after comparison, evidence interpretation, risk response, limitations and next priorities |
| [AI-use disclosure](ai-use-disclosure.md) | Tools used, representative prompts, where my judgment overrode AI suggestions, verification, and AI inside the product |
| [Before/after screenshots](docs/) | Same custom log on the original and revised versions |

## Demo Video

**[Watch the demo on Google Drive](DRIVE_LINK_HERE)** (2–3 minutes, narrated)

## AI role: what's working and what's simulated

The intended AI judges each agent action against a plain-English policy, detects multi-step workarounds (e.g., "access denied → assume a stronger role → retry"), and drafts a summary in which every claim cites log lines.

| Part of the flow | Status |
| --- | --- |
| Log parsing, numbered timeline, secret redaction | **Working** |
| Rule checks: destructive commands, IAM/credential use, production changes, writes outside allowed folders (path-normalized), plaintext credentials | **Working** |
| Coverage banners and "not a safety clearance" messaging | **Working** |
| Flag review, export gate, Markdown export | **Working** |
| AI findings, multi-step detection, AI summary | **Simulated**: prewritten for the three samples and labeled "AI review (simulated)" |
| Custom logs | **Rule checks only**, labeled as such |

No model is called and no credentials are used. See [`revision.md`](revision.md) for how the simulation works and why a live model was deferred.

## Version history

- **First working slice:** [`761d05d`](https://github.com/stardess/genai-practice/blob/761d05d/index.html), with the three original tests in that version's README
- **Prototype revision (current):** honest empty and partial results, path normalization and credential redaction, policy-edit notice, labeled Inputs/Results zones

## Repository safety

All logs, tests and screenshots use synthetic data. The credential strings in the samples are fake. Interview notes and real logs are not stored in this public repository.
