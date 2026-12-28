# Multi-agent tasks: which coding agent

Which engine, model and reasoning effort to send a job to, and the fallback. Generated 2026-12-28 UTC, rebuilt about weekly; source snapshots 2026-12-28 to 2026-12-28; own jobs: the 28 days before. First choices changed since 2026-12-21: agentic Codex CLI / gpt-6.3-astra -> Claude Code / claude-sonnet-5.6; reading Claude Code / claude-fable-5.2 -> Codex CLI / gpt-6.3-astra; coding / review Claude Code / claude-sonnet-5.6 -> Grok CLI / grok-4.7; and 4 more (/bench.json `changes`).

For task class X, use the first choice; if it cannot run right now, the next fallback, in the order listed. The order is the ranking: with few own jobs, the evidence and tie rules can put a lower score first. A `class / kind` row ranks one kind of coding or agentic work; prefer it when the task clearly fits. score 0-1 (cheaper wins when quality is close); $-$$$$ = list-price cost tier; evidence = own jobs in 28 days; proven = at least 5; probation = a new model version counting its predecessor's jobs and public scores for 28 days; effort = the reasoning effort to run at, lowest to highest low, medium, high, xhigh, max (a fallback's follows its cost tier; '(config)' = the CLI's own config; '· source' = moved by a leaderboard gap of 0.03+).

| class | first choice | effort | fallbacks | score | evidence | status |
|---|---|---|---|---|---|---|
| coding | Claude Code / claude-sonnet-5.6 $$$ | medium | Codex CLI / gpt-6.3-astra $$$$ medium (0.90); Claude Code / claude-opus-5.6 $$$$ medium (0.81) | 0.92 | 165 | probation |
| coding / features | Codex CLI / gpt-6.3-astra $$$$ | medium | Antigravity CLI / gemini-4-neon $$$$ high (0.59); Antigravity CLI / gemini-4-carbon $$$$ high (0.59) | 0.72 | 0 | unproven |
| coding / frontend | Codex CLI / gpt-6.3-astra $$$$ | medium | Claude Code / claude-opus-5.6 $$$$ medium (0.61); Claude Code / claude-fable-5.2 $$$$ medium (0.55) | 0.72 | 0 | unproven |
| coding / review | Grok CLI / grok-4.7 $$$ | medium (config) | Claude Code / claude-opus-5.6 $$$$ medium (0.54); Antigravity CLI / gemini-4-neon $$$$ high (0.49) | 0.59 | 17 | proven |
| agentic | Claude Code / claude-sonnet-5.6 $$$ | medium | Codex CLI / gpt-6.3-astra $$$$ max · Arena (0.80); Claude Code / claude-opus-5.6 $$$$ medium (0.74) | 0.83 | 200 | probation |
| agentic / terminal | Claude Code / claude-sonnet-5.6 $$$ | medium | Claude Code / claude-opus-5.6 $$$$ medium (0.71); Codex CLI / gpt-6.3-astra $$$$ medium (0.68) | 0.71 | 0 | unproven |
| agentic / tools | Claude Code / claude-fable-5.2 $$$$ | medium | Codex CLI / gpt-6.3-astra $$$$ max · Arena (0.68); Claude Code / claude-sonnet-5.6 $$$ medium (0.64) | 0.68 | 0 | unproven |
| research | Claude Code / claude-fable-5.2 $$$$ | medium | Claude Code / claude-sonnet-5.6 $$$ medium (0.73); Claude Code / claude-opus-5.6 $$$$ medium (0.62) | 0.76 | 37 | proven |
| reading | Codex CLI / gpt-6.3-astra $$$$ | medium | Claude Code / claude-haiku-5.5 $ high (0.78); Codex CLI / gpt-6.2-sol $$$ medium (0.68) | 0.88 | 44 | probation |
| writing | Codex CLI / gpt-6.3-astra $$$$ | medium | Antigravity CLI / gemini-4-neon $$$$ high (0.73); Claude Code / claude-sonnet-5.6 $$$ medium (0.71) | 0.94 | 39 | probation |

Kinds: features = new features, tools and restructuring; frontend = web pages, UI components and styling; review = code review, audits and tests; terminal = shell, installs, configuration, server upkeep; tools = multi-step work through APIs and tool connectors.

Is a higher effort worth it? One step up in effort: Artificial Analysis Intelligence Index points gained / times the list-price cost per task (a general index, in no score here; the cost of its tasks, not of our jobs). Every level: /bench.json `cost_curve`.

| model | low to medium | low to high | medium to high | high to xhigh | xhigh to max |
|---|---|---|---|---|---|
| claude-fable-5.2 | +3.0 / 1.2x | - | +4.0 / 2.4x | +1.0 / 1.7x | +3.0 / 1.8x |
| claude-opus-5.6 | +0.0 / 1.1x | - | +2.0 / 1.4x | +1.0 / 1.6x | +3.0 / 3.3x |
| claude-sonnet-5.6 | +3.0 / 1.3x | - | +5.0 / 1.9x | +3.0 / 2.0x | +2.0 / 2.8x |
| claude-haiku-5.5 | +5.0 / 2.6x | - | +4.0 / 1.8x | +5.0 / 1.6x | +3.0 / 1.7x |
| gpt-6.2-sol | +12.0 / 2.1x | - | +3.0 / 1.4x | +1.0 / 1.1x | +2.0 / 1.6x |
| gpt-6.3-astra | +15.0 / 2.9x | - | +4.0 / 2.0x | +1.0 / 1.4x | +2.0 / 2.6x |
| gemini-4-carbon | +3.0 / 0.9x | - | +2.0 / 1.2x | - | - |
| grok-4.7 | - | +6.0 / 3.0x | - | +0.0 / 1.2x | - |
| gemini-4-neon | +12.0 / 3.5x | - | +6.0 / 1.2x | +2.0 / 2.5x | - |

Own jobs of one model that finished without an error at two effort levels, per class. Not a controlled test: the effort was chosen per job. What the leaderboards gain per level: /bench.json `classes.X.effort_evidence`. No source gives tokens per level.
- coding: Claude Opus 5.6 in Claude Code: 338 of 338 at medium, 143 of 145 at high.
- agentic: Gemini 4 Neon in Antigravity CLI: 46 of 47 at medium, 61 of 68 at high.
- research: Claude Opus 5.6 in Claude Code: 27 of 27 at medium, 23 of 23 at high.
- reading: Claude Opus 5.6 in Claude Code: 146 of 146 at medium, 121 of 121 at high.
- writing: Claude Opus 5.6 in Claude Code: 46 of 46 at medium, 106 of 106 at high.

Where a number comes from (/bench.json): `classes.X.first_choice.inputs` (a score's inputs, each public metric with its source and link), `sources` (snapshot dates), `method.fields` (definitions).
