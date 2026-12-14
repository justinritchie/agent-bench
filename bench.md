# Multi-agent tasks: which coding agent

Which engine, model and reasoning effort to send a job to, and the fallback. Generated 2026-12-14 UTC, rebuilt about weekly; source snapshots 2026-12-14 to 2026-12-14; own jobs: the 28 days before. First choices changed since 2026-12-07: coding Claude Code / claude-sonnet-5.5 -> Codex CLI / gpt-6.2-sol; agentic Claude Code / claude-fable-5.2 -> Codex CLI / gpt-6.2-sol; writing Claude Code / claude-fable-5.2 -> Antigravity CLI / gemini-4-carbon; and 3 more (/bench.json `changes`).

For task class X, use the first choice; if it cannot run right now, the next fallback, in the order listed. The order is the ranking: with few own jobs, the evidence and tie rules can put a lower score first. A `class / kind` row ranks one kind of coding or agentic work; prefer it when the task clearly fits. score 0-1 (cheaper wins when quality is close); $-$$$$ = list-price cost tier; evidence = own jobs in 28 days; proven = at least 5; probation = a new model version counting its predecessor's jobs and public scores for 28 days; effort = the reasoning effort to run at, lowest to highest low, medium, high, xhigh, max (a fallback's follows its cost tier; '(config)' = the CLI's own config; '· source' = moved by a leaderboard gap of 0.03+).

| class | first choice | effort | fallbacks | score | evidence | status |
|---|---|---|---|---|---|---|
| coding | Codex CLI / gpt-6.2-sol $$$ | medium | Codex CLI / gpt-6.3-astra $$$$ medium (0.82); Claude Code / claude-sonnet-5.5 $$$ medium (0.79) | 0.81 | 104 | proven |
| coding / bugfix | Codex CLI / gpt-6.2-sol $$$ | medium | Claude Code / claude-sonnet-5.5 $$$ medium (0.58); Grok CLI / grok-4.7 $$$ medium (config) (0.38) | 0.59 | 11 | proven |
| coding / features | Antigravity CLI / gemini-4-carbon $$$$ | high | Antigravity CLI / gemini-4-neon $$$$ high (0.67); Claude Code / claude-opus-5.5 $$$$ medium (0.50) | 0.69 | 0 | unproven |
| coding / frontend | Codex CLI / gpt-6.3-astra $$$$ | medium | Claude Code / claude-opus-5.5 $$$$ medium (0.52); Claude Code / claude-fable-5.2 $$$$ medium (0.50) | 0.68 | 1 | unproven |
| coding / review | Codex CLI / gpt-6.2-sol $$$ | medium | Antigravity CLI / gemini-4-neon $$$$ high (0.63); Codex CLI / gpt-6.3-astra $$$$ medium (0.60) | 0.74 | 57 | proven |
| agentic | Codex CLI / gpt-6.2-sol $$$ | medium | Claude Code / claude-sonnet-5.5 $$$ medium (0.64); Claude Code / claude-fable-5.2 $$$$ medium (0.61) | 0.67 | 22 | proven |
| agentic / terminal | Codex CLI / gpt-6.3-astra $$$$ | medium | Claude Code / claude-opus-5.5 $$$$ medium (0.65); Claude Code / claude-fable-5.2 $$$$ medium (0.63) | 0.64 | 0 | unproven |
| agentic / data | Codex CLI / gpt-6.2-sol $$$ | medium | - | 0.50 | 2 | unproven |
| agentic / browser | Claude Code / claude-sonnet-5.5 $$$ | medium | Claude Code / claude-opus-5.5 $$$$ medium (0.42) | 0.57 | 1 | unproven |
| agentic / tools | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-opus-5.5 $$$$ medium (0.60); Antigravity CLI / claude-opus-5.5 $$$$ high (0.60) | 0.65 | 0 | unproven |
| research | Claude Code / claude-fable-5.2 $$$$ | medium | Antigravity CLI / gemini-4-neon $$$$ high (0.65); Claude Code / claude-opus-5.5 $$$$ medium (0.54) | 0.69 | 13 | proven |
| reading | Claude Code / claude-fable-5.2 $$$$ | medium | Codex CLI / gpt-6.2-sol $$$ medium (0.61); Antigravity CLI / gemini-4-neon $$$$ high (0.52) | 0.79 | 13 | proven |
| writing | Antigravity CLI / gemini-4-carbon $$$$ | high | Claude Code / claude-fable-5.2 $$$$ medium (0.60); Claude Code / claude-opus-5.5 $$$$ medium (0.63) | 0.67 | 0 | unproven |

Kinds: bugfix = finding and fixing defects in existing code; features = new features, tools and restructuring; frontend = web pages, UI components and styling; review = code review, audits and tests; terminal = shell, installs, configuration, server upkeep; data = data processing and one-off scripts; browser = driving web pages and forms; tools = multi-step work through APIs and tool connectors.

Is a higher effort worth it? One step up in effort: Artificial Analysis Intelligence Index points gained / times the list-price cost per task (a general index, in no score here; the cost of its tasks, not of our jobs). Every level: /bench.json `cost_curve`.

| model | low to medium | low to high | medium to high | high to xhigh | xhigh to max |
|---|---|---|---|---|---|
| claude-fable-5.2 | +2.0 / 1.2x | - | +6.0 / 2.4x | +0.0 / 1.6x | +3.0 / 1.8x |
| claude-opus-5.5 | +13.0 / 2.5x | - | +4.0 / 1.4x | +6.0 / 1.7x | +1.0 / 1.7x |
| claude-sonnet-5.5 | +5.0 / 1.5x | - | +10.0 / 2.1x | +9.0 / 2.5x | +5.0 / 2.4x |
| gpt-6.2-sol | +11.0 / 2.3x | - | +3.0 / 1.4x | +1.0 / 1.2x | +1.0 / 1.6x |
| gpt-6.3-astra | +14.0 / 2.6x | - | +4.0 / 1.9x | +1.0 / 1.4x | +2.0 / 2.2x |
| gemini-4-carbon | +4.0 / 0.9x | - | +2.0 / 1.2x | - | - |
| grok-4.7 | - | +4.0 / 2.5x | - | +0.0 / 1.3x | - |
| gemini-4-neon | +11.0 / 2.2x | - | +5.0 / 2.0x | +2.0 / 1.7x | - |

Own jobs of one model at two effort levels, per class. Not a controlled test: the effort was chosen per job. What the leaderboards gain per level: /bench.json `classes.X.effort_evidence`. No source gives tokens per level.
- coding: Claude Opus 5.5 in Claude Code: 9 of 148 finished cleanly at medium, 2 of 36 at high.
- agentic: GPT-6.1 Sol in Codex CLI: 9 of 9 finished cleanly at medium, 20 of 22 at high.
- research: GPT-6.2 Sol in Codex CLI: 13 of 14 finished cleanly at medium, 5 of 6 at high.
- reading: Claude Opus 5.5 in Claude Code: 1 of 25 finished cleanly at medium, 7 of 44 at high.
- writing: not enough data (no model has 5 or more jobs at each of two effort levels).

Where a number comes from (/bench.json): `classes.X.first_choice.inputs` (a score's inputs, each public metric with its source and link), `sources` (snapshot dates), `method.fields` (definitions).
