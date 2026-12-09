# SDOS-003 — NVIDIA model and API compatibility assessment

**Status:** PARTIAL / BLOCKED for live validation
**Priority:** P0 — prerequisite for autonomous coding runtime
**Branch:** `task/SDOS-003-nvidia-model-compatibility`
**Base:** `task/TASK-008H-cloudinary-signed-upload-correction` at `6ef539fac9200b2589607bf03cac70d50c01e621`

## Goal

Verify a model/API route for the SYNERGY autonomous coding agent that supports reliable tool calling, structured outputs, multi-step tool-result continuation and a controlled cost profile. Establish whether NVIDIA API Catalog trial access can be used only for evaluation or for production.

## Non-goals

- No Modal account provisioning or paid subscription.
- No use of production or private user data in a trial model endpoint.
- No code-agent execution against the SYNERGY repository.
- No changes to application code, database, secrets, Vercel, production or GitHub settings.
- No selection of a production model until cost and eligibility are verified.

## Acceptance criteria

1. Verify official endpoint format and API compatibility from NVIDIA documentation.
2. Identify at least one candidate with documented tool-calling support.
3. Verify current endpoint availability and distinguish trial from production rights.
4. Record model IDs, capabilities, context, limitations and source URLs.
5. Define a repeatable live evaluation suite and pass criteria.
6. Record actual API access, quota, token cost and latency only when tested with an owner-configured secret.
7. Keep all credentials out of source, logs and reports.
8. Create a handoff and update current project status.

## Findings

See `docs/SDOS-003-nvidia-model-compatibility.md`.

## Risks

- NVIDIA free endpoint availability and quotas can change.
- Trial access is not a production entitlement and trial-generated content cannot be treated as production output.
- Tool-call support at API level does not prove the model will reliably operate our specific coding tools.
- The $20 ceiling requires measured token and sandbox costs, not assumed free access.

## Test plan

Use a synthetic/public fixture repository only. Test chat completion, tool-call round trips, structured output, bounded retries, multi-step task flow, repeated code tasks, latency and token usage. Run at least three repetitions for each representative task.

## Dependencies

- SDOS-002 architecture must be preserved/reconciled into the current Git branch before infrastructure implementation.
- Owner-configured `NVIDIA_API_KEY` in Modal Secret for any live trial call.
- Owner approval of any paid production endpoint or recurring service.
- Modal account eligibility and budget controls verified.

## Review notes

Public documentation review is complete. Live API validation is BLOCKED because this execution has no access to an owner-configured NVIDIA credential. No model was called. Do not mark this task DONE until the live checks and owner eligibility checks pass. A trial-only model cannot be promoted to production use.
