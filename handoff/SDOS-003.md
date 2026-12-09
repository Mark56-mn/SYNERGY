# SDOS-003 Handoff — NVIDIA model and API compatibility

**Status:** PARTIAL — documentation research complete; live account test BLOCKED
**Branch:** `task/SDOS-003-nvidia-model-compatibility`
**Base commit:** `6ef539fac9200b2589607bf03cac70d50c01e621`
**Latest verified branch tip at handoff preparation:** `55effa714fa9a731246528eae7e18fdfd491b71d` (this handoff update will create the next commit)
**Date:** 2026-12-09

## Scope completed

- Inspected the live repository before writing. The default `main` branch contains only `LICENSE` and a minimal `README.md`; the active application is on the TASK-008H development line. This task branch is based on the verified TASK-008H tip, not `main`.
- Read `AGENTS.md`, `handoff/CURRENT_STATUS.md`, the TASK-008H handoff and ADR index.
- Reviewed NVIDIA's official API Catalog, model references and trial terms, plus Modal's current pricing.
- Identified `nvidia/nemotron-3.5-super-vl-120b-a12b` as the leading trial-evaluation candidate with documented function calling, structured output, reasoning and OpenAI-compatible Chat Completions.
- Identified `nvidia/nemotron-3.5-bolt-e4b` as a smaller tool-call comparison candidate.
- Rejected older Qwen coding model free endpoints as primary options because their NVIDIA catalog pages show free endpoints deprecated.
- Confirmed NVIDIA API Catalog trial access is for evaluation, not production. A separate production-eligible endpoint is required.
- Defined the live evaluation suite, pass criteria, credential handling and budget boundaries.
- Identified paid partner routes listed by NVIDIA for the same model: CoreWeave and OpenRouter at $0.15 input / $0.47 output per million tokens; DeepInfra at $0.15 / $0.50; Baseten at $0.20 / $0.50. These are indicative listed rates, not a provider/account approval.

## Files

- `task/SDOS-003-nvidia-model-compatibility.md`
- `docs/SDOS-003-nvidia-model-compatibility.md`
- `handoff/SDOS-003.md`
- `handoff/CURRENT_STATUS.md` — status entry to be added in this branch.

## Tests and evidence

- Public documentation review: PASS.
- GitHub repository/base-branch inspection: PASS.
- Live NVIDIA API call: NOT RUN — no owner-configured credential available in this execution.
- Tool-call round-trip: NOT RUN.
- Model latency/token/cost measurement: NOT RUN.
- Modal provisioning: NOT RUN.
- Application code tests: NOT RUN — no application code changed.

## Security and privacy

- No credentials read, printed, stored or committed.
- No production/private user data sent to NVIDIA.
- Trial evaluation must use synthetic/public fixtures only.
- No provider resources or paid subscriptions created.
- No application, database, deployment or repository settings changed.

## Decisions / blockers

- NVIDIA API Catalog trial is evaluation-only; do not use it as the unattended production coding endpoint.
- Keep the model provider replaceable.
- Continuous availability must use an idle/scale-to-zero controller and ephemeral task sandboxes, not a permanently running full sandbox.
- Hard monthly budget remains US$20.
- Live API validation requires the owner to configure `NVIDIA_API_KEY` as a Modal Secret; never paste the key into chat.
- A production-eligible model route and actual token price must be selected and approved before SDOS-004 provisioning.

## Next READY action

Resolve the model-provider gate: perform the controlled NVIDIA trial evaluation using the owner-configured secret, then compare a production-eligible priced endpoint against the $20 ceiling. Only after this gate passes should SDOS-004 provision Modal infrastructure.
