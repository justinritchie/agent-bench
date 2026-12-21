# Multi-agent tasks: which coding agent

Which engine, model and reasoning effort to send a job to, and the fallback. Generated 2026-12-21 UTC, rebuilt about weekly; source snapshots 2026-12-21 to 2026-12-21; own jobs: the 28 days before. First choices changed since 2026-12-14: coding Codex CLI / gpt-6.2-sol -> Claude Code / claude-sonnet-5.6; agentic gpt-6.2-sol -> gpt-6.3-astra; writing Antigravity CLI / gemini-4-carbon -> Codex CLI / gpt-6.3-astra; and 4 more (/bench.json `changes`).

For task class X, use the first choice; if it cannot run right now, the next fallback, in the order listed. The order is the ranking: with few own jobs, the evidence and tie rules can put a lower score first. A `class / kind` row ranks one kind of coding or agentic work; prefer it when the task clearly fits. score 0-1 (cheaper wins when quality is close); $-$$$$ = list-price cost tier; evidence = own jobs in 28 days; proven = at least 5; probation = a new model version counting its predecessor's jobs and public scores for 28 days; effort = the reasoning effort to run at, lowest to highest low, medium, high, xhigh, max (a fallback's follows its cost tier; '(config)' = the CLI's own config; '· source' = moved by a leaderboard gap of 0.03+).

| class | first choice | effort | fallbacks | score | evidence | status |
|---|---|---|---|---|---|---|
| coding | Claude Code / claude-sonnet-5.6 $$$ | medium | Codex CLI / gpt-6.3-astra $$$$ medium (0.89); Codex CLI / gpt-6.2-sol $$$ medium (0.85) | 0.88 | 159 | probation |
| coding / bugfix | Claude Code / claude-sonnet-5.6 $$$ | medium | Codex CLI / gpt-6.2-sol $$$ medium (0.56); Codex CLI / gpt-6.3-astra $$$$ medium (0.57) | 0.61 | 35 | probation |
| coding / features | Codex CLI / gpt-6.3-astra $$$$ | medium | Antigravity CLI / gemini-4-neon $$$$ high (0.73); Claude Code / claude-opus-5.6 $$$$ medium (0.67) | 0.80 | 4 | unproven |
| coding / frontend | Codex CLI / gpt-6.3-astra $$$$ | medium | Claude Code / claude-fable-5.2 $$$$ medium (0.59); Claude Code / claude-opus-5.6 $$$$ medium (0.57) | 0.79 | 1 | unproven |
| coding / review | Claude Code / claude-sonnet-5.6 $$$ | medium | Codex CLI / gpt-6.2-sol $$$ medium (0.65); Grok CLI / grok-4.7 $$$ medium (config) (0.65) | 0.70 | 37 | probation |
| agentic | Codex CLI / gpt-6.3-astra $$$$ | max · Arena | Claude Code / claude-sonnet-5.6 $$$ medium (0.74); Claude Code / claude-fable-5.2 $$$$ medium (0.73) | 0.84 | 16 | probation |
| agentic / terminal | Codex CLI / gpt-6.3-astra $$$$ | medium | Claude Code / claude-haiku-5.5 $ high (0.65); Claude Code / claude-opus-5.6 $$$$ medium (0.67) | 0.78 | 3 | unproven |
| agentic / data | Codex CLI / gpt-6.2-sol $$$ | medium | Claude Code / claude-opus-5.6 $$$$ medium (0.35); Codex CLI / gpt-6.3-astra $$$$ medium (0.59) | 0.68 | 15 | proven |
| agentic / browser | Claude Code / claude-opus-5.6 $$$$ | medium | Codex CLI / gpt-6.2-sol $$$ medium (0.65); Claude Code / claude-sonnet-5.6 $$$ medium (0.44) | 0.40 | 5 | probation |
| agentic / tools | Claude Code / claude-fable-5.2 $$$$ | medium | Codex CLI / gpt-6.3-astra $$$$ max · Arena (0.65); Claude Code / claude-opus-5.6 $$$$ medium (0.63) | 0.67 | 0 | unproven |
| research | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-sonnet-5.6 $$$ medium (0.75); Grok CLI / grok-4.5 $$$ medium (config) (0.63) | 0.78 | 38 | proven |
| reading | Claude Code / claude-fable-5.2 $$$$ | medium | Grok CLI / grok-4.7 $$$ medium (config) (0.67); Claude Code / claude-sonnet-5.6 $$$ medium (0.62) | 0.87 | 20 | proven |
| writing | Codex CLI / gpt-6.3-astra $$$$ | medium | Antigravity CLI / gemini-4-neon $$$$ high (0.76); Claude Code / claude-sonnet-5.6 $$$ medium (0.69) | 0.87 | 10 | probation |

Kinds: bugfix = finding and fixing defects in existing code; features = new features, tools and restructuring; frontend = web pages, UI components and styling; review = code review, audits and tests; terminal = shell, installs, configuration, server upkeep; data = data processing and one-off scripts; browser = driving web pages and forms; tools = multi-step work through APIs and tool connectors.

Is a higher effort worth it? One step up in effort: Artificial Analysis Intelligence Index points gained / times the list-price cost per task (a general index, in no score here; the cost of its tasks, not of our jobs). Every level: /bench.json `cost_curve`.

| model | low to medium | low to high | medium to high | high to xhigh | xhigh to max |
|---|---|---|---|---|---|
| claude-fable-5.2 | +3.0 / 1.2x | - | +4.0 / 2.4x | +1.0 / 1.7x | +3.0 / 1.8x |
| claude-opus-5.6 | +0.0 / 1.1x | - | +2.0 / 1.3x | +1.0 / 1.6x | +3.0 / 3.4x |
| claude-sonnet-5.6 | +3.0 / 1.3x | - | +5.0 / 1.9x | +3.0 / 2.0x | +2.0 / 2.8x |
| claude-haiku-5.5 | +5.0 / 2.6x | - | +4.0 / 1.8x | +5.0 / 1.6x | +3.0 / 1.7x |
| gpt-6.2-sol | +12.0 / 2.1x | - | +3.0 / 1.4x | +1.0 / 1.1x | +2.0 / 1.6x |
| gpt-6.3-astra | +15.0 / 2.9x | - | +4.0 / 2.0x | +1.0 / 1.4x | +2.0 / 2.4x |
| grok-4.7 | - | +5.0 / 2.6x | - | +1.0 / 1.3x | - |
| gemini-4-neon | +12.0 / 2.1x | - | +6.0 / 2.0x | +2.0 / 1.7x | - |

Own jobs of one model at two effort levels, per class. Not a controlled test: the effort was chosen per job. What the leaderboards gain per level: /bench.json `classes.X.effort_evidence`. No source gives tokens per level.
- coding: GPT-6.2 Sol in Codex CLI: 60 of 84 finished cleanly at medium, 120 of 167 at high.
- agentic: GPT-6.2 Sol in Codex CLI: 25 of 27 finished cleanly at medium, 44 of 50 at high.
- research: GPT-6.2 Sol in Codex CLI: 34 of 45 finished cleanly at medium, 10 of 16 at high.
- reading: GPT-6.2 Sol in Codex CLI: 7 of 11 finished cleanly at medium, 32 of 37 at high.
- writing: not enough data (no model has 5 or more jobs at each of two effort levels).

Where a number comes from (/bench.json): `classes.X.first_choice.inputs` (a score's inputs, each public metric with its source and link), `sources` (snapshot dates), `method.fields` (definitions).
