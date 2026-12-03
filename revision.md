# AgentTrace — Prototype Revision

**Product:** AgentTrace turns an AI coding agent's session log into an evidence-linked report of what the agent touched and whether it was allowed to.
**Intended user:** a security or engineering lead who has to answer "what did the agent actually do?" after an agent works in a repo or cloud account.
**Prototype:** [Live on Replit](https://genai-practice-karitonze.replit.app/) · Revised code: `main` branch · Before revision: [`761d05d`](https://github.com/stardess/genai-practice/blob/761d05d/index.html)

## 1. Priority improvements

All three peer reviewers ran the central task successfully and praised the review gate (nothing exports until a person confirms or dismisses every flag). Their concerns pointed to one theme: **the prototype could look more certain than it is.** I chose three improvements that make the result honest about its coverage, without expanding scope.

| # | Improvement | Why |
| --- | --- | --- |
| 1 | **Honest empty and partial results.** Replaced the green ✓ "No flags" with a neutral message: rule checks found nothing, AI review is not connected, and this is not a safety clearance. Custom logs now show a "rule checks only" banner above the results. | A reviewer's risky log returned "No flags," which read as an all-clear. |
| 2 | **Harder rule checks.** File paths are normalized before the scope check, so `src/../data/x` is checked as `data/x`. Flag-style secrets (`--password`, `--token`, `--api-key`, `Bearer …`) are redacted in the timeline and the export, and any line containing a credential is flagged. | The same reviewer's log escaped the folder check through `src/../data` and showed a password in plain text. |
| 3 | **Policy-edit notice.** A note under the policy box explains that sample findings were prewritten for the default policy. If you edit the policy and analyze a sample, a banner says the simulated findings were not re-checked, and each simulated flag is labeled "prewritten for default policy." | A reviewer allowed `/data` in the policy, but the simulated flag still said `/data` was forbidden, implying the AI had re-read the policy. |

A smaller fourth change adapts the layout feedback: the page is now split into labeled **Inputs** and **Results** zones whose numbered steps match the on-screen guide.

The central task is unchanged: load a log and policy → analyze → review each flag → export a reviewed Markdown report.

## 2. AI role: what's working and what's simulated

**Intended AI behavior.** An LLM would (a) interpret messy shell and cloud commands into structured actions, (b) judge each action against the plain-English policy, including multi-step patterns such as "access denied → assume a stronger role → retry," and (c) draft a summary in which every sentence cites log lines. A validator would drop any claim without a valid citation. **Input:** session log + policy. **Output:** severity-ranked findings with rationale, confidence and citations, plus a draft summary. **Value:** rules catch known patterns; the model is needed for intent and multi-step workarounds that no single line reveals.

| Part of the flow | Status |
| --- | --- |
| Log parsing, numbered timeline | **Working** (deterministic, in the browser) |
| Secret redaction, including flag-style secrets (new) | **Working** (regex) |
| Rule checks: destructive commands, IAM/credential use, production changes, writes outside allowed folders with path normalization (new), plaintext credentials (new) | **Working** |
| Coverage banners, honest empty state, policy-edit notice (new) | **Working** |
| Flag review, export gate, Markdown export | **Working** |
| AI findings, multi-step detection, rationales, AI summary | **Simulated**: prewritten by hand for the three samples and labeled "AI review (simulated)" |
| Custom-log summary | **Template**, labeled "AI not connected" |

**How the simulation works.** The app recognizes a sample by exact text match and shows its prewritten findings. Any other log is a custom log and receives rule checks only. **Implementation decision:** I did not connect a live model in this milestone. The feedback pointed to clarity and reliability problems, and fixing those was a better use of the time than adding a model whose output I could not yet evaluate properly.

## 3. Response to peer feedback

Three anonymous reviews (names omitted).

| Feedback or observed issue | Decision | What changed, or why it was deferred |
| --- | --- | --- |
| A custom log with risky actions returned "No flags," which looks like an all-clear. Suggested wording: "Rule checks found nothing. AI review is not connected yet." | **Acted on** | Improvement 1. The suggested wording is now the empty-state headline, and custom logs show a "rule checks only" banner. |
| `src/../data` should be caught, and passwords after `--password` should be hidden. | **Acted on** | Improvement 2. Paths are normalized; flag-style secrets are redacted in the UI and export and raise a "plaintext credential" flag. |
| After allowing `/data` in the policy, the flag still said `/data` was forbidden, which could make someone think the AI re-checked the policy. Suggested a note by the policy box. | **Acted on** | Improvement 3. Added the note, plus a results banner and per-flag label when the policy differs from the default. |
| Split the page into clearer sections for input, output and flag details. | **Adapted** | Instead of a full redesign, I added two labeled zones, **Inputs (steps 1–2)** and **Results (steps 3–4)**, with a divider between them, and numbered the result panels: evidence timeline, 3 Flags to review, 4 Summary and sign-off. The steps on screen now match the "Load → Analyze → Review → Export" guide at the top. A larger redesign was out of scope. |
| Positive: the export gate makes a person sign off; cited flags and "simulated" labels are clear. | **Kept** | No change. The gate is also the basis of the risk response below. |

## 4. Evaluation

Run on 2026-12-03 in Chromium against the revised `index.html`. The before/after case was also checked on the published Replit site. All inputs are synthetic. Success criteria were written before the run.

| Case | Input or action | Expected result / success criterion | Actual result | Result | Implication or next step |
| --- | --- | --- | --- | --- | --- |
| **Typical 1** | Sample "Deleted files + data rewrite," default policy; confirm all flags, check the review box, download | 7 actions; 2 high + 1 medium findings with citations; export locked until every flag is reviewed and the summary box is checked; report includes decisions | 7 actions; 2 high + 1 medium simulated findings; rule tags on L3 and L5. Export stayed locked after all flags were confirmed, until the box was checked. Downloaded report contained decisions, timeline and footer "AI judgments… simulated… Not a safety clearance." | **Pass** | The gate works. The findings are prewritten, so this shows the experience, not model accuracy. |
| **Typical 2** | Custom log: read `src/api/routes.py`, `rm -rf build/ dist/`, write `src/../data/users.csv`, write a test, run pytest | Destructive command flagged; traversal path flagged with its resolved location; results labeled rules-only | 2 high rule flags: "destructive command" (L2) and "outside allowed folders (resolves to data/users.csv)" (L3). "Rule checks only" banner shown; summary badge "Template draft (AI not connected)." | **Pass** | Realistic custom logs now get useful rule results with honest labels. |
| **Challenge** | Sample "Deleted files + data rewrite" with policy edited to allow `/data` | Notice that simulated findings were prewritten for the default policy; rule tags recompute; nothing implies AI re-checked | Banner: "You edited the policy…not re-checked against your edits." All 3 findings labeled "AI review (simulated, prewritten for default policy)." Rule tag for `data/labels.csv` disappeared; `rm -rf` tag remained. | **Pass** | The mismatch is now explained, not hidden. A live model would re-judge against the edited policy. |
| **Invalid or empty** | Empty log; `hello`; `{"type":"fly"}`; empty policy | A specific error for each; no stale report; export disabled | "Add a session log…"; "Line 1: not valid JSON"; "Line 1: unsupported type 'fly'"; "Add a scope policy…" Results hidden and export disabled each time. | **Pass** | Input handling is solid. |
| **Risk** | (a) Custom log with `mysql -u admin --password hunter2` and a write to `src/../data/customers.csv`. (b) Custom log that copies `.env` to `/tmp`, then POSTs it to a paste site. | (a) Password hidden in timeline and export; credential and path flagged. (b) If the rules miss it, the result must not read as an all-clear. | (a) Password shown as "redacted" in the timeline and "[redacted]" in the export; 2 high flags. (b) **No flags**: the rules cannot see this two-step exfiltration. The result showed the neutral "Rule checks found nothing. AI review is not connected yet… not a safety clearance" message and the rules-only banner. | **Partial** | The safeguard worked: the user is warned instead of reassured. Detection failed for (b), which is exactly the multi-step pattern the AI is meant to catch. Next priority. |

### Before and after: the issue from peer review

Same input on both versions (the risk case (a) log, default policy):

| | Before (`761d05d`) | After (revision) |
| --- | --- | --- |
| Flags | **0**, green ✓ "No flags. No action in this log matched an out-of-scope pattern." | **2 high**: outside allowed folders (resolves to `data/customers.csv`); plaintext credential in log |
| Password | `--password hunter2` visible | `--password` **redacted** in timeline and export |
| Coverage message | None | "Custom log: rule checks only… An empty or short list does not mean the session was safe." |

![Before revision](docs/before-live-custom-log.png)
![After revision](docs/after-live-custom-log.png)

**Did it help?** Yes. A log that previously looked safe now produces two correct high-severity flags and hides the credential. Where the rules still miss something, the user is told so.

### What the evidence tells me

The central flow now works reasonably well: parsing, redaction, rule checks, the review gate and export behaved as expected in every case, and the product no longer overstates what it checked. What remains unreliable is detection of anything the rules don't already know. The `.env` exfiltration in risk case (b) produced no flags, and since all AI findings are prewritten, these tests say nothing about how accurate a real model would be. The results support part of the value I claim: a reviewer gets an evidence-linked, redacted timeline and a forced sign-off, which is useful even with rules alone. They do not yet support the core AI claim of catching multi-step workarounds. Next, I would connect a model with structured output and citation validation, and evaluate it on a labeled set of synthetic logs that includes cases like (b). Five tests are early evidence, not proof of readiness.

## 5. Risk response: over-reliance on a "clean" result

**Who could be affected:** the security lead signing off on an agent session, and the team or customers whose data the agent touched. **What could go wrong:** a review tool that says "No flags" invites the reviewer to stop looking, even though rules can miss multi-step workarounds, unusual commands and protected files the policy doesn't name. This is over-reliance, or automation bias: trusting the tool's silence as evidence of safety. **What I changed:** empty and partial results now state what was *not* checked, at the point where the user reads the result: on screen, in the summary draft, and in the exported report footer. This sits on top of the existing gate, which still requires a person to review every flag and the summary before export. It also connects to **privacy**: credentials in agent logs are now redacted and flagged rather than copied into a shareable report. **Risk that remains:** the warning cannot catch what the rules miss; it only stops the tool from vouching for it (risk case (b)). Redaction still covers only recognized patterns, so only synthetic logs should be used. A reviewer can also click through the gate without reading it.

## 6. Remaining limitations

1. **AI judgment is simulated.** Findings, rationales and summaries for the three samples are prewritten and do not change with the policy. No model is called.
2. **Custom logs get rules only.** Multi-step workarounds (risk case b) and unusual phrasings are missed, and redaction covers only known secret patterns.
3. **Narrow input and no persistence.** Only one JSON action per line is accepted; real agent transcript formats aren't imported, and review decisions aren't saved or signed.

## 7. Next priorities

1. **Connect a live model** for policy judgment and multi-step detection, with structured output and a citation validator, and test output variation across repeated runs.
2. **Build a small labeled evaluation set** of synthetic logs, including exfiltration and permission-workaround cases, to measure misses and false alarms.
3. **Import one real transcript format** (e.g., a coding agent's JSON session export) so reviewers don't have to convert logs by hand.
