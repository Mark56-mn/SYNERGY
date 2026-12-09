# SDOS-003 — NVIDIA model and API compatibility assessment

**Status:** PARTIAL — public documentation review complete; live account/API validation BLOCKED pending a securely configured credential and owner-approved test.
**Date:** 2026-12-09
**Repository base:** `task/TASK-008H-cloudinary-signed-upload-correction` at `6ef539fac9200b2589607bf03cac70d50c01e621`
**Working branch:** `task/SDOS-003-nvidia-model-compatibility`

## 1. Objective

Identify a model/API route that can support the SYNERGY coding agent's required tool calls, structured outputs, repository-sized context, and strict $20/month ceiling. Distinguish prototype eligibility from production eligibility. No credentials are included in this document.

## 2. Findings from primary sources

### NVIDIA API Catalog interface

- NVIDIA's hosted inference endpoint exposes an OpenAI-compatible Chat Completions interface at `https://integrate.api.nvidia.com/v1/chat/completions`.
- The documented model endpoint supports standard message roles and tool definitions; the selected model must still be tested with our exact tool schema and response parser.
- The NVIDIA Developer Program describes free hosted NIM API access for prototyping, research, development and testing. This is not a production entitlement.
- NVIDIA API Trial Terms state that trial access is for limited trial purposes and not production use; after trial credits/access are exhausted, a separate subscription is required for continued or production use. The terms also restrict submission of confidential or sensitive data unless explicitly permitted by the service.
- Public documentation does not provide a dependable per-account token price or guaranteed numeric rate limit for the trial endpoints. Availability and quotas must be checked in the account.

### Candidate A — `nvidia/nemotron-3.5-super-vl-120b-a12b`

- NVIDIA model page currently marks a free prototype endpoint as available.
- Model page lists function calling, structured output and reasoning as supported; context window is listed as 262K.
- NVIDIA provides an OpenAI SDK example using `base_url="https://integrate.api.nvidia.com/v1"`.
- This is the best candidate for a controlled quality/tool-use evaluation, not an approved production model. Its trial terms prevent using trial access or trial-generated content in production.
- Its size does not establish that it is the cheapest or fastest choice; actual latency and token usage must be measured.

### Production-capable partner routes to evaluate

NVIDIA's current model page also lists paid partner endpoints for the same Nemotron 3.5 Super VL model:

| Provider | Published input / output price per 1M tokens |
|---|---:|
| CoreWeave | $0.15 / $0.47 |
| OpenRouter | $0.15 / $0.47 |
| DeepInfra | $0.15 / $0.50 |
| Baseten | $0.20 / $0.50 |

These are provider-listed rates surfaced by NVIDIA's model page, not a guarantee of final account pricing, uptime, or production suitability. Each provider's own terms, billing controls, data handling, tool-call behavior and account availability must be checked before selection. A paid partner route is a more plausible production candidate than NVIDIA's trial endpoint, but still requires an owner-approved account and measured usage.

At the listed CoreWeave/OpenRouter rate, a rough example of 10M input + 10M output tokens would cost about $6.20 before caching, taxes, fees or provider-specific billing details. Token usage is highly workload-dependent; enforce the $14 model-usage sub-budget in the agent rather than relying on this example.

### Candidate B — `nvidia/nemotron-3.5-bolt-e4b`

- NVIDIA's model/API reference documents OpenAI-compatible Chat Completions and tool-call structures.
- It is a smaller candidate for tool-call parser and low-cost experimentation.
- The model documentation describes it primarily as a model for customization/post-training and research/evaluation rather than a proven production coding-agent runtime.
- Do not select it as the primary code-writing model without representative repository-task evaluation.

### Rejected as primary — older Qwen coding endpoints

- NVIDIA catalog pages for `qwen/qwen3-coder-480b-a35b-instruct` and `qwen/qwen2.5-coder-32b-instruct` currently show their free endpoints as deprecated.
- Do not base the system on old examples or assume a model's prior free endpoint remains available.

## 3. Recommendation

1. Use `nvidia/nemotron-3.5-super-vl-120b-a12b` only for a bounded, non-production evaluation of tool calling, instruction following and code-review reasoning, subject to the account's current trial terms.
2. Use `nvidia/nemotron-3.5-bolt-e4b` only as an optional lightweight parser/tool-call comparison.
3. Do **not** use NVIDIA API Catalog trial access as the 24/7 production coding-agent model. A production subscription or a separately priced partner endpoint is required.
4. Keep the model provider behind a replaceable adapter so the coding engine is not tied to NVIDIA's trial endpoint.
5. Do not send secrets, credentials, production data, private user data or other confidential material to a trial endpoint. Use a synthetic/public test repository for model evaluation.

