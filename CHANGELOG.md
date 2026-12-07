# Changelog

## 2026-12-07
- README: the first screen now says what the study shows and where to look, leads with the measured spend chart, and states next to the 35% estimate that the real logs and the controlled test only partly support it. The result table has a Kind column and five rows; the full tables stay in STUDY.md.
- README: Limits moved up to just after the result. A Mermaid diagram of the pipeline replaces the inline poster image (the PNG and PDF are still linked). The options, the file list and the Next list are folded, and the sample output of `simulate.py` is shown.
- README: the controlled-test and model-price charts are only in STUDY.md and GUIDE.md now, next to their tables.
- `prices.py` holds the date its prices were read, and both reports print it in their header.
- `test_scripts.py` names each test as it passes and reports every failure at the end, not just the first.
- Charts: darker grey text on light screens, so small labels reach 4.5:1 contrast. Dark screens keep the old grey.

## 2026-11-30
- The reports list each model id that prices.py does not price, with its number of calls, and leave those calls out of every US$ figure. If no call can be priced, they stop with a clear message instead of a ZeroDivisionError.
- Runs on **sample/** print SYNTHETIC first, so the made-up numbers are not mistaken for my real logs.
- The scripts read logs from `CLAUDE_CONFIG_DIR` when it is set.
- Fixed: the extractor stopped on a reply with null content, and its output depended on the order the OS listed files in.
- Fixed: experiment.py priced cache writes at $0 when the log had no 5-min/1-h breakdown.
- CI also tests on Python 3.13 and runs both reports on **sample/**.

## 2026-11-23
- README: a new **In short** section at the top explains the study in three sentences and one picture.
- Added five charts in **figures/**: the saving per test, what fills a new session, the same month on each model, every run of the controlled tests, and an illustration of why long sessions cost more. They also appear in STUDY.md and GUIDE.md next to their tables.
- Moved the existing chart and the repo map (**how_it_works.***) into **figures/**.

## 2026-11-20
- STUDY.md cites Anthropic's docs where a finding rests on a published rule (prices, prompt caching, subagent model, the cap setting), with a Sources list at the end.
- STUDY.md section 9 states what 3 runs per arm could detect: a difference of about 25% (computed). Also fixed a stale `test_simulate.py` name there.
- README and STUDY.md say the simulator models only the cap, not `/clear` or clearing old tool results.
- STUDY.md section 1: checked against ccusage 20.0.51. Same tokens to within 0.01% and the same US$5,150.83 for Oct 19 to Nov 18.
- Added **sample/**, made-up usage data, and a `--data` flag on `analyze_usage.py` and `simulate.py` to read it. A test runs both reports on it.
- Added a GitHub Actions check (`.github/workflows/test.yml`): the tests run on Ubuntu and Windows with Python 3.9 on every pull request and push to `main`.
- Renamed `test_simulate.py` to `test_scripts.py`: it now checks every script, not just the simulator.
- Version 1.0: tagged and released on GitHub.
- Added `CITATION.cff` and two README badges (tests, licence).
- Re-rendered **how_it_works.png** and **how_it_works.pdf** with the new test file name.
- Fixed `simulate.py --since`: a fresh session is now sized from each session's true first call, not from the first call inside the date range. The whole-month figures did not change.
- The scripts no longer crash on logs with a model that `prices.py` does not list, on an empty log folder, or on a missing `usage.csv`. They say what happened instead.
- `extract_usage.py` counts a tool call once when a resumed session logs it again. `audit_startup.py` has `--help` and skips half-written log lines.
- `experiment.py` saves the `claude` version with each run. Tests added for the extractor, the date-range fix and unpriced models.
- Added a controlled test of the 200k cap: a 35-prompt task (`LONG_PROMPTS`, 32 checks) and arms E and F in `experiment.py`. STUDY.md section 9 has the 6 runs: 22% fewer prompt tokens with the cap, no saving in dollars, same quality.
- README: a seventh finding and a result row from that test. The 35% is now stated as an estimate for long sessions.
- `experiment.py` reports the CLI's own cost in its medians and counts compactions.
- Added `experiment.py` and `experiment_task.py`: a controlled test of a project file, a code map and a mid-task handoff on the same scripted task. STUDY.md section 8 has the 12 runs: no measurable saving from the file or the map, and the handoff cost more.
- README: a sixth finding from that test.
- `analyze_usage.py --split` now also prints cost and calls per typed prompt, per model.
- `simulate.py --without-top N` leaves out the N costliest sessions.
- The repo map's result strip now shows the 26% figure without the longest session and all three models.
- The README result table now shows all three models and the month without its largest session (26% saved, not 35%).

## 2026-11-19
- The repo map (**how_it_works.png**, **how_it_works.pdf**) now shows the headline result: the month with and without a 200k context cap.
- Added the usage extractor, the baseline report and the what-if simulator.
- Costs are in US$ at API list prices (prices read from Anthropic's pricing page on 2026-11-19).
- Added `test_simulate.py` with hand-made calls and known answers.
- Added `python analyze_usage.py --split YYYY-MM-DD`: cost per call before and from a date, per model, plus what real compactions cost.
- README: measured before and after for the 200k auto-compact setting, and a check of the simulator against 67 real compactions.
- Added `python audit_startup.py`: sizes each part of a session's first prompt (tool definitions, system prompt, skills list, connectors, instruction files). README has the result for one session, and two measured trims: skills moved into their project, and a deny rule that removes an unused tool (needs an app restart).
- Added the `/delegate` skill: one job, one subagent, cheapest model that fits. README has one measured run on Haiku 5.5.
- Added **GUIDE.md**: which model and effort for which job, with list prices and my month of calls priced on each model. `python analyze_usage.py` now ends with that comparison.
- Added `python simulate.py --sensitivity`: the saving of a cap for a range of the two assumed checkpoint values. README has the table for the 200k cap.
- README rewritten as the front page of the study (question, five findings, what to do, how to run it). The detailed sections moved unchanged into **STUDY.md**.
- Added an MIT licence.
- Added **spend_by_prompt_size.svg**, the chart on the front page.
- Dropped the planned cap warning: Claude Code's `autoCompactWindow` setting already does it.
- Added **how_it_works.pdf**: a one-page map of how the scripts fit together, made from **how_it_works.html**.
- README: the map is now on the front page as **how_it_works.png**.
- README: a result table at the top, the month with and without the 200k cap, in dollars and percent.
