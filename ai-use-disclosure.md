# AI-Use Disclosure

## Tools used

- **Claude (Anthropic)**: interview synthesis, idea shaping, drafting the workflow and build specs, the revision code changes, test runs, and drafting documentation.
- **Replit Agent (Replit)**: building the first working slice from the drafted specs, and publishing.

## How AI helped, by stage

| Stage | What I did | What AI did |
| --- | --- | --- |
| Discovery | Ran customer interviews with security engineers. Logged each interview in an assumption tracker and categorized pains by the interviewee's level of desperation. Chose the problem to pursue. | Claude synthesized the transcripts and the assumption tracker into recurring problems and the features users cared about most, which helped me frame the core question: "What did the agent actually do?" |
| Workflow and spec | Drafted the initial user workflow (log + policy → findings → human review → export) | Claude turned my draft into structured build specs |
| First working slice | Reviewed and tested the build against my workflow | Replit Agent generated the prototype from those specs |
| Revision | Chose which peer feedback to act on, defer or adapt, and decided to stay Wizard-of-Oz | Claude implemented the three priority fixes (honest empty state, path normalization and credential redaction, policy-edit notice) and the layout zones; ran the five test cases in a browser |
| Documentation | Reviewed every claim against the app and the test results | Claude drafted `revision.md`, this disclosure and README updates |

## Representative prompts

1. **Interview synthesis.** *"Go through these interview notes and the assumption tracker from security engineers interviews and pull out the recurring problems with AI coding agents."* + the de-identified transcripts and my assumption tracker → A synthesis of recurring problems and the features users valued most. I set priorities using the desperation levels I had already assigned in the tracker, not just how often a theme came up. That led to the core features: an evidence-linked action timeline, policy checks, and a human sign-off before anything is shared.

Interview transcripts and the tracker are not included in this public repository.
2. **Revision planning.** *"Use the peer feedback to help me plan the revision. What should I start with?"* + the three peer reviews → A plan with three priority improvements, a feedback-decision table and test cases. I accepted the priorities and the recommendation to stay Wizard-of-Oz.
3. **Layout feedback.** Claude's draft marked a reviewer's layout suggestion as **Deferred**. I asked instead to *"make that small visual change"* → Claude added labeled Inputs/Results zones and numbered result panels; I changed the decision to **Adapted**.

## Human judgment: suggestions I rejected or changed

- **Layout feedback (overruled).** Claude recommended deferring the reviewer's request to separate the page into sections, because the panels already existed. I decided the reviewer's confusion was a usability issue worth a small fix and had it implemented.
- **Which site to submit.** I had two Replit sites: the working prototype and a marketing site claiming the product "generates evidence for the EU AI Act, NIST AI RMF, and ISO 42001." I submitted only the prototype, because the prototype does not support those compliance claims.
- **Scope.** I kept AI judgments simulated instead of rushing a live model, and labeled every simulated part in the interface and the docs.


## Verification

- Ran all five test cases in a real browser, written with success criteria first, and recorded actual output, including a **partial** result (risk case b).
- Checked the before/after on the **published** Replit site with the same input, and captured screenshots.
- Opened the downloaded Markdown reports to confirm redaction holds in the export, not just on screen.
- Confirmed the GitHub commits match what is published, and that the "before" version is preserved at commit `761d05d`.
- **Still needs checking:** redaction of secret formats beyond the patterns tested, behavior on real (non-synthetic) agent logs, and any live-model output, since no model is connected.

## AI inside the product

| | |
| --- | --- |
| **Task** | Judge each agent action against a plain-English policy, detect multi-step workarounds, and draft a cited summary |
| **Inputs** | Agent session log (one JSON action per line) and scope policy |
| **Outputs** | Severity-ranked findings with rationale, confidence and log-line citations; draft summary |
| **Status** | **Simulated.** Prewritten for three synthetic samples and labeled "AI review (simulated)." Custom logs get deterministic rule checks only. No model is called and no API key is used. |

Data note: all logs in the prototype, tests and screenshots are synthetic. No interview notes or real logs are stored in this repository.
