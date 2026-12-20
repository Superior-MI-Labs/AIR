# AIR public repository coding contract

Read README.md and OPEN_SOURCE_SCOPE.md, then the relevant code and tests. This public repository is a research release surface, not authority to publish private development work or retag a qualified release. Preserve one inference service/scheduler, explicit state ownership, separation of semantics and physical execution plans, and an independent reference path as correctness oracle. The browser is a projection, not another runtime.

Build and test with the documented `./scripts/build.sh` and `ctest --test-dir build --output-on-failure`; distinguish CPU/ref, CUDA, live-model, browser and packaging evidence. Preserve frozen v0.9.12 identifiers and evidence. Never infer release qualification from a documentation or implementation change.

## Shared agent-assisted development

Follow the [Superior MI agent-assisted engineering standard](https://github.com/Superior-MI-Labs/.github/blob/main/docs/architecture/AGENT-CODING.md) for coding tasks, within this repository's existing owner, scope and release gates.

- Start from live branch/revision, applicable instructions and relevant source/tests; check ongoing PRs. Clarify the outcome and acceptance evidence; isolate independent changes and keep one owner per responsibility.
- Reproduce or characterize behavior first when feasible; make a focused patch, then run the existing applicable checks. For UI changes, inspect actual local/fixture behavior. Never weaken tests or invent verification.
- Review the exact diff; report revision, checks and actual outcomes, limitations and remaining gates. No new privileges, paid usage, external effects or release authority are granted by these instructions.
