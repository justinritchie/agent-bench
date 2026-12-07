# Multi-agent tasks: which coding agent

Which engine, model and reasoning effort to send a job to, and the fallback. Generated 2026-12-07 UTC, rebuilt about weekly; source snapshots 2026-12-07 to 2026-12-07; own jobs: the 28 days before. First choices changed since 2026-11-30: coding Codex CLI / gpt-6.2-sol -> Claude Code / claude-sonnet-5.5; agentic claude-haiku-5.5 -> claude-fable-5.2; writing Antigravity CLI / gemini-4-argon -> Claude Code / claude-fable-5.2; and 4 more (/bench.json `changes`).

For task class X, use the first choice; if it cannot run right now, the next fallback, in the order listed. The order is the ranking: with few own jobs, the evidence and tie rules can put a lower score first. A `class / kind` row ranks one kind of coding or agentic work; prefer it when the task clearly fits. score 0-1 (cheaper wins when quality is close); $-$$$$ = list-price cost tier; evidence = own jobs in 28 days; proven = at least 5; probation = a new model version counting its predecessor's jobs and public scores for 28 days; effort = the reasoning effort to run at, lowest to highest low, medium, high, xhigh, max (a fallback's follows its cost tier; '(config)' = the CLI's own config; '· source' = moved by a leaderboard gap of 0.03+).

| class | first choice | effort | fallbacks | score | evidence | status |
|---|---|---|---|---|---|---|
| coding | Claude Code / claude-sonnet-5.5 $$$ | medium | Codex CLI / gpt-6.2-sol $$$ xhigh (config) (0.83); Claude Code / claude-opus-5.5 $$$$ medium (0.68) | 0.86 | 67 | proven |
| coding / bugfix | Codex CLI / gpt-6.2-sol $$$ | xhigh (config) | Claude Code / claude-sonnet-5.5 $$$ medium (0.58); Claude Code / claude-opus-5.5 $$$$ medium (0.48) | 0.62 | 11 | proven |
| coding / features | Antigravity CLI / gemini-4-carbon $$$$ | high | Antigravity CLI / gemini-4-neon $$$$ high (0.67); Claude Code / claude-opus-5.5 $$$$ medium (0.62) | 0.69 | 0 | unproven |
| coding / frontend | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-opus-5.5 $$$$ medium (0.53); Antigravity CLI / claude-opus-5.5 $$$$ high (0.68) | 0.76 | 14 | proven |
| coding / multilang | Claude Code / claude-opus-5.5 $$$$ | medium | - | 0.50 | 2 | unproven |
| coding / review | Codex CLI / gpt-6.2-sol $$$ | xhigh (config) | Claude Code / claude-opus-5.5 $$$$ medium (0.58); Antigravity CLI / gemini-4-neon $$$$ high (0.59) | 0.77 | 57 | proven |
| agentic | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-haiku-5.5 $ high (0.70); Claude Code / claude-sonnet-5.5 $$$ medium (0.65) | 0.68 | 40 | proven |
| agentic / terminal | Claude Code / claude-opus-5.5 $$$$ | medium | Claude Code / claude-fable-5.2 $$$$ medium (0.57); Claude Code / claude-sonnet-5.5 $$$ medium (0.67) | 0.67 | 1 | unproven |
| agentic / data | Codex CLI / gpt-6.2-sol $$$ | xhigh (config) | Claude Code / claude-sonnet-5.5 $$$ medium (0.50) | 0.50 | 2 | unproven |
| agentic / browser | Claude Code / claude-sonnet-5.5 $$$ | medium | Claude Code / claude-opus-5.5 $$$$ medium (0.42) | 0.57 | 1 | unproven |
| agentic / tools | Claude Code / claude-fable-5.2 $$$$ | medium | Antigravity CLI / claude-opus-5.5 $$$$ high (0.57); Codex CLI / gpt-6.2-sol $$$ xhigh (config) (0.49) | 0.62 | 1 | unproven |
| research | Claude Code / claude-fable-5.2 $$$$ | medium | Grok CLI / grok-4.7 $$$ medium (config) (0.56); Antigravity CLI / gemini-4-neon $$$$ high (0.57) | 0.66 | 41 | proven |
| reading | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-sonnet-5.5 $$$ medium (0.58); Codex CLI / gpt-6.2-sol $$$ xhigh (config) (0.60) | 0.69 | 63 | proven |
| writing | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-sonnet-5.5 $$$ medium (0.66); Antigravity CLI / gemini-4-carbon $$$$ high (0.66) | 0.66 | 148 | proven |

Kinds: bugfix = finding and fixing defects in existing code; features = new features, tools and restructuring; frontend = web pages, UI components and styling; multilang = repo work outside Python: JS/TS, Go, Rust, Java, PHP; review = code review, audits and tests; terminal = shell, installs, configuration, server upkeep; data = data processing and one-off scripts; browser = driving web pages and forms; tools = multi-step work through APIs and tool connectors.

Is a higher effort worth it? One step up in effort: Artificial Analysis Intelligence Index points gained / times the list-price cost per task (a general index, in no score here; the cost of its tasks, not of our jobs). Every level: /bench.json `cost_curve`.

| model | low to medium | low to high | medium to high | high to xhigh | xhigh to max |
|---|---|---|---|---|---|
| claude-fable-5.2 | +2.0 / 1.2x | - | +6.0 / 2.4x | +0.0 / 1.6x | +3.0 / 1.8x |
| claude-opus-5.5 | +13.0 / 2.5x | - | +4.0 / 1.4x | +6.0 / 1.7x | +1.0 / 1.7x |
| claude-sonnet-5.5 | +5.0 / 1.5x | - | +10.0 / 2.1x | +9.0 / 2.5x | +5.0 / 2.4x |
| claude-haiku-5.5 | +6.0 / 2.1x | - | +5.0 / 1.7x | +5.0 / 1.6x | +2.0 / 1.6x |
| gpt-6.2-sol | +11.0 / 2.3x | - | +3.0 / 1.4x | +1.0 / 1.2x | +1.0 / 1.6x |
| gemini-4-carbon | +4.0 / 0.9x | - | +2.0 / 1.2x | - | - |
| grok-4.7 | - | +4.0 / 2.1x | - | +0.0 / 1.3x | - |
| gemini-4-neon | +11.0 / 2.2x | - | +5.0 / 2.0x | +2.0 / 1.7x | - |

Own jobs of one model at two effort levels, per class. Not a controlled test: the effort was chosen per job. What the leaderboards gain per level: /bench.json `classes.X.effort_evidence`. No source gives tokens per level.
- coding: Claude Opus 5.5 in Claude Code: 280 of 620 finished cleanly at medium, 20 of 83 at high.
- agentic: Claude Opus 5.5 in Claude Code: 12 of 73 finished cleanly at medium, 8 of 14 at high.
- research: GPT-6.1 Sol in Codex CLI: 9 of 9 finished cleanly at medium, 23 of 23 at high.
- reading: Claude Opus 5.5 in Claude Code: 14 of 43 finished cleanly at medium, 101 of 169 at high.
- writing: Claude Opus 5.5 in Claude Code: 8 of 20 finished cleanly at medium, 10 of 17 at high.

Where a number comes from (/bench.json): `classes.X.first_choice.inputs` (a score's inputs, each public metric with its source and link), `sources` (snapshot dates), `method.fields` (definitions).
