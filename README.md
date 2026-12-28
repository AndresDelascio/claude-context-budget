# claude-context-budget

[![tests](https://github.com/AndresDelascio/claude-context-budget/actions/workflows/test.yml/badge.svg)](https://github.com/AndresDelascio/claude-context-budget/actions/workflows/test.yml)
[![licence: MIT](https://img.shields.io/badge/licence-MIT-blue.svg)](LICENSE)

A study of where my Claude Code tokens went over one month, and the small Python tool that measured it, which you can run on your own logs.

**What this shows:** measuring a real system from its own logs (39,275 API calls), a cost model with a sensitivity check, two controlled tests with three runs per set-up, unit tests with known answers, and CI on Linux and Windows. Every number is labelled measured, computed or estimated, and the tests that found no saving are reported next to the one that did.

**Where to look:** [STUDY.md](STUDY.md) has the method and every table. [simulate.py](simulate.py) is the cost model. [test_scripts.py](test_scripts.py) holds the tests.

## In short

**Claude Code's usage is counted in tokens (short chunks of text), and it re-sends the whole conversation on every step.** So the longer a session grows, the more each step costs.

I read one month of my own logs (39,275 API calls, Oct 19 to Nov 19, 2026) to see where my usage went. Long sessions, not the choice of model, drove most of it: 76% of the spend was on calls whose prompt was over 200,000 tokens (computed).

![Share of main-conversation spend by prompt size: 2% at 50k to 100k tokens, 16% at 100k to 200k, 23% at 200k to 400k, 59% over 400k](figures/spend_by_prompt_size.svg)

One built-in setting caps a session at 200,000 tokens: past that, Claude summarizes the chat so far and carries on from the summary. Replaying my month with that cap cuts its cost at list prices by an estimated 35%. The other tests are less clear. After I turned the cap on, cost per call fell 45% on Opus 5.5 but rose 14% on Sonnet 5.5, which was already under the cap. In a controlled test on a task that ends near 300,000 tokens, the cap saved nothing. So the saving depends on how long your sessions run.

![Illustration: without a cap the conversation re-read on each step keeps growing past 400k tokens; with a 200k cap Claude summarizes and the bars drop back](figures/why_long_sessions_cost_more.svg)

*Illustration with assumed numbers, not measured data: how a cap keeps the re-read conversation short.*

The scripts run on your own logs with Python 3.9 or newer, no installs, and nothing is uploaded ([Run it on your own logs](#run-it-on-your-own-logs)).

## The result

The models named below are three Claude models. From priciest to cheapest per token: Fable 5.2, Opus 5.5, Sonnet 5.5 (**prices.py**).

![What the 200k cap saved, test by test: 35%, 39% and 26% in the simulator; 45%, 7% and 14% more per call in the real logs on Opus 5.5, Fable 5.2 and Sonnet 5.5; no difference in the controlled test](figures/saving_by_test.svg)

| Test | Kind | Without the cap | With it | Saved |
|---|---|---|---|---|
| **Simulator:** my month replayed | estimated | US$5,179 | US$3,356 | **35%** (27% to 38%) |
| **Real logs, before and after:** cost per call, Opus 5.5 | computed, not controlled | US$0.137 | US$0.075 | 45% |
| Same, Fable 5.2 | computed, not controlled | US$0.167 | US$0.155 | 7% |
| Same, Sonnet 5.5 | computed, not controlled | US$0.036 | US$0.041 | none: 14% more |
| **Controlled test:** one 35-prompt task on Sonnet 5.5, median of 3 runs | controlled, tokens measured | US$3.26 | US$3.39 | none (runs overlap) |

- **Kinds of number.** Measured: token, call and character counts read from the logs. Computed: measured tokens times API list prices. Estimated: rests on a stated assumption (the simulator, and token counts per part of a prompt).
- **Dollars are list-price equivalents, not money saved.** I am on a subscription, so for me the saving is usage. I assume the usage limit counts tokens roughly the way the prices do. Prices are those in **prices.py**, read on 2026-11-19 and unchanged when I read them again on 2026-12-28.
- "Without" is the month as logged, measured tokens at list prices. An open-source tool, ccusage, counts the same tokens to within 0.01% ([STUDY.md](STUDY.md), section 1).
- The simulator replays the same calls with the cap, so it rests on stated assumptions. With subagents moved to Sonnet 5.5 it saves 39%; without the one session that was half the month, 26%.
- The real logs are what happened after I turned the setting on: four days of data. The cap helps where prompts were long: my median prompt before was 370k tokens on Opus 5.5, 199k on Fable 5.2 and 111k on Sonnet 5.5 (measured). My requests in those four days were also smaller (16 calls per typed prompt against 34 on Opus 5.5, measured), so these numbers cannot separate the cap from the change in work.
- The controlled test ran the same scripted task with the cap off and on. The cap cut the prompt tokens re-read by 22%, but on a task that only just passes 200k the two compactions cost as much as they saved.
- **Follow-up, ten more days (Nov 20 to 29):** at about the same spend per day I typed twice as many prompts. Cost per typed prompt fell by 33% to 47%, depending on the measure (computed). That is an Opus 5.5 result: Fable 5.2 stayed about the same per call, and Sonnet 5.5 cost 42% more. My work also changed, so this does not prove the cap did it.

Full tables for all three kinds of test: [STUDY.md](STUDY.md), sections 2, 3 and 9. The follow-ups are in sections 10 and 11.

## My usage since then

I measured again on Dec 28. The cap was still on, and I now hand much more of the work to subagents (helper chats that Claude starts to do one part of a job).

![Cost per week at list prices from Oct 19 to Dec 27: US$1,516 in the first week, US$522 in the last. Subagents go from none to about half](figures/spend_per_week.svg)

| | Oct 19 to Nov 19 | Nov 30 to Dec 27 | Kind |
|---|---|---|---|
| Cost per day | US$165 | US$98 | computed |
| Cost per typed prompt, all spend | US$4.51 | US$2.71 | computed |
| Main-chat calls with a prompt over 200k tokens | 69% | none | measured |
| Subagents, share of spend | 7% | 45% | computed |
| Re-reading the chat, share of spend | 55% | 24% | computed |
| Writing it to the cache, share of spend | 29% | 55% | computed |

- **The cost moved.** Re-reading long chats was the biggest cost. Now it is writing the chat to the cache again: about 14% of spend comes right after Claude summarizes a chat, and about 11% when I come back to one after more than an hour (computed).
- **The next saving is the subagents' model.** Running all of them on Sonnet 5.5 would have cut these four weeks by an estimated 19%, if they used the same tokens. A tighter cap would not help: 150k costs an estimated 8% more.
- This is not a controlled test. The projects and models changed too. The full tables are in [STUDY.md](STUDY.md), section 11.

## Limits

- One person, one month plus two follow-ups, mostly long coding sessions in the Claude desktop app. Your mix will differ, which is why the tool runs on your logs.
- Dollars are list prices times measured tokens, not a bill.
- The before and after comparison is not a controlled test: the work differs (less than half as many calls per prompt on Opus 5.5), and the second period is four days. The two follow-ups are not controlled either.
- One session was 50% of the month. Without it the simulated saving is 26%, not 35%.
- The simulator assumes the same work after a checkpoint. It does not model answer quality. Its result moves from 38% to 27% as the assumed carry-over grows from 5,000 to 50,000 tokens.
- The simulator only models the cap. `/clear` between tasks and Claude Code's clearing of old tool results also shrink a session, and their savings are not counted.
- `/delegate` has two measured runs, both small jobs.
- The controlled tests are one small repo, one model and three runs per set-up. The cap test ends near 300,000 tokens, so it does not show what the cap does in the much longer sessions where most of my spend was.

## Seven findings

| # | Finding | Evidence | Kind |
|---|---|---|---|
| 1 | Long sessions, not the model, drove the cost | 76% of spend on prompts over 200k tokens; one session was 50% of the month | computed |
| 2 | Capping the context cut the cost per call where sessions were long | -45% per call on Opus 5.5, -7% on Fable 5.2, +14% on Sonnet 5.5 | computed, not controlled |
| 3 | A new session is already large before you type | First prompt 89,428 tokens; 54% tool definitions, 2% my `CLAUDE.md` | total measured, shares estimated |
| 4 | Subagents copy the main chat's model | One small job: US$0.15 on Sonnet 5.5, US$0.60 on Fable 5.2 | computed, one run |
| 5 | The cheapest model is not always cheap | Haiku 5.5 pays 5 times the price above 100k tokens; 96% of my calls were above that | price published, share measured |
| 6 | On a small task, a project file or a code map saved nothing | 15-prompt task, 3 runs each: US$0.86, 0.93, 0.89 medians, same 18 checks passed | controlled test |
| 7 | On a task that only just passes 200k, the cap saved tokens but not money | 35-prompt task, 3 runs each: US$3.26 without, US$3.39 with; 22% fewer prompt tokens | controlled test |

![What fills a new session before you type: 89,428 tokens, 54% of it tool definitions and 2% my own CLAUDE.md](figures/startup_prompt.svg)

Three results surprised me:

- **A tighter cap is not better.** A 150k cap saves less than a 200k cap (30.6% against 35.2%, estimated), because every fresh session has to write its starting prompt to the cache again.
- **Delegating a tiny job loses money.** A subagent starts at about 48,000 tokens before it reads anything (measured, two runs).
- **The model ignored the code map.** In the controlled test it never opened the map, though the project file told it to. A handoff to a fresh session halfway cost more, not less (US$1.11), because the context was still small.

## What to do about it

In order of effect on my usage in the first month:

| Step | How | Effect on my usage |
|---|---|---|
| 1. Cap the context | Add `"autoCompactWindow": 200000` to `~/.claude/settings.json` | -45% per call on Opus 5.5. The simulator puts it at 27% to 38% of the whole month (estimated) |
| 2. One task per session | Start a new session when the task changes | Part of the same estimate |
| 3. Remove tools you do not use | A deny rule in the project's `.claude/settings.local.json` | One tool was 37,384 characters (measured), about 13,000 tokens in every request (estimated) |
| 4. Keep one-project skills in that project | Move them from `~/.claude/skills` to the project's `.claude/skills` | About 1,500 tokens (estimated), and 28 skill descriptions that had been cut off came back (measured) |
| 5. Give subagents a cheaper model | The `/delegate` skill in this repo | About 4 times cheaper for one job. Subagents were 7% of my spend in the first month and 45% from Nov 30 to Dec 27, so this is now my largest lever: an estimated 19% |
| 6. Pick the model on purpose | **[GUIDE.md](GUIDE.md)**, one page | The same month costs US$2,509 on Sonnet 5.5 and US$7,131 on Fable 5.2 (computed, assumes equal tokens) |
| 7. Finish a chat in one sitting | After a break of more than an hour, start a new chat with a short summary if the old one is long | Coming back late was 11% of spend from Nov 30 to Dec 27 (computed). The saving is smaller, because a new chat also loads about 80,000 tokens (measured) |

I use steps 1, 3 and 4 every day.

Not on this list: writing a project file or building a code map to save tokens. On a small task neither changed the cost (finding 6). A short `CLAUDE.md` is still useful for telling Claude things it cannot see in the code.

## How it works

```mermaid
flowchart LR
    logs["Claude Code logs<br/>~/.claude/projects"] --> extract["extract_usage.py"]
    extract --> data["data/<br/>usage.csv, prompts.json, turns.json"]
    data --> analyze["analyze_usage.py"] --> r1["where the spend went<br/>before and after (--split)"]
    data --> sim["simulate.py"] --> r2["what a cap would save<br/>sensitivity check"]
    logs --> audit["audit_startup.py"] --> r3["what fills a new session"]
    prices["prices.py"] -.-> analyze
    prices -.-> sim
```

All of these only read local files. **experiment.py** is separate: it runs the scripted task in **experiment_task.py** through the `claude` CLI for the controlled tests, so each run calls the model and costs money.

A one-page poster of the same pipeline with the headline results: [figures/how_it_works.pdf](figures/how_it_works.pdf) ([PNG](figures/how_it_works.png)). Its savings figures are the simulator estimate and four days of real logs, not a controlled test.

## Run it on your own logs

You need Python 3.9 or newer. No packages to install. Everything stays on your machine.

1. Get the code and open a terminal in it:
   ```
   git clone https://github.com/AndresDelascio/claude-context-budget
   cd claude-context-budget
   ```
2. Extract your usage. This only reads your logs in `~/.claude/projects`. If you set `CLAUDE_CONFIG_DIR` for Claude Code, the scripts read `$CLAUDE_CONFIG_DIR/projects` instead:
   ```
   python extract_usage.py
   ```
3. See where your spend went (per day, model, session and prompt size):
   ```
   python analyze_usage.py
   ```
4. Estimate what a context cap would have saved you:
   ```
   python simulate.py
   ```
5. See what fills a new session before you type. This reads the logs directly, so it works without step 2:
   ```
   python audit_startup.py
   ```

No logs yet? Try the reports on the made-up data in **sample/**:

```
python analyze_usage.py --data sample   # synthetic data, not my real logs
python simulate.py --data sample        # synthetic data, not my real logs
```

<details>
<summary>What <code>python simulate.py --data sample</code> prints (made-up data: the numbers mean nothing and are not from the 39,275 real calls)</summary>

```
SYNTHETIC: made-up sample data, not real usage. MEASURED below means read from these made-up logs.

1794 API calls, 2026-01-01 .. 2026-01-14 (UTC)
Cost = US$ at API list prices as of 2026-12-28 (prices.py), COMPUTED from MEASURED tokens. Not a subscription bill.

policy                                                    cost  saved  checkpoints
as logged                                          $    147.88   0.0%
new session past 300k context                      $    135.87   8.1%  12
new session past 200k context                      $    147.79   0.1%  49
new session past 150k context                      $    169.02 -14.3%  104
subagents on sonnet-5-5                            $    140.27   5.1%
300k cap + sonnet-5-5 subagents                    $    128.27  13.3%  12
200k cap + sonnet-5-5 subagents                    $    140.18   5.2%  49
150k cap + sonnet-5-5 subagents                    $    161.41  -9.2%  104

Score: 43% of spend was on main-conversation calls with a prompt over 200k tokens (lower is better)
ASSUMED: checkpoint summary 4000 output tokens, fresh session carries 20000 tokens, subagents use the same tokens on sonnet-5-5.
```

</details>

<details>
<summary>Useful options</summary>

```
python simulate.py --cap 250 200            # try other caps, in thousands of tokens
python simulate.py --trim-startup 30        # also try a 30k smaller startup prompt
python simulate.py --since 2026-11-12       # only calls from this date
python simulate.py --sensitivity --cap 200  # how much the two assumed values matter
python simulate.py --without-top 1          # leave out your costliest session
python analyze_usage.py --split 2026-11-16  # cost per call and per typed prompt, before and from a date (the date I turned the cap on; use yours)
python audit_startup.py path/to/session.jsonl  # audit one chosen session
```

</details>

To install `/delegate` for all your projects, copy one folder:

```powershell
Copy-Item -Recurse .claude\skills\delegate $HOME\.claude\skills\   # PowerShell
```

```bash
mkdir -p ~/.claude/skills && cp -r .claude/skills/delegate ~/.claude/skills/   # bash
```

Then type, in any Claude Code chat:

```
/delegate list every assumed constant in simulate.py
```

**Privacy:** the extract step writes three files into **data/**, which is git-ignored because it holds the first 200 to 300 characters of your prompts. Nothing is uploaded.

## Check the code

```
python test_scripts.py
```

It runs the extractor, the price function, the simulator, the report helpers, the startup audit and the experiment's cost summary on hand-made inputs with known answers, runs both reports on **sample/**, names each test as it passes, and ends with `ok`.

GitHub runs the same check, plus both reports on **sample/**, on Ubuntu 24.04 and Windows with Python 3.9 and 3.13 on every pull request (**.github/workflows/test.yml**). The badge at the top shows the last result on `main`.

<details>
<summary>Files</summary>

- **STUDY.md** is the full write-up: method, tables and limits for every finding.
- **GUIDE.md** is the one-page guide for picking a model and an effort level.
- **figures/** holds the charts and the one-page map of the repo (**how_it_works.png** and **.pdf**, made from **how_it_works.html**). Each chart is a small SVG file whose numbers come from STUDY.md, noted in a comment at its top.
- **extract_usage.py** reads the Claude Code logs and writes one row per API call to **data/usage.csv**.
- **prices.py** holds the price table, the date it was read, and the function that turns tokens into dollars. It lists nine models. Calls on any other model are left out, and the scripts say how many.
- **analyze_usage.py** prints the baseline report and, with `--split`, the before and after comparison.
- **simulate.py** runs the what-if comparison and the sensitivity check.
- **audit_startup.py** sizes each part of a session's first prompt.
- **.claude/skills/delegate/SKILL.md** is the `/delegate` skill.
- **experiment.py** runs the controlled test (it calls the model). **experiment_task.py** holds its prompts and checks.
- **test_scripts.py** checks the scripts above.
- **sample/** holds made-up usage data in the same format as **data/**: 16 invented sessions, not from anyone's logs. Its numbers mean nothing; it only lets you try the reports.
- **CHANGELOG.md** lists what changed and when.
- **CITATION.cff** says how to cite this study. GitHub shows it as **Cite this repository**.

</details>

<details>
<summary>Next</summary>

- The cap test on a task that runs to 500k tokens or more, and on Opus 5.5, to find where the cap starts to pay.
- Count every compaction in `analyze_usage.py`. Its 70% rule misses most of them now that the cap keeps prompts short (STUDY.md, section 11).
- More startup trims (connectors, the skills list budget, other unused tools), each measured like the first two.
- More measured `/delegate` runs, on bulk reading jobs where it should pay.
- The code map on a larger repo, where grep is not enough.

</details>

## About

Built by Andres Delascio, mechanical engineering grad. Human-led engineering with AI-assisted implementation (Claude Code) and manual verification. Every number comes from running these scripts on my own logs.

Licence: MIT, see **LICENSE**.
