# JS/TS support for Nasiko replay evals (solo)

## Direction
More languages: JavaScript/TypeScript. Nasiko replay evals only build
tasks from Rust (Cargo) repos today.

## Planned change
- spec.rs: detect npm + vitest/jest build and test commands
- patch.rs: split test files from the fix for JS/TS repos
- gate.rs: run the before/after gate several times for JS tests
- testlog.rs: parse vitest/jest output

## How grading would stay trustworthy
Hidden tests never shown to the agent; each test run several times to
drop flaky ones; grading in a fresh container with no network; cost
taken from the Nasiko router's own figure.

## Results
No results. Setup was not finished in time to run a replay.

## What failed
Docker Desktop's Linux engine returned 500 errors at first. After a WSL
restart it worked, but `docker compose up -d` was still at 27/29 when
the deadline arrived. No code was written; no LLM API key was set up.

## Next
Finish setup, run two models on one public TS repo, report resolved
rate and cost with error bars.
