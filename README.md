# Multi-agent tasks: which coding agent

A weekly routing table for multi-agent work: which coding-agent CLI (Claude Code, Codex CLI, Antigravity CLI, Grok CLI) and model to use for five task classes (coding, agentic, research, reading, writing), with coding and agentic work also ranked by kind (for example bug fixing, frontend, terminal work). This repository holds the generated site; it is refreshed weekly.

## Files

- `index.html`: the page for people.
- `bench.md`: compact Markdown table for agents; start here.
- `bench.json`: every ranked candidate with its scoring inputs and the method (schema_version 11).
- `llms.txt`: pointers for language models.
- `history/`: one `bench.json` per day the site was built, listed in `history/index.json`.

## How the ranking works

`priority = 0.45*public_norm + 0.25*own_success + 0.15*speed_rank + 0.15*cost_rank` (weights public 0.45, own jobs finished without an error 0.25, speed 0.15, cost 0.15; every input 0-1).

- Public: results from public leaderboards for the models each CLI runs, scaled across the candidates; a score measured in another agent's harness counts at 0.8x.
- Own jobs: the share of our own dispatched jobs that finished without an error over the last 28 days. It does not measure the quality of the work.
- Speed: median minutes of our own jobs, else a public output-speed figure.
- Cost: estimated list-price cost per successful job, ranked on a log scale; the $ to $$$$ tier is the model's list price alone.
- Evidence first: Proven means at least 5 own jobs in the window. An unproven entry ranks above a proven one only with a clearly better public score, never on cost or speed alone, and leads at all only with a public score within 0.05 of the best.

`bench.json` also holds `effort_charts` (each benchmark's published score per model and effort level, as charted on the page) and, per class, `effort_evidence` (the score a board gains between two effort levels, beside our own jobs of one model at two levels, and our jobs per effort level) and `cost_curve` (the Artificial Analysis Intelligence Index against what running it cost per task at API list price, per model and effort level; in no score), with `cost_steps` (what each step up gains and costs), `cost_chart` (the points the chart at the top of the page plots and their frontier, kept in every dated build so an earlier week can be drawn again), `data_dates` (the build date against the range of source snapshot dates), `changes` (first choices that differ from an earlier build) and `method.fields` (what each field means).

Only aggregates of our own jobs are published: job counts, the share that finished without an error, median minutes and, per effort level, median turns and median output tokens; no prompts, job details or dollar amounts of our jobs.

## Public sources

- [Terminal-Bench 4.0](https://www.tbench.ai/): terminal tasks an agent completes
- [SWE-bench Verified](https://www.swebench.com/verified.html): real repo issues resolved
- [SWE-bench Multilingual](https://www.swebench.com/multilingual.html): repo issues resolved in nine languages
- [Artificial Analysis coding index](https://artificialanalysis.ai/): composite coding score
- [Arena Text: coding](https://arena.ai/leaderboard/text): people's votes on coding prompts
- [Arena WebDev](https://arena.ai/leaderboard/webdev): people's votes on built web apps
- [Arena Agent: Coding index](https://arena.ai/blog/agent-arena-methodology/): coding in real agent sessions
- [Artificial Analysis agentic index](https://artificialanalysis.ai/): composite agentic score
- [Arena Agent: overall score](https://arena.ai/blog/agent-arena-methodology/): combined score in real agent sessions
- [Arena Agent Index](https://arena.ai/blog/agent-arena-methodology/): combined score over 10.9M agent sessions
- [Arena Agent: Tool Use index](https://arena.ai/blog/agent-arena-methodology/): tool use in real sessions
- [Arena Agent: bash reliability](https://arena.ai/blog/agent-arena-methodology/): shell commands that succeed
- [Arena Agent: Task Completion](https://arena.ai/blog/agent-arena-methodology/): users marking the task done
- [Arena Agent: Steerability](https://arena.ai/blog/agent-arena-methodology/): how well the agent takes correction
- [DeepResearch Bench](https://deepresearch-bench.github.io/): long research reports
- [Arena Search](https://arena.ai/leaderboard/search): people's votes on search answers
- [Arena Document](https://arena.ai/leaderboard/document): people's votes on answers about PDFs
- [Arena Text: creative writing](https://arena.ai/leaderboard/text): people's votes on creative writing
- [Arena Text](https://arena.ai/leaderboard/text): people's votes on all text prompts
- [Artificial Analysis Intelligence Index v5.1](https://artificialanalysis.ai/): overall index, per effort level, with cost per task
- [Artificial Analysis output speed](https://artificialanalysis.ai/methodology): output tokens per second
- [OpenRouter prices](https://openrouter.ai/models): list price per token