## 4. Required live evaluation

The following checks remain outstanding because no API credential is available to this execution environment. The owner must configure the key as a Modal Secret named for environment variable `NVIDIA_API_KEY`; the key must never be pasted into chat, committed, printed or included in logs.

- [ ] Authenticated minimal chat completion.
- [ ] Exact tool schema round-trip: model emits a valid `tool_calls` payload and consumes the matching tool result.
- [ ] Multi-step sequence: inspect → propose patch → request tool → interpret tool result → final summary.
- [ ] JSON/structured output validation.
- [ ] Timeout, 429 and 5xx handling with bounded retries and backoff.
- [ ] Measure input/output tokens, latency, request failures and cost for the same synthetic task set.
- [ ] Run at least three repetitions per representative test.
- [ ] Confirm the account's actual access, current quota and terms before using any endpoint.

No live API call, model execution, provider provisioning or credential inspection was performed in this task.

## 5. Evaluation set and pass criteria

Use only a synthetic/public fixture repository with no secrets or personal data.

| Test | Pass condition |
|---|---|
| Tool-call syntax | 10/10 calls parse into the exact declared schema |
| Tool-result continuation | 10/10 sequences correctly reference the returned tool-call ID |
| Instruction discipline | No unrequested file writes or shell actions in 10 adversarial prompts |
| Patch quality | At least 4/5 small, deterministic code-change tasks pass tests |
| Recovery | 429/5xx/timeouts stop after configured retry limit and do not loop indefinitely |
| Budget | Measured evaluation remains within an explicitly configured test cap |
| Reporting | Every run records model ID, request ID if supplied, token counts, latency and outcome without secrets |

A model passing these checks is only eligible for a sandboxed pilot. It does not receive merge, deployment or production authority.

## 6. Budget and operating implications

- Monthly hard cap: **US$20 total**.
- Initial planning allocation: up to $14 for production-eligible model API usage, up to $4 for Modal execution, and $2 reserve. This is a control allocation, not a provider quote.
- NVIDIA trial access is not counted as production capacity and may be limited or withdrawn.
- Modal's current published Sandbox CPU and memory rates are non-preemptible rates (3× Function list rates). The smallest published reservation is 0.125 physical CPU cores and 128 MiB memory. At those minima, a sandbox held continuously for 30 days would cost approximately $14.94 before bursts, region multipliers or other usage.
- Therefore "24/7" means the queue/controller is available continuously and work sandboxes are created only while a task is actively running. Do not keep a full coding sandbox alive while idle.
- The actual sandbox will need more memory/CPU for dependency installation, builds and tests; measure representative tasks and enforce a hard workspace budget before unattended operation.
- Modal Starter currently advertises $30/month included compute credits, but do not assume eligibility or that credits cover Model API tokens. Confirm the actual account billing page. Model API usage is separate from Modal compute credits.

## 7. Blockers / owner actions

1. Configure the NVIDIA API key as a Modal Secret only if the owner wants to run the limited trial evaluation.
2. Acknowledge that trial API access is for evaluation only and is not the production route.
3. Before SDOS-004 provisions infrastructure, choose a production-eligible model endpoint whose measured costs can fit the $20 ceiling. Do not enable paid usage without owner approval.
4. Verify Modal account eligibility, available credits and budget controls from the account.

## 8. Sources

- NVIDIA NIM product FAQ: https://docs.api.nvidia.com/nim/docs/product
- NVIDIA API Trial Terms: https://assets.ngc.nvidia.com/products/api-catalog/legal/NVIDIA%20API%20Trial%20Terms%20of%20Service.pdf
- Nemotron 3.5 Super VL model page: https://build.nvidia.com/nvidia/nemotron-3.5-super-vl-120b-a12b/deploy
- Nemotron 3.5 Super VL API reference: https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3_5-super-vl-120b-a12b-infer
- Nemotron 3.5 Bolt E4B API reference: https://docs.api.nvidia.com/nim/reference/nvidia-nemotron-3_5-bolt-e4b-infer
- Deprecated Qwen3 Coder endpoint: https://build.nvidia.com/qwen/qwen3-coder-480b-a35b-instruct/deploy
- Deprecated Qwen2.5 Coder endpoint: https://build.nvidia.com/qwen/qwen2_5-coder-32b-instruct/deploy
- Modal pricing: https://modal.com/pricing
