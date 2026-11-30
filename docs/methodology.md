# Evaluation system (user perspective)

For an engineer about to use an LLM gateway/relay API, the questions that really matter, in priority order, are: **can I trust it → is it cheap → is it stable**.
Each question maps to an evaluation dimension and a set of collectable metrics. Everything automatable comes from the public probe script
(`probe/probe.mjs`); what can't be automated (policy-class) uses "manual annotation + evidence links" and accepts PR corrections.
All raw data is committed in `data/results/`.

## Dimension 1: Trust & integrity — "can I trust it?"

This is the core anxiety that sets a relay apart from the official API, broken into three verifiable sub-items:

| Sub-item | Metric | Collection method |
|---|---|---|
| Channel origin | Direct official upstream (official routing) vs reverse/account-pool/multi-layer resale | **Diff verification** (see below) + the gateway's public claims + evidence links |
| Data retention | Whether the prompt body is logged, the retention period, whether used for training | Manual annotation of privacy policy/ToS, with link to original text and annotation date |
| Legal-entity qualifications | Whether the operating entity is public, whether invoices are available, exit-risk signals | Manual annotation + evidence links |

**Diff verification (hard evidence of channel origin)**: following the [K2 Vendor Verifier](https://github.com/MoonshotAI/K2-Vendor-Verifier)
method — a fixed request set (including tool calls, long context, and sampling-parameter-sensitive cases) is fired at both the gateway and the official API simultaneously,
comparing tool-call validity rate, tokenizer behavior, output distribution, and latency signature. Those that consistently pass the diff are marked
`direct-connection verified`; those that fail or refuse testing are marked `unverified` — no presumption of guilt, but a clear distinction.

> Ratings have only three tiers: `verified` / `claimed but unverified` / `unverified`. Anything missing an evidence link never gets `verified`.

> **Further reading on fidelity/quantization detection:** beyond K2-Vendor-Verifier's tool-call-F1 approach, see [DiFR — Inference Verification Despite Nondeterminism](https://arxiv.org/abs/2511.20621) (verifying a provider actually runs the claimed model, robust to sampling nondeterminism) and the [rank-based uniformity test](https://arxiv.org/abs/2506.06975) for detecting silent quantization / model substitution behind a black-box API (with the honest caveat that detection is weak for 8-bit variants). These are the statistical backing for the diff-verification stance above.

**Data-retention/training rating** (the `good`/`warn`/`bad`/`unknown` four tiers of the `data retention` sub-item; per-gateway annotations in the `promptRetention`, `training` fields of `data/annotations/*.json`):

| Tier | Criteria | Examples |
|---|---|---|
| `good` | Has a **formal public policy** (privacy policy/ToS/official docs) with favorable terms: not used for training by default, not retained by default or only short-term for troubleshooting | OpenAI, Together, Groq, SiliconFlow (both items good) |
| `warn` | Has a formal policy but with terms needing caution (trained by default with only opt-out, data stored in a specific jurisdiction, broad retention scope or no explicit period), **or** only a marketing-style self-claim without formal policy docs / not independently verified | DeepSeek, Moonshot (trained by default + in-territory); OpenRouter, AiHubMix (retention only warn, training good) |
| `bad` | Policy explicitly states user content is used for training with no opt-out, or publicly admits resale/leakage | (none currently) |
| `unknown` | Verified but the policy is **silent** on this sub-item (with the source noted), or not yet annotated (`to be annotated`, `evidence:null`) | OhMyGPT training item |

Two iron rules: (1) anything lacking formal policy docs and having only a homepage slogan is **at most `warn`**, never `good`; (2) **related parties are judged strictly** and don't get a higher tier for the relationship. The maintainer's own gateways (Runix, and Synthorai since 2026-11-30) are not benchmarked at all; see the standing disclosure in the README.

## Dimension 2: Price — "is it cheap? where does it stand vs others?"

| Metric | Collection method |
|---|---|
| List price $/1M tokens (input/output) | The gateway's public price API or pricing page; official price from the litellm open price library |
| Price index | Per-model multiplier = (input price ratio + output price ratio) ÷ 2 (arithmetic mean); then geometric mean across all comparable models (<1 cheap, >1 pricey). Asymmetric pricing like input-discount/output-markup gets averaged out, so also read the two raw columns of the price matrix |
| Billing transparency | Whether there's a public price API, whether cache price is distinguished, whether there are hidden multipliers (manual annotation) |

## Dimension 3: Stability — "has it been stable recently?"

| Metric | Collection method |
|---|---|
| Success rate (uptime%) | Request success rate from the every-6-hours probe, aggregated by day, 7/30-day rolling |
| Error breakdown | Distribution of failed requests: 429 rate-limit vs 5xx outage vs timeout (completely different in nature, read separately) |
| Latency drift | The over-time curve of TTFT p50, identifying "slows down at peak" |
| Time-of-day profile | TTFT/success rate aggregated by UTC hour; peak drift = slowest-hour ÷ fastest-hour TTFT (≥2× goes red). Directly addresses the "peak-hour throttling/freezing" pain point; the cron asks for every 6 hours, but GitHub skips scheduled runs under load (the 30 most recent scheduled runs, 2026-11-22 to 2026-11-29, came to 2 a day), so the slots fill out over weeks rather than days |
| Network reachability | Connection latency from each probe region to the gateway (GH Actions starts in the US; CN/Hong Kong probes on the roadmap) |

> **Fairness rule (user-side error exclusion)**: errors caused by the probe itself don't count as failures — those are probe/config
> problems, not gateway outages. Two classes are excluded: (1) auth 401/403 (key not authorized, whitelist restriction);
> (2) other 4xx (400/404/422…: the gateway doesn't have this model, the parameter is unsupported, the probe was used wrong).
> Both are removed from the uptime denominator per error per sample, and disclosed separately on the stability panel. **429 rate-limit is not excluded**
> — it's a real availability signal (capacity/rate-limiting). The convention aligns with OpenRouter uptime (excludes user-side 4xx).
> Implementation in `probe/aggregate.mjs:classifyError` and `rollupGateway`.
>
> Success-rate statistics are strictly capped to a 30-day window (the 7-day rolling value is given alongside); history outside the window
> lives only in the `data/results/` raw data and doesn't affect leaderboard numbers.

> This is where the long-term value of accumulated data lies: the longer it runs, the more convincing the curve, and a new site can't fake it.

## Supporting dimension 4: Speed — "is it fast?"

| Metric | Definition |
|---|---|
| TTFT | The time from a streaming request's start to the first content token, reported as p50/p95. **p95 is given only when a single probe has ≥5 successful samples** (default 3 samples/model, where p95≈max is statistically meaningless → shows "—", never fabricated) |
| Throughput tok/s | Decode throughput = tokens generated **after the first token** ÷ decode time **after the first token**, i.e. `(completion_tokens − 1) ÷ (total − ttft)`. Aligns with the llmperf / Artificial Analysis convention ("after the first token"): it doesn't count the first token in the numerator while subtracting its time from the denominator — otherwise it would systematically overestimate, and the slower the model the larger the inflation |
| Non-streaming latency | The p50 of full-request time for the tool-call probe (non-streaming) |

The methodology follows the llmperf community convention: a small prompt (with a random request id to defeat gateway-side caching), a capped max_tokens,
multi-sampling for percentiles in a single probe, concurrency ≤4 to avoid becoming a load test. The detection prompts are public in the script.

> Speed conventions align with [Artificial Analysis's provider-performance methodology](https://artificialanalysis.ai/methodology/intelligence-benchmarking) (TTFT, output tokens/sec and price-per-token measured across live APIs); for audited serving-system benchmarks at the hardware layer see [MLPerf Inference](https://mlcommons.org/benchmarks/inference-datacenter/) (MLCommons).

## Capability probing: tool calls and billing transparency

| Metric | Definition | Why measure it |
|---|---|---|
| Tool calls | Send a request with a public tool definition; does the model return a valid JSON call for that tool | Reverse/resale channels commonly drop the tools field — a hard signal of channel quality |
| Usage report rate | Whether the streaming response carries usage.completion_tokens | A gateway without usage can't have its billing reconciled, and throughput can only be estimated from chunk counts |
| Streaming authenticity | Behavioral fingerprint for fake streaming: the first token takes long (ttft ≥800ms and ≥4× the window) + all content dumped within a ≤250ms window (≥5 chunks required to judge) | Buffer-then-dump "fake streaming" makes TTFT effectively equal to the full latency, a common relay disguise; fast-but-real streaming (small ttft) and slow-but-real streaming (large window) don't get misfired |

> Channel origin is hard to directly "prove"; this benchmark's stance is a **combination of behavioral fingerprints**: whether tool calls get stripped,
> whether streaming is real, whether usage is reported, whether the latency signature matches the official — multiple black-box-measurable signals
> jointly form a channel-quality profile, without relying on the gateway's self-declaration.

## Probe regions

| Probe | Frequency | Viewpoint |
|---|---|---|
| GitHub Actions (gh-us) | Every 6 hours | Overseas public-internet baseline |
| Local recorder (local-*, see README) | Every 10 minutes | High-frequency time series + the user's real network (e.g. CN direct-connection feel) |

Data from different regions each carry a region label and coexist in `data/results/`, shown distinctly during aggregation.

## Supporting dimension: self-hosted gateway overhead — "what does the proxy itself cost me?"

Vendors market conflicting overhead claims (µs-level vs ms-level) with no independent measurement. This benchmark measures it reproducibly, with no API keys and no network egress:

| Aspect | Convention |
|---|---|
| Setup | A local **mock OpenAI upstream** (canned `/v1/chat/completions` reply, zero inference) — the gateway under test is configured with the mock as its provider, so the *only* variable is the gateway itself |
| Measurement | Sequential requests, **interleaved rounds** (direct *n*, gateway *n*, repeated R times) so machine noise hits both arms equally; per-round medians → the reported figure is the **median of round medians**, with the IQR of per-round deltas as spread |
| Metric | `overhead_ms` = gateway round-median − direct round-median, per request |
| Environment | Canonical numbers come from the GitHub Actions runner (`data/overhead.json`, env-stamped); anyone can reproduce locally: `node probe/overhead.mjs --help` |
| Honest scope | This isolates **per-request proxy latency only** — not throughput, not concurrency behavior, not TLS/network overhead, not streaming. CI-runner numbers are indicative (shared hardware), which is why we report medians-of-medians with IQR, not single runs |

Implementation: `probe/overhead.mjs` (pure stats functions unit-tested in `probe/overhead.test.mjs`, incl. a direct-vs-direct self-test that must show ~0 overhead). Measured gateways: **LiteLLM** (pip, `--api_base` → mock), **Portkey Gateway OSS** (npx, `x-portkey-custom-host` → mock), **Bifrost** (docker with `--network host` so container networking adds no unfair hop; `network_config.base_url` → mock, `allow_private_network: true`; `client.enforce_auth_on_inference: false`, because since transports v2.2.6 (2026-10-06) new deployments get inference auth on by default and the earlier runs had it off), **GoModel** (docker, `--network host`, `OPENAI_BASE_URL` → mock, `OPENAI_MODELS` naming the mock's one model, `GOMODEL_OFFLINE=true` so the gateway makes no outbound call of its own; its audit log and usage tracking are left at the image defaults, i.e. on), **Kaeso** (docker with `--network host` beside its PostgreSQL and Valkey; the mock added as a custom provider speaking OpenAI Chat Completions, with `KAESO_CUSTOM_PROVIDERS_ALLOWED_NETWORKS` allowing loopback; request logging (ClickHouse) is not provisioned, while the other gateways here run with their shipped defaults apart from Bifrost's inference auth, so the figures are not strictly like-for-like). Absolute figures also move between GitHub-hosted runners: three runs on 2026-11-30 measured LiteLLM at 13.99, 10.78 and 6.62 ms, with the gateways in the same order each time, so compare gateways within one run. PRs adding more gateways (Kong, Envoy AI Gateway, Higress…) are welcome — the harness only needs the gateway to accept a custom OpenAI-compatible upstream URL.

## Supporting dimension: protocol-translation fidelity — "will it break my Claude Code?"

The #1 gateway failure in real bug trackers is **corrupted tool-call / streaming / usage translation** ("claude code" appears in 400+ LiteLLM issues; the top-commented issues on Portkey/OpenRouter/Bifrost are all format-translation breakage). Nobody measures it. `probe/fidelity.mjs` does, reproducibly, with no keys:

| Check | What it sends → verifies | Maps to the cited pain |
|---|---|---|
| **tool_calls** | request with a `tools` definition → is a valid `tool_calls` (function name + parseable JSON args) relayed back? | tool_use blocks lost/mangled in translation |
| **streaming** | `stream:true` → do ≥2 SSE chunks arrive and reassemble to the sent content (vs collapsed/buffered)? | "fake streaming", collapsed streams |
| **stream_usage** | does a streamed chunk carry `usage.total_tokens`? | a gateway that drops usage can't have its billing reconciled |

The mock upstream returns spec-correct OpenAI responses (a tool_call, a genuine multi-chunk SSE stream with usage); the check is what arrives at the client THROUGH each gateway — any drop is the gateway's relay layer. This is structural OpenAI-format *passthrough* fidelity. Pure checks unit-tested in `probe/fidelity.test.mjs` (incl. a self-test that must score 3/3 through the bare mock). Canonical results per gateway in `data/fidelity.json` (CI-run monthly, env-stamped).

### Cross-format fidelity — the hardest path (`probe/xformat.mjs`)

Passthrough is the easy case. The bugs users actually hit come from **cross-format translation**: a client speaking one wire format (Anthropic Messages API) routed to an upstream speaking another (OpenAI). This is the "point Claude Code at an OpenAI model through gateway X and tool calls break" complaint. `probe/xformat.mjs` drives each gateway's **Anthropic** endpoint (`POST /v1/messages`) against the same mock OpenAI upstream, then checks what arrives back as Anthropic events:

| Check | Verifies | Classic failure |
|---|---|---|
| **tool_use** | OpenAI `tool_calls` → an Anthropic `tool_use` block with a **parsed `input` object** (not a raw JSON string) | tool args left as an unparsed string |
| **streaming** | the OpenAI SSE → a well-formed Anthropic event stream (`content_block_delta`/`text_delta`) that reassembles to the sent text | collapsed/buffered stream |
| **stream_usage** | upstream token counts survive into the final Anthropic `message_delta` `usage.output_tokens` | Anthropic-path billing can't be reconciled |

**Multi-vendor result (2026-07-10, neutral CI runner):** **LiteLLM 1.91.1 — 3/3** (`/v1/messages`) · **Bifrost — 3/3** (`/anthropic/v1/messages`) · **Portkey Gateway OSS 1.15.2 — unsupported** (its `/v1/messages` is Anthropic-provider-only; with an OpenAI provider it rejects the request, `messages is not supported by openai`). LiteLLM and Bifrost both translate Claude Code → OpenAI cleanly; Portkey OSS doesn't offer the path in the header-config self-host mode. Architectural note: only gateways built to *accept* an Anthropic client can offer this path — API-gateway-style gateways (Kong `ai-proxy`, Envoy AI Gateway, Higress) take OpenAI-format input and translate to the configured *upstream* (Kong's `llm_format: anthropic` selects the upstream format, not the client's), so they're OpenAI-in and out of scope for the Anthropic-client → OpenAI-upstream test.

**Upstream-path caveat:** gateways serve `/v1/messages` two different ways by version. LiteLLM ≤1.57.x translated to OpenAI *Chat Completions* (that path scores 2/3 — drops streaming usage); LiteLLM ≥~1.9x (and Bifrost) route through the OpenAI *Responses* API — POSTing the upstream `/v1/responses`, whose transformer raises `KeyError('created_at')` on a chat-completions body. The mock therefore speaks **both** endpoints. **Three verdict classes, kept honest by construction:** a genuine `0/3`–`3/3` is a fidelity score; **`unsupported`** = the gateway doesn't offer this path (endpoint absent / provider rejects it — a capability fact); **`inconclusive`** = a setup/compat error that yielded no clean measurement. Only the first is ever a score. Results in `data/xformat.json`; only fair, conclusive, neutral-runner numbers are published.

## Supporting dimension 5: Catalog — "does it have the model I need?"

| Metric | Collection method |
|---|---|
| Model count | The count returned by `GET /v1/models` |
| Key-model coverage | An availability matrix for mainstream models (Claude/GPT/Gemini/DeepSeek/Qwen flagship and flash tiers) |
| Protocol coverage | OpenAI-compatible / Anthropic native / Gemini native |

## Model-eval layer (evals.html)

The gateway layer answers "which gateway is reliable to route through"; the model layer answers "which model gives the most value". Data source `data/models.json`
(official list prices + traceable benchmarks, dated by `asOf`); `aggregate.mjs` produces `web/models.json`.
The core calculations are pure functions (`probe/metrics.mjs`), with unit tests.

| Sub-item | Convention | Implementation |
|---|---|---|
| Price-value measurement | Task cost = (input price × input tokens + output price × output tokens) ÷ 1e6; budget can buy = budget ÷ unit price × 1e6; local/free recorded as 0 / ∞ | `taskCost` / `tokensForBudget` |
| Authoritative benchmark | Includes only hard scores **with a public source** (MMLU-Pro/GPQA/SWE-bench/AIME…), each carrying a source link + collection date; missing recorded as — **never fabricated**; cross-source not fully comparable, magnitude reference only; links out to Artificial Analysis / LM Council / OpenCompass for a fuller picture | The `bench` field in `data/models.json` |
| By scenario | Maps benchmarks to scenarios (coding→SWE-bench, science→GPQA, math→AIME, knowledge→MMLU-Pro), no fabricated numbers from the same source | `renderScenarios` in evals.html |
| Quality-per-dollar | Composite knowledge score (MMLU-Pro) ÷ output price = how many points per dollar; a rough quality/cost ratio, a sorting reference within the same-benchmark column only | `valuePerDollar` |

> Prices are official list prices, adjusted by vendors; maintainable in `data/models.json`, and benchmark scores
> are welcome via PRs with sources. The model layer does no probing (that's the gateway layer's job); it's a "list price + public evals" benchmark.

## Composite scoring

No weighted total score (a black-box total score is inevitably questioned). The leaderboard defaults to sorting by "30-day stability", with trust rating,
price index, etc. each as their own column, and engineers sort by the column they care about. The model layer is the same: price-value, benchmark, and
cost-effectiveness are each independent, not synthesized into a single total.

## Fairness

- The probe code, detection prompts, raw data, and aggregation logic are all open source — anyone can reproduce with their own key;
- Policy-class annotations must carry an evidence link and annotation date, and accept PR corrections;
- The gateway list accepts self-service PR submissions (`data/gateways.json`);
- When the maintainer has a conflict of interest with a gateway, it is disclosed in the list entry.
