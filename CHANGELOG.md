# Changelog

## [0.3.0](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.12...v0.3.0) (2026-12-02)

### Features

- A job that exhausts its timeout retries no longer stops the evaluation. It is marked failed, the other jobs keep running, and the run ends with `JOBS_FAILED` (exit code 3) listing every failed job. Re-running retries only the failed jobs
- If Copilot fails before any job finishes, the run stops early with `RUNNER_UNAVAILABLE` instead of failing every job
- `operation status` and `operation wait` report the lock heartbeat age (`lock.heartbeatAgeMs`) and suggest a remedy when the heartbeat is stale

### Bug fixes

- `operation wait` no longer reports `interrupted` for completed or still-running operations. It follows the running operation, or else the most recently active one, and `--detach` prints a wait command that names the operation explicitly
- A late heartbeat no longer marks a live run as interrupted or lets a second run take it over
- Heartbeat write failures are reported as progress warnings

## [0.2.12](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.11...v0.2.12) (2026-11-20)

### Maintenance

- Migrated from `@github/copilot-sdk` to `@microsoft/copilot-sdk` 2.0

## [0.2.11](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.10...v0.2.11) (2026-11-19)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.31

## [0.2.10](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.9...v0.2.10) (2026-11-18)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.30

## [0.2.9](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.8...v0.2.9) (2026-11-17)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.29

## [0.2.8](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.7...v0.2.8) (2026-11-05)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.28

## [0.2.7](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.6...v0.2.7) (2026-11-04)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.27

## [0.2.6](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.5...v0.2.6) (2026-10-30)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.25

## [0.2.5](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.4...v0.2.5) (2026-10-29)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.24

## [0.2.4](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.3...v0.2.4) (2026-10-28)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.23

## [0.2.3](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.2...v0.2.3) (2026-10-21)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.20

## [0.2.2](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.1...v0.2.2) (2026-10-20)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.19

## [0.2.1](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.2.0...v0.2.1) (2026-10-15)

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.17

## [0.2.0](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.1.2...v0.2.0) (2026-10-09)

### Features

- A single failing section no longer discards a dataset build. Failures are reported immediately by file, heading and line range, the other sections are kept, and a section that does not settle gets a larger pass budget and is then split in half. Failed sections save a transcript of every prompt and answer
- Raising `--max-residual-passes` (or any other budget) resumes the same build instead of restarting it, and finished sections are reused by later builds with the same settings
- Jobs from a stopped run are taken over immediately: `SIGINT` and `SIGTERM` release claimed jobs, leases are short with heartbeats, and two runs can no longer work on the same operation at once
- Progress shows the stage, section counts, failures and an ETA in agent mode, and `progress.json` and `events.jsonl` mirror the state in the work directory
- New `operation wait`, `operation recover` and richer `operation status` (`--jobs`, `--watch`), `--detach` for background runs, and structured `--json` errors with distinct exit codes
- New `dataset plan` previews the cost of a build, and `--profile`, `--importance`, `--include`, `--exclude`, `--min-section-chars`, `--max-audit-passes` and `--max-generation-attempts` control its scope and budgets. A corpus can be a single file
- Fewer Copilot calls per build: small sections are merged, judgments run in parallel, and prompts put the source first so it can be cached
- Skill answers record a trace of what the agent did. Failures are staged (not discovered, retrieval miss, false refusal, hallucination, application error), and progressive-disclosure metrics show how much of the skill each answer loaded
- New `eval run` options: `--sample`, `--seed`, `--filter`, `--adaptive`, `--since`, `--probes` and `--fail-under`, plus `eval compare` for paired run comparisons
- Reports and summaries add confidence intervals, breakdowns by section, importance and difficulty, a corpus heat map, usage and latency
- A bundled agent skill in `skills/skillfid` teaches coding agents the workflow and can be installed with `npx skills add`

### Bug fixes

- Perfect oracle answers are no longer failed because rubric weights summed to slightly less than 1
- Operations whose run stopped no longer appear as running indefinitely

### Breaking changes

- `eval baseline` defaults to one trial per question, and existing baselines no longer match the new compatibility rules and must be recreated
- The printed resume command is now `skillfid …` instead of `npm start -- …`
- `--max-residual-passes` now limits residual passes per section only, and `--max-audit-passes` limits the completeness audit

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.16
- Restructured the README around the step-by-step workflow

## [0.1.2](https://github.com/waldekmastykarz/knowledge-eval/compare/v0.1.1...v0.1.2) (2026-09-28)

### Bug fixes

- Improved dataset build progress reporting with steadier completion updates and more accurate time estimates
- Isolated temporary workspaces so concurrent dataset builds no longer interfere with each other

## 0.1.1 (2026-09-25)

### Features

- Initial release of `skillfid`, a CLI for evaluating how faithfully agent skills apply their source documentation

### Bug fixes

- Fixed the CLI exiting silently when invoked through a symlink, such as after `npm link` or a global install
- `--version` now reports the package version

### Maintenance

- Updated `@github/copilot-sdk` to 1.0.14
