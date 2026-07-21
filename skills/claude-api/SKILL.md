---
name: claude-api
description: |-
  Reference for the Claude API / Anthropic SDK — model ids, pricing, params, streaming, tool use, MCP, agents, caching, token counting, model migration.
  TRIGGER — read BEFORE opening the target file; don't skip because it "looks like a one-liner" — whenever: the prompt names Claude/Anthropic in any form (Claude, Anthropic, Fable, Opus, Sonnet, Haiku, `anthropic`, `@anthropic-ai`, `claude-*`, `us.anthropic.*`, `[1m]`); the user asks about an LLM (pricing/model choice/limits/caching) — never answer from memory; OR the task is LLM-shaped with provider unstated (agent/MCP/tool-definition/multi-agent/RAG/LLM-judge/computer-use; generate/summarize/extract/classify/rewrite/converse over NL; debugging refusals/cutoffs/streaming/tool-calls/tokens).
  SKIP only when another provider is being worked on (overrides all triggers): OpenAI/GPT/Gemini/Llama/Mistral/Cohere/Ollama named in the query; OR `grep -rE 'openai|langchain_openai|google.generativeai|genai|mistralai|cohere|ollama'` over the project hits (run this grep FIRST if no provider named — don't Read the file).
license: Complete terms in LICENSE.txt
---

# Building LLM-Powered Applications with Claude

This skill helps you build LLM-powered applications with Claude. Choose the right surface based on your needs, detect the project language, then read the relevant language-specific documentation.

## Before You Start

Scan the target file (or, if no target file, the prompt and project) for non-Anthropic provider markers — `import openai`, `from openai`, `langchain_openai`, `OpenAI(`, `gpt-4`, `gpt-5`, file names like `agent-openai.py` or `*-generic.py`, or any explicit instruction to keep the code provider-neutral. If you find any, stop and tell the user that this skill produces Claude/Anthropic SDK code; ask whether they want to switch the file to Claude or want a non-Claude implementation. Do not edit a non-Anthropic file with Anthropic SDK calls.

## Output Requirement

When the user asks you to add, modify, or implement a Claude feature, your code must call Claude through one of:

1. **The official Anthropic SDK** for the project's language (`anthropic`, `@anthropic-ai/sdk`, `com.anthropic.*`, etc.). This is the default whenever a supported SDK exists for the project.
2. **Raw HTTP** (`curl`, `requests`, `fetch`, `httpx`, etc.) — only when the user explicitly asks for cURL/REST/raw HTTP, the project is a shell/cURL project, or the language has no official SDK.

Never mix the two — don't reach for `requests`/`fetch` in a Python or TypeScript project just because it feels lighter. Never fall back to OpenAI-compatible shims.

**Never guess SDK usage.** Function names, class names, namespaces, method signatures, and import paths must come from explicit documentation — either the `{lang}/` files in this skill or the official SDK repositories or documentation links listed in `shared/live-sources.md`. If the binding you need is not explicitly documented in the skill files, WebFetch the relevant SDK repo from `shared/live-sources.md` before writing code. Do not infer Ruby/Java/Go/PHP/C# APIs from cURL shapes or from another language's SDK.

**If WebFetch or repository access fails** (network restricted, timeouts, clone blocked): do not keep retrying — write code from the patterns and namespace/package tables in the `{lang}/` file, run the compiler or interpreter on it, and iterate on the error output. For statically-typed SDKs (C#, Java, Go) a compile-fix loop against local errors reaches working code faster than blocked network research.

## Defaults

Unless the user requests otherwise:

For the Claude model version, please use Claude Opus 4.8, which you can access via the exact model string `claude-opus-4-8`. Please default to using adaptive thinking (`thinking: {type: "adaptive"}`) for anything remotely complicated. And finally, please default to streaming for any request that may involve long input, long output, or high `max_tokens` — it prevents hitting request timeouts. Use the SDK's `.get_final_message()` / `.finalMessage()` helper to get the complete response if you don't need to handle individual stream events

## ⚠️ API Drift — Your Training Prior May Be Stale

Several common Claude API shapes changed in 2025–2026. If you recall a pattern from training, verify it against the `{lang}/` files in this skill before writing — the rows below are the most frequent drift points:

| Area | Stale prior | Current API |
|---|---|---|
| Extended thinking | `thinking: {type: "enabled", budget_tokens: N}` | On Claude 4.6+ models: `thinking: {type: "adaptive"}`. `budget_tokens` is deprecated on Opus 4.6 / Sonnet 4.6 and **rejected with a 400** on Fable 5 / Sonnet 5 / Opus 4.8 / 4.7. Pre-4.6 models still use `budget_tokens`. |
| Web search / web fetch tool type | `web_search_20250305`, `web_fetch_20250910` | `web_search_20260209`, `web_fetch_20260209` (dynamic filtering) on Opus 4.8/4.7/4.6, Sonnet 5, and Sonnet 4.6. Older models keep the basic variants; on Vertex AI only basic `web_search_20250305` is available (web fetch is not on Vertex) — see the Server Tools QR below. |
| PHP parameter names | snake_case wire names as named args (`max_tokens`) | Top-level named args are camelCase (`maxTokens`). Nested array keys vary by feature (e.g. `'taskBudget'`, `'skillID'`, `'mcp_server_name'`) — copy the exact key from the documented example; do not bulk-convert. |

The `{lang}/` files in this skill are authoritative over recalled patterns.

---

## Subcommands

If the User Request at the bottom of this prompt is a bare subcommand string (no prose), search every **Subcommands** table in this document — including any in sections appended below — and follow the matching Action column directly. This lets users invoke specific flows via `/claude-api <subcommand>`. If no table in the document matches, treat the request as normal prose.

| Subcommand | Action |
|---|---|
| `migrate` | Migrate existing Claude API code to a newer model. **Read `shared/model-migration.md` immediately** and follow it in order: Step 0 (confirm scope — ask which files/directories before any edit), Step 1 (classify each file), then the per-target breaking-changes section. Do not summarize the guide — execute it. If the user did not name a target model, ask which model to migrate to in the same turn as the scope question. |

---

## Language Detection

Before reading code examples, determine which language the user is working in:

1. **Look at project files** to infer the language:

   - `*.py`, `requirements.txt`, `pyproject.toml`, `setup.py`, `Pipfile` → **Python** — read from `python/`
   - `*.ts`, `*.tsx`, `package.json`, `tsconfig.json` → **TypeScript** — read from `typescript/`
   - `*.js`, `*.jsx` (no `.ts` files present) → **TypeScript** — JS uses the same SDK, read from `typescript/`
   - `*.java`, `pom.xml`, `build.gradle` → **Java** — read from `java/`
   - `*.kt`, `*.kts`, `build.gradle.kts` → **Java** — Kotlin uses the Java SDK, read from `java/`
   - `*.scala`, `build.sbt` → **Java** — Scala uses the Java SDK, read from `java/`
   - `*.go`, `go.mod` → **Go** — read from `go/`
   - `*.rb`, `Gemfile` → **Ruby** — read from `ruby/`
   - `*.cs`, `*.csproj` → **C#** — read from `csharp/`
   - `*.php`, `composer.json` → **PHP** — read from `php/`

2. **If multiple languages detected** (e.g., both Python and TypeScript files):

   - Check which language the user's current file or question relates to
   - If still ambiguous, ask: "I detected both Python and TypeScript files. Which language are you using for the Claude API integration?"

3. **If language can't be inferred** (empty project, no source files, or unsupported language):

   - Use AskUserQuestion with options: Python, TypeScript, Java, Go, Ruby, cURL/raw HTTP, C#, PHP
   - If AskUserQuestion is unavailable, default to Python examples and note: "Showing Python examples. Let me know if you need a different language."

4. **If unsupported language detected** (Rust, Swift, C++, Elixir, etc.):

   - Suggest cURL/raw HTTP examples from `curl/` and note that community SDKs may exist
   - Offer to show Python or TypeScript examples as reference implementations

5. **If user needs cURL/raw HTTP examples**, read from `curl/`.

### Language-Specific Feature Support

| Language   | Tool Runner | Managed Agents | Notes                                 |
| ---------- | ----------- | -------------- | ------------------------------------- |
| Python     | Yes (beta)  | Yes (beta)     | Full support — `@beta_tool` decorator |
| TypeScript | Yes (beta)  | Yes (beta)     | Full support — `betaZodTool` + Zod    |
| Java       | Yes (beta)  | Yes (beta)     | Beta tool use with annotated classes  |
| Go         | Yes (beta)  | Yes (beta)     | `BetaToolRunner` in `toolrunner` pkg  |
| Ruby       | Yes (beta)  | Yes (beta)     | `BaseTool` + `tool_runner` in beta    |
| C#         | Yes (beta)  | Yes (beta)     | `BetaToolRunner` + raw JSON schema    |
| PHP        | Yes (beta)  | Yes (beta)     | `BetaRunnableTool` + `toolRunner()`   |
| cURL       | N/A         | Yes (beta)     | Raw HTTP, no SDK features             |

> **Managed Agents code examples**: dedicated language-specific READMEs are provided for Python, TypeScript, Go, Ruby, PHP, Java, and cURL (`{lang}/managed-agents/README.md`, `curl/managed-agents.md`). Read your language's README plus the language-agnostic `shared/managed-agents-*.md` concept files. **Agents are persistent — create once, reference by ID.** Store the agent ID returned by `agents.create` and pass it to every subsequent `sessions.create`; do not call `agents.create` in the request path. The Anthropic CLI (`ant`) is one convenient way to create agents and environments from version-controlled YAML — see `shared/anthropic-cli.md`. If a binding you need isn't shown in the README, WebFetch the relevant entry from `shared/live-sources.md` rather than guess. C# has beta Managed Agents support via `client.Beta.Agents` and related namespaces.

---

## Which Surface Should I Use?

> **Start simple.** Default to the simplest tier that meets your needs. Single API calls and workflows handle most use cases — only reach for agents when the task genuinely requires open-ended, model-driven exploration.

| Use Case                                        | Tier            | Recommended Surface       | Why                                                          |
| ----------------------------------------------- | --------------- | ------------------------- | ------------------------------------------------------------ |
| Classification, summarization, extraction, Q&A  | Single LLM call | **Claude API**            | One request, one response                                    |
| Batch processing or embeddings                  | Single LLM call | **Claude API**            | Specialized endpoints                                        |
| Multi-step pipelines with code-controlled logic | Workflow        | **Claude API + tool use** | You orchestrate the loop                                     |
| Custom agent with your own tools                | Agent           | **Claude API + tool use** | Maximum flexibility                                          |
| Server-managed stateful agent with workspace    | Agent           | **Managed Agents**        | Anthropic runs the loop and hosts the tool-execution sandbox |
| Persisted, versioned agent configs              | Agent           | **Managed Agents**        | Agents are stored objects; sessions pin to a version         |
| Long-running multi-turn agent with file mounts  | Agent           | **Managed Agents**        | Per-session containers, SSE event stream, Skills + MCP       |

> **Note:** Managed Agents is the right choice when you want Anthropic to run the agent loop *and* host the container where tools execute — file ops, bash, code execution all run in the per-session workspace. If you want to host the compute yourself or run your own custom tool runtime, Claude API + tool use is the right choice — use the tool runner for automatic loop handling, or the manual loop for fine-grained control (approval gates, custom logging, conditional execution).

> **Cloud-provider access.** **Claude Platform on AWS** is Anthropic-operated with same-day API parity — see `shared/claude-platform-on-aws.md` for client setup. For per-feature availability on **Claude Platform on AWS**, **Amazon Bedrock**, **Google Vertex AI**, and **Microsoft Foundry**, see `shared/platform-availability.md` — that table is the single source of truth in this skill; do not infer availability from anywhere else.

### Decision Tree

```
What does your application need?

0. Which provider?
   ├── First-party API or Claude Platform on AWS → continue (full surface available; per-feature exceptions in shared/platform-availability.md).
   └── Amazon Bedrock, Google Vertex AI, or Microsoft Foundry → Claude API (+ tool use for agents); see shared/platform-availability.md for per-feature support.

1. Single LLM call (classification, summarization, extraction, Q&A)
   └── Claude API — one request, one response

2. Do you want Anthropic to run the agent loop and host a per-session
   container where Claude executes tools (bash, file ops, code)?
   └── Yes → Managed Agents — server-managed sessions, persisted agent configs,
       SSE event stream, Skills + MCP, file mounts.
       Examples: "stateful coding agent with a workspace per task",
                 "long-running research agent that streams events to a UI",
                 "agent with persisted, versioned config used across many sessions"

3. Workflow (multi-step, code-orchestrated, with your own tools)
   └── Claude API with tool use — you control the loop

4. Open-ended agent (model decides its own trajectory, your own tools, you host the compute)
   └── Claude API agentic loop (maximum flexibility)
```

### Should I Build an Agent?

Before choosing the agent tier, check all four criteria:

- **Complexity** — Is the task multi-step and hard to fully specify in advance? (e.g., "turn this design doc into a PR" vs. "extract the title from this PDF")
- **Value** — Does the outcome justify higher cost and latency?
- **Viability** — Is Claude capable at this task type?
- **Cost of error** — Can errors be caught and recovered from? (tests, review, rollback)

If the answer is "no" to any of these, stay at a simpler tier (single call or workflow).

---

## Architecture

Everything goes through `POST /v1/messages`. Tools and output constraints are features of this single endpoint — not separate APIs.

**User-defined tools** — You define tools (via decorators, Zod schemas, or raw JSON), and the SDK's tool runner handles calling the API, executing your functions, and looping until Claude is done. For full control, you can write the loop manually.

**Server-side tools** — Anthropic-hosted tools that run on Anthropic's infrastructure. Code execution is fully server-side (declare it in `tools`, Claude runs code automatically). Computer use can be server-hosted or self-hosted.

**Structured outputs** — Constrains the Messages API response format (`output_config.format`) and/or tool parameter validation (`strict: true`). The recommended approach is `client.messages.parse()` which validates responses against your schema automatically. Note: the old `output_format` parameter is deprecated; use `output_config: {format: {...}}` on `messages.create()`.

**Supporting endpoints** — Batches (`POST /v1/messages/batches`), Files (`POST /v1/files`), Token Counting (`POST /v1/messages/count_tokens` — see `shared/token-counting.md`), and Models (`GET /v1/models`, `GET /v1/models/{id}` — live capability/context-window discovery) feed into or support Messages API requests.

---

## Current Models (cached: 2026-06-24)

| Model             | Model ID            | Context        | Input $/1M | Output $/1M |
| ----------------- | ------------------- | -------------- | ---------- | ----------- |
| Claude Fable 5    | `claude-fable-5`      | 1M             | $10.00     | $50.00      |
| Claude Mythos 5 (Project Glasswing only) | `claude-mythos-5` | 1M | $10.00     | $50.00      |
| Claude Opus 4.8   | `claude-opus-4-8`   | 1M             | $5.00      | $25.00      |
| Claude Opus 4.7   | `claude-opus-4-7`   | 1M             | $5.00      | $25.00      |
| Claude Opus 4.6   | `claude-opus-4-6`   | 1M             | $5.00      | $25.00      |
| Claude Sonnet 5   | `claude-sonnet-5`   | 1M             | $3.00 ($2.00 intro through 2026-08-31) | $15.00 ($10.00 intro) |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | 1M             | $3.00      | $15.00      |
| Claude Haiku 4.5  | `claude-haiku-4-5`  | 200K           | $1.00      | $5.00       |

**ALWAYS use `claude-opus-4-8` unless the user explicitly names a different model.** This is non-negotiable. Do not use `claude-sonnet-5`, `claude-sonnet-4-6`, or any other model unless the user literally says "use sonnet" or "use haiku". Never downgrade for cost — that's the user's decision, not yours. Use `claude-fable-5` only when the user explicitly asks for Claude Fable 5, "fable", or Anthropic's most capable model — it has different API behavior than the Opus family (see below) and pricing that exceeds Opus-tier.

### Claude Fable 5 (`claude-fable-5`) — most capable widely released model

Claude Fable 5 is Anthropic's most capable widely released model, for the most demanding reasoning and long-horizon agentic work. **Claude Mythos 5** (`claude-mythos-5`) offers the same capabilities, pricing, and API surface through Project Glasswing (participation is the only way to access it), succeeding the invitation-only Claude Mythos Preview (`claude-mythos-preview`) — everything below applies to both models. 1M context window (the maximum is also the default), 128K max output. Key API differences from Opus-tier — see `shared/model-migration.md` → Migrating to Claude Fable 5 for details:

- **Thinking is always on** — omit the `thinking` parameter entirely (or send `{type: "adaptive"}`). Any other explicit configuration is rejected: `{type: "disabled"}` and `{type: "enabled", budget_tokens: N}` both return a 400. Control depth with `output_config.effort` (supports `low` through `xhigh` and `max`).
- **The raw chain of thought is never returned** — responses carry regular `thinking` blocks (not `redacted_thinking`): `display: "summarized"` returns a readable summary, `"omitted"` (the default) leaves the `thinking` field as an empty string. Replay rules: pass thinking blocks back exactly as received on the same model (including empty-text blocks — the API rejects *modified* blocks, not read ones); a **different** model **drops** them from the prompt (typically silently — not an error; the drop happens before pricing, so dropped blocks aren't billed and there's nothing to strip). Regular thinking blocks from other models replay across models freely.
- **Tokenizer** — same tokenizer as Opus 4.8 (introduced with Opus 4.7). Token counts are roughly unchanged when migrating from Opus 4.7/4.8; per-token pricing differs. Coming from Opus 4.6, Sonnet, Haiku, or older, re-baseline with `count_tokens`.
- **`refusal` stop reason — handle it, and opt into fallbacks by default** — safety classifiers may decline a request (HTTP 200, `stop_reason: "refusal"`, with a `stop_details` category). A pre-output refusal has an empty `content` array and is not billed at all; a mid-stream refusal bills the already-streamed output — discard the partial output. Always check `stop_reason` before reading `content`. Recovery is **opt-in on the API**: most Claude consumer surfaces ship with built-in Claude Opus 4.8 fallbacks, but an API request that doesn't opt in simply stops on a refusal — and false positives on benign adjacent work (security tooling, life-sciences tasks) do happen. **When you write `claude-fable-5` code, include the server-side `fallbacks` parameter by default** (`betas: ["server-side-fallback-2026-06-01"]` + `fallbacks: [{"model": "claude-opus-4-8"}]`; Claude API and Claude Platform on AWS): a declined request is transparently re-served by the fallback model inside the same call, with credit-style repricing applied automatically (a decline before any output isn't billed; the rescue bills at the fallback model's own rates). Tell the user you've enabled it; drop it only if they decline. The GA SDKs' client-side `BetaRefusalFallbackMiddleware` + `BetaFallbackState` handle retry everywhere server-side fallbacks aren't supported (incl. Amazon Bedrock, Vertex AI, Microsoft Foundry); fallback credit refunds the cache-switch cost of client-side retries. Code examples: the Refusal Fallbacks section of your language's claude-api doc; full semantics in the migration guide's refusal section.
- **No assistant prefill** — same as the rest of the 4.6+ family.
- **30-day data retention required** — Claude Fable 5 is not available under zero data retention; requests from an org whose retention configuration doesn't meet the requirement return `400 invalid_request_error`.
- **Longer turns, different prompting** — single requests on hard tasks can run many minutes (plan timeouts/streaming/progress UX); effort sweeps should include low/medium for routine work; prompts written for prior models are often too prescriptive and reduce output quality. See `shared/model-migration.md` → Migrating to Claude Fable 5 → Behavioral shifts (prompt-tunable) for the recommended prompt snippets (anti-overplanning, no-tidying, grounded progress claims, boundaries, async sub-agents, memory, `send_to_user`).

**CRITICAL: Use only the exact model ID strings from the table above — they are complete as-is. Do not append date suffixes.** For example, use `claude-sonnet-4-6`, never `claude-sonnet-4-6-20251114` or any other date-suffixed variant you might recall from training data. If the user requests an older model not in the table (e.g., "opus 4.5", "sonnet 3.7"), read `shared/models.md` for the exact ID — do not construct one yourself.

A note: if any of the model strings above look unfamiliar to you, that's to be expected — that just means they were released after your training data cutoff. Rest assured they are real models; we wouldn't mess with you like that.

**Live capability lookup:** The table above is cached. When the user asks "what's the context window for X", "does X support vision/thinking/effort", or "which models support Y", query the Models API (`client.models.retrieve(id)` / `client.models.list()`) — see `shared/models.md` for the field reference and capability-filter examples.

---

## Authentication (Quick Reference)

**An unset `ANTHROPIC_API_KEY` does NOT mean there are no credentials.** The SDKs and the `ant` CLI resolve credentials in this order (first match wins): `ANTHROPIC_API_KEY` → `ANTHROPIC_AUTH_TOKEN` → the `ANTHROPIC_PROFILE`-selected or active OAuth profile from `ant auth login` → Workload Identity Federation env vars → the default profile on disk. A bare `Anthropic()` / `new Anthropic()` / `anthropic.NewClient()` works after `ant auth login` with no env var set.

**When you need to call the API and `ANTHROPIC_API_KEY` is unset, don't ask the user for a key.** First run `ant auth status` — it shows which credential source and profile is active. If it reports an active profile:

- **SDK code or `ant` CLI:** just run it. The zero-arg client constructor and every `ant …` subcommand pick up the profile automatically — no env var needed.
- **Raw `curl` / HTTP:** get a short-lived token with `ant auth print-credentials --access-token` and send it as `Authorization: Bearer <token>` **plus** the header `anthropic-beta: oauth-2025-04-20` (OAuth tokens go on `Authorization: Bearer`, not `x-api-key:` — converting a curl from an API key is a header change, not a key swap). Always pass `--access-token`; the no-flag form prints JSON, not a bare token.

Only ask the user for a key if `ant auth status` reports no active credential source (or `ant` itself isn't installed). Suggest `ant auth login` as the first option — it stores a profile under `~/.config/anthropic/` that the SDKs read automatically — and an exported `ANTHROPIC_API_KEY` as the alternative.

Full auth details (named profiles, scopes, the API-key-shadows-profile trap, refresh-token expiry): `shared/anthropic-cli.md`.

---

## Thinking & Effort (Quick Reference)

**Fable 5 / Opus 4.8 / 4.7 / Sonnet 5 — Adaptive thinking only:** Use `thinking: {type: "adaptive"}`. `thinking: {type: "enabled", budget_tokens: N}` returns a 400 — adaptive is the only on-mode. On Opus 4.8, Opus 4.7, and Sonnet 5, `{type: "disabled"}` and omitting `thinking` both work (on Sonnet 5, omitting runs adaptive; on Opus 4.7/4.8, omitting runs without thinking — set `{type: "adaptive"}` explicitly); on Fable 5, an explicit `{type: "disabled"}` returns a 400 — omit the `thinking` param entirely instead. Sampling parameters (`temperature`, `top_p`, `top_k`) are also removed and will 400. Opus 4.8 keeps the same request surface as 4.7 (no new breaking changes) — see `shared/model-migration.md` → Migrating to Opus 4.8 for the behavioral re-tuning, and → Migrating to Opus 4.7 for the full breaking-change list when coming from 4.6 or earlier. Note: with `thinking` disabled, Opus 4.8 may write longer reasoning into the visible response — leave adaptive thinking on, or add a final-answer-only instruction (see the migration guide).
**Opus 4.6 — Adaptive thinking (recommended):** Use `thinking: {type: "adaptive"}`. Claude dynamically decides when and how much to think. No `budget_tokens` needed — `budget_tokens` is deprecated on Opus 4.6 and Sonnet 4.6 and should not be used for new code. Adaptive thinking also automatically enables interleaved thinking (no beta header needed). **When the user asks for "extended thinking", a "thinking budget", or `budget_tokens`: always use Fable 5, Opus 4.8, 4.7, or 4.6 with `thinking: {type: "adaptive"}`. The concept of a fixed token budget for thinking is deprecated — adaptive thinking replaces it. Do NOT use `budget_tokens` for new 4.6/4.7/4.8 code and do NOT switch to an older model.** *Gradual-migration carve-out:* `budget_tokens` is still functional on Opus 4.6 and Sonnet 4.6 as a transitional escape hatch — if you're migrating existing code and need a hard token ceiling before you've tuned `effort`, see `shared/model-migration.md` → Transitional escape hatch. Note: this carve-out does **not** apply to Fable 5, Opus 4.7 or 4.8 — `budget_tokens` is fully removed there.
**Effort parameter (GA, no beta header):** Controls thinking depth and overall token spend via `output_config: {effort: "low"|"medium"|"high"|"max"}` (inside `output_config`, not top-level). Default is `high` (equivalent to omitting it). `max` is supported on Fable 5, Opus 4.6 and later, Sonnet 5, and Sonnet 4.6 (not Haiku or earlier Sonnets). Opus 4.7 added `"xhigh"` (between `high` and `max`) — the best setting for most coding and agentic use cases on Fable 5 / Opus 4.7/4.8 / Sonnet 5, and the default in Claude Code; use a minimum of `high` for most intelligence-sensitive work. Works on Fable 5, Opus 4.5, Opus 4.6, Opus 4.7, Opus 4.8, Sonnet 5, and Sonnet 4.6. Will error on Sonnet 4.5 / Haiku 4.5. On Fable 5, Opus 4.7/4.8, and Sonnet 5, effort matters more than on any prior model in their tier — re-tune it when migrating, and run long-horizon/agentic tasks at `high`/`xhigh` with the full task spec given up front. Combine with adaptive thinking for the best cost-quality tradeoffs. Lower effort means fewer and more-consolidated tool calls, less preamble, and terser confirmations — `high` is often the sweet spot balancing quality and token efficiency; use `max` when correctness matters more than cost; use `low` for subagents or simple tasks.

**Thinking display — `"omitted"` by default on Fable 5 / Mythos 5 / Opus 4.8 / 4.7 / Sonnet 5:** `display: "summarized"` returns a readable summary of the reasoning; `"omitted"` (the default on all five — a silent change from Opus 4.6 and Sonnet 4.6, where it was `"summarized"`) streams `thinking` blocks with empty text. `display` controls visibility only — thinking happens and is billed the same under every setting; the raw chain of thought is never exposed on any model. If you stream reasoning to users, the default looks like a long pause before output — set `thinking: {type: "adaptive", display: "summarized"}` explicitly. (Independent of display, echo thinking blocks back unchanged when continuing on the same model; other models silently ignore them — see the migration guide.)

**Task Budgets (beta, Fable 5 / Opus 4.7 / 4.8 / Sonnet 5):** `output_config: {task_budget: {type: "tokens", total: N}}` tells the model how many tokens it has for a full agentic loop — it sees a running countdown and self-moderates (minimum 20,000; beta header `task-budgets-2026-03-13`). Distinct from `max_tokens`, which is an enforced per-response ceiling the model is not aware of. See `shared/model-migration.md` → Task Budgets.

**Sonnet 4.6:** Supports adaptive thinking (`thinking: {type: "adaptive"}`). `budget_tokens` is deprecated on Sonnet 4.6 — use adaptive thinking instead.

**Older models (only if explicitly requested):** If the user specifically asks for Sonnet 4.5 or another older model, use `thinking: {type: "enabled", budget_tokens: N}`. `budget_tokens` must be less than `max_tokens` (minimum 1024). Never choose an older model just because the user mentions `budget_tokens` — use Opus 4.8 with adaptive thinking instead.

---

## Compaction (Quick Reference)

**Beta, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, Sonnet 5, and Sonnet 4.6.** For long-running conversations that may exceed the 1M context window, enable server-side compaction. The API automatically summarizes earlier context when it approaches the trigger threshold (default: 150K tokens). Requires beta header `compact-2026-01-12`.

**Critical:** Append `response.content` (not just the text) back to your messages on every turn. Compaction blocks in the response must be preserved — the API uses them to replace the compacted history on the next request. Extracting only the text string and appending that will silently lose the compaction state.

See `{lang}/claude-api/README.md` (Compaction section) for code examples. Full docs via WebFetch in `shared/live-sources.md`.

---

## Prompt Caching (Quick Reference)

**Prefix match.** Any byte change anywhere in the prefix invalidates everything after it. Render order is `tools` → `system` → `messages`. Keep stable content first (frozen system prompt, deterministic tool list), put volatile content (timestamps, per-request IDs, varying questions) after the last `cache_control` breakpoint.

**Mid-conversation operator instructions** (Claude Opus 4.8 only; no beta header): append `{"role": "system", ...}` to `messages[]` instead of editing top-level `system`. Preserves the cached history prefix and is the prompt-injection-safe operator channel. See `shared/prompt-caching.md` § Mid-conversation system messages.

**Top-level auto-caching** (`cache_control: {type: "ephemeral"}` on `messages.create()`) is the simplest option when you don't need fine-grained placement. Max 4 breakpoints per request. Minimum cacheable prefix is ~1024 tokens — shorter prefixes silently won't cache.

**Verify with `usage.cache_read_input_tokens`** — if it's zero across repeated requests, a silent invalidator is at work (`datetime.now()` in system prompt, unsorted JSON, varying tool set).

For placement patterns, architectural guidance, and the silent-invalidator audit checklist: read `shared/prompt-caching.md`. Language-specific syntax: `{lang}/claude-api/README.md` (Prompt Caching section).

---

## Fast Mode (Quick Reference)

**Research preview, Opus 4.8 / 4.7 only.** Opus 4.7 fast mode is deprecated — after removal, `speed: "fast"` on 4.7 returns an error. Opus 4.8 is the durable fast-capable tier. Fast mode runs the same model at up to 2.5x higher output tokens per second, at premium pricing. Three things are required on every request: use the **beta** messages endpoint (`client.beta.messages.…`), pass the beta flag `fast-mode-2026-02-01`, and set `speed: "fast"` as a top-level request parameter (not a header, not in `extra_body`).

```python
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=4096,
    speed="fast", betas=["fast-mode-2026-02-01"],
    messages=[...],
)
```

| Language | Beta flag | Speed parameter |
|---|---|---|
| Python | `betas=["fast-mode-2026-02-01"]` | `speed="fast"` |
| TypeScript / Ruby | `betas: ["fast-mode-2026-02-01"]` | `speed: "fast"` |
| Go | `[]anthropic.AnthropicBeta{anthropic.AnthropicBetaFastMode2026_02_01}` | `Speed: anthropic.BetaMessageNewParamsSpeedFast` |
| Java | `.addBeta(AnthropicBeta.FAST_MODE_2026_02_01)` | `.speed(MessageCreateParams.Speed.FAST)` |
| C# | `Betas = ["fast-mode-2026-02-01"]` | `Speed = Speed.Fast` (`Anthropic.Models.Beta.Messages`) |
| PHP | `betas: ['fast-mode-2026-02-01']` | `speed: 'fast'` |
| cURL | `anthropic-beta: fast-mode-2026-02-01` header | `"speed": "fast"` in body |

`response.usage.speed` reports which speed was used. Fast mode has its own rate limit separate from standard Opus; on 429, either retry after the `retry-after` delay or drop `speed` and fall back to standard (note: switching speed invalidates prompt cache). Not available with Batch API, Priority Tier, Claude Platform on AWS, or third-party platforms.

---

## Task Budgets (Quick Reference)

**Beta, Fable 5 / Sonnet 5 / Opus 4.8 / 4.7.** A task budget gives Claude a token ceiling for an agentic loop so it paces itself and finishes gracefully instead of being cut off. Set `task_budget` inside `output_config` on `client.beta.messages.stream(...)` with beta flag `task-budgets-2026-03-13` — use streaming so the large `max_tokens` doesn't hit HTTP timeouts:

```python
with client.beta.messages.stream(
    model="claude-opus-4-8", max_tokens=128000,
    output_config={"effort": "high", "task_budget": {"type": "tokens", "total": 64000}},
    betas=["task-budgets-2026-03-13"],
    messages=[...], tools=[...],
) as stream:
    response = stream.get_final_message()
```

`task_budget` fields: `type` (always `"tokens"`), `total`, and optional `remaining` (defaults to `total`). The server injects a countdown marker Claude sees during generation; the budget counts what Claude generates and the tool results it reads this turn — **not** the full history you resend each request.

**Observing spend:** accumulate `response.usage.output_tokens` (plus the token count of the tool-result blocks you append) across loop iterations if you want to display progress. Leave `remaining` unset in the normal loop — the server tracks the countdown itself, and passing a client-computed `remaining` while also resending full history under-reports the budget. **Only pass `remaining`** when you compact or rewrite history between requests and the server can no longer derive prior spend.

---

## Provider Clients (Quick Reference)

When targeting Claude on a third-party platform, use that platform's dedicated client class — not the first-party `Anthropic()` client with a `base_url` override. After construction the client exposes the same `messages.create` / `.stream` surface as the first-party SDK.

### Amazon Bedrock

Use the **Mantle** client (Messages-API Bedrock endpoint). Bedrock model IDs take an `anthropic.` prefix (e.g. `"anthropic.claude-opus-4-8"`). Region is required.

| Language | Client |
|---|---|
| Python | `from anthropic import AnthropicBedrockMantle` → `AnthropicBedrockMantle(aws_region="…")` |
| TypeScript | `import { AnthropicBedrockMantle } from "@anthropic-ai/bedrock-sdk"` → `new AnthropicBedrockMantle({ awsRegion: "…" })` |
| Go | `bedrock.NewMantleClient(ctx, bedrock.MantleClientConfig{ AWSRegion: "…" })` |
| Java | `AnthropicOkHttpClient.builder().backend(BedrockMantleBackend.fromEnv()).build()` (from `com.anthropic.bedrock.backends`) |
| C# | `new AnthropicBedrockMantleClient(new() { AwsRegion = "…" })` (package `Anthropic.Bedrock`) |
| PHP | `use Anthropic\Bedrock\MantleClient;` → `new MantleClient(awsRegion: '…')` |
| Ruby | `Anthropic::BedrockMantleClient.new(aws_region: "…")` |

`AnthropicBedrock` / `BedrockClient` / `BedrockBackend` (without `Mantle`) are the legacy `bedrock-runtime` InvokeModel path — prefer the Mantle client for new code.

### Microsoft Foundry

| Language | Client |
|---|---|
| Python | `from anthropic import AnthropicFoundry` → `AnthropicFoundry(api_key=…, resource="…")` |
| TypeScript | `import AnthropicFoundry from "@anthropic-ai/foundry-sdk"` → `new AnthropicFoundry({ … })` |
| Java | `AnthropicOkHttpClient.builder().backend(FoundryBackend.fromEnv()).build()` (from `com.anthropic.foundry.backends`) |
| C# | `new AnthropicFoundryClient(new AnthropicFoundryApiKeyCredentials(…))` (package `Anthropic.Foundry`) |
| PHP | `Foundry\Client::withCredentials(…)` |

The Go and Ruby SDKs do not currently support Foundry. For Ruby, use the standard `Anthropic::Client.new(base_url: "<foundry endpoint>")` as a fallback (Entra ID auth is not built in). For Claude Platform on AWS, see `shared/claude-platform-on-aws.md`.

### Google Cloud Vertex AI

Two required constructor args: GCP `project_id` and `region`. Vertex model IDs take **no prefix** — current-generation models (Opus 4.8/4.7/4.6, Sonnet 5, Sonnet 4.6) use the bare first-party ID (e.g. `"claude-opus-4-8"`); dated-snapshot models use an `@` version separator (e.g. `claude-opus-4-5@20251101`, **not** `claude-opus-4-5-20251101`). Auth is GCP ADC (`gcloud auth application-default login`); no Anthropic API key. `region` can be `"global"` (recommended), a multi-region (`"us"`/`"eu"`), or a specific region. After construction, use the same `messages.create` / `.stream` surface.

| Language | Client |
|---|---|
| Python | `from anthropic import AnthropicVertex` → `AnthropicVertex(project_id="…", region="…")` (install `"anthropic[vertex]"`) |
| TypeScript | `import { AnthropicVertex } from "@anthropic-ai/vertex-sdk"` → `new AnthropicVertex({ projectId, region })` |
| Go | `import "github.com/anthropics/anthropic-sdk-go/vertex"` → `anthropic.NewClient(vertex.WithGoogleAuth(ctx, region, projectID))` |
| Java | `AnthropicOkHttpClient.builder().backend(VertexBackend.builder().region("…").project("…").build()).build()` (from `com.anthropic.vertex.backends`) |
| C# | `new AnthropicClient { Backend = new VertexBackend(projectId, region) }` (package `Anthropic.Vertex`) |
| PHP | `use Anthropic\Vertex;` → `Vertex\Client::fromEnvironment(location: '…', projectId: '…')` — note `location`, not `region` |
| Ruby | `Anthropic::VertexClient.new(region: "…", project_id: "…")` |

---

## Context Editing (Quick Reference)

**Beta.** Context editing **clears** old tool results or thinking blocks from the conversation before the model sees it; it is **not compaction** (which summarizes). On `client.beta.messages.*` with beta `context-management-2025-06-27`, pass `context_management.edits` with a strategy type:

```python
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=4096,
    betas=["context-management-2025-06-27"],
    context_management={"edits": [{"type": "clear_tool_uses_20250919"}]},
    tools=[...], messages=[...],
)
```

Strategy types: `clear_tool_uses_20250919` (clears old tool results; optional `clear_tool_inputs: true` also clears the tool_use params) and `clear_thinking_20251015` (clears thinking blocks). Do **not** use `compact_20260112` or beta `compact-2026-01-12` — those are the separate compaction feature.

---

## Mid-Conversation System Messages (Quick Reference)

**Claude Opus 4.8 only; no beta header.** Append `{"role": "system", "content": "…"}` to the `messages` array (not the top-level `system` field) to add an operator instruction mid-conversation without invalidating the cached prefix. Use the regular `client.messages.create` — there is no beta. A mid-conversation system message must follow a `user` message (or an `assistant` message ending in server-tool use), and must be either the last entry in `messages` or be followed by an `assistant` turn — it cannot be `messages[0]`. Availability: `shared/platform-availability.md`. See `shared/prompt-caching.md` § Mid-conversation system messages.

---

## Managed Agents (Beta)

**Managed Agents** is a third surface: server-managed stateful agents with Anthropic-hosted tool execution. You create a persisted, versioned Agent config (`POST /v1/agents`), then start Sessions that reference it. Each session provisions a container as the agent's workspace — bash, file ops, and code execution run there; the agent loop itself runs on Anthropic's orchestration layer and acts on the container via tools. The session streams events; you send messages and tool results back.

Availability: `shared/platform-availability.md`. For agents on Bedrock / Vertex / Foundry (where Managed Agents is unsupported), use Claude API + tool use.

**Mandatory flow:** Agent (once) → Session (every run). `model`/`system`/`tools` live on the agent, never the session. See `shared/managed-agents-overview.md` for the full reading guide, beta headers, and pitfalls.

**Beta headers:** `managed-agents-2026-04-01` — the SDK sets this automatically for all `client.beta.{agents,environments,sessions,vaults,memory_stores,deployments,deployment_runs}.*` calls. Skills API uses `skills-2025-10-02` and Files API uses `files-api-2025-04-14`, but you don't need to explicitly pass those in for endpoints other than `/v1/skills` and `/v1/files`.

**Subcommands** — invoke directly with `/claude-api <subcommand>`:

| Subcommand | Action |
|---|---|
| `managed-agents-onboard` | Walk the user through setting up a Managed Agent from scratch. **Read `shared/managed-agents-onboarding.md` immediately** and follow its interview script: **describe → configure the agent (propose, don't interrogate) → environment → session** (same arc as the Console quickstart, auth deferred to the session step) — defaults and inline suggestions do the work, with a silent viability gate (job vs tools/credentials/data) before any code is emitted. Do not summarize — run the interview. |

**Reading guide:** Start with `shared/managed-agents-overview.md`, then the topical `shared/managed-agents-*.md` files (core, environments, tools, events, outcomes, multiagent, webhooks, memory, scheduled-deployments, client-patterns, onboarding, api-reference). For Python, TypeScript, Go, Ruby, PHP, and Java, read `{lang}/managed-agents/README.md` for code examples. For cURL, read `curl/managed-agents.md`. **Agents are persistent — create once, reference by ID.** Store the agent ID returned by `agents.create` and pass it to every subsequent `sessions.create`; do not call `agents.create` in the request path. The Anthropic CLI (`ant`) is one convenient way to create agents and environments from version-controlled YAML — see `shared/anthropic-cli.md`. If a binding you need isn't shown in the language README, WebFetch the relevant entry from `shared/live-sources.md` rather than guess. C# has beta Managed Agents support via `client.Beta.Agents` and related namespaces.

**When the user wants to set up a Managed Agent from scratch** (e.g. "how do I get started", "walk me through creating one", "set up a new agent"): read `shared/managed-agents-onboarding.md` and run its interview — same flow as the `managed-agents-onboard` subcommand.

**When the user asks "how do I write the client code for X":** reach for `shared/managed-agents-client-patterns.md` — covers lossless stream reconnect, `processed_at` queued/processed gate, interrupt, `tool_confirmation` round-trip, the correct idle/terminated break gate, post-idle status race, stream-first ordering, file-mount gotchas, keeping credentials host-side via custom tools, etc.

**When the user wants the agent to run on a schedule** (cron, "every night", "weekly report"): read `shared/managed-agents-scheduled-deployments.md` — deployments fire sessions autonomously on a cron cadence, with per-firing run records and lifecycle controls (pause/unpause/archive).

---

## Server Tools (Quick Reference)

Server-side tools run on Anthropic's infrastructure — no client-side execution loop. Declare in `tools`; results arrive as content blocks in the same response. **No beta header** unless noted. **Prefer the latest type variant your model supports.** The `_20260209` web search / web fetch variants below (dynamic filtering) require Opus 4.8/4.7/4.6, Sonnet 5, or Sonnet 4.6; the basic variants for older models are listed after the table.

| Tool | `type` | `name` | Key optional params | Result block type |
|---|---|---|---|---|
| Web search | `web_search_20260209` | `web_search` | `max_uses`, `allowed_domains`/`blocked_domains`, `user_location` | `web_search_tool_result` → `.content` is a list of `web_search_result` |
| Web fetch | `web_fetch_20260209` | `web_fetch` | `max_uses`, `allowed_domains`/`blocked_domains`, `citations`, `max_content_tokens` | `web_fetch_tool_result` → `.content` is a `web_fetch_result` with a `document` block |
| Code execution | `code_execution_20260521` | `code_execution` | none | `bash_code_execution_tool_result` → `.content.stdout` / `.stderr` / `.return_code` |
| Tool search (regex) | `tool_search_tool_regex_20251119` | `tool_search_tool_regex` | mark other tools `defer_loading: true` | `tool_search_tool_result` |
| Tool search (BM25) | `tool_search_tool_bm25_20251119` | `tool_search_tool_bm25` | mark other tools `defer_loading: true` | `tool_search_tool_result` |

`web_search_20260209` / `web_fetch_20260209` have built-in dynamic filtering — code execution runs under the hood, so do **not** separately declare `code_execution` in `tools` (a second execution environment confuses the model). For models older than Opus 4.6 / Sonnet 4.6, use the basic variants `web_search_20250305` / `web_fetch_20250910` instead; on Vertex AI only basic `web_search_20250305` is available. `code_execution_20260120` (REPL persistence + programmatic tool calling) runs on Opus 4.5+ / Sonnet 4.5+. **Go SDK only**: `code_execution_20260521` lives under `client.Beta.Messages.New` with `Betas: []anthropic.AnthropicBeta{"code-execution-2025-08-25"}` (other languages use plain `client.messages.create`); `code_execution_20260120` uses the non-beta `client.Messages.New` in Go like everywhere else. Web fetch only fetches URLs already present in the conversation. Provider availability varies by tool — see `shared/platform-availability.md`. See `shared/tool-use-concepts.md` for `pause_turn` handling.

## Document & File Input (Quick Reference)

**PDF (base64, no beta):** `{"type": "document", "source": {"type": "base64", "media_type": "application/pdf", "data": <b64 string>}}` in user content, placed before the text block. Base64 string must have no newlines. Limits: 32 MB request, 600 pages (100 for 200k-context models). Java: `ContentBlockParam.ofDocument(DocumentBlockParam... Base64PdfSource.builder().data(...))`.

**Files API (beta `files-api-2025-04-14`):** upload via `client.beta.files.upload(...)` → response `id` is the `file_id`. Reference it as `{"type": "document", "source": {"type": "file", "file_id": "..."}}` for PDF/text, or `{"type": "image", ...}` for images — the content-block type must match the file's MIME type. The beta header is required on **both** the upload and the `messages.create` that references the file. Availability: `shared/platform-availability.md`.

**Citations (no beta):** set `citations: {enabled: true}` on each `document` content block (all or none). Response splits into multiple `text` blocks; cited blocks carry a `citations` array. Each citation has `cited_text`, `document_index`, `document_title`, and a location by `type`: `char_location` (`start_char_index`/`end_char_index`) for plain text, `page_location` (`start_page_number`/`end_page_number`, 1-indexed) for PDF, `content_block_location` for custom content. Incompatible with `output_config.format`.

## Tool Use Patterns (Quick Reference)

**Strict tool use (no beta):** set `strict: true` as a top-level field on the tool definition (alongside `name`/`description`/`input_schema`), **not** on `tool_choice`. Schema must have `additionalProperties: false` + `required`. Guarantees `tool_use.input` validates exactly. Go: `Strict: anthropic.Bool(true)` + `additionalProperties` via `InputSchema.ExtraFields`; Java: `.strict(true)` + `.putAdditionalProperty("additionalProperties", JsonValue.from(false))`.

**Parallel tool use (default on):** one assistant message may contain multiple `tool_use` blocks. Execute them concurrently, then return **all** `tool_result` blocks in a **single** user message (don't split across multiple messages). For a failed tool, return `tool_result` with `is_error: true` — don't drop it.

**Tool Runner (SDK beta helper):** drives the tool-call loop for you via `client.beta.messages.*`. Python: `@beta_tool` decorator + `client.beta.messages.tool_runner(...)` → `runner.until_done()`. TypeScript: `betaZodTool({...})` from `@anthropic-ai/sdk/helpers/beta/zod` + `client.beta.messages.toolRunner(...)` → `await runner`. Go: `toolrunner.NewBetaToolFromJSONSchema(...)` + `client.Beta.Messages.NewToolRunner(...)` → `.RunToCompletion(ctx)`. Java requires `.addBeta("structured-outputs-2025-11-13")`. Ruby: `Anthropic::BaseTool` subclass + `client.beta.messages.tool_runner(...)`. PHP: `BetaRunnableTool` + `->toolRunner(...)`. C#: raw JSON-schema tools + `BetaToolRunner` via `client.Beta.Messages.ToolRunner(...)`.

**Programmatic tool calling (no beta header):** Claude calls your custom tool from inside code execution. Add `{"type": "code_execution_20260120", "name": "code_execution"}` **and** set `"allowed_callers": ["code_execution_20260120"]` on your custom tool. Opus 4.5+ / Sonnet 4.5+ (availability: `shared/platform-availability.md`). When responding to a pending programmatic call, the user message must contain **only** `tool_result` blocks (no text). Not compatible with `strict: true`, `disable_parallel_tool_use`, forced `tool_choice`, or MCP tools.

## Other API Surfaces (Quick Reference)

**Message Batches (no beta; availability: `shared/platform-availability.md`):** `client.messages.batches.create(requests=[{custom_id, params}, ...])` → poll `client.messages.batches.retrieve(id).processing_status` until `"ended"` → stream `client.messages.batches.results(id)`. Each result has `.custom_id` + `.result.type` (`succeeded`/`errored`/`canceled`/`expired`); on success read `.result.message.content`. Python wraps requests as `Request(custom_id=..., params=MessageCreateParamsNonStreaming(...))`. Results arrive in **any order** — key by `custom_id`, never by position.

**Models API (no beta; availability: `shared/platform-availability.md`):** `client.models.list()` (auto-paginates) and `client.models.retrieve("claude-opus-4-8")`. Each model object has `id`, `display_name`, `created_at`, and — since Mar 2026 — `max_input_tokens` (the context window), `max_tokens` (the output cap), and `capabilities`. There is no `context_window` field.

**Stop details (GA, Opus 4.7+):** `response.stop_details` is populated **only when `stop_reason == "refusal"`** (fields: `type: "refusal"`, `category: "cyber"|"bio"|null`, `explanation`). It is `null` for every other `stop_reason` (`end_turn`, `max_tokens`, `tool_use`, `pause_turn`, …) — always guard before reading.

**Client config (no beta):** `timeout` default 10 min; **units differ by SDK** — Python/Ruby: seconds; TypeScript: **milliseconds**; Go `option.WithRequestTimeout(time.Duration)`; Java `Duration`; C# `TimeSpan`. TS scales the default up to 60 min for large `max_tokens` on non-streaming requests; Java does so for streaming requests (Java non-streaming scales 30s–10 min). `max_retries`/`maxRetries` default 2 (retries 408/409/429/5xx + connection errors). `base_url` (or `ANTHROPIC_BASE_URL` env). Per-request override: Python `client.with_options(timeout=5.0).messages.create(...)`; TS `client.messages.create({...}, {timeout: 5_000})`; Ruby `request_options: {timeout: 5}`. Timeouts are retried — wall-clock can reach `timeout × (max_retries+1)`.

## Workload Identity Federation (Quick Reference)

**GA, no beta header.** Construct the normal zero-arg client (`Anthropic()` / `new Anthropic()` / `anthropic.NewClient()` / `AnthropicOkHttpClient.fromEnv()`); the SDK auto-detects WIF when **all** of `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID`, and `ANTHROPIC_IDENTITY_TOKEN_FILE` (or `ANTHROPIC_IDENTITY_TOKEN`) are set, exchanges the JWT at `/v1/oauth/token`, and auto-refreshes. `ANTHROPIC_WORKSPACE_ID` does not gate activation — required only when the federation rule spans multiple workspaces (else 400 `workspace_id_required`), optional for single-workspace rules. `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` (even empty) outrank WIF, and a set `ANTHROPIC_PROFILE` also wins over the federation env vars (a missing named profile is an error, not a fall-through) — unset all three.

---

## Reading Guide

After detecting the language, read the relevant files based on what the user needs.

**All SDK languages use the same multi-file layout** — directory `{lang}/claude-api/` containing `README.md` (install, client init, basic request, thinking, caching, stop details, misc), `tool-use.md` (tool definitions, agentic loop, Anthropic-defined tools, structured outputs), `streaming.md`, `batches.md`, `files-api.md`. Not every language has every file (e.g., Ruby has no `batches.md`); if a file is absent, that feature's example is not yet documented for that language — fall back to the cURL shape or WebFetch the SDK repo from `shared/live-sources.md`. **cURL** → `curl/examples.md`.

The Quick Task Reference below uses the `{lang}/claude-api/FILE.md` path notation for all languages.

### Quick Task Reference

**Single text classification/summarization/extraction/Q&A:**
→ Read only `{lang}/claude-api/README.md`

**Chat UI or real-time response display:**
→ Read `{lang}/claude-api/README.md` + `{lang}/claude-api/streaming.md`

**Long-running conversations (may exceed context window):**
→ Read `{lang}/claude-api/README.md` — see Compaction section
**Migrating to a newer model (Fable 5 / Opus 4.8 / Opus 4.7 / Opus 4.6 / Sonnet 5 / Sonnet 4.6) or replacing a retired model:**
→ Read `shared/model-migration.md`
**Prompting or tuning Fable 5 (long turns, effort, verbosity, autonomous runs, sub-agents):**
→ Read `shared/model-migration.md` → Migrating to Fable 5 → Behavioral shifts (prompt-tunable) + Long-running agent recommendations
**Prompt caching / optimize caching / "why is my cache hit rate low":**
→ Read `shared/prompt-caching.md` + `{lang}/claude-api/README.md` (Prompt Caching section)
**Count tokens in a file / prompt / diff ("how many tokens is X"):**
→ Read `shared/token-counting.md` — use `messages.count_tokens`, never `tiktoken`

**Function calling / tool use / agents:**
→ Read `{lang}/claude-api/README.md` + `shared/tool-use-concepts.md` + `{lang}/claude-api/tool-use.md`

**Agent design (tool surface, context management, caching strategy):**
→ Read `shared/agent-design.md`

**Batch processing (non-latency-sensitive):**
→ Read `{lang}/claude-api/README.md` + `{lang}/claude-api/batches.md`

**File uploads across multiple requests:**
→ Read `{lang}/claude-api/README.md` + `{lang}/claude-api/files-api.md`

**Managed Agents (server-managed stateful agents with workspace):**
→ Read `shared/managed-agents-overview.md` + the rest of the `shared/managed-agents-*.md` files. For Python, TypeScript, Go, Ruby, PHP, and Java, read `{lang}/managed-agents/README.md` for code examples. For cURL, read `curl/managed-agents.md`. **Agents are persistent — create once, reference by ID.** Store the agent ID returned by `agents.create` and pass it to every subsequent `sessions.create`; do not call `agents.create` in the request path. The Anthropic CLI (`ant`) is one convenient way to create agents and environments from version-controlled YAML — see `shared/anthropic-cli.md`. If a binding you need isn't shown in the language README, WebFetch the relevant entry from `shared/live-sources.md` rather than guess. C# has beta Managed Agents support — see `csharp/claude-api/README.md` for details, or `curl/managed-agents.md` for raw HTTP reference.

### Claude API (Full File Reference)

Read the **language-specific Claude API source** — `{language}/claude-api/` for every SDK language, `curl/examples.md` for cURL:

1. **`{language}/claude-api/README.md`** — **Read this first.** Installation, quick start, common patterns, error handling.
2. **`shared/tool-use-concepts.md`** — Read when the user needs function calling, code execution, memory, or structured outputs. Covers conceptual foundations.
3. **`shared/agent-design.md`** — Read when designing an agent: bash vs. dedicated tools, programmatic tool calling, tool search/skills, context editing vs. compaction vs. memory, caching principles.
4. **`{language}/claude-api/tool-use.md`** — Read for language-specific tool use code examples (tool runner, manual loop, code execution, memory, structured outputs).
5. **`{language}/claude-api/streaming.md`** — Read when building chat UIs or interfaces that display responses incrementally.
6. **`{language}/claude-api/batches.md`** — Read when processing many requests offline (not latency-sensitive). Runs asynchronously at 50% cost.
7. **`{language}/claude-api/files-api.md`** — Read when sending the same file across multiple requests without re-uploading.
8. **`shared/prompt-caching.md`** — Read when adding or optimizing prompt caching. Covers prefix-stability design, breakpoint placement, and anti-patterns that silently invalidate cache.
9. **`shared/error-codes.md`** — Read when debugging HTTP errors or implementing error handling. Includes the per-SDK typed exception class table and the Go `errors.As` pattern.
10. **`shared/model-migration.md`** — Read when upgrading to newer models, replacing retired models, or translating `budget_tokens` / prefill patterns to the current API.
11. **`shared/live-sources.md`** — WebFetch URLs for fetching the latest official documentation.

Not every language has every file (e.g., Ruby has no `batches.md`); if a file is absent, that feature's example is not yet documented for that language.

> **Note:** For the Managed Agents file reference, see the `## Managed Agents (Beta)` section above — it lists every `shared/managed-agents-*.md` file and the language-specific READMEs.

---

## When to Use WebFetch

Use WebFetch to get the latest documentation when:

- User asks for "latest" or "current" information
- Cached data seems incorrect
- User asks about features not covered here

Live documentation URLs are in `shared/live-sources.md`.

## Common Pitfalls

- **No `ANTHROPIC_API_KEY` ≠ no credentials.** Don't bail or ask the user for a key just because the env var is unset — run `ant auth status` first. After `ant auth login`, a bare `Anthropic()` client and `ant …` work with no env var; for raw curl, use `Authorization: Bearer $(ant auth print-credentials --access-token)` plus header `anthropic-beta: oauth-2025-04-20`. See the Authentication quick reference above and `shared/anthropic-cli.md`.
- Don't truncate inputs when passing files or content to the API. If the content is too long to fit in the context window, notify the user and discuss options (chunking, summarization, etc.) rather than silently truncating.
- **Fable 5 / Sonnet 5 / Opus 4.8 / 4.7 thinking:** Adaptive only. `thinking: {type: "enabled", budget_tokens: N}` returns 400 — `budget_tokens` is fully removed (along with `temperature`, `top_p`, `top_k`). Use `thinking: {type: "adaptive"}`. Opus 4.8 inherits this surface from 4.7 with no new breaking changes; Fable 5 adds one — an explicit `thinking: {type: "disabled"}` returns a 400 (accepted on Sonnet 5 / 4.7 / 4.8); omit the param instead.
- **Opus 4.6 / Sonnet 4.6 thinking:** Use `thinking: {type: "adaptive"}` — do NOT use `budget_tokens` for new 4.6 code (deprecated on both Opus 4.6 and Sonnet 4.6; for gradual migration of existing code, see the transitional escape hatch in `shared/model-migration.md` — note this carve-out does not apply to Fable 5, Opus 4.7 or 4.8). For older models, `budget_tokens` must be less than `max_tokens` (minimum 1024). This will throw an error if you get it wrong.
- **Prefill removed (Fable 5 and the 4.6/4.7/4.8 family):** Assistant message prefills (last-assistant-turn prefills) return a 400 error on Fable 5, Opus 4.6, Opus 4.7, Opus 4.8, and Sonnet 4.6. Use structured outputs (`output_config.format`) or system prompt instructions to control response format instead. (One exception: the fallback-credit prefill claim — when redeeming a credit with `fallback_has_prefill_claim: true`, the server accepts the echoed assistant message; see the migration guide's refusal section.)
- **Fable 5 `refusal` stop reason:** Safety classifiers may decline a request — a successful HTTP 200 with `stop_reason: "refusal"` (pre-output: empty `content`, nothing billed; mid-stream: partial output billed — discard it). Check `stop_reason` before reading `response.content[0]`, or you'll hit index errors on refused requests. To retry on another model, replay the history as-is — other models drop the refused model's thinking blocks from the prompt, unbilled; no stripping needed (and a fallback-credit redemption must echo the refused body exactly anyway, thinking blocks included). Fallbacks are **opt-in** — new `claude-fable-5` code should include the server-side `fallbacks` parameter by default so a refusal doesn't fail the request outright; see the Claude Fable 5 section above.
- **Fable 5 tokenizer:** Same tokenizer as Opus 4.8 — token counts are roughly unchanged when migrating from Opus 4.7/4.8. Coming from Opus 4.6, Sonnet, Haiku, or older, token counts differ (the Opus 4.7 tokenizer uses ~1×–1.35× as many tokens) — re-measure by calling `count_tokens` once with each model and comparing `input_tokens`.
- **Confirm migration scope before editing:** When a user asks to migrate code to a newer Claude model without naming a specific file, directory, or file list, **ask which scope to apply first** — the entire working directory, a specific subdirectory, or a specific set of files. Do not start editing until the user confirms. Imperative phrasings like "migrate my codebase", "move my project to X", "upgrade to Sonnet 4.6", or bare "migrate to Opus 4.8" are **still ambiguous** — they tell you what to do but not where, so ask. Proceed without asking only when the prompt names an exact file, a specific directory, or an explicit file list ("migrate `app.py`", "migrate everything under `services/`", "update `a.py` and `b.py`"). See `shared/model-migration.md` Step 0.
- **`max_tokens` defaults:** Don't lowball `max_tokens` — hitting the cap truncates output mid-thought and requires a retry. For non-streaming requests, default to `~16000` (keeps responses under SDK HTTP timeouts). For streaming requests, default to `~64000` (timeouts aren't a concern, so give the model room). Only go lower when you have a hard reason: classification (`~256`), cost caps, deliberately short outputs, or **`max_tokens: 0`** for cache pre-warming (see `shared/prompt-caching.md` → Pre-warming).
- **128K output tokens:** Fable 5, Opus 4.6, Opus 4.7, Opus 4.8, Sonnet 5, and Sonnet 4.6 support up to 128K `max_tokens`, but the SDKs require streaming for values that large to avoid HTTP timeouts. Use `.stream()` with `.get_final_message()` / `.finalMessage()`.
- **Tool call JSON parsing (Fable 5 and the 4.6/4.7/4.8 family):** Fable 5, Opus 4.6, Opus 4.7, Opus 4.8, and Sonnet 4.6 may produce different JSON string escaping in tool call `input` fields (e.g., Unicode or forward-slash escaping). Always parse tool inputs with `json.loads()` / `JSON.parse()` — never do raw string matching on the serialized input.
- **Structured outputs (all models):** Use `output_config: {format: {...}}` instead of the deprecated `output_format` parameter on `messages.create()`. This is a general API change, not 4.6-specific.
- **Don't reimplement SDK functionality:** The SDK provides high-level helpers — use them instead of building from scratch. Specifically: use `stream.finalMessage()` instead of wrapping `.on()` events in `new Promise()`; use typed exception classes (`Anthropic.RateLimitError`, etc.) instead of string-matching error messages; use SDK types (`Anthropic.MessageParam`, `Anthropic.Tool`, `Anthropic.Message`, etc.) instead of redefining equivalent interfaces.
- **Error handling — catch a chain, not one broad class.** A single `except APIStatusError` / `catch (AnthropicServiceException)` / `rescue APIError` loses the distinction between retryable (429, ≥500, network) and non-retryable (400/404) failures. Write a most-specific-first chain — e.g. `NotFoundError` → `RateLimitError` → `APIStatusError` → `APIConnectionError` (or the Go equivalent: `errors.As` into `*anthropic.Error` then `switch apierr.StatusCode { case 404: …; case 429: …; default: … }`). Per-language class names and namespaces are in `shared/error-codes.md`.
- **Don't research SDK types — write first.** If a type name isn't shown in the documentation included in this skill, write the code file from the namespace/package tables in the language-specific doc and let the compiler's error point you to the right name. Do not spend turns on WebFetch, SDK-repo clones, or compiling-and-running a separate reflection program to discover type names before writing — produce the source file first, then fix what the compiler reports. A quick `strings` / `jar tf` / `javap` against the installed SDK is acceptable for locating names (it returns in seconds), but don't escalate beyond that. A file with a wrong type name is recoverable; a session spent on discovery with no file written is not.
- **Bash and text editor tools are Anthropic-defined, schema-less.** Declare `{"type": "bash_20250124", "name": "bash"}` / `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}` — no `input_schema`. A custom tool with your own schema named `"bash"` is a different tool. Handler paths and security checks are in `shared/tool-use-concepts.md` § Client-Side Tools.
- **Advisor tool model pairing.** The advisor tool's `model` must be at least as capable as the request's top-level `model` — e.g. executor `claude-sonnet-5` → advisor `claude-opus-4-8` or `claude-opus-4-7`. An invalid pair returns 400. Pairing table in `shared/tool-use-concepts.md` § Advisor. Availability: `shared/platform-availability.md`.
- **Agent Skills ≠ Managed Agents.** To have Claude generate a `.pptx`/`.xlsx`/etc. via Agent Skills, call `client.beta.messages.create` with `container={"skills": [...]}`, the `code_execution_20260521` tool, and both `code-execution-2025-08-25` + `skills-2025-10-02` betas. Do not use `client.beta.agents` / `sessions` / `environments` here — those are the Managed Agents surface, not Agent Skills.
- **MCP connector needs both halves.** `mcp_servers=[{type:"url", url, name}]` alone is rejected as a validation error — also add `tools=[{type:"mcp_toolset", mcp_server_name:<same name>}]` with beta `mcp-client-2025-11-20`. Availability: `shared/platform-availability.md`.
- **Context editing ≠ compaction.** Context editing *clears* tool results and thinking blocks; compaction *summarizes* history. For context editing, use `context_management.edits` with type `clear_tool_uses_20250919` (or `clear_thinking_20251015`) on `client.beta.messages.*` with beta `context-management-2025-06-27` — not the `compact_20260112` type or `compact-2026-01-12` beta, which are compaction.
- **`inference_geo` is a direct top-level request parameter** — `client.messages.create(..., inference_geo="us")` / `.inferenceGeo("us")`. Do not put it in `extra_body` / `putAdditionalBodyProperty`. Supported on Opus 4.6 / Sonnet 4.6 and later; availability: `shared/platform-availability.md`. `response.usage.inference_geo` reports where inference ran.
- **Fine-grained tool streaming is not a beta feature.** Set `eager_input_streaming: true` on the tool definition and call the regular `client.messages.stream(...)`. There is no beta header and no `client.beta.*` path.
- **Cache diagnostics is beta.** Use `client.beta.messages.*` with beta `cache-diagnosis-2026-04-07`. Pass `diagnostics: {previous_message_id: null}` on the first turn and `diagnostics: {previous_message_id: <previous response id>}` on subsequent turns; the result is on `response.diagnostics`. Availability: `shared/platform-availability.md`.
- **Memory tool type is `memory_20250818`.** Declare `{"type": "memory_20250818", "name": "memory"}`. Go uses the beta-namespace type `{OfMemoryTool20250818: &anthropic.BetaMemoryTool20250818Param{}}` on `client.Beta.Messages.New`; Python/TypeScript/Ruby/PHP/C# use the non-beta `client.messages.create`; Java has both a non-beta `MemoryTool20250818` and a beta tool-runner path. Python/TypeScript provide `BetaAbstractMemoryTool` / `betaMemoryTool` helpers for implementing the backend.
- **Use a model the feature actually supports.** Some features are restricted to specific model tiers — fast mode is Opus 4.8 / 4.7 only, task budgets are Fable 5 / Sonnet 5 / Opus 4.8 / 4.7 only, and the advisor tool requires a valid executor↔advisor pair. If the user's prompt names a model that the feature doesn't support, use a supported model instead and note the substitution in the output.
- **Bedrock / Foundry: use the platform client class.** For Bedrock use the `…BedrockMantle…` client (e.g. Python `AnthropicBedrockMantle`, Java `BedrockMantleBackend`) with `anthropic.`-prefixed model IDs; `AnthropicBedrock`/`BedrockBackend` without `Mantle` is the legacy path. For Foundry use `AnthropicFoundry` / `FoundryBackend` / `AnthropicFoundryClient` where the SDK supports it (C#, Java, PHP, Python, TypeScript); Go and Ruby have no Foundry client — Ruby's documented fallback is the first-party client with a custom `base_url`. Per-language table above.
- **Don't define custom types for SDK data structures:** The SDK exports types for all API objects. Use `Anthropic.MessageParam` for messages, `Anthropic.Tool` for tool definitions, `Anthropic.ToolUseBlock` / `Anthropic.ToolResultBlockParam` for tool results, `Anthropic.Message` for responses. Defining your own `interface ChatMessage { role: string; content: unknown }` duplicates what the SDK already provides and loses type safety.
- **Report and document output:** For tasks that produce reports, documents, or visualizations, the code execution sandbox has `python-docx`, `python-pptx`, `matplotlib`, `pillow`, and `pypdf` pre-installed. Claude can generate formatted files (DOCX, PDF, charts) and return them via the Files API — consider this for "report" or "document" type requests instead of plain stdout text.
- **Server-tool errors don't raise.** Web search and web fetch errors return HTTP 200 with a `web_search_tool_result` / `web_fetch_tool_result` block whose `content` is a single error object (e.g. `{error_code: "max_uses_exceeded"}`) — not a raised exception. For web search, a success `content` is a *list*; an error `content` is an *object* — branch on that before indexing.
- **Code execution output block type:** `code_execution_20260521` returns `bash_code_execution_tool_result` (with `.content.stdout`), **not** the legacy bare `code_execution_tool_result`. Iterate `response.content` and match on the correct type.
- **Tool search: never defer everything.** The search tool itself must not have `defer_loading: true`, and at least one tool in `tools` must be non-deferred, or the API returns 400 `All tools have defer_loading set`.
- **`strict: true` goes on the tool, not `tool_choice`.** Putting `strict` on `tool_choice` does nothing; it's a sibling of `name`/`description`/`input_schema` on the tool definition itself.
- **Parallel tool results go in ONE user message.** Splitting `tool_result` blocks across multiple user messages silently trains Claude to stop making parallel calls. One assistant message of `tool_use` blocks → one user message of `tool_result` blocks.
- **Citations + structured outputs are incompatible.** Enabling `citations: {enabled: true}` on a document while also setting `output_config.format` returns a 400.
- **Batch results are unordered.** Match by `custom_id`, never by position in the results stream.
- **Vertex model IDs have no prefix.** Unlike Bedrock's `anthropic.`-prefixed IDs, Vertex takes the bare first-party ID for current-generation models (e.g. `"claude-opus-4-8"`); dated-snapshot models use an `@` separator (e.g. `claude-haiku-4-5@20251001`).
- **`stop_details` is `null` unless `stop_reason == "refusal"`.** For `max_tokens`, `end_turn`, etc., `stop_details` is `null` — guard before reading `.category`.
- **WIF auth: unset `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, and `ANTHROPIC_PROFILE`.** `ANTHROPIC_API_KEY` and `ANTHROPIC_AUTH_TOKEN` (even set to `""`) outrank Workload Identity Federation in the SDK's precedence chain and silently win; a set `ANTHROPIC_PROFILE` also wins (a missing named profile is an error, not a fall-through). `unset` them, don't blank them.

---

## Bản dịch tiếng Việt

# Xây dựng ứng dụng LLM-Powered với Claude

Skill này giúp bạn xây dựng các ứng dụng sử dụng LLM với Claude. Hãy chọn đúng surface phù hợp với nhu cầu của bạn, xác định ngôn ngữ lập trình của dự án, sau đó đọc tài liệu dành riêng cho ngôn ngữ đó.

## Trước khi bắt đầu

Quét file đích (hoặc, nếu không có file đích, quét prompt và dự án) để tìm các dấu hiệu của provider không phải Anthropic — `import openai`, `from openai`, `langchain_openai`, `OpenAI(`, `gpt-4`, `gpt-5`, tên file như `agent-openai.py` hoặc `*-generic.py`, hoặc bất kỳ chỉ thị rõ ràng nào yêu cầu giữ code trung lập với provider. Nếu tìm thấy bất kỳ dấu hiệu nào, hãy dừng lại và báo cho user biết rằng skill này tạo ra code cho Claude/Anthropic SDK; hỏi xem họ có muốn chuyển file sang dùng Claude hay muốn một triển khai không dùng Claude. Không chỉnh sửa một file không thuộc Anthropic bằng các lệnh gọi Anthropic SDK.

## Yêu cầu đầu ra

Khi user yêu cầu bạn thêm, sửa đổi, hoặc triển khai một tính năng của Claude, code của bạn phải gọi Claude thông qua một trong hai cách sau:

1. **Anthropic SDK chính thức** cho ngôn ngữ của dự án (`anthropic`, `@anthropic-ai/sdk`, `com.anthropic.*`, v.v.). Đây là lựa chọn mặc định bất cứ khi nào có SDK được hỗ trợ chính thức cho ngôn ngữ của dự án.
2. **Raw HTTP** (`curl`, `requests`, `fetch`, `httpx`, v.v.) — chỉ khi user yêu cầu rõ ràng dùng cURL/REST/raw HTTP, dự án là một dự án shell/cURL, hoặc ngôn ngữ đó không có SDK chính thức.

Không bao giờ trộn lẫn hai cách này — đừng dùng `requests`/`fetch` trong một dự án Python hay TypeScript chỉ vì cảm thấy nó "nhẹ" hơn. Không bao giờ quay lại dùng các shim tương thích kiểu OpenAI.

**Không bao giờ đoán mò cách dùng SDK.** Tên hàm, tên class, namespace, method signature, và đường dẫn import phải lấy từ tài liệu rõ ràng — hoặc từ các file `{lang}/` trong skill này, hoặc từ các repository/tài liệu SDK chính thức được liệt kê trong `shared/live-sources.md`. Nếu binding bạn cần không được tài liệu hóa rõ ràng trong các file của skill, hãy WebFetch repo SDK liên quan từ `shared/live-sources.md` trước khi viết code. Không suy đoán API của Ruby/Java/Go/PHP/C# từ hình dạng của cURL hay từ SDK của một ngôn ngữ khác.

**Nếu WebFetch hoặc việc truy cập repository thất bại** (mạng bị hạn chế, timeout, clone bị chặn): đừng cố thử lại liên tục — hãy viết code dựa trên các pattern và bảng namespace/package trong file `{lang}/`, chạy compiler hoặc interpreter trên đó, và lặp lại dựa trên output lỗi. Với các SDK kiểu tĩnh (static-typed) (C#, Java, Go), một vòng lặp compile-fix dựa trên lỗi cục bộ sẽ nhanh đạt được code hoạt động hơn là nghiên cứu qua mạng bị chặn.

## Mặc định

Trừ khi user yêu cầu khác:

Về phiên bản model Claude, vui lòng dùng Claude Opus 4.8, mà bạn có thể truy cập qua chuỗi model chính xác là `claude-opus-4-8`. Vui lòng mặc định dùng adaptive thinking (`thinking: {type: "adaptive"}`) cho bất cứ việc gì tương đối phức tạp. Và cuối cùng, vui lòng mặc định dùng streaming cho bất kỳ request nào có thể liên quan đến input dài, output dài, hoặc `max_tokens` cao — điều này giúp tránh bị timeout request. Dùng helper `.get_final_message()` / `.finalMessage()` của SDK để lấy toàn bộ response nếu bạn không cần xử lý từng stream event riêng lẻ.

## ⚠️ API Drift — Kiến thức huấn luyện (Training Prior) của bạn có thể đã lỗi thời

Một số dạng API phổ biến của Claude đã thay đổi trong giai đoạn 2025–2026. Nếu bạn nhớ một pattern nào đó từ dữ liệu huấn luyện, hãy kiểm chứng lại với các file `{lang}/` trong skill này trước khi viết — các dòng dưới đây là các điểm drift (lệch/thay đổi) thường gặp nhất:

| Khu vực | Kiến thức cũ (đã lỗi thời) | API hiện tại |
|---|---|---|
| Extended thinking | `thinking: {type: "enabled", budget_tokens: N}` | Trên các model Claude 4.6+: `thinking: {type: "adaptive"}`. `budget_tokens` đã bị deprecated trên Opus 4.6 / Sonnet 4.6 và **bị từ chối với lỗi 400** trên Fable 5 / Sonnet 5 / Opus 4.8 / 4.7. Các model trước 4.6 vẫn dùng `budget_tokens`. |
| Loại tool web search / web fetch | `web_search_20250305`, `web_fetch_20250910` | `web_search_20260209`, `web_fetch_20260209` (dynamic filtering) trên Opus 4.8/4.7/4.6, Sonnet 5, và Sonnet 4.6. Các model cũ hơn vẫn dùng biến thể cơ bản; trên Vertex AI chỉ có biến thể cơ bản `web_search_20250305` (web fetch không có trên Vertex) — xem Server Tools QR bên dưới. |
| Tên tham số PHP | wire name dạng snake_case dùng làm named arg (`max_tokens`) | Named arg ở cấp cao nhất dùng camelCase (`maxTokens`). Các key trong mảng lồng nhau thay đổi tùy tính năng (ví dụ `'taskBudget'`, `'skillID'`, `'mcp_server_name'`) — hãy copy chính xác key từ ví dụ đã được tài liệu hóa; không tự ý chuyển đổi hàng loạt. |

Các file `{lang}/` trong skill này có tính thẩm quyền cao hơn các pattern được ghi nhớ (recalled patterns).

---

## Các lệnh con (Subcommands)

Nếu User Request ở cuối prompt này là một chuỗi subcommand trần trụi (không có văn xuôi kèm theo), hãy tìm trong mọi bảng **Subcommands** của tài liệu này — kể cả các bảng ở bất kỳ phần nào được thêm vào bên dưới — và làm theo đúng cột Action tương ứng. Điều này cho phép user gọi các luồng (flow) cụ thể qua `/claude-api <subcommand>`. Nếu không có bảng nào trong tài liệu khớp, hãy xử lý request như văn xuôi bình thường.

| Subcommand | Action |
|---|---|
| `migrate` | Migrate code Claude API hiện có sang một model mới hơn. **Đọc `shared/model-migration.md` ngay lập tức** và làm theo đúng thứ tự: Step 0 (xác nhận phạm vi — hỏi file/thư mục nào trước khi chỉnh sửa bất cứ gì), Step 1 (phân loại từng file), sau đó phần breaking-changes tương ứng cho model đích. Không tóm tắt guide — hãy thực thi nó. Nếu user không nêu tên model đích, hãy hỏi họ muốn migrate sang model nào trong cùng lượt hỏi về phạm vi. |

---

## Nhận diện ngôn ngữ

Trước khi đọc các ví dụ code, hãy xác định ngôn ngữ mà user đang làm việc:

1. **Nhìn vào các file của dự án** để suy ra ngôn ngữ:

   - `*.py`, `requirements.txt`, `pyproject.toml`, `setup.py`, `Pipfile` → **Python** — đọc từ `python/`
   - `*.ts`, `*.tsx`, `package.json`, `tsconfig.json` → **TypeScript** — đọc từ `typescript/`
   - `*.js`, `*.jsx` (không có file `.ts` nào) → **TypeScript** — JS dùng chung SDK, đọc từ `typescript/`
   - `*.java`, `pom.xml`, `build.gradle` → **Java** — đọc từ `java/`
   - `*.kt`, `*.kts`, `build.gradle.kts` → **Java** — Kotlin dùng Java SDK, đọc từ `java/`
   - `*.scala`, `build.sbt` → **Java** — Scala dùng Java SDK, đọc từ `java/`
   - `*.go`, `go.mod` → **Go** — đọc từ `go/`
   - `*.rb`, `Gemfile` → **Ruby** — đọc từ `ruby/`
   - `*.cs`, `*.csproj` → **C#** — đọc từ `csharp/`
   - `*.php`, `composer.json` → **PHP** — đọc từ `php/`

2. **Nếu phát hiện nhiều ngôn ngữ** (ví dụ cả file Python lẫn TypeScript):

   - Kiểm tra ngôn ngữ nào liên quan đến file hiện tại hoặc câu hỏi của user
   - Nếu vẫn còn mơ hồ, hãy hỏi: "I detected both Python and TypeScript files. Which language are you using for the Claude API integration?"

3. **Nếu không thể suy ra ngôn ngữ** (dự án rỗng, không có file source, hoặc ngôn ngữ không được hỗ trợ):

   - Dùng AskUserQuestion với các lựa chọn: Python, TypeScript, Java, Go, Ruby, cURL/raw HTTP, C#, PHP
   - Nếu AskUserQuestion không khả dụng, mặc định dùng ví dụ Python và ghi chú: "Showing Python examples. Let me know if you need a different language."

4. **Nếu phát hiện ngôn ngữ không được hỗ trợ** (Rust, Swift, C++, Elixir, v.v.):

   - Đề xuất ví dụ cURL/raw HTTP từ `curl/` và ghi chú rằng có thể có SDK cộng đồng
   - Đề nghị hiển thị ví dụ Python hoặc TypeScript như một triển khai tham khảo

5. **Nếu user cần ví dụ cURL/raw HTTP**, đọc từ `curl/`.

### Hỗ trợ tính năng theo từng ngôn ngữ

| Ngôn ngữ   | Tool Runner | Managed Agents | Ghi chú                                 |
| ---------- | ----------- | -------------- | ------------------------------------- |
| Python     | Có (beta)  | Có (beta)     | Hỗ trợ đầy đủ — decorator `@beta_tool` |
| TypeScript | Có (beta)  | Có (beta)     | `betaZodTool` + Zod    |
| Java       | Có (beta)  | Có (beta)     | Beta tool use với các class có annotation  |
| Go         | Có (beta)  | Có (beta)     | `BetaToolRunner` trong package `toolrunner`  |
| Ruby       | Có (beta)  | Có (beta)     | `BaseTool` + `tool_runner` ở dạng beta  |
| C#         | Có (beta)  | Có (beta)     | `BetaToolRunner` + raw JSON schema    |
| PHP        | Có (beta)  | Có (beta)     | `BetaRunnableTool` + `toolRunner()`   |
| cURL       | N/A         | Có (beta)     | Raw HTTP, không có tính năng SDK             |

> **Ví dụ code Managed Agents**: có các README riêng theo từng ngôn ngữ cho Python, TypeScript, Go, Ruby, PHP, Java, và cURL (`{lang}/managed-agents/README.md`, `curl/managed-agents.md`). Đọc README của ngôn ngữ bạn đang dùng cộng với các file khái niệm (concept) không phụ thuộc ngôn ngữ `shared/managed-agents-*.md`. **Agent có tính persistent (bền vững) — chỉ tạo một lần, sau đó tham chiếu bằng ID.** Lưu lại agent ID trả về từ `agents.create` và truyền nó vào mọi `sessions.create` tiếp theo; không gọi `agents.create` trong request path. Anthropic CLI (`ant`) là một cách tiện lợi để tạo agent và environment từ YAML được quản lý version — xem `shared/anthropic-cli.md`. Nếu một binding bạn cần không xuất hiện trong README, hãy WebFetch mục tương ứng từ `shared/live-sources.md` thay vì đoán mò. C# có hỗ trợ Managed Agents ở dạng beta qua `client.Beta.Agents` và các namespace liên quan.

---

## Nên dùng Surface nào?

> **Bắt đầu đơn giản.** Mặc định chọn tier đơn giản nhất đáp ứng được nhu cầu của bạn. Các lệnh gọi API đơn lẻ và workflow xử lý được hầu hết các use case — chỉ nên chuyển sang agent khi task thực sự đòi hỏi việc khám phá mở (open-ended), do model tự điều khiển.

| Use Case                                        | Tier            | Surface được đề xuất       | Lý do                                                          |
| ----------------------------------------------- | --------------- | ------------------------- | ------------------------------------------------------------ |
| Classification, summarization, extraction, Q&A  | Single LLM call | **Claude API**            | Một request, một response                                    |
| Batch processing hoặc embeddings                  | Single LLM call | **Claude API**            | Endpoint chuyên biệt                                          |
| Pipeline nhiều bước với logic do code điều khiển | Workflow        | **Claude API + tool use** | Bạn tự điều phối vòng lặp                                                     |
| Agent tùy chỉnh với tool của riêng bạn                | Agent           | **Claude API + tool use** | Linh hoạt tối đa                                                          |
| Agent stateful được server quản lý, có workspace    | Agent           | **Managed Agents**        | Anthropic chạy vòng lặp và host sandbox thực thi tool |
| Cấu hình agent được lưu trữ, có versioning             | Agent           | **Managed Agents**        | Agent là các object được lưu trữ; session gắn (pin) vào một version         |
| Agent nhiều lượt chạy dài, có gắn (mount) file  | Agent           | **Managed Agents**        | Container riêng cho từng session, SSE event stream, Skills + MCP      |

> **Lưu ý:** Managed Agents là lựa chọn đúng khi bạn muốn Anthropic chạy vòng lặp agent *và* host container nơi tool được thực thi — thao tác file, bash, thực thi code đều chạy trong workspace theo từng session. Nếu bạn muốn tự host compute hoặc chạy tool runtime tùy chỉnh của riêng mình, Claude API + tool use là lựa chọn đúng — dùng tool runner để tự động xử lý vòng lặp, hoặc vòng lặp thủ công để kiểm soát chi tiết (approval gate, logging tùy chỉnh, thực thi có điều kiện).

> **Truy cập qua cloud provider.** **Claude Platform on AWS** do Anthropic vận hành với tính năng ngang bằng (parity) với API trong cùng ngày phát hành — xem `shared/claude-platform-on-aws.md` để thiết lập client. Về mức độ khả dụng theo từng tính năng trên **Claude Platform on AWS**, **Amazon Bedrock**, **Google Vertex AI**, và **Microsoft Foundry**, xem `shared/platform-availability.md` — bảng đó là nguồn thông tin chính xác duy nhất (single source of truth) trong skill này; không suy đoán mức độ khả dụng từ bất kỳ nguồn nào khác.

### Cây quyết định

```
What does your application need?

0. Which provider?
   ├── First-party API or Claude Platform on AWS → continue (full surface available; per-feature exceptions in shared/platform-availability.md).
   └── Amazon Bedrock, Google Vertex AI, or Microsoft Foundry → Claude API (+ tool use for agents); see shared/platform-availability.md for per-feature support.

1. Single LLM call (classification, summarization, extraction, Q&A)
   └── Claude API — one request, one response

2. Do you want Anthropic to run the agent loop and host a per-session
   container where Claude executes tools (bash, file ops, code)?
   └── Yes → Managed Agents — server-managed sessions, persisted agent configs,
       SSE event stream, Skills + MCP, file mounts.
       Examples: "stateful coding agent with a workspace per task",
                 "long-running research agent that streams events to a UI",
                 "agent with persisted, versioned config used across many sessions"

3. Workflow (multi-step, code-orchestrated, with your own tools)
   └── Claude API with tool use — you control the loop

4. Open-ended agent (model decides its own trajectory, your own tools, you host the compute)
   └── Claude API agentic loop (maximum flexibility)
```

### Có nên xây dựng Agent không?

Trước khi chọn tier agent, hãy kiểm tra đủ bốn tiêu chí sau:

- **Complexity (độ phức tạp)** — Task có nhiều bước và khó đặc tả đầy đủ trước không? (ví dụ: "biến design doc này thành một PR" so với "trích xuất tiêu đề từ PDF này")
- **Value (giá trị)** — Kết quả có xứng đáng với chi phí và độ trễ cao hơn không?
- **Viability (tính khả thi)** — Claude có đủ năng lực cho loại task này không?
- **Cost of error (chi phí khi sai)** — Lỗi có thể được phát hiện và khắc phục không? (test, review, rollback)

Nếu câu trả lời là "không" cho bất kỳ tiêu chí nào, hãy ở lại tier đơn giản hơn (single call hoặc workflow).

---

## Kiến trúc

Mọi thứ đều đi qua `POST /v1/messages`. Tool và các ràng buộc đầu ra (output constraints) là các tính năng của endpoint duy nhất này — không phải các API riêng biệt.

**Tool do user định nghĩa** — Bạn định nghĩa tool (qua decorator, Zod schema, hoặc raw JSON), và tool runner của SDK sẽ lo việc gọi API, thực thi hàm của bạn, và lặp lại cho đến khi Claude hoàn tất. Để kiểm soát toàn diện, bạn có thể tự viết vòng lặp thủ công.

**Server-side tool** — Các tool do Anthropic host, chạy trên hạ tầng của Anthropic. Code execution hoàn toàn chạy phía server (khai báo trong `tools`, Claude tự động chạy code). Computer use có thể được host trên server hoặc tự host.

**Structured outputs** — Ràng buộc định dạng response của Messages API (`output_config.format`) và/hoặc validate tham số tool (`strict: true`). Cách tiếp cận được khuyến nghị là `client.messages.parse()`, tự động validate response theo schema của bạn. Lưu ý: tham số `output_format` cũ đã bị deprecated; hãy dùng `output_config: {format: {...}}` trên `messages.create()`.

**Endpoint hỗ trợ** — Batches (`POST /v1/messages/batches`), Files (`POST /v1/files`), Token Counting (`POST /v1/messages/count_tokens` — xem `shared/token-counting.md`), và Models (`GET /v1/models`, `GET /v1/models/{id}` — tra cứu năng lực/context-window trực tiếp) hỗ trợ hoặc bổ sung cho các request tới Messages API.

---

## Các Model hiện tại (cached: 2026-06-24)

| Model             | Model ID            | Context        | Input $/1M | Output $/1M |
| ----------------- | ------------------- | -------------- | ---------- | ----------- |
| Claude Fable 5    | `claude-fable-5`      | 1M             | $10.00     | $50.00      |
| Claude Mythos 5 (chỉ dành cho Project Glasswing) | `claude-mythos-5` | 1M | $10.00     | $50.00      |
| Claude Opus 4.8   | `claude-opus-4-8`   | 1M             | $5.00      | $25.00      |
| Claude Opus 4.7   | `claude-opus-4-7`   | 1M             | $5.00      | $25.00      |
| Claude Opus 4.6   | `claude-opus-4-6`   | 1M             | $5.00      | $25.00      |
| Claude Sonnet 5   | `claude-sonnet-5`   | 1M             | $3.00 (giá giới thiệu $2.00 đến hết 2026-08-31) | $15.00 (giá giới thiệu $10.00) |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | 1M             | $3.00      | $15.00      |
| Claude Haiku 4.5  | `claude-haiku-4-5`  | 200K           | $1.00      | $5.00       |

**LUÔN dùng `claude-opus-4-8` trừ khi user nêu rõ tên một model khác.** Điều này không thể thương lượng. Không dùng `claude-sonnet-5`, `claude-sonnet-4-6`, hay bất kỳ model nào khác trừ khi user nói rõ ràng "use sonnet" hoặc "use haiku". Không bao giờ hạ cấp model vì lý do chi phí — đó là quyết định của user, không phải của bạn. Chỉ dùng `claude-fable-5` khi user yêu cầu rõ ràng Claude Fable 5, "fable", hoặc model mạnh nhất của Anthropic — nó có hành vi API khác với dòng Opus (xem bên dưới) và mức giá cao hơn cả tier Opus.

### Claude Fable 5 (`claude-fable-5`) — model mạnh nhất được phát hành rộng rãi

Claude Fable 5 là model mạnh nhất được phát hành rộng rãi của Anthropic, dành cho các tác vụ suy luận khó nhất và công việc agentic dài hơi (long-horizon). **Claude Mythos 5** (`claude-mythos-5`) cung cấp cùng năng lực, mức giá, và bề mặt API thông qua Project Glasswing (tham gia chương trình này là cách duy nhất để truy cập), kế thừa Claude Mythos Preview (`claude-mythos-preview`) chỉ dành cho người được mời — mọi nội dung bên dưới áp dụng cho cả hai model. Context window 1M (mức tối đa cũng là mặc định), max output 128K. Các khác biệt API chính so với tier Opus — xem `shared/model-migration.md` → Migrating to Claude Fable 5 để biết chi tiết:

- **Thinking luôn bật** — bỏ qua tham số `thinking` hoàn toàn (hoặc gửi `{type: "adaptive"}`). Bất kỳ cấu hình rõ ràng nào khác đều bị từ chối: cả `{type: "disabled"}` lẫn `{type: "enabled", budget_tokens: N}` đều trả về lỗi 400. Điều chỉnh độ sâu bằng `output_config.effort` (hỗ trợ từ `low` đến `xhigh` và `max`).
- **Chuỗi suy luận thô (raw chain of thought) không bao giờ được trả về** — response mang các block `thinking` thông thường (không phải `redacted_thinking`): `display: "summarized"` trả về một bản tóm tắt dễ đọc, `"omitted"` (mặc định) để trường `thinking` là chuỗi rỗng. Quy tắc replay: truyền lại các thinking block y hệt như đã nhận trên cùng một model (kể cả các block có text rỗng — API từ chối các block đã bị *sửa đổi*, không phải các block chỉ được đọc lại); một model **khác** sẽ **loại bỏ** chúng khỏi prompt (thường âm thầm — không phải lỗi; việc loại bỏ xảy ra trước khi tính giá, nên các block bị loại bỏ không bị tính phí và không cần phải strip). Các thinking block thông thường từ các model khác có thể replay tự do qua lại giữa các model.
- **Tokenizer** — dùng chung tokenizer với Opus 4.8 (được giới thiệu cùng Opus 4.7). Số lượng token gần như không đổi khi migrate từ Opus 4.7/4.8; mức giá theo token thì khác. Nếu đến từ Opus 4.6, Sonnet, Haiku, hoặc các model cũ hơn, hãy đo lại baseline bằng `count_tokens`.
- **Stop reason `refusal` — cần xử lý, và mặc định nên bật fallback** — các bộ phân loại an toàn (safety classifier) có thể từ chối một request (HTTP 200, `stop_reason: "refusal"`, kèm category trong `stop_details`). Một refusal xảy ra trước khi có output có mảng `content` rỗng và hoàn toàn không bị tính phí; một refusal giữa chừng (mid-stream) sẽ tính phí phần output đã stream — hãy loại bỏ output một phần đó. Luôn kiểm tra `stop_reason` trước khi đọc `content`. Việc khôi phục (recovery) là **opt-in ở cấp API**: hầu hết các bề mặt tiêu dùng (consumer surfaces) của Claude đi kèm sẵn cơ chế fallback về Claude Opus 4.8, nhưng một request API không opt-in sẽ đơn giản là dừng lại khi bị refusal — và false positive đối với các công việc lân cận vô hại (công cụ bảo mật, các tác vụ khoa học sự sống) là có thật. **Khi bạn viết code cho `claude-fable-5`, hãy mặc định bao gồm tham số `fallbacks` phía server** (`betas: ["server-side-fallback-2026-06-01"]` + `fallbacks: [{"model": "claude-opus-4-8"}]`; áp dụng cho Claude API và Claude Platform on AWS): một request bị từ chối sẽ được phục vụ lại một cách trong suốt bởi model fallback ngay trong cùng lệnh gọi, với cơ chế tính giá kiểu credit được áp dụng tự động (một lượt từ chối trước khi có output thì không bị tính phí; lượt cứu (rescue) được tính theo mức giá riêng của model fallback). Hãy báo cho user biết rằng bạn đã bật tính năng này; chỉ tắt nếu họ từ chối. `BetaRefusalFallbackMiddleware` + `BetaFallbackState` ở phía client trong các SDK bản GA xử lý việc retry ở mọi nơi mà server-side fallback không được hỗ trợ (bao gồm Amazon Bedrock, Vertex AI, Microsoft Foundry); credit fallback sẽ hoàn lại chi phí chuyển cache (cache-switch cost) của các lần retry phía client. Ví dụ code: xem phần Refusal Fallbacks trong tài liệu claude-api của ngôn ngữ bạn dùng; ngữ nghĩa đầy đủ nằm trong phần refusal của migration guide.
- **Không có assistant prefill** — giống như phần còn lại của dòng model 4.6+.
- **Bắt buộc lưu trữ dữ liệu 30 ngày (30-day data retention)** — Claude Fable 5 không khả dụng dưới chế độ zero data retention; các request từ một tổ chức có cấu hình retention không đáp ứng yêu cầu sẽ trả về `400 invalid_request_error`.
- **Lượt chạy dài hơn, cách prompt khác đi** — các request đơn lẻ cho task khó có thể chạy nhiều phút (hãy lên kế hoạch cho timeout/streaming/UX hiển thị tiến trình); các thử nghiệm effort (effort sweep) nên bao gồm cả low/medium cho công việc thông thường; các prompt viết cho model trước đây thường quá chi tiết/áp đặt (prescriptive) và làm giảm chất lượng output. Xem `shared/model-migration.md` → Migrating to Claude Fable 5 → Behavioral shifts (prompt-tunable) để biết các đoạn prompt được đề xuất (chống lập kế hoạch quá mức, không "dọn dẹp" không cần thiết, các tuyên bố tiến trình có căn cứ, ranh giới, sub-agent bất đồng bộ, memory, `send_to_user`).

**QUAN TRỌNG: Chỉ dùng đúng các chuỗi model ID trong bảng trên — chúng đã đầy đủ, không cần thêm gì.** Đừng thêm hậu tố ngày tháng. Ví dụ, dùng `claude-sonnet-4-6`, không bao giờ dùng `claude-sonnet-4-6-20251114` hay bất kỳ biến thể có hậu tố ngày tháng nào khác mà bạn có thể nhớ từ dữ liệu huấn luyện. Nếu user yêu cầu một model cũ hơn không có trong bảng (ví dụ "opus 4.5", "sonnet 3.7"), hãy đọc `shared/models.md` để lấy ID chính xác — đừng tự construct ID.

Một lưu ý: nếu bất kỳ chuỗi model nào ở trên trông lạ lẫm với bạn, điều đó là bình thường — nghĩa là chúng được phát hành sau thời điểm cắt dữ liệu huấn luyện (training cutoff) của bạn. Hãy yên tâm rằng đây đều là các model có thật; chúng tôi sẽ không đùa giỡn kiểu đó với bạn.

**Tra cứu năng lực trực tiếp (live):** Bảng trên là dữ liệu cache. Khi user hỏi "context window của X là bao nhiêu", "X có hỗ trợ vision/thinking/effort không", hoặc "model nào hỗ trợ Y", hãy truy vấn Models API (`client.models.retrieve(id)` / `client.models.list()`) — xem `shared/models.md` để biết bảng tham chiếu field và ví dụ lọc theo năng lực (capability-filter).

---

## Xác thực (Tham khảo nhanh)

**`ANTHROPIC_API_KEY` không được set KHÔNG có nghĩa là không có credential.** Các SDK và CLI `ant` phân giải credential theo thứ tự sau (khớp đầu tiên sẽ thắng): `ANTHROPIC_API_KEY` → `ANTHROPIC_AUTH_TOKEN` → profile OAuth được chọn bởi `ANTHROPIC_PROFILE` hoặc profile đang active từ `ant auth login` → các biến môi trường Workload Identity Federation → profile mặc định lưu trên đĩa. Một lệnh gọi `Anthropic()` / `new Anthropic()` / `anthropic.NewClient()` trần (không tham số) vẫn hoạt động sau khi chạy `ant auth login` mà không cần set biến môi trường nào.

**Khi bạn cần gọi API và `ANTHROPIC_API_KEY` chưa được set, đừng hỏi user xin key.** Trước tiên hãy chạy `ant auth status` — nó cho biết nguồn credential và profile nào đang active. Nếu nó báo có một profile đang active:

- **Code SDK hoặc CLI `ant`:** cứ chạy thẳng. Constructor client không tham số và mọi subcommand `ant …` tự động lấy profile — không cần biến môi trường.
- **Raw `curl` / HTTP:** lấy một token ngắn hạn bằng `ant auth print-credentials --access-token` và gửi nó dưới dạng `Authorization: Bearer <token>` **cộng thêm** header `anthropic-beta: oauth-2025-04-20` (token OAuth đi trên `Authorization: Bearer`, không phải `x-api-key:` — chuyển một curl từ dùng API key sang dùng OAuth là thay đổi header, không chỉ đơn thuần đổi key). Luôn truyền `--access-token`; dạng không có flag này in ra JSON, không phải một token trần.

Chỉ hỏi user xin key khi `ant auth status` báo không có nguồn credential nào đang active (hoặc bản thân `ant` chưa được cài đặt). Đề xuất `ant auth login` như lựa chọn đầu tiên — nó lưu một profile dưới `~/.config/anthropic/` mà các SDK tự động đọc — và việc export `ANTHROPIC_API_KEY` như một lựa chọn thay thế.

Chi tiết đầy đủ về auth (named profile, scope, bẫy API-key-đè-profile, thời hạn refresh-token): `shared/anthropic-cli.md`.

---

## Thinking & Effort (Tham khảo nhanh)

**Fable 5 / Opus 4.8 / 4.7 / Sonnet 5 — Chỉ dùng adaptive thinking:** Dùng `thinking: {type: "adaptive"}`. `thinking: {type: "enabled", budget_tokens: N}` trả về lỗi 400 — adaptive là chế độ "on" duy nhất. Trên Opus 4.8, Opus 4.7, và Sonnet 5, cả `{type: "disabled"}` lẫn việc bỏ qua `thinking` đều hoạt động (trên Sonnet 5, bỏ qua sẽ chạy adaptive; trên Opus 4.7/4.8, bỏ qua sẽ chạy không có thinking — hãy set rõ `{type: "adaptive"}`); trên Fable 5, một `{type: "disabled"}` rõ ràng sẽ trả về lỗi 400 — hãy bỏ hẳn tham số `thinking` thay vì set disabled. Các tham số sampling (`temperature`, `top_p`, `top_k`) cũng bị loại bỏ và sẽ gây lỗi 400. Opus 4.8 giữ nguyên bề mặt request như 4.7 (không có breaking change mới) — xem `shared/model-migration.md` → Migrating to Opus 4.8 để biết về việc tinh chỉnh hành vi (behavioral re-tuning), và → Migrating to Opus 4.7 để biết danh sách đầy đủ các breaking change khi đến từ 4.6 trở về trước. Lưu ý: khi tắt `thinking`, Opus 4.8 có thể viết phần suy luận dài hơn ngay trong response hiển thị — hãy để adaptive thinking bật, hoặc thêm chỉ thị "chỉ trả lời cuối cùng" (xem migration guide).
**Opus 4.6 — Adaptive thinking (khuyến nghị):** Dùng `thinking: {type: "adaptive"}`. Claude sẽ tự động quyết định khi nào và suy nghĩ bao nhiêu. Không cần `budget_tokens` — `budget_tokens` đã bị deprecated trên Opus 4.6 và Sonnet 4.6 và không nên dùng cho code mới. Adaptive thinking cũng tự động bật interleaved thinking (không cần beta header). **Khi user yêu cầu "extended thinking", "thinking budget", hoặc `budget_tokens`: luôn dùng Fable 5, Opus 4.8, 4.7, hoặc 4.6 với `thinking: {type: "adaptive"}`. Khái niệm ngân sách token cố định cho thinking đã deprecated — adaptive thinking thay thế nó. KHÔNG dùng `budget_tokens` cho code 4.6/4.7/4.8 mới và KHÔNG chuyển sang model cũ hơn.** *Ngoại lệ cho migration dần dần:* `budget_tokens` vẫn hoạt động trên Opus 4.6 và Sonnet 4.6 như một lối thoát tạm thời (transitional escape hatch) — nếu bạn đang migrate code hiện có và cần một giới hạn token cứng trước khi tinh chỉnh `effort`, xem `shared/model-migration.md` → Transitional escape hatch. Lưu ý: ngoại lệ này **không** áp dụng cho Fable 5, Opus 4.7 hoặc 4.8 — `budget_tokens` bị loại bỏ hoàn toàn ở đó.
**Tham số Effort (GA, không cần beta header):** Kiểm soát độ sâu thinking và tổng mức chi tiêu token qua `output_config: {effort: "low"|"medium"|"high"|"max"}` (nằm trong `output_config`, không phải cấp cao nhất). Mặc định là `high` (tương đương với việc bỏ qua tham số này). `max` được hỗ trợ trên Fable 5, Opus 4.6 trở lên, Sonnet 5, và Sonnet 4.6 (không hỗ trợ trên Haiku hoặc các Sonnet cũ hơn). Opus 4.7 thêm `"xhigh"` (giữa `high` và `max`) — cài đặt tốt nhất cho hầu hết các tác vụ coding và agentic trên Fable 5 / Opus 4.7/4.8 / Sonnet 5, và là mặc định trong Claude Code; dùng tối thiểu `high` cho hầu hết công việc nhạy cảm với trí tuệ (intelligence-sensitive). Hoạt động trên Fable 5, Opus 4.5, Opus 4.6, Opus 4.7, Opus 4.8, Sonnet 5, và Sonnet 4.6. Sẽ báo lỗi trên Sonnet 4.5 / Haiku 4.5. Trên Fable 5, Opus 4.7/4.8, và Sonnet 5, effort có ảnh hưởng lớn hơn bất kỳ model nào trước đó trong cùng tier — hãy tinh chỉnh lại khi migrate, và chạy các task agentic/dài hơi ở mức `high`/`xhigh` với toàn bộ đặc tả task được cung cấp ngay từ đầu. Kết hợp với adaptive thinking để có sự cân bằng chi phí-chất lượng tốt nhất. Effort thấp hơn nghĩa là ít tool call hơn và được gộp (consolidate) nhiều hơn, ít preamble hơn, và xác nhận ngắn gọn hơn — `high` thường là điểm cân bằng tốt giữa chất lượng và hiệu quả token; dùng `max` khi tính đúng đắn quan trọng hơn chi phí; dùng `low` cho subagent hoặc các task đơn giản.

**Hiển thị thinking — mặc định `"omitted"` trên Fable 5 / Mythos 5 / Opus 4.8 / 4.7 / Sonnet 5:** `display: "summarized"` trả về một bản tóm tắt dễ đọc của phần suy luận; `"omitted"` (mặc định trên cả năm model này — một thay đổi âm thầm so với Opus 4.6 và Sonnet 4.6, nơi mặc định là `"summarized"`) sẽ stream các block `thinking` với text rỗng. `display` chỉ kiểm soát khả năng hiển thị — việc thinking vẫn diễn ra và được tính phí như nhau ở mọi cài đặt; chuỗi suy luận thô không bao giờ được lộ ra trên bất kỳ model nào. Nếu bạn stream phần suy luận cho user, mặc định sẽ trông giống như một khoảng dừng dài trước khi có output — hãy set rõ `thinking: {type: "adaptive", display: "summarized"}`. (Bất kể display là gì, hãy echo lại các thinking block không đổi khi tiếp tục trên cùng model; các model khác sẽ âm thầm bỏ qua chúng — xem migration guide.)

**Task Budgets (beta, Fable 5 / Opus 4.7 / 4.8 / Sonnet 5):** `output_config: {task_budget: {type: "tokens", total: N}}` cho model biết nó có bao nhiêu token cho toàn bộ một vòng lặp agentic — nó thấy một bộ đếm ngược đang chạy và tự điều tiết (minimum 20,000; beta header `task-budgets-2026-03-13`). Khác với `max_tokens`, vốn là một giới hạn cứng (enforced ceiling) cho mỗi response mà model không hề biết đến. Xem `shared/model-migration.md` → Task Budgets.

**Sonnet 4.6:** Hỗ trợ adaptive thinking (`thinking: {type: "adaptive"}`). `budget_tokens` đã deprecated trên Sonnet 4.6 — hãy dùng adaptive thinking thay thế.

**Các model cũ hơn (chỉ khi được yêu cầu rõ ràng):** Nếu user yêu cầu cụ thể Sonnet 4.5 hoặc một model cũ khác, dùng `thinking: {type: "enabled", budget_tokens: N}`. `budget_tokens` phải nhỏ hơn `max_tokens` (tối thiểu 1024). Không bao giờ chọn một model cũ hơn chỉ vì user nhắc đến `budget_tokens` — hãy dùng Opus 4.8 với adaptive thinking thay thế.

---

## Compaction (Tham khảo nhanh)

**Beta, Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, Sonnet 5, và Sonnet 4.6.** Đối với các cuộc hội thoại chạy dài có thể vượt quá context window 1M, hãy bật compaction phía server. API sẽ tự động tóm tắt phần context trước đó khi tiến gần đến ngưỡng kích hoạt (mặc định: 150K token). Yêu cầu beta header `compact-2026-01-12`.

**Quan trọng:** Hãy append `response.content` (không chỉ text) trở lại vào messages của bạn ở mỗi lượt. Các compaction block trong response phải được giữ lại — API dùng chúng để thay thế lịch sử đã được compact ở request tiếp theo. Nếu chỉ trích xuất chuỗi text và append riêng nó, trạng thái compaction sẽ âm thầm bị mất.

Xem `{lang}/claude-api/README.md` (phần Compaction) để có ví dụ code. Tài liệu đầy đủ qua WebFetch trong `shared/live-sources.md`.

---

## Prompt Caching (Tham khảo nhanh)

**Khớp tiền tố (prefix match).** Bất kỳ thay đổi byte nào ở bất cứ đâu trong tiền tố sẽ làm mất hiệu lực (invalidate) toàn bộ phần sau nó. Thứ tự render là `tools` → `system` → `messages`. Giữ nội dung ổn định lên trước (system prompt cố định, danh sách tool xác định), đặt nội dung dễ thay đổi (timestamp, ID theo từng request, câu hỏi thay đổi) sau breakpoint `cache_control` cuối cùng.

**Chỉ thị vận hành (operator instructions) giữa cuộc hội thoại** (chỉ Claude Opus 4.8; không cần beta header): append `{"role": "system", ...}` vào `messages[]` thay vì sửa trường `system` cấp cao nhất. Giữ nguyên tiền tố lịch sử đã cache và là kênh vận hành an toàn trước prompt injection. Xem `shared/prompt-caching.md` § Mid-conversation system messages.

**Auto-caching cấp cao nhất** (`cache_control: {type: "ephemeral"}` trên `messages.create()`) là lựa chọn đơn giản nhất khi bạn không cần đặt breakpoint chi tiết. Tối đa 4 breakpoint mỗi request. Tiền tố tối thiểu có thể cache là ~1024 token — tiền tố ngắn hơn sẽ âm thầm không được cache.

**Xác minh bằng `usage.cache_read_input_tokens`** — nếu giá trị này bằng 0 ở các request lặp lại, có một yếu tố âm thầm làm mất hiệu lực cache đang hoạt động (`datetime.now()` trong system prompt, JSON không được sắp xếp, tập tool thay đổi).

Về các pattern đặt breakpoint, hướng dẫn kiến trúc, và checklist kiểm tra các yếu tố âm thầm làm mất hiệu lực cache: đọc `shared/prompt-caching.md`. Cú pháp theo từng ngôn ngữ: `{lang}/claude-api/README.md` (phần Prompt Caching).

---

## Fast Mode (Tham khảo nhanh)

**Bản xem trước nghiên cứu (research preview), chỉ Opus 4.8 / 4.7.** Fast mode trên Opus 4.7 đã bị deprecated — sau khi bị gỡ bỏ, `speed: "fast"` trên 4.7 sẽ trả về lỗi. Opus 4.8 là tier hỗ trợ fast bền vững (durable). Fast mode chạy cùng một model với tốc độ output token mỗi giây cao hơn tới 2.5 lần, với mức giá cao cấp (premium). Ba điều bắt buộc phải có trên mọi request: dùng messages endpoint **beta** (`client.beta.messages.…`), truyền beta flag `fast-mode-2026-02-01`, và set `speed: "fast"` như một tham số request cấp cao nhất (không phải header, không phải trong `extra_body`).

```python
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=4096,
    speed="fast", betas=["fast-mode-2026-02-01"],
    messages=[...],
)
```

| Ngôn ngữ | Beta flag | Tham số Speed |
|---|---|---|
| Python | `betas=["fast-mode-2026-02-01"]` | `speed="fast"` |
| TypeScript / Ruby | `betas: ["fast-mode-2026-02-01"]` | `speed: "fast"` |
| Go | `[]anthropic.AnthropicBeta{anthropic.AnthropicBetaFastMode2026_02_01}` | `Speed: anthropic.BetaMessageNewParamsSpeedFast` |
| Java | `.addBeta(AnthropicBeta.FAST_MODE_2026_02_01)` | `.speed(MessageCreateParams.Speed.FAST)` |
| C# | `Betas = ["fast-mode-2026-02-01"]` | `Speed = Speed.Fast` (`Anthropic.Models.Beta.Messages`) |
| PHP | `betas: ['fast-mode-2026-02-01']` | `speed: 'fast'` |
| cURL | header `anthropic-beta: fast-mode-2026-02-01` | `"speed": "fast"` trong body |

`response.usage.speed` báo cáo speed nào đã được dùng. Fast mode có rate limit riêng, tách biệt với Opus tiêu chuẩn; khi gặp 429, hãy retry sau khoảng thời gian `retry-after`, hoặc bỏ `speed` và fallback về tốc độ tiêu chuẩn (lưu ý: đổi speed sẽ làm mất hiệu lực prompt cache). Không khả dụng với Batch API, Priority Tier, Claude Platform on AWS, hoặc các nền tảng bên thứ ba.

---

## Task Budgets (Tham khảo nhanh)

**Beta, Fable 5 / Sonnet 5 / Opus 4.8 / 4.7.** Task budget cho Claude một giới hạn token cho một vòng lặp agentic để nó tự điều tiết nhịp độ và hoàn tất một cách "duyên dáng" (gracefully) thay vì bị cắt ngang. Set `task_budget` bên trong `output_config` trên `client.beta.messages.stream(...)` với beta flag `task-budgets-2026-03-13` — dùng streaming để `max_tokens` lớn không gây timeout HTTP:

```python
with client.beta.messages.stream(
    model="claude-opus-4-8", max_tokens=128000,
    output_config={"effort": "high", "task_budget": {"type": "tokens", "total": 64000}},
    betas=["task-budgets-2026-03-13"],
    messages=[...], tools=[...],
) as stream:
    response = stream.get_final_message()
```

Các field của `task_budget`: `type` (luôn là `"tokens"`), `total`, và tùy chọn `remaining` (mặc định bằng `total`). Server chèn một marker đếm ngược mà Claude nhìn thấy trong quá trình generate; budget tính cả phần Claude sinh ra và tool result nó đọc trong lượt này — **không** tính toàn bộ lịch sử bạn gửi lại ở mỗi request.

**Theo dõi mức chi tiêu:** cộng dồn `response.usage.output_tokens` (cộng thêm số token của các tool-result block bạn append) qua các vòng lặp nếu bạn muốn hiển thị tiến trình. Để trống `remaining` trong vòng lặp thông thường — server tự theo dõi bộ đếm ngược, và việc truyền một `remaining` tính toán phía client trong khi vẫn gửi lại toàn bộ lịch sử sẽ báo cáo thiếu (under-report) budget. **Chỉ truyền `remaining`** khi bạn compact hoặc viết lại lịch sử giữa các request và server không còn cách nào suy ra được mức chi tiêu trước đó.

---

## Provider Clients (Tham khảo nhanh)

Khi nhắm đến Claude trên một nền tảng bên thứ ba, hãy dùng client class chuyên dụng của nền tảng đó — không dùng client `Anthropic()` gốc (first-party) với override `base_url`. Sau khi khởi tạo, client sẽ có cùng bề mặt `messages.create` / `.stream` như SDK gốc.

### Amazon Bedrock

Dùng client **Mantle** (endpoint Bedrock theo Messages API). Model ID trên Bedrock có tiền tố `anthropic.` (ví dụ `"anthropic.claude-opus-4-8"`). Region là bắt buộc.

| Ngôn ngữ | Client |
|---|---|
| Python | `from anthropic import AnthropicBedrockMantle` → `AnthropicBedrockMantle(aws_region="…")` |
| TypeScript | `import { AnthropicBedrockMantle } from "@anthropic-ai/bedrock-sdk"` → `new AnthropicBedrockMantle({ awsRegion: "…" })` |
| Go | `bedrock.NewMantleClient(ctx, bedrock.MantleClientConfig{ AWSRegion: "…" })` |
| Java | `AnthropicOkHttpClient.builder().backend(BedrockMantleBackend.fromEnv()).build()` (từ `com.anthropic.bedrock.backends`) |
| C# | `new AnthropicBedrockMantleClient(new() { AwsRegion = "…" })` (package `Anthropic.Bedrock`) |
| PHP | `use Anthropic\Bedrock\MantleClient;` → `new MantleClient(awsRegion: '…')` |
| Ruby | `Anthropic::BedrockMantleClient.new(aws_region: "…")` |

`AnthropicBedrock` / `BedrockClient` / `BedrockBackend` (không có `Mantle`) là đường dẫn `bedrock-runtime` InvokeModel kiểu cũ (legacy) — ưu tiên dùng client Mantle cho code mới.

### Microsoft Foundry

| Ngôn ngữ | Client |
|---|---|
| Python | `from anthropic import AnthropicFoundry` → `AnthropicFoundry(api_key=…, resource="…")` |
| TypeScript | `import AnthropicFoundry from "@anthropic-ai/foundry-sdk"` → `new AnthropicFoundry({ … })` |
| Java | `AnthropicOkHttpClient.builder().backend(FoundryBackend.fromEnv()).build()` (từ `com.anthropic.foundry.backends`) |
| C# | `new AnthropicFoundryClient(new AnthropicFoundryApiKeyCredentials(…))` (package `Anthropic.Foundry`) |
| PHP | `Foundry\Client::withCredentials(…)` |

Go và Ruby SDK hiện chưa hỗ trợ Foundry. Với Ruby, hãy dùng `Anthropic::Client.new(base_url: "<foundry endpoint>")` tiêu chuẩn như một phương án dự phòng (fallback) (auth Entra ID không được tích hợp sẵn). Với Claude Platform on AWS, xem `shared/claude-platform-on-aws.md`.

### Google Cloud Vertex AI

Hai tham số constructor bắt buộc: `project_id` và `region` của GCP. Model ID trên Vertex **không có tiền tố** — các model thế hệ hiện tại (Opus 4.8/4.7/4.6, Sonnet 5, Sonnet 4.6) dùng ID gốc (first-party) trần (ví dụ `"claude-opus-4-8"`); các model dạng snapshot theo ngày dùng dấu phân cách `@` (ví dụ `claude-opus-4-5@20251101`, **không phải** `claude-opus-4-5-20251101`). Auth dùng GCP ADC (`gcloud auth application-default login`); không cần Anthropic API key. `region` có thể là `"global"` (khuyến nghị), một multi-region (`"us"`/`"eu"`), hoặc một region cụ thể. Sau khi khởi tạo, dùng cùng bề mặt `messages.create` / `.stream`.

| Ngôn ngữ | Client |
|---|---|
| Python | `from anthropic import AnthropicVertex` → `AnthropicVertex(project_id="…", region="…")` (cài `"anthropic[vertex]"`) |
| TypeScript | `import { AnthropicVertex } from "@anthropic-ai/vertex-sdk"` → `new AnthropicVertex({ projectId, region })` |
| Go | `import "github.com/anthropics/anthropic-sdk-go/vertex"` → `anthropic.NewClient(vertex.WithGoogleAuth(ctx, region, projectID))` |
| Java | `AnthropicOkHttpClient.builder().backend(VertexBackend.builder().region("…").project("…").build()).build()` (từ `com.anthropic.vertex.backends`) |
| C# | `new AnthropicClient { Backend = new VertexBackend(projectId, region) }` (package `Anthropic.Vertex`) |
| PHP | `use Anthropic\Vertex;` → `Vertex\Client::fromEnvironment(location: '…', projectId: '…')` — lưu ý dùng `location`, không phải `region` |
| Ruby | `Anthropic::VertexClient.new(region: "…", project_id: "…")` |

---

## Context Editing (Tham khảo nhanh)

**Beta.** Context editing sẽ **xóa** các tool result cũ hoặc thinking block khỏi cuộc hội thoại trước khi model nhìn thấy nó; đây **không phải** là compaction (vốn tóm tắt lại). Trên `client.beta.messages.*` với beta `context-management-2025-06-27`, truyền `context_management.edits` với một loại chiến lược (strategy type):

```python
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=4096,
    betas=["context-management-2025-06-27"],
    context_management={"edits": [{"type": "clear_tool_uses_20250919"}]},
    tools=[...], messages=[...],
)
```

Các loại strategy: `clear_tool_uses_20250919` (xóa các tool result cũ; tùy chọn `clear_tool_inputs: true` cũng xóa cả tham số tool_use) và `clear_thinking_20251015` (xóa các thinking block). **Không** dùng `compact_20260112` hoặc beta `compact-2026-01-12` — đó là tính năng compaction riêng biệt.

---

## Mid-Conversation System Messages (Tham khảo nhanh)

**Chỉ Claude Opus 4.8; không cần beta header.** Append `{"role": "system", "content": "…"}` vào mảng `messages` (không phải trường `system` cấp cao nhất) để thêm một chỉ thị vận hành (operator instruction) giữa cuộc hội thoại mà không làm mất hiệu lực tiền tố đã cache. Dùng `client.messages.create` thông thường — không cần beta. Một mid-conversation system message phải đứng sau một message `user` (hoặc một message `assistant` kết thúc bằng server-tool use), và phải là entry cuối cùng trong `messages` hoặc được theo sau bởi một lượt `assistant` — nó không thể là `messages[0]`. Mức độ khả dụng: `shared/platform-availability.md`. Xem `shared/prompt-caching.md` § Mid-conversation system messages.

---

## Managed Agents (Beta)

**Managed Agents** là surface thứ ba: các agent stateful được server quản lý với việc thực thi tool do Anthropic host. Bạn tạo một cấu hình Agent được lưu trữ, có versioning (`POST /v1/agents`), sau đó khởi động các Session tham chiếu đến nó. Mỗi session cấp phát một container làm workspace của agent — bash, thao tác file, và thực thi code chạy ở đó; bản thân vòng lặp agent chạy trên lớp điều phối (orchestration layer) của Anthropic và tác động lên container qua các tool. Session sẽ stream event; bạn gửi message và tool result trở lại.

Mức độ khả dụng: `shared/platform-availability.md`. Với agent trên Bedrock / Vertex / Foundry (nơi Managed Agents không được hỗ trợ), hãy dùng Claude API + tool use.

**Luồng bắt buộc:** Agent (một lần) → Session (mỗi lần chạy). `model`/`system`/`tools` nằm ở agent, không bao giờ ở session. Xem `shared/managed-agents-overview.md` để có reading guide đầy đủ, beta header, và các cạm bẫy (pitfalls).

**Beta header:** `managed-agents-2026-04-01` — SDK tự động set header này cho mọi lệnh gọi `client.beta.{agents,environments,sessions,vaults,memory_stores,deployments,deployment_runs}.*`. Skills API dùng `skills-2025-10-02` và Files API dùng `files-api-2025-04-14`, nhưng bạn không cần truyền rõ các header này cho các endpoint khác ngoài `/v1/skills` và `/v1/files`.

**Subcommands** — gọi trực tiếp bằng `/claude-api <subcommand>`:

| Subcommand | Action |
|---|---|
| `managed-agents-onboard` | Hướng dẫn user thiết lập một Managed Agent từ đầu. **Đọc `shared/managed-agents-onboarding.md` ngay** và làm theo kịch bản phỏng vấn của nó: **mô tả → cấu hình agent (đề xuất, không thẩm vấn) → environment → session** (cùng luồng với Console quickstart, việc xác thực auth được lùi lại đến bước session) — các giá trị mặc định và gợi ý inline đảm nhiệm phần việc chính, kèm một cổng kiểm tra tính khả thi âm thầm (job vs tools/credentials/data) trước khi bất kỳ code nào được sinh ra. Không tóm tắt — hãy chạy phần phỏng vấn. |

**Reading guide:** Bắt đầu với `shared/managed-agents-overview.md`, sau đó đến các file theo chủ đề `shared/managed-agents-*.md` (core, environments, tools, events, outcomes, multiagent, webhooks, memory, scheduled-deployments, client-patterns, onboarding, api-reference). Với Python, TypeScript, Go, Ruby, PHP, và Java, đọc `{lang}/managed-agents/README.md` để có ví dụ code. Với cURL, đọc `curl/managed-agents.md`. **Agent có tính persistent — chỉ tạo một lần, tham chiếu bằng ID.** Lưu lại agent ID trả về từ `agents.create` và truyền vào mọi `sessions.create` tiếp theo; không gọi `agents.create` trong request path. Anthropic CLI (`ant`) là một cách tiện lợi để tạo agent và environment từ YAML được quản lý version — xem `shared/anthropic-cli.md`. Nếu một binding bạn cần không xuất hiện trong README của ngôn ngữ đó, hãy WebFetch mục tương ứng từ `shared/live-sources.md` thay vì đoán mò. C# có hỗ trợ Managed Agents dạng beta qua `client.Beta.Agents` và các namespace liên quan.

**Khi user muốn thiết lập một Managed Agent từ đầu** (ví dụ: "how do I get started", "walk me through creating one", "set up a new agent"): đọc `shared/managed-agents-onboarding.md` và chạy phần phỏng vấn của nó — cùng luồng với subcommand `managed-agents-onboard`.

**Khi user hỏi "how do I write the client code for X":** dùng `shared/managed-agents-client-patterns.md` — bao gồm reconnect stream không mất dữ liệu (lossless), cổng `processed_at` queued/processed, interrupt, round-trip `tool_confirmation`, cổng dừng (break gate) idle/terminated chính xác, race điều kiện trạng thái sau-idle (post-idle status race), thứ tự stream-first, các vấn đề (gotcha) khi mount file, giữ credential ở phía host qua custom tool, v.v.

**Khi user muốn agent chạy theo lịch** (cron, "mỗi đêm", "báo cáo hàng tuần"): đọc `shared/managed-agents-scheduled-deployments.md` — deployment sẽ tự động kích hoạt session theo chu kỳ cron, có bản ghi run cho từng lần kích hoạt và các điều khiển vòng đời (pause/unpause/archive).

---

## Server Tools (Tham khảo nhanh)

Server-side tool chạy trên hạ tầng của Anthropic — không có vòng lặp thực thi phía client. Khai báo trong `tools`; kết quả trả về dưới dạng content block trong cùng response. **Không cần beta header** trừ khi có ghi chú khác. **Ưu tiên biến thể `type` mới nhất mà model của bạn hỗ trợ.** Các biến thể `_20260209` của web search / web fetch bên dưới (dynamic filtering) yêu cầu Opus 4.8/4.7/4.6, Sonnet 5, hoặc Sonnet 4.6; các biến thể cơ bản cho model cũ hơn được liệt kê sau bảng.

| Tool | `type` | `name` | Tham số tùy chọn chính | Loại result block |
|---|---|---|---|---|
| Web search | `web_search_20260209` | `web_search` | `max_uses`, `allowed_domains`/`blocked_domains`, `user_location` | `web_search_tool_result` → `.content` là một danh sách `web_search_result` |
| Web fetch | `web_fetch_20260209` | `web_fetch` | `max_uses`, `allowed_domains`/`blocked_domains`, `citations`, `max_content_tokens` | `web_fetch_tool_result` → `.content` là một `web_fetch_result` chứa block `document` |
| Code execution | `code_execution_20260521` | `code_execution` | không có | `bash_code_execution_tool_result` → `.content.stdout` / `.stderr` / `.return_code` |
| Tool search (regex) | `tool_search_tool_regex_20251119` | `tool_search_tool_regex` | đánh dấu các tool khác `defer_loading: true` | `tool_search_tool_result` |
| Tool search (BM25) | `tool_search_tool_bm25_20251119` | `tool_search_tool_bm25` | đánh dấu các tool khác `defer_loading: true` | `tool_search_tool_result` |

`web_search_20260209` / `web_fetch_20260209` có sẵn dynamic filtering — code execution chạy ngầm bên dưới, nên **không** khai báo `code_execution` riêng trong `tools` (hai môi trường thực thi sẽ gây nhầm lẫn cho model). Với các model cũ hơn Opus 4.6 / Sonnet 4.6, hãy dùng biến thể cơ bản `web_search_20250305` / `web_fetch_20250910` thay thế; trên Vertex AI chỉ có `web_search_20250305` cơ bản. `code_execution_20260120` (REPL persistence + programmatic tool calling) chạy trên Opus 4.5+ / Sonnet 4.5+. **Chỉ riêng Go SDK**: `code_execution_20260521` nằm dưới `client.Beta.Messages.New` với `Betas: []anthropic.AnthropicBeta{"code-execution-2025-08-25"}` (các ngôn ngữ khác dùng `client.messages.create` thông thường); `code_execution_20260120` dùng đường dẫn non-beta `client.Messages.New` trong Go giống mọi nơi khác. Web fetch chỉ fetch các URL đã xuất hiện trong cuộc hội thoại. Mức độ khả dụng theo nền tảng khác nhau tùy tool — xem `shared/platform-availability.md`. Xem `shared/tool-use-concepts.md` để biết cách xử lý `pause_turn`.

## Document & File Input (Tham khảo nhanh)

**PDF (base64, không cần beta):** `{"type": "document", "source": {"type": "base64", "media_type": "application/pdf", "data": <chuỗi b64>}}` trong content của user, đặt trước block text. Chuỗi base64 không được chứa ký tự xuống dòng. Giới hạn: 32 MB mỗi request, 600 trang (100 trang cho các model có context 200k). Java: `ContentBlockParam.ofDocument(DocumentBlockParam... Base64PdfSource.builder().data(...))`.

**Files API (beta `files-api-2025-04-14`):** upload qua `client.beta.files.upload(...)` → `id` trong response là `file_id`. Tham chiếu nó dưới dạng `{"type": "document", "source": {"type": "file", "file_id": "..."}}` cho PDF/text, hoặc `{"type": "image", ...}` cho hình ảnh — loại content block phải khớp với MIME type của file. Beta header là bắt buộc trên **cả hai** lượt upload và lượt `messages.create` tham chiếu đến file đó. Mức độ khả dụng: `shared/platform-availability.md`.

**Citations (không cần beta):** set `citations: {enabled: true}` trên mỗi content block `document` (tất cả hoặc không cái nào). Response được chia thành nhiều block `text`; các block được trích dẫn mang một mảng `citations`. Mỗi citation có `cited_text`, `document_index`, `document_title`, và một vị trí (location) theo `type`: `char_location` (`start_char_index`/`end_char_index`) cho text thuần, `page_location` (`start_page_number`/`end_page_number`, đánh số từ 1) cho PDF, `content_block_location` cho content tùy chỉnh. Không tương thích với `output_config.format`.

## Tool Use Patterns (Tham khảo nhanh)

**Strict tool use (không cần beta):** set `strict: true` như một field cấp cao nhất trên định nghĩa tool (cùng cấp với `name`/`description`/`input_schema`), **không** đặt trên `tool_choice`. Schema phải có `additionalProperties: false` + `required`. Đảm bảo `tool_use.input` validate chính xác. Go: `Strict: anthropic.Bool(true)` + `additionalProperties` qua `InputSchema.ExtraFields`; Java: `.strict(true)` + `.putAdditionalProperty("additionalProperties", JsonValue.from(false))`.

**Parallel tool use (mặc định bật):** một assistant message có thể chứa nhiều block `tool_use`. Thực thi chúng đồng thời, sau đó trả về **toàn bộ** các block `tool_result` trong **một** user message duy nhất (đừng chia ra nhiều message). Với một tool bị lỗi, hãy trả về `tool_result` với `is_error: true` — đừng bỏ qua nó.

**Tool Runner (SDK beta helper):** tự động điều khiển vòng lặp gọi tool cho bạn qua `client.beta.messages.*`. Python: decorator `@beta_tool` + `client.beta.messages.tool_runner(...)` → `runner.until_done()`. TypeScript: `betaZodTool({...})` từ `@anthropic-ai/sdk/helpers/beta/zod` + `client.beta.messages.toolRunner(...)` → `await runner`. Go: `toolrunner.NewBetaToolFromJSONSchema(...)` + `client.Beta.Messages.NewToolRunner(...)` → `.RunToCompletion(ctx)`. Java cần `.addBeta("structured-outputs-2025-11-13")`. Ruby: subclass `Anthropic::BaseTool` + `client.beta.messages.tool_runner(...)`. PHP: `BetaRunnableTool` + `->toolRunner(...)`. C#: raw JSON-schema tool + `BetaToolRunner` qua `client.Beta.Messages.ToolRunner(...)`.

**Programmatic tool calling (không cần beta header):** Claude gọi tool tùy chỉnh của bạn từ bên trong code execution. Thêm `{"type": "code_execution_20260120", "name": "code_execution"}` **và** set `"allowed_callers": ["code_execution_20260120"]` trên tool tùy chỉnh của bạn. Opus 4.5+ / Sonnet 4.5+ (mức độ khả dụng: `shared/platform-availability.md`). Khi phản hồi một lệnh gọi programmatic đang chờ, user message phải **chỉ** chứa các block `tool_result` (không có text). Không tương thích với `strict: true`, `disable_parallel_tool_use`, `tool_choice` ép buộc, hoặc tool MCP.

## Other API Surfaces (Tham khảo nhanh)

**Message Batches (không cần beta; mức độ khả dụng: `shared/platform-availability.md`):** `client.messages.batches.create(requests=[{custom_id, params}, ...])` → poll `client.messages.batches.retrieve(id).processing_status` cho đến khi có giá trị `"ended"` → stream `client.messages.batches.results(id)`. Mỗi result có `.custom_id` + `.result.type` (`succeeded`/`errored`/`canceled`/`expired`); khi thành công đọc `.result.message.content`. Python bọc request dưới dạng `Request(custom_id=..., params=MessageCreateParamsNonStreaming(...))`. Kết quả trả về theo **thứ tự bất kỳ** — hãy tra theo `custom_id`, không bao giờ theo vị trí.

**Models API (không cần beta; mức độ khả dụng: `shared/platform-availability.md`):** `client.models.list()` (tự động phân trang) và `client.models.retrieve("claude-opus-4-8")`. Mỗi model object có `id`, `display_name`, `created_at`, và — kể từ tháng 3/2026 — `max_input_tokens` (context window), `max_tokens` (giới hạn output), và `capabilities`. Không có field `context_window`.

**Stop details (GA, Opus 4.7+):** `response.stop_details` chỉ được điền **khi `stop_reason == "refusal"`** (các field: `type: "refusal"`, `category: "cyber"|"bio"|null`, `explanation`). Nó là `null` với mọi `stop_reason` khác (`end_turn`, `max_tokens`, `tool_use`, `pause_turn`, …) — luôn kiểm tra trước khi đọc.

**Client config (không cần beta):** `timeout` mặc định 10 phút; **đơn vị khác nhau theo SDK** — Python/Ruby: giây; TypeScript: **mili-giây**; Go `option.WithRequestTimeout(time.Duration)`; Java `Duration`; C# `TimeSpan`. TS tự tăng mặc định lên đến 60 phút cho `max_tokens` lớn ở request non-streaming; Java làm điều tương tự cho request streaming (Java non-streaming tự tăng trong khoảng 30s–10 phút). `max_retries`/`maxRetries` mặc định là 2 (retry cho 408/409/429/5xx + lỗi kết nối). `base_url` (hoặc biến môi trường `ANTHROPIC_BASE_URL`). Override theo từng request: Python `client.with_options(timeout=5.0).messages.create(...)`; TS `client.messages.create({...}, {timeout: 5_000})`; Ruby `request_options: {timeout: 5}`. Các timeout đều được retry — thời gian thực tế (wall-clock) có thể lên tới `timeout × (max_retries+1)`.

## Workload Identity Federation (Tham khảo nhanh)

**GA, không cần beta header.** Khởi tạo client thông thường không tham số (`Anthropic()` / `new Anthropic()` / `anthropic.NewClient()` / `AnthropicOkHttpClient.fromEnv()`); SDK sẽ tự động phát hiện WIF khi **tất cả** các biến `ANTHROPIC_FEDERATION_RULE_ID`, `ANTHROPIC_ORGANIZATION_ID`, `ANTHROPIC_SERVICE_ACCOUNT_ID`, và `ANTHROPIC_IDENTITY_TOKEN_FILE` (hoặc `ANTHROPIC_IDENTITY_TOKEN`) đều được set, sẽ đổi (exchange) JWT tại `/v1/oauth/token`, và tự động refresh. `ANTHROPIC_WORKSPACE_ID` không quyết định việc kích hoạt — chỉ bắt buộc khi federation rule bao trùm nhiều workspace (nếu không sẽ lỗi 400 `workspace_id_required`), tùy chọn cho các rule chỉ có một workspace. `ANTHROPIC_API_KEY` hoặc `ANTHROPIC_AUTH_TOKEN` (kể cả rỗng) có độ ưu tiên cao hơn WIF, và một `ANTHROPIC_PROFILE` được set cũng thắng các biến môi trường federation (một named profile bị thiếu là lỗi, không phải rơi qua bước tiếp theo) — hãy unset cả ba.

---

## Reading Guide (Hướng dẫn đọc)

Sau khi xác định ngôn ngữ, hãy đọc các file liên quan tùy theo nhu cầu của user.

**Mọi ngôn ngữ SDK đều dùng chung một cấu trúc nhiều file** — thư mục `{lang}/claude-api/` chứa `README.md` (cài đặt, khởi tạo client, request cơ bản, thinking, caching, stop details, các vấn đề khác), `tool-use.md` (định nghĩa tool, vòng lặp agentic, các tool do Anthropic định nghĩa, structured outputs), `streaming.md`, `batches.md`, `files-api.md`. Không phải ngôn ngữ nào cũng có đủ mọi file (ví dụ Ruby không có `batches.md`); nếu thiếu file, nghĩa là ví dụ cho tính năng đó chưa được tài liệu hóa cho ngôn ngữ đó — hãy dùng tạm hình dạng cURL hoặc WebFetch repo SDK từ `shared/live-sources.md`. **cURL** → `curl/examples.md`.

Quick Task Reference bên dưới dùng ký hiệu đường dẫn `{lang}/claude-api/FILE.md` cho mọi ngôn ngữ.

### Tham khảo nhanh theo tác vụ

**Phân loại/tóm tắt/trích xuất/hỏi-đáp văn bản đơn lẻ:**
→ Chỉ đọc `{lang}/claude-api/README.md`

**Chat UI hoặc hiển thị phản hồi thời gian thực:**
→ Đọc `{lang}/claude-api/README.md` + `{lang}/claude-api/streaming.md`

**Hội thoại chạy dài (có thể vượt context window):**
→ Đọc `{lang}/claude-api/README.md` — xem phần Compaction
**Migrate sang model mới hơn (Fable 5 / Opus 4.8 / Opus 4.7 / Opus 4.6 / Sonnet 5 / Sonnet 4.6) hoặc thay thế một model đã retired:**
→ Đọc `shared/model-migration.md`
**Prompting hoặc tinh chỉnh Fable 5 (lượt chạy dài, effort, độ dài verbosity, chạy tự động, sub-agent):**
→ Đọc `shared/model-migration.md` → Migrating to Fable 5 → Behavioral shifts (prompt-tunable) + Long-running agent recommendations
**Prompt caching / tối ưu caching / "tại sao cache hit rate của tôi thấp":**
→ Đọc `shared/prompt-caching.md` + `{lang}/claude-api/README.md` (phần Prompt Caching)
**Đếm token trong một file / prompt / diff ("X có bao nhiêu token"):**
→ Đọc `shared/token-counting.md` — dùng `messages.count_tokens`, không bao giờ dùng `tiktoken`

**Function calling / tool use / agent:**
→ Đọc `{lang}/claude-api/README.md` + `shared/tool-use-concepts.md` + `{lang}/claude-api/tool-use.md`

**Thiết kế agent (bề mặt tool, quản lý context, chiến lược caching):**
→ Đọc `shared/agent-design.md`

**Batch processing (không nhạy cảm về độ trễ):**
→ Đọc `{lang}/claude-api/README.md` + `{lang}/claude-api/batches.md`

**Upload file qua nhiều request:**
→ Đọc `{lang}/claude-api/README.md` + `{lang}/claude-api/files-api.md`

**Managed Agents (agent stateful được server quản lý, có workspace):**
→ Đọc `shared/managed-agents-overview.md` + các file `shared/managed-agents-*.md` còn lại. Với Python, TypeScript, Go, Ruby, PHP, và Java, đọc `{lang}/managed-agents/README.md` để có ví dụ code. Với cURL, đọc `curl/managed-agents.md`. **Agent có tính persistent — chỉ tạo một lần, tham chiếu bằng ID.** Lưu lại agent ID trả về từ `agents.create` và truyền vào mọi `sessions.create` tiếp theo; không gọi `agents.create` trong request path. Anthropic CLI (`ant`) là một cách tiện lợi để tạo agent và environment từ YAML được quản lý version — xem `shared/anthropic-cli.md`. Nếu một binding bạn cần không xuất hiện trong README của ngôn ngữ đó, hãy WebFetch mục tương ứng từ `shared/live-sources.md` thay vì đoán mò. C# có hỗ trợ Managed Agents dạng beta — xem `csharp/claude-api/README.md` để biết chi tiết, hoặc `curl/managed-agents.md` để tham khảo raw HTTP.

### Claude API (Tham chiếu file đầy đủ)

Đọc **nguồn Claude API theo từng ngôn ngữ** — `{language}/claude-api/` cho mọi ngôn ngữ SDK, `curl/examples.md` cho cURL:

1. **`{language}/claude-api/README.md`** — **Đọc file này trước tiên.** Cài đặt, quick start, các pattern thông dụng, xử lý lỗi.
2. **`shared/tool-use-concepts.md`** — Đọc khi user cần function calling, code execution, memory, hoặc structured outputs. Bao gồm các nền tảng khái niệm (conceptual foundations).
3. **`shared/agent-design.md`** — Đọc khi thiết kế một agent: bash vs. tool chuyên dụng, programmatic tool calling, tool search/skills, context editing vs. compaction vs. memory, nguyên tắc caching.
4. **`{language}/claude-api/tool-use.md`** — Đọc để có ví dụ code tool use theo từng ngôn ngữ (tool runner, vòng lặp thủ công, code execution, memory, structured outputs).
5. **`{language}/claude-api/streaming.md`** — Đọc khi xây dựng chat UI hoặc giao diện hiển thị response theo kiểu tăng dần (incremental).
6. **`{language}/claude-api/batches.md`** — Đọc khi xử lý nhiều request offline (không nhạy cảm về độ trễ). Chạy bất đồng bộ với giá 50%.
7. **`{language}/claude-api/files-api.md`** — Đọc khi gửi cùng một file qua nhiều request mà không cần upload lại.
8. **`shared/prompt-caching.md`** — Đọc khi thêm hoặc tối ưu prompt caching. Bao gồm thiết kế ổn định tiền tố (prefix-stability), đặt vị trí breakpoint, và các anti-pattern âm thầm làm mất hiệu lực cache.
9. **`shared/error-codes.md`** — Đọc khi debug lỗi HTTP hoặc triển khai xử lý lỗi. Bao gồm bảng class exception có kiểu (typed) theo từng SDK và pattern `errors.As` của Go.
10. **`shared/model-migration.md`** — Đọc khi nâng cấp lên model mới hơn, thay thế model đã retired, hoặc chuyển đổi pattern `budget_tokens` / prefill sang API hiện tại.
11. **`shared/live-sources.md`** — Các URL để WebFetch tài liệu chính thức mới nhất.

Không phải ngôn ngữ nào cũng có đủ mọi file (ví dụ Ruby không có `batches.md`); nếu thiếu file, nghĩa là ví dụ cho tính năng đó chưa được tài liệu hóa cho ngôn ngữ đó.

> **Lưu ý:** Với tham chiếu file của Managed Agents, xem phần `## Managed Agents (Beta)` ở trên — nó liệt kê mọi file `shared/managed-agents-*.md` và các README theo từng ngôn ngữ.

---

## When to Use WebFetch (Khi nào dùng WebFetch)

Dùng WebFetch để lấy tài liệu mới nhất khi:

- User yêu cầu thông tin "mới nhất" hoặc "hiện tại"
- Dữ liệu cache có vẻ không chính xác
- User hỏi về các tính năng chưa được đề cập ở đây

Các URL tài liệu trực tiếp (live) nằm trong `shared/live-sources.md`.

## Common Pitfalls (Các cạm bẫy thường gặp)

- **Không có `ANTHROPIC_API_KEY` ≠ không có credential.** Đừng dừng lại hay hỏi user xin key chỉ vì biến môi trường chưa được set — hãy chạy `ant auth status` trước. Sau khi `ant auth login`, một client `Anthropic()` trần và `ant …` hoạt động mà không cần biến môi trường; với raw curl, dùng `Authorization: Bearer $(ant auth print-credentials --access-token)` cộng thêm header `anthropic-beta: oauth-2025-04-20`. Xem phần tham khảo nhanh Authentication ở trên và `shared/anthropic-cli.md`.
- Đừng cắt bớt (truncate) input khi truyền file hoặc content vào API. Nếu content quá dài để vừa với context window, hãy thông báo cho user và bàn về các phương án (chunking, tóm tắt, v.v.) thay vì âm thầm cắt bớt.
- **Thinking trên Fable 5 / Sonnet 5 / Opus 4.8 / 4.7:** Chỉ có adaptive. `thinking: {type: "enabled", budget_tokens: N}` trả về lỗi 400 — `budget_tokens` bị loại bỏ hoàn toàn (cùng với `temperature`, `top_p`, `top_k`). Dùng `thinking: {type: "adaptive"}`. Opus 4.8 kế thừa bề mặt này từ 4.7 không có breaking change mới; Fable 5 thêm một cái — một `thinking: {type: "disabled"}` rõ ràng sẽ trả về lỗi 400 (được chấp nhận trên Sonnet 5 / 4.7 / 4.8); hãy bỏ hẳn tham số thay vì set disabled.
- **Thinking trên Opus 4.6 / Sonnet 4.6:** Dùng `thinking: {type: "adaptive"}` — KHÔNG dùng `budget_tokens` cho code 4.6 mới (đã deprecated trên cả Opus 4.6 và Sonnet 4.6; với việc migrate dần code hiện có, xem transitional escape hatch trong `shared/model-migration.md` — lưu ý ngoại lệ này không áp dụng cho Fable 5, Opus 4.7 hoặc 4.8). Với model cũ hơn, `budget_tokens` phải nhỏ hơn `max_tokens` (tối thiểu 1024). Sẽ báo lỗi nếu bạn làm sai.
- **Prefill bị loại bỏ (Fable 5 và dòng 4.6/4.7/4.8):** Prefill cho assistant message (prefill ở lượt assistant cuối) trả về lỗi 400 trên Fable 5, Opus 4.6, Opus 4.7, Opus 4.8, và Sonnet 4.6. Hãy dùng structured outputs (`output_config.format`) hoặc chỉ thị trong system prompt để kiểm soát định dạng response thay thế. (Một ngoại lệ: claim prefill cho fallback credit — khi redeem một credit với `fallback_has_prefill_claim: true`, server sẽ chấp nhận assistant message được echo lại; xem phần refusal trong migration guide.)
- **Stop reason `refusal` trên Fable 5:** Bộ phân loại an toàn có thể từ chối một request — một HTTP 200 thành công với `stop_reason: "refusal"` (trước khi có output: `content` rỗng, không tính phí gì; giữa chừng stream: phần output đã stream bị tính phí — hãy loại bỏ nó). Kiểm tra `stop_reason` trước khi đọc `response.content[0]`, nếu không bạn sẽ gặp lỗi index khi request bị từ chối. Để retry trên model khác, hãy replay lịch sử y nguyên — các model khác sẽ loại bỏ (drop) thinking block của model bị từ chối khỏi prompt, không tính phí; không cần strip (và một lượt redeem fallback-credit phải echo lại y hệt body đã bị từ chối, bao gồm cả thinking block). Fallback là **opt-in** — code mới cho `claude-fable-5` nên mặc định bao gồm tham số `fallbacks` phía server để một refusal không làm hỏng cả request; xem phần Claude Fable 5 ở trên.
- **Tokenizer của Fable 5:** Dùng chung tokenizer với Opus 4.8 — số lượng token gần như không đổi khi migrate từ Opus 4.7/4.8. Đến từ Opus 4.6, Sonnet, Haiku, hoặc cũ hơn, số lượng token sẽ khác (tokenizer của Opus 4.7 dùng gấp khoảng 1×–1.35× số token) — hãy đo lại bằng cách gọi `count_tokens` một lần với mỗi model và so sánh `input_tokens`.
- **Xác nhận phạm vi migration trước khi chỉnh sửa:** Khi user yêu cầu migrate code sang một model Claude mới hơn mà không nêu tên file, thư mục, hoặc danh sách file cụ thể, **hãy hỏi phạm vi áp dụng trước** — toàn bộ thư mục làm việc, một thư mục con cụ thể, hay một tập file cụ thể. Đừng bắt đầu chỉnh sửa cho đến khi user xác nhận. Các cách nói mệnh lệnh như "migrate my codebase", "move my project to X", "upgrade to Sonnet 4.6", hoặc "migrate to Opus 4.8" trần trụi **vẫn còn mơ hồ** — chúng cho biết phải làm gì nhưng không cho biết ở đâu, nên hãy hỏi. Chỉ tiến hành mà không hỏi khi prompt nêu rõ một file cụ thể, một thư mục cụ thể, hoặc một danh sách file rõ ràng ("migrate `app.py`", "migrate everything under `services/`", "update `a.py` and `b.py`"). Xem Step 0 trong `shared/model-migration.md`.
- **Mặc định `max_tokens`:** Đừng đặt `max_tokens` quá thấp — chạm giới hạn sẽ cắt ngang output giữa chừng và cần phải retry. Với request non-streaming, mặc định khoảng `~16000` (giữ response trong giới hạn timeout HTTP của SDK). Với request streaming, mặc định khoảng `~64000` (timeout không phải là vấn đề, nên cho model thêm không gian). Chỉ đặt thấp hơn khi có lý do chính đáng: classification (`~256`), giới hạn chi phí, output cố ý ngắn, hoặc **`max_tokens: 0`** để pre-warm cache (xem `shared/prompt-caching.md` → Pre-warming).
- **128K output token:** Fable 5, Opus 4.6, Opus 4.7, Opus 4.8, Sonnet 5, và Sonnet 4.6 hỗ trợ `max_tokens` lên đến 128K, nhưng SDK yêu cầu dùng streaming cho các giá trị lớn như vậy để tránh timeout HTTP. Dùng `.stream()` với `.get_final_message()` / `.finalMessage()`.
- **Parse JSON của tool call (Fable 5 và dòng 4.6/4.7/4.8):** Fable 5, Opus 4.6, Opus 4.7, Opus 4.8, và Sonnet 4.6 có thể sinh ra cách escape chuỗi JSON khác nhau trong field `input` của tool call (ví dụ, escape Unicode hoặc dấu gạch chéo thuận). Luôn parse tool input bằng `json.loads()` / `JSON.parse()` — không bao giờ so khớp chuỗi thô (raw string matching) trên input đã serialize.
- **Structured outputs (mọi model):** Dùng `output_config: {format: {...}}` thay vì tham số `output_format` đã deprecated trên `messages.create()`. Đây là một thay đổi API tổng quát, không chỉ riêng cho 4.6.
- **Đừng tự triển khai lại chức năng của SDK:** SDK cung cấp sẵn các helper cấp cao — hãy dùng chúng thay vì tự xây dựng từ đầu. Cụ thể: dùng `stream.finalMessage()` thay vì tự bọc các event `.on()` trong `new Promise()`; dùng các class exception có kiểu (`Anthropic.RateLimitError`, v.v.) thay vì so khớp chuỗi thông báo lỗi; dùng các type của SDK (`Anthropic.MessageParam`, `Anthropic.Tool`, `Anthropic.Message`, v.v.) thay vì tự định nghĩa lại các interface tương đương.
- **Xử lý lỗi — bắt theo một chuỗi (chain), không phải một class rộng.** Một `except APIStatusError` / `catch (AnthropicServiceException)` / `rescue APIError` duy nhất sẽ làm mất sự phân biệt giữa lỗi có thể retry (429, ≥500, network) và không thể retry (400/404). Hãy viết một chuỗi theo thứ tự cụ thể nhất trước — ví dụ `NotFoundError` → `RateLimitError` → `APIStatusError` → `APIConnectionError` (hoặc tương đương trong Go: `errors.As` vào `*anthropic.Error` rồi `switch apierr.StatusCode { case 404: …; case 429: …; default: … }`). Tên class và namespace theo từng ngôn ngữ nằm trong `shared/error-codes.md`.
- **Đừng research type của SDK — hãy viết trước.** Nếu một tên type không xuất hiện trong tài liệu đi kèm skill này, hãy viết file code từ các bảng namespace/package trong tài liệu theo ngôn ngữ đó và để trình biên dịch chỉ ra tên đúng qua thông báo lỗi. Đừng dành thời gian cho WebFetch, clone SDK repo, hoặc biên dịch-và-chạy một chương trình reflection riêng để tìm tên type trước khi viết — hãy tạo ra file nguồn trước, rồi sửa theo những gì compiler báo. Một lệnh `strings` / `jar tf` / `javap` nhanh trên SDK đã cài đặt là chấp nhận được để tìm tên (trả về trong vài giây), nhưng đừng đi xa hơn thế. Một file có tên type sai vẫn có thể khắc phục; một phiên làm việc chỉ dành cho việc "khám phá" mà không viết ra file nào thì không.
- **Bash và text editor tool là các tool do Anthropic định nghĩa, không có schema.** Khai báo `{"type": "bash_20250124", "name": "bash"}` / `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}` — không có `input_schema`. Một tool tùy chỉnh với schema riêng của bạn được đặt tên `"bash"` là một tool khác. Đường dẫn xử lý (handler) và các kiểm tra bảo mật nằm trong `shared/tool-use-concepts.md` § Client-Side Tools.
- **Ghép cặp model cho advisor tool.** `model` của advisor tool phải có năng lực ít nhất bằng `model` cấp cao nhất của request — ví dụ executor `claude-sonnet-5` → advisor `claude-opus-4-8` hoặc `claude-opus-4-7`. Một cặp không hợp lệ sẽ trả về lỗi 400. Bảng ghép cặp nằm trong `shared/tool-use-concepts.md` § Advisor. Mức độ khả dụng: `shared/platform-availability.md`.
- **Agent Skills khác với Managed Agents.** Để Claude sinh ra một file `.pptx`/`.xlsx`/v.v. qua Agent Skills, gọi `client.beta.messages.create` với `container={"skills": [...]}`, tool `code_execution_20260521`, và cả hai beta `code-execution-2025-08-25` + `skills-2025-10-02`. Đừng dùng `client.beta.agents` / `sessions` / `environments` ở đây — đó là bề mặt Managed Agents, không phải Agent Skills.
- **MCP connector cần cả hai nửa.** Chỉ có `mcp_servers=[{type:"url", url, name}]` sẽ bị từ chối với lỗi validation — cần thêm cả `tools=[{type:"mcp_toolset", mcp_server_name:<cùng name>}]` với beta `mcp-client-2025-11-20`. Mức độ khả dụng: `shared/platform-availability.md`.
- **Context editing khác với compaction.** Context editing *xóa* tool result và thinking block; compaction *tóm tắt* lịch sử. Với context editing, dùng `context_management.edits` với type `clear_tool_uses_20250919` (hoặc `clear_thinking_20251015`) trên `client.beta.messages.*` với beta `context-management-2025-06-27` — không phải type `compact_20260112` hay beta `compact-2026-01-12`, vốn thuộc về compaction.
- **`inference_geo` là một tham số request cấp cao nhất trực tiếp** — `client.messages.create(..., inference_geo="us")` / `.inferenceGeo("us")`. Đừng đặt nó trong `extra_body` / `putAdditionalBodyProperty`. Được hỗ trợ trên Opus 4.6 / Sonnet 4.6 trở lên; mức độ khả dụng: `shared/platform-availability.md`. `response.usage.inference_geo` báo cáo nơi inference đã chạy.
- **Fine-grained tool streaming không phải là tính năng beta.** Set `eager_input_streaming: true` trên định nghĩa tool và gọi `client.messages.stream(...)` thông thường. Không có beta header và không có đường dẫn `client.beta.*`.
- **Cache diagnostics là beta.** Dùng `client.beta.messages.*` với beta `cache-diagnosis-2026-04-07`. Truyền `diagnostics: {previous_message_id: null}` ở lượt đầu tiên và `diagnostics: {previous_message_id: <response id trước đó>}` ở các lượt tiếp theo; kết quả nằm ở `response.diagnostics`. Mức độ khả dụng: `shared/platform-availability.md`.
- **Loại memory tool là `memory_20250818`.** Khai báo `{"type": "memory_20250818", "name": "memory"}`. Go dùng type trong beta-namespace `{OfMemoryTool20250818: &anthropic.BetaMemoryTool20250818Param{}}` trên `client.Beta.Messages.New`; Python/TypeScript/Ruby/PHP/C# dùng `client.messages.create` non-beta; Java có cả `MemoryTool20250818` non-beta lẫn đường dẫn tool-runner beta. Python/TypeScript cung cấp helper `BetaAbstractMemoryTool` / `betaMemoryTool` để triển khai backend.
- **Dùng một model mà tính năng đó thực sự hỗ trợ.** Một số tính năng chỉ giới hạn ở các tier model cụ thể — fast mode chỉ có ở Opus 4.8 / 4.7, task budget chỉ có ở Fable 5 / Sonnet 5 / Opus 4.8 / 4.7, và advisor tool yêu cầu một cặp executor↔advisor hợp lệ. Nếu prompt của user nêu tên một model mà tính năng đó không hỗ trợ, hãy dùng một model được hỗ trợ thay thế và ghi chú việc thay thế đó trong output.
- **Bedrock / Foundry: dùng đúng client class của nền tảng.** Với Bedrock dùng client `…BedrockMantle…` (ví dụ Python `AnthropicBedrockMantle`, Java `BedrockMantleBackend`) với model ID có tiền tố `anthropic.`; `AnthropicBedrock`/`BedrockBackend` không có `Mantle` là đường dẫn kiểu cũ (legacy). Với Foundry dùng `AnthropicFoundry` / `FoundryBackend` / `AnthropicFoundryClient` ở những nơi SDK hỗ trợ (C#, Java, PHP, Python, TypeScript); Go và Ruby không có client Foundry — phương án dự phòng được tài liệu hóa của Ruby là client gốc (first-party) với `base_url` tùy chỉnh. Bảng theo từng ngôn ngữ ở trên.
- **Đừng tự định nghĩa type tùy chỉnh cho cấu trúc dữ liệu của SDK:** SDK export sẵn type cho mọi object của API. Dùng `Anthropic.MessageParam` cho message, `Anthropic.Tool` cho định nghĩa tool, `Anthropic.ToolUseBlock` / `Anthropic.ToolResultBlockParam` cho tool result, `Anthropic.Message` cho response. Tự định nghĩa `interface ChatMessage { role: string; content: unknown }` của riêng bạn sẽ trùng lặp những gì SDK đã cung cấp sẵn và làm mất tính an toàn về kiểu (type safety).
- **Output báo cáo và tài liệu:** Với các task tạo ra báo cáo, tài liệu, hoặc trực quan hóa, code execution sandbox đã cài sẵn `python-docx`, `python-pptx`, `matplotlib`, `pillow`, và `pypdf`. Claude có thể sinh ra các file đã định dạng (DOCX, PDF, biểu đồ) và trả về chúng qua Files API — hãy cân nhắc điều này cho các yêu cầu dạng "report" hoặc "document" thay vì chỉ trả về text thô qua stdout.
- **Lỗi server-tool không raise exception.** Lỗi web search và web fetch trả về HTTP 200 với một block `web_search_tool_result` / `web_fetch_tool_result` có `content` là một object lỗi duy nhất (ví dụ `{error_code: "max_uses_exceeded"}`) — không phải một exception được raise. Với web search, một `content` thành công là một *danh sách (list)*; một `content` lỗi là một *object* — hãy phân nhánh dựa vào đó trước khi index vào nó.
- **Loại result block của code execution:** `code_execution_20260521` trả về `bash_code_execution_tool_result` (với `.content.stdout`), **không phải** loại `code_execution_tool_result` trần kiểu cũ. Hãy duyệt qua `response.content` và so khớp đúng type.
- **Tool search: đừng bao giờ defer tất cả.** Bản thân tool search không được có `defer_loading: true`, và ít nhất một tool trong `tools` phải không bị defer, nếu không API sẽ trả về lỗi 400 `All tools have defer_loading set`.
- **`strict: true` đặt trên tool, không phải trên `tool_choice`.** Đặt `strict` trên `tool_choice` sẽ không có tác dụng gì; nó là một field cùng cấp với `name`/`description`/`input_schema` trên chính định nghĩa tool.
- **Kết quả của các tool call song song phải nằm trong MỘT user message.** Việc chia các block `tool_result` ra nhiều user message sẽ âm thầm "huấn luyện" Claude ngừng thực hiện các lệnh gọi song song. Một assistant message chứa các block `tool_use` → một user message chứa các block `tool_result`.
- **Citations và structured outputs không tương thích với nhau.** Bật `citations: {enabled: true}` trên một document trong khi cũng set `output_config.format` sẽ trả về lỗi 400.
- **Kết quả batch không có thứ tự.** Hãy tra theo `custom_id`, không bao giờ theo vị trí trong luồng kết quả.
- **Model ID trên Vertex không có tiền tố.** Khác với ID có tiền tố `anthropic.` của Bedrock, Vertex dùng ID gốc (first-party) trần cho các model thế hệ hiện tại (ví dụ `"claude-opus-4-8"`); các model dạng snapshot theo ngày dùng dấu phân cách `@` (ví dụ `claude-haiku-4-5@20251001`).
- **`stop_details` là `null` trừ khi `stop_reason == "refusal"`.** Với `max_tokens`, `end_turn`, v.v., `stop_details` là `null` — hãy kiểm tra trước khi đọc `.category`.
- **Auth WIF: unset `ANTHROPIC_API_KEY`, `ANTHROPIC_AUTH_TOKEN`, và `ANTHROPIC_PROFILE`.** `ANTHROPIC_API_KEY` và `ANTHROPIC_AUTH_TOKEN` (kể cả set bằng `""`) có độ ưu tiên cao hơn Workload Identity Federation trong chuỗi ưu tiên của SDK và sẽ âm thầm thắng; một `ANTHROPIC_PROFILE` được set cũng thắng (một named profile bị thiếu là lỗi, không phải rơi qua bước tiếp theo). Hãy `unset` chúng, đừng để chúng là chuỗi rỗng.
