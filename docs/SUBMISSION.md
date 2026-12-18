# Submission texts

Replace `VIDEO_LINK` everywhere before pasting.

---

## A. DoraHacks: "Submit Build"

**BUIDL name:** PhishCheck

**One-line description (tagline):**
An OpenMinion agent that tells IT helpdesks whether a reported email is phishing, with evidence, and resists prompt injection hidden in the email.

**Description:**

PhishCheck turns the daily helpdesk question "is this email real?" into a repeatable, evidence-backed workflow, built on the OpenMinion 0.1 Python SDK (0.1.27).

**What it does:** you give it a saved email (.eml). 19 deterministic rules score it (lookalike and punycode domains, display-name spoofing, link text that lies, SPF/DKIM/DMARC, dangerous attachments, hidden text, text aimed at AI tools). Then an OpenMinion analyst agent investigates with 5 READ_ONLY tools (forced to call `scan_email` first) and writes a verdict, evidence, helpdesk actions and a plain-language warning for staff. It never opens links or attachments.

**Real results (Groq openai/gpt-oss-120b, Windows 11):** 4 of 4 correct. The agent caught a hidden prompt injection telling AI assistants to mark a crypto scam safe, and on a legitimate IT notice it chose 3 tools by itself and overruled a false-positive rule ("IT will never ask for your password").

**OpenMinion usage:** `@tool(READ_ONLY)`, `forced_tools`, `run_stream(on_delta)`, `session_id`, `approval_callback`, three `subagent()`s (reviewer, formatter, direct-answer fallback), `output_type` + `AgentOutputValidationError.raw_text`, `ProviderError` / `TurnTimeoutError`, `run.stats`, `brain.auto_fact_extraction` config.

**Findings (25% of judging):** 20+ findings from 7 real-model runs, each with telemetry. The main ones:
- `output_type` is never shown to the model, and JSON wording in the turn correlated with the closure judge discarding finished answers (7/7 passes without it, 2/2 failures with it).
- About 30% of first turns, the hidden `task_update` gate discarded the forced tool call and returned "Please restate the current task" as a normal reply.
- Setup leaves two default connections and rewrites the openai provider block.
- **Bug + fix:** the auto-fact-extraction `timeout_seconds` is filtered out before every request, so the documented 20 s timeout never applies. No-key repro, one-line fix, regression test (6/7 fail before, 7/7 pass after).

**Links:**
- Repo: https://github.com/theguynextd0r/phishcheck
- Demo video: VIDEO_LINK
- Hackathon PR: COMMUNITY_PR_LINK
- OpenMinion issue: ISSUE_LINK · fix PR: FIX_PR_LINK

**Tags:** OpenMinion, Cortensor, AI agent, cybersecurity, phishing, IT support, Python

---

## B. Pull request to the Hackathon #5 repository

**Title:** `[Hackathon #5] PhishCheck: OpenMinion phishing triage agent for IT helpdesks (tools/phishcheck)`

**Body:**

### PhishCheck: Cortensor Hackathon #5

An OpenMinion 0.1.27 agent that triages reported emails (.eml) for IT helpdesks: 19 deterministic rules plus an analyst agent with READ_ONLY tools, which produces a verdict, evidence, actions and a staff warning.

- **Public repo:** https://github.com/theguynextd0r/phishcheck
- **Demo video (about 3 min):** VIDEO_LINK
- **Setup / run:** [README](https://github.com/theguynextd0r/phishcheck#setup) · Windows guide: `docs/WINDOWS_SETUP.md`
- **Working example (real model):** `examples/run-07-groq-all-four/`: 4/4 correct on Groq `openai/gpt-oss-120b`

#### OpenMinion SDK workflow (short)
1. `phishtools.evaluate()` runs 19 rules and gives a score and baseline verdict.
2. Analyst `Agent(tools=[5 × @tool(min_scope="READ_ONLY")], forced_tools=["scan_email"], session_id=…)` with `run_stream(on_delta=…)` writes a labelled plain-text analysis.
3. `parse_analysis()` builds a Pydantic `PhishReport`. Recovery: a fresh-session retry on runtime refusals, then a tool-less `subagent()` direct answer, then a formatter `subagent(output_type=PhishReport)`, then the rules verdict.
4. A reviewer `subagent()` gives a second opinion when the model is more lenient than the rules, or the verdict is borderline.
5. Reports: Markdown + JSON + `TRIAGE_SUMMARY.md` + `RUN_LOG.jsonl` (with `run.stats`).

#### Building Blocks Tested
See [BUILDING_BLOCKS_TESTED.md](https://github.com/theguynextd0r/phishcheck/blob/main/BUILDING_BLOCKS_TESTED.md). It worked: READ_ONLY tools, forced tools on real models, model-chosen extra tools, typed errors, subagents and telemetry. It didn't: `output_type` in tool turns, the task-context gate (R17), the closure judge discarding answers (R7), and the fact-extraction timeout (R1).

#### What We Learned
See [WHAT_WE_LEARNED.md](https://github.com/theguynextd0r/phishcheck/blob/main/WHAT_WE_LEARNED.md): 8 prioritised product asks, each with telemetry evidence in `docs/FINDINGS_LOG.md`.

#### Bonus: bug report + fix
- Issue: ISSUE_LINK: `brain.auto_fact_extraction.timeout_seconds` never reaches the request (`structured_timeout_seconds` is dropped by the phase-hint filter).
- Fix PR: FIX_PR_LINK: a one-line allowlist fix + regression test (6/7 fail before, 7/7 pass after); no-key repro included.

---

## C. Commit message for the community-projects branch

```
Add PhishCheck (Hackathon #5): OpenMinion phishing triage agent
```
