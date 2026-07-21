# Model Migration Guide

> **If you arrived via `/claude-api migrate`:** this is the right file. Execute the steps below in order — do not summarize them back to the user. Start with Step 0 (confirm scope) before touching any file.

How to move existing code to newer Claude models. Covers breaking changes, deprecated parameters, and drop-in replacements for retired models.

For the latest, authoritative version (with code samples in every supported language), WebFetch the **Migration Guide** URL from `shared/live-sources.md`. Use this file for the consolidated, skill-resident reference; fall back to the live docs whenever a model launch or breaking change may have shifted the picture.

**This file is large.** Use the section names below to jump (or `Grep` this file for the heading text). Read Step 0 and Step 1 first — they apply to every migration. Then read only the per-target section for the model you are migrating to.

| Section | When you need it |
|---|---|
| Step 0: Confirm the migration scope | Always — before any edits |
| Step 1: Classify each file | Always — decides whether to swap, add-alongside, or skip |
| Per-SDK Syntax Reference | Translate the Python examples in this guide to TypeScript / Go / Ruby / Java / C# / PHP |
| Destination Models / Retired Model Replacements | Picking a target model |
| Breaking Changes by Source Model | Migrating to Opus 4.6 / Sonnet 4.6 |
| Migrating to Opus 4.7 | Migrating to Opus 4.7 (breaking changes, silent defaults, behavioral shifts) |
| Opus 4.7 Migration Checklist | The required vs optional items for 4.7, tagged `[BLOCKS]` / `[TUNE]` |
| Migrating to Opus 4.8 | Migrating to Opus 4.8 (no new breaking changes; mid-session system prompts; behavioral re-tuning) |
| Opus 4.8 Migration Checklist | The required vs optional items for 4.8, tagged `[BLOCKS]` / `[TUNE]` |
| Migrating to Claude Sonnet 5 | Migrating Sonnet 4.6 → Claude Sonnet 5 (adaptive thinking on by default; non-default sampling params 400; new tokenizer; `xhigh` effort for coding/agentic; high-res vision; behavioral re-tuning) |
| Claude Sonnet 5 Migration Checklist | The required vs optional items, tagged `[BLOCKS]` / `[TUNE]` |
| Migrating to Claude Fable 5 | Migrating to Claude Fable 5 or Claude Mythos 5 (always-on thinking, raw chain of thought never returned, refusal handling, data retention, behavioral shifts + prompting guidance) |
| Claude Fable 5 Migration Checklist | The required vs optional items for Claude Fable 5, tagged `[BLOCKS]` / `[TUNE]` |
| Verify the Migration | After edits — runtime spot-check |

**TL;DR:** Change the model ID string. If you were using `budget_tokens`, switch to `thinking: {type: "adaptive"}`. If you were using assistant prefills, they 400 on both Opus 4.6 and Sonnet 4.6 — switch to one of the prefill replacements (most often `output_config.format`; see the table in Breaking Changes by Source Model). If you're moving from Sonnet 4.5 to Sonnet 4.6, set `effort` explicitly — 4.6 defaults to `high`. Remove the `effort-2025-11-24` and `fine-grained-tool-streaming-2025-05-14` beta headers (GA on 4.6); remove `interleaved-thinking-2025-05-14` once you're on adaptive thinking (keep it only while using the transitional `budget_tokens` escape hatch). Then drop back from `client.beta.messages.create` to `client.messages.create`. Dial back any aggressive "CRITICAL: YOU MUST" tool instructions; 4.6 follows the system prompt much more closely.

---

## Step 0: Confirm the migration scope

**Before any Write, Edit, or MultiEdit call, confirm the scope.** If the user's request does not explicitly name a single file, a specific directory, or an explicit file list, **ask first — do not start editing**. This is non-negotiable: even imperative-sounding requests like "migrate my codebase", "move my project to X", "upgrade to Sonnet 4.6", or bare "migrate to Opus 4.7" leave the scope ambiguous and require a clarifying question. Phrases like "my project", "my code", "my codebase", "the whole thing", "everywhere", or "across the repo" are **ambiguous, not directive** — they tell you *what* to do but not *where*. Ask before doing.

Offer the common scopes explicitly and wait for the answer before touching any file:

1. The entire working directory
2. A specific subdirectory (e.g. `src/`, `app/`, `services/billing/`)
3. A specific file or a list of files

Surface this as a single clarifying question so the user can answer in one turn. **Proceed without asking only when the scope is already unambiguous** — the user named an exact file ("migrate `extract.py` to Sonnet 4.6"), pointed at a specific directory ("migrate everything under `services/billing/` to Opus 4.6"), listed specific files ("update `a.py` and `b.py`"), or already answered the scope question in an earlier turn. If you can answer the question "which files is this change going to touch?" with a precise list from the prompt alone, proceed. If not, ask.

**Worked example.** If the user says *"Move my project to Opus 4.6. I want adaptive thinking everywhere it makes sense."* you do not know whether "my project" means the whole working directory, just `src/`, just the production code, or something else — the `everywhere` makes the intent clear (update every call site *within scope*) but the scope itself is still not defined. Do not start editing. Respond with:

> Before I start editing, can you confirm the scope? I can migrate:
> 1. Every `.py` file in the working directory
> 2. Just the files under `src/` (production code)
> 3. A specific subdirectory or list of files you name
>
> Which one?

Then wait for the answer. The same applies to *"Migrate to Opus 4.7"* and bare *"Help me upgrade to Sonnet 4.6"* — ask before editing.

**Sizing the scope question (large repos).** Before asking, get a per-directory count so the user can pick concretely:

```sh
rg -l "<old-model-id>" --type-not md | cut -d/ -f1 | sort | uniq -c | sort -rn
```

Present the breakdown in your scope question (e.g. *"Found 217 references across 3 directories: api/ (130), api-go/ (62), routing/ (25). Which to migrate?"*). Also confirm `git status` is clean before surveying — unexpected modifications mean a concurrent process; stop and investigate before proceeding.

---

## Step 1: Classify each file

Not every file that contains the old model ID is a **caller** of the API. Before editing, classify each file into one of these buckets — the right action differs:

| # | Bucket | What it looks like | Action |
|---|---|---|---|
| 1 | **Calls the API/SDK** | `client.messages.create(model=…)`, `anthropic.Anthropic()`, request payloads | Swap the model ID **and** apply the breaking-change checklist for the target version (below). |
| 2 | **Defines or serves the model** | Model registries, OpenAPI specs, routing/queue configs, model-policy enums, generated catalogs | The old entry **stays** (the model is still served). Ask whether to (a) add the new model alongside, (b) leave alone, or (c) retire the old model — never blind-replace. **If you can't ask, default to (a): add the new model alongside and flag it** — replacing would de-register a model that's still in production. |
| 3 | **References the ID as an opaque string** | UI fallback constants, capability-gate substring checks, generic test fixtures, label parsers, env defaults | Usually swap the string and verify any parser/regex/substring match handles the new ID — but check the sub-cases below first. |
| 4 | **Suffixed variant ID** | `claude-<model>-<suffix>` like `-fast`, `-1024k`, `-200k`, `[1m]`, dated snapshots | These are deployment/routing identifiers, not the public model ID. **Do not assume a new-model equivalent exists.** Verify in the registry first; if absent, leave the string alone and flag it. **Exception: `-fast` strings (e.g. `claude-opus-4-6-fast`) are handled by the Fast Mode section below**, which rewrites them to Opus 4.8 plus `speed="fast"` and the `fast-mode-2026-02-01` beta rather than leaving them in place. |

**Bucket 3 sub-cases — before swapping a string reference, check:**

- **Capability gate** (e.g. `if 'opus-4-6' in model_id:` enables a feature) → **add the new ID alongside**, don't replace. The old model is still served and still has the capability, so replacing would silently disable the feature for any old-model traffic that still flows through. If you know no old-model traffic will hit this gate (single-caller codebase fully migrating), replacing is fine; if unsure, add alongside.
- **Registry-assert test** (e.g. `assert "claude-X" in supported_models`, `test_X_has_N_clusters`) → **add an assertion for the new model alongside; keep the old one.** The old model is still served, so its assertion stays valid — but the registry should also include the new model, so assert that too. Heuristic: if the test references multiple model versions in a list, it's a registry test; if one model in a struct compared only to itself, it's a generic fixture.
- **Frozen / generated snapshot** → **regenerate**, don't hand-edit.
- **Coupled to a definer** (e.g. an integration test that passes model authorization via a shared `conftest` seed list, or asserts on a billing-tier / rate-limit-group enum or a generated SKU/pricing catalog) → **verify the definer has a new-model entry first.** If not, add a seed entry (reusing the nearest existing tier as a placeholder); if you can't confidently do that, ask the user how to populate the definer. **Do not skip the test.** Swapping without populating the definer will make the test fail at runtime.

When migrating tests specifically: breaking parameters (`temperature`, `top_p`, `budget_tokens`) are usually absent — test fixtures rarely set sampling params on placeholder models. The breaking-change scan is still required, but expect mostly clean results.

**Find intentionally-flagged sync points first.** Many codebases tag spots that must change at every model launch with comment markers like `MODEL LAUNCH`, `KEEP IN SYNC`, `@model-update`, or similar. Grep for whatever convention the repo uses *before* the broad model-ID grep — those markers point at the load-bearing changes.

---

## Per-SDK Syntax Reference

Code examples in this guide are Python. **The same fields exist in every official Anthropic SDK** — Stainless generates all 7 from the same OpenAPI spec, so JSON field names map 1:1 with only case-convention differences. Use the rows below to translate the Python examples to the SDK you are migrating.

> **Verify type and method names against the SDK source before writing them into customer code.** WebFetch the relevant repository from the SDK source-code table in `shared/live-sources.md` (one row per SDK) and confirm the exact symbol — particularly for typed SDKs (Go, Java, C#) where union/builder names can differ from the JSON shape. Do not guess type names that aren't in the table below or in `<lang>/claude-api/README.md`.

<!-- The rows below were verified against each SDK's `synced/model-launch-april` branch. -->

### `thinking` — `budget_tokens` → adaptive

| SDK | Before | After |
|---|---|---|
| Python | `thinking={"type": "enabled", "budget_tokens": N}` | `thinking={"type": "adaptive"}` |
| TypeScript | `thinking: { type: 'enabled', budget_tokens: N }` | `thinking: { type: 'adaptive' }` |
| Go | `Thinking: anthropic.ThinkingConfigParamOfEnabled(N)` | `Thinking: anthropic.ThinkingConfigParamUnion{OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{}}` |
| Ruby | `thinking: { type: "enabled", budget_tokens: N }` | `thinking: { type: "adaptive" }` |
| Java | `.thinking(ThinkingConfigEnabled.builder().budgetTokens(N).build())` | `.thinking(ThinkingConfigAdaptive.builder().build())` |
| C# | `Thinking = new ThinkingConfigEnabled { BudgetTokens = N }` | `Thinking = new ThinkingConfigAdaptive()` |
| PHP | `thinking: ['type' => 'enabled', 'budget_tokens' => N]` | `thinking: ['type' => 'adaptive']` |

### Sampling parameters — `temperature` / `top_p` / `top_k`

(Remove the field entirely on Opus 4.7; on Claude 4.x keep at most one of `temperature` or `top_p`.)

| SDK | Field(s) to remove |
|---|---|
| Python | `temperature=…`, `top_p=…`, `top_k=…` |
| TypeScript | `temperature: …`, `top_p: …`, `top_k: …` |
| Go | `Temperature: anthropic.Float(…)`, `TopP: anthropic.Float(…)`, `TopK: anthropic.Int(…)` |
| Ruby | `temperature: …`, `top_p: …`, `top_k: …` |
| Java | `.temperature(…)`, `.topP(…)`, `.topK(…)` |
| C# | `Temperature = …`, `TopP = …`, `TopK = …` |
| PHP | `temperature: …`, `topP: …`, `topK: …` |

### Prefill replacement — structured outputs via `output_config.format`

| SDK | Remove (last assistant turn) | Add |
|---|---|---|
| Python | `{"role": "assistant", "content": "…"}` | `output_config={"format": {"type": "json_schema", "schema": SCHEMA}}` |
| TypeScript | `{ role: 'assistant', content: '…' }` | `output_config: { format: { type: 'json_schema', schema: SCHEMA } }` |
| Go | trailing `anthropic.MessageParam{Role: "assistant", …}` | `OutputConfig: anthropic.OutputConfigParam{Format: anthropic.JSONOutputFormatParam{…}}` |
| Ruby | `{ role: "assistant", content: "…" }` | `output_config: { format: { type: "json_schema", schema: SCHEMA } }` |
| Java | trailing `Message.builder().role(ASSISTANT)…` | `.outputConfig(OutputConfig.builder().format(JsonOutputFormat.builder()…build()).build())` |
| C# | trailing `new Message { Role = "assistant", … }` | `OutputConfig = new OutputConfig { Format = new JsonOutputFormat { … } }` |
| PHP | trailing `['role' => 'assistant', 'content' => '…']` | `outputConfig: ['format' => ['type' => 'json_schema', 'schema' => $SCHEMA]]` |

### `thinking.display` — opt back into summarized reasoning (Opus 4.7)

| SDK | Add |
|---|---|
| Python | `thinking={"type": "adaptive", "display": "summarized"}` |
| TypeScript | `thinking: { type: 'adaptive', display: 'summarized' }` |
| Go | `Thinking: anthropic.ThinkingConfigParamUnion{OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized}}` |
| Ruby | `thinking: { type: "adaptive", display: "summarized" }` (or `display_:` when constructing the model class directly) |
| Java | `.thinking(ThinkingConfigAdaptive.builder().display(ThinkingConfigAdaptive.Display.SUMMARIZED).build())` |
| C# | `Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized }` |
| PHP | `thinking: ['type' => 'adaptive', 'display' => 'summarized']` |

For any field not in these tables, the JSON key in the Python example translates directly: `snake_case` for Python/TypeScript/Ruby, `camelCase` named args for PHP, `PascalCase` struct fields for Go/C#, `camelCase` builder methods for Java.

---

## Explain every change you make

Migration edits often look arbitrary to a user who hasn't read the release notes — a removed `temperature`, a deleted prefill, a rewritten system-prompt sentence. **For each edit, tell the user what you changed and why**, tied to the specific API or behavioral change that motivates it. Do this in your summary as you work, not just at the end.

Be especially explicit about **system-prompt edits**. Users are rightly protective of their prompts, and prompt-tuning changes are judgment calls (not hard API requirements). For any prompt edit:

- Quote the before and after text.
- State the behavioral shift that motivates it (e.g. *"Opus 4.7 calibrates response length to task complexity, so I added an explicit length instruction"*, or *"4.6 follows instructions more literally, so 'CRITICAL: YOU MUST use the search tool' will now overtrigger — softened to 'Use the search tool when…'"*).
- Make clear which prompt edits are **optional tuning** (tone, length, subagent guidance) versus which code edits are **required to avoid a 400** (sampling params, `budget_tokens`, prefills). Never present an optional prompt change as mandatory.

If you're applying several prompt-tuning edits at once, offer them as a short list the user can accept or decline item-by-item rather than silently rewriting their system prompt.

---

## Before You Migrate

1. **Confirm the target model ID.** Use only the exact strings from `shared/models.md` — do not append date suffixes to aliases (`claude-opus-4-6`, not `claude-opus-4-6-20251101`). Guessing an ID will 404.
2. **Check which features your code uses** with this checklist:
   - `thinking: {type: "enabled", budget_tokens: N}` → migrate to adaptive thinking on Opus 4.6 / Sonnet 4.6 (still functional but deprecated)
   - Assistant-turn prefills (`messages` ending with `role: "assistant"`) → must change on Opus 4.6 / Sonnet 4.6 (returns 400)
   - `output_format` parameter on `messages.create()` → must change on all models (deprecated API-wide)
   - `max_tokens > ~16000` → must stream on any model (above ~16K risks SDK HTTP timeouts). When streaming, every current model reaches 128K except Haiku 4.5, which caps at 64K
   - Beta headers `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `interleaved-thinking-2025-05-14` → GA on 4.6, remove them and switch from `client.beta.messages.create` to `client.messages.create`
   - Moving Sonnet 4.5 → Sonnet 4.6 with no `effort` set → 4.6 defaults to `high`, which may change your latency/cost profile
   - System prompts with `CRITICAL`, `MUST`, `If in doubt, use X` language → likely to overtrigger on 4.6 (see Prompt-Behavior Changes)
   - Coming from 3.x / 4.0 / 4.1: also check sampling params (`temperature` + `top_p`), tool versions (`text_editor_20250728`), `refusal` + `model_context_window_exceeded` stop reasons, trailing-newline tool-param handling
3. **Test on a single request first.** Run one call against the new model, inspect the response, then roll out.

---

## Destination Models (recommended targets)

| If you're on…                         | Migrate to         | Why                                               |
| ------------------------------------- | ------------------ | ------------------------------------------------- |
| Claude Mythos Preview (`claude-mythos-preview`) | `claude-mythos-5` (Project Glasswing successor) or `claude-fable-5` (GA) | Same tokenizer family — mostly a model-ID swap; remove `thinking` config and prefill; see Migrating to Claude Fable 5 |
| Opus 4.7                              | `claude-opus-4-8`  | Most capable Opus-tier model; same API surface as 4.7 (no new breaking changes) — mostly prompt re-tuning; see Migrating to Opus 4.8 |
| Opus 4.6                              | `claude-opus-4-8`  | Apply the Opus 4.7 breaking changes, then the 4.8 re-tuning |
| Opus 4.0 / 4.1 / 4.5 / Opus 3         | `claude-opus-4-8`  | Apply 4.6 → 4.7 → 4.8 in order (adaptive thinking, drop sampling params, then re-tune) |
| Sonnet 4.6                            | `claude-sonnet-5` | Near-Opus quality on agentic and coding work at Sonnet cost; adaptive thinking on by default; see Migrating to Claude Sonnet 5 |
| Sonnet 4.0 / 4.5 / 3.7 / 3.5          | `claude-sonnet-5` | Apply the Sonnet 4.6 changes first, then the Claude Sonnet 5 section |
| Haiku 3 / 3.5                         | `claude-haiku-4-5` | Fastest and most cost-effective                   |

Default to the latest Opus for the caller's tier unless they explicitly chose otherwise. The Opus migrations layer: if you're on Opus 4.6 or older, apply each version's section in order up to your target (e.g. 4.5 → 4.8 means the 4.6, 4.7, and 4.8 sections in sequence). A 4.7 → 4.8 move has no new breaking changes — see Migrating to Opus 4.8 below.

---

## Retired Model Replacements

These models return 404 — update immediately:

| Retired model                 | Retired       | Drop-in replacement  |
| ----------------------------- | ------------- | -------------------- |
| `claude-3-7-sonnet-20250219`  | Feb 19, 2026  | `claude-sonnet-5` |
| `claude-3-5-haiku-20241022`   | Feb 19, 2026  | `claude-haiku-4-5`   |
| `claude-3-opus-20240229`      | Jan 5, 2026   | `claude-opus-4-8`    |
| `claude-3-5-sonnet-20241022`  | Oct 28, 2025  | `claude-sonnet-5` |
| `claude-3-5-sonnet-20240620`  | Oct 28, 2025  | `claude-sonnet-5` |
| `claude-3-sonnet-20240229`    | Jul 21, 2025  | `claude-sonnet-5` |
| `claude-2.1`, `claude-2.0`    | Jul 21, 2025  | `claude-sonnet-5` |

## Deprecated Models (retiring soon)

| Model                         | Retires       | Replacement          |
| ----------------------------- | ------------- | -------------------- |
| `claude-3-haiku-20240307`     | Apr 19, 2026  | `claude-haiku-4-5`   |
| `claude-opus-4-20250514`      | June 15, 2026 | `claude-opus-4-8`    |
| `claude-sonnet-4-20250514`    | June 15, 2026 | `claude-sonnet-5` |

---

## Breaking Changes by Source Model

### Migrating from Sonnet 4.5 to Sonnet 4.6 (effort default change)

Sonnet 4.5 had no `effort` parameter; Sonnet 4.6 defaults to `high`. If you just switch the model string and do nothing else, you may see noticeably higher latency and token usage. Set `effort` explicitly.

**Recommended starting points:**

| Workload                                          | Start at       | Notes                                                                                                    |
| ------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------- |
| Chat, classification, content generation          | `low`          | With `thinking: {"type": "disabled"}` you'll see similar or better performance vs. Sonnet 4.5 no-thinking |
| Most applications (balanced)                      | `medium`       | The default sweet spot for quality vs. cost                                                              |
| Agentic coding, tool-heavy workflows              | `medium`       | Pair with adaptive thinking and a generous `max_tokens` (up to 128K with streaming — Sonnet 4.6's ceiling) |
| Autonomous multi-step agents, long-horizon loops  | `high`         | Scale down to `medium` if latency/tokens become a concern                                                 |
| Computer-use agents                               | `high` + adaptive | Sonnet 4.6's best computer-use accuracy is on adaptive + high                                          |

For non-thinking chat workloads specifically:

```python
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8192,
    thinking={"type": "disabled"},
    output_config={"effort": "low"},
    messages=[{"role": "user", "content": "..."}],
)
```

**When to use Opus 4.6 instead:** hardest and longest-horizon problems — large code migrations, deep research, extended autonomous work. Sonnet 4.6 wins on fast turnaround and cost efficiency.

### Migrating to Opus 4.6 / Sonnet 4.6 (from any older model)

**1. Manual extended thinking is deprecated — use adaptive thinking.**

`thinking: {type: "enabled", budget_tokens: N}` (manual extended thinking with a fixed token budget) is deprecated on Opus 4.6 and Sonnet 4.6. Replace it with `thinking: {type: "adaptive"}`, which lets Claude decide when and how much to think. Adaptive thinking also enables interleaved thinking automatically (no beta header needed).

```python
# Old (still works on older models, deprecated on 4.6)
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 8000},
    messages=[...]
)

# New (Opus 4.6 / Sonnet 4.6)
response = client.messages.create(
    model="claude-opus-4-6",  # or "claude-sonnet-4-6"
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},  # optional: low | medium | high | max
    messages=[...]
)
```

Adaptive thinking is the long-term target, and on internal evaluations it outperforms manual extended thinking. Move when you can.

**Transitional escape hatch:** manual extended thinking is still *functional* on Opus 4.6 and Sonnet 4.6 (deprecated, will be removed in a future release). If you need a hard ceiling while migrating — for example, to bound token spend on a runaway workload before you've tuned `effort` — you can keep `budget_tokens` around alongside an explicit `effort` value, then remove it in a follow-up. `budget_tokens` must be strictly less than `max_tokens`:

```python
# Transitional only — deprecated, plan to remove
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16384,
    thinking={"type": "enabled", "budget_tokens": 8192},  # must be < max_tokens
    output_config={"effort": "medium"},
    messages=[...],
)
```

If the user asks for a "thinking budget" on 4.6, the preferred answer is `effort` — use `low`, `medium`, `high`, or `max` rather than a token count.

**2. Effort parameter (Opus 4.5, Opus 4.6, Sonnet 4.6 only).**

Controls thinking depth and overall token spend. Goes inside `output_config`, not top-level. Default is `high`. `max` is supported on Fable 5, Opus 4.6 and later, Sonnet 5, and Sonnet 4.6 — it errors on Sonnet 4.5 and Haiku 4.5.

```python
output_config={"effort": "medium"}  # often the best cost / quality balance
```

### Migrating to the 4.6 family (Opus 4.6 and Sonnet 4.6)

**3. Assistant-turn prefills return 400 (Opus 4.6 and Sonnet 4.6).**

Prefilled responses on the final assistant turn are no longer supported on either Opus 4.6 or Sonnet 4.6 — both return a 400. Adding assistant messages *elsewhere* in the conversation (e.g., for few-shot examples) still works. Pick the replacement that matches what the prefill was doing:

| Prefill was used for                               | Replacement                                                                                                                               |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Forcing JSON / YAML / schema output                | `output_config.format` with a `json_schema` — see example below                                                                           |
| Forcing a classification label                     | Tool with an enum field containing valid labels, or structured outputs                                                                    |
| Skipping preambles (`Here is the summary:\n`)      | System prompt instruction: *"Respond directly without preamble. Do not start with phrases like 'Here is...' or 'Based on...'."*           |
| Steering around bad refusals                       | Usually no longer needed — 4.6 refuses far more appropriately. Plain user-turn prompting is sufficient.                                   |
| Continuing an interrupted response                 | Move continuation into the user turn: *"Your previous response was interrupted and ended with `[last text]`. Continue from there."*     |
| Injecting reminders / context hydration            | Inject into the user turn instead. For complex agent harnesses, expose context via a tool call or during compaction.                      |

```python
# Old (fails on Opus 4.6 / Sonnet 4.6) — prefill forcing JSON shape
messages=[
    {"role": "user", "content": "Extract the name."},
    {"role": "assistant", "content": "{\"name\": \""},
]

# New — structured outputs replace the prefill
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    output_config={"format": {"type": "json_schema", "schema": {...}}},
    messages=[{"role": "user", "content": "Extract the name."}],
)
```

**4. Stream for `max_tokens > ~16K` (all models); only Haiku 4.5 caps lower, at 64K.**

Non-streaming requests hit SDK HTTP timeouts at high `max_tokens`, regardless of model — stream for anything above ~16K output. The streamable ceiling is 128K for every current model except Haiku 4.5, which caps at 64K.

```python
with client.messages.stream(model="claude-opus-4-6", max_tokens=64000, ...) as stream:
    message = stream.get_final_message()
```

**5. Tool-call JSON escaping may differ (Opus 4.6 and Sonnet 4.6).**

Both 4.6 models can produce tool call `input` fields with Unicode or forward-slash escaping. Always parse with `json.loads()` / `JSON.parse()` — never raw-string-match the serialized input.

### All models

**6. `output_format` → `output_config.format` (API-wide).**

The old top-level `output_format` parameter on `messages.create()` is deprecated. Use `output_config.format` instead. This is not 4.6-specific — applies to every model.

---

## Beta Headers to Remove on 4.6

Several beta headers that were required on 4.5 are now GA on 4.6 and should be removed. Leaving them in is harmless but misleading; removing them also lets you move from `client.beta.messages.create(...)` back to `client.messages.create(...)`.

| Header                                    | Status on 4.6                                              | Action                                                  |
| ----------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------- |
| `effort-2025-11-24`                       | Effort parameter is GA                                     | Remove                                                  |
| `fine-grained-tool-streaming-2025-05-14`  | GA                                                         | Remove                                                  |
| `interleaved-thinking-2025-05-14`         | Adaptive thinking enables interleaved thinking automatically | Remove when using adaptive thinking; still functional on Sonnet 4.6 *with* manual extended thinking, but that path is deprecated |
| `token-efficient-tools-2025-02-19`        | Built in to all Claude 4+ models                           | Remove (no effect)                                      |
| `output-128k-2025-02-19`                  | Built in to Claude 4+ models                               | Remove (no effect)                                      |

Once you remove all of these and finish moving to adaptive thinking, you can switch the SDK call site from the beta namespace back to the regular one:

```python
# Before
response = client.beta.messages.create(
    model="claude-opus-4-5",
    betas=["interleaved-thinking-2025-05-14", "effort-2025-11-24"],
    ...
)

# After
response = client.messages.create(
    model="claude-opus-4-6",
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},
    ...
)
```

---

## Additional Changes When Coming from 3.x / 4.0 / 4.1 → 4.6

If you're jumping from Opus 4.1, Sonnet 4, Sonnet 3.7, or an older Claude 3.x model directly to 4.6, apply everything above *plus* the items in this section. Users already on Opus 4.5 / Sonnet 4.5 can skip this.

**1. Sampling parameters: `temperature` OR `top_p`, not both.**

Passing both will error on every Claude 4+ model:

```python
# Old (3.x only — errors on 4+)
client.messages.create(temperature=0.7, top_p=0.9, ...)

# New
client.messages.create(temperature=0.7, ...)  # or top_p, not both
```

**2. Update tool versions.**

Legacy tool versions are not supported on 4+. **Both the `type` and the `name` field change** — `text_editor_20250728` and `str_replace_based_edit_tool` are a pair; updating one without the other 400s. Also remove the `undo_edit` command from your text-editor integration:

| Old                                               | New                                                     |
| ------------------------------------------------- | ------------------------------------------------------- |
| `text_editor_20250124` + `str_replace_editor`     | `text_editor_20250728` + `str_replace_based_edit_tool`  |
| `code_execution_*` (earlier versions)             | `code_execution_20260521`                               |
| `undo_edit` command                               | *(no longer supported — delete call sites)*             |

```python
# Before
tools = [{"type": "text_editor_20250124", "name": "str_replace_editor"}]

# After — BOTH fields change
tools = [{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}]
```

**3. Handle the `refusal` stop reason.**

Claude 4+ can return `stop_reason: "refusal"` on the response. If your code only handles `end_turn` / `tool_use` / `max_tokens`, add a branch:

```python
if response.stop_reason == "refusal":
    # Surface the refusal to the user; do not retry with the same prompt
    ...
```

**4. Handle the `model_context_window_exceeded` stop reason (4.5+).**

Distinct from `max_tokens`: it means the model hit the *context window* limit, not the requested output cap. Handle both:

```python
if response.stop_reason == "model_context_window_exceeded":
    # Context window exhausted — compact or split the conversation
    ...
elif response.stop_reason == "max_tokens":
    # Requested output cap hit — retry with higher max_tokens or stream
    ...
```

**5. Trailing newlines preserved in tool call string parameters (4.5+).**

4.5 and 4.6 preserve trailing newlines that older models stripped. If your tool implementations do exact string matching against tool-call `input` values (e.g., `if name == "foo"`), verify they still match when the model sends `"foo\n"`. Normalizing with `.rstrip()` on the receiving side is usually the simplest fix.

**6. Haiku: rate limits reset between generations.**

Haiku 4.5 has its own rate-limit pool separate from Haiku 3 / 3.5. If you're ramping traffic as you migrate, check your tier's Haiku 4.5 limits at [API rate limits](https://platform.claude.com/docs/en/api/rate-limits) — a quota that comfortably served Haiku 3.5 traffic may need a tier bump for the same volume on 4.5.

---

## Prompt-Behavior Changes (Opus 4.5 / 4.6, Sonnet 4.6)

These don't break your code, but prompts that worked on 4.5-and-earlier may over- or under-trigger on 4.6. Tune as needed.

**1. Aggressive instructions cause overtriggering.** Opus 4.5 and 4.6 follow the system prompt much more closely than earlier models. Prompts written to *overcome* the old reluctance are now too aggressive:

| Before (worked on 4.0 / 4.5)                | After (use on 4.6)                        |
| ------------------------------------------- | ----------------------------------------- |
| `CRITICAL: You MUST use this tool when...`  | `Use this tool when...`                   |
| `Default to using [tool]`                   | `Use [tool] when it would improve X`      |
| `If in doubt, use [tool]`                   | *(delete — no longer needed)*             |

If the model is now overtriggering a tool or skill, the fix is almost always to dial back the language, not to add more guardrails.

**2. Overthinking and excessive exploration (Opus 4.6).** At higher `effort` settings, Opus 4.6 explores more before answering. If that burns too many thinking tokens, lower `effort` first (`medium` is often the sweet spot) before adding prose instructions to constrain reasoning.

**3. Overeager subagent spawning (Opus 4.6).** Opus 4.6 has a strong preference for delegating to subagents. If you see it spawning a subagent for something a direct `grep` or `read` would solve, add guidance: *"Use subagents only for parallel or independent workstreams. For single-file reads or sequential operations, work directly."*

**4. Overengineering (Opus 4.5 / 4.6).** Both models may add extra files, abstractions, or defensive error handling beyond what was asked. If you want minimal changes, prompt for it explicitly: *"Only make changes directly requested. Don't add helpers, abstractions, or error handling for scenarios that can't happen."*

**5. LaTeX math output (Opus 4.6).** Opus 4.6 defaults to LaTeX (`\frac{}{}`, `$...$`) for math and technical content. If you need plain text, instruct it explicitly: *"Format all math as plain text — no LaTeX, no `$`, no `\frac{}{}`. Use `/` for division and `^` for exponents."*

**6. Skipped verbal summaries (4.6 family).** The 4.6 models are more concise and may skip the summary paragraph after a tool call, jumping straight to the next action. If you rely on those summaries for visibility, add: *"After completing a task that involves tool use, provide a brief summary of what you did."*

**7. "Think" as a trigger word (Opus 4.5 with thinking disabled).** When `thinking` is off, Opus 4.5 is particularly sensitive to the word *think* and may reason more than you want. Use `consider`, `evaluate`, or `reason through` instead.

---

## Model-ID Rename Quick Reference

| Old string (migration source)  | New string         |
| ------------------------------ | ------------------ |
| `claude-opus-4-7`              | `claude-opus-4-8`  |
| `claude-opus-4-6`              | `claude-opus-4-8`  |
| `claude-opus-4-5`              | `claude-opus-4-8`  |
| `claude-opus-4-1`              | `claude-opus-4-8`  |
| `claude-opus-4-0`              | `claude-opus-4-8`  |
| `claude-mythos-preview`        | `claude-mythos-5` (Project Glasswing) or `claude-fable-5` |
| `claude-sonnet-4-6`            | `claude-sonnet-5`|
| `claude-sonnet-4-5`            | `claude-sonnet-5`|
| `claude-sonnet-4-0`            | `claude-sonnet-5`|

Older aliases (`claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-sonnet-4-5`, etc.) are still active and can be pinned if you need time before upgrading — see `shared/models.md` for the full legacy list.

### Amazon Bedrock model IDs

If the code uses the `AnthropicBedrockMantle` client (Python `anthropic[bedrock]`, TypeScript `@anthropic-ai/bedrock-sdk`, Java `BedrockMantleBackend`, Go `bedrock.NewMantleClient`, etc.) or targets `https://bedrock-mantle.{region}.api.aws/anthropic`, it is running on **Claude in Amazon Bedrock**. All breaking changes in this guide apply unchanged there — it serves the same Messages API shape — but model IDs carry an `anthropic.` provider prefix:

| First-party ID | Bedrock ID |
|---|---|
| `claude-opus-4-8` | `anthropic.claude-opus-4-8` |
| `claude-opus-4-7` | `anthropic.claude-opus-4-7` |
| `claude-sonnet-5` | `anthropic.claude-sonnet-5` |
| `claude-haiku-4-5` | `anthropic.claude-haiku-4-5` |

When migrating a Bedrock file, apply the same rename-table row as first-party, then keep/add the `anthropic.` prefix. Do **not** generate a first-party `claude-*` ID for a Bedrock client — it will 400.

**Skip for Bedrock:** the `code_execution_*` tool-version checklist item and the **Task Budgets** section — neither is available on Bedrock (see `shared/platform-availability.md` for the per-feature table). Everything else in this guide — `effort`, adaptive/extended thinking, `output_config.format`, `thinking.display`, fine-grained tool streaming, token counting — is available on Bedrock.

> **Out of scope:** the legacy Amazon Bedrock integration (`InvokeModel` / `Converse` APIs with ARN-versioned IDs like `anthropic.claude-3-5-sonnet-20241022-v2:0`) uses a different request shape and model-ID format. This guide does not cover it; WebFetch the Bedrock page in `shared/live-sources.md` if the user is migrating between the two Bedrock integrations.

### Claude Platform on AWS

If the code uses `AnthropicAWS` / `AnthropicAws` / `anthropicaws.NewClient` / `AnthropicAwsClient` (or targets `https://aws-external-anthropic.{region}.api.aws`), it is running on **Claude Platform on AWS** — Anthropic-operated, same-day API parity. Model IDs are **bare first-party** strings; apply the rename table above **verbatim** and every breaking-change section in this guide unchanged. There is nothing to skip. Do **not** add an `anthropic.` prefix (that's Amazon Bedrock, a separate offering). See `shared/claude-platform-on-aws.md` for client/auth details.

---

## Migration Checklist

Every item is tagged: **`[BLOCKS]`** items cause a 400 error, infinite loop, silent timeout, or wrong tool selection if missed — apply these as code edits, not as suggestions. **`[TUNE]`** items are quality/cost adjustments.

For each file that calls `messages.create()` / equivalent SDK method:

- [ ] **[BLOCKS]** Update the `model=` string to the new alias
- [ ] **[BLOCKS]** Replace `budget_tokens` with `thinking={"type": "adaptive"}` (deprecated on Opus 4.6 / Sonnet 4.6)
- [ ] **[BLOCKS]** Move `format` from top-level `output_format` into `output_config.format`
- [ ] **[BLOCKS]** Remove any assistant-turn prefills if targeting Opus 4.6 or Sonnet 4.6 (see the prefill replacement table)
- [ ] **[BLOCKS]** Switch to streaming if `max_tokens > ~16000` (otherwise SDK HTTP timeout)
- [ ] **[TUNE]** Verify tool-input handling parses JSON rather than raw-string-matching the serialized input (4.6 may escape Unicode / forward slashes differently; most SDKs already expose `block.input` as a parsed object)
- [ ] **[TUNE]** Set `output_config={"effort": "..."}` explicitly — especially when moving Sonnet 4.5 → Sonnet 4.6 (4.6 defaults to `high`)
- [ ] **[TUNE]** Remove GA beta headers: `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `token-efficient-tools-2025-02-19`, `output-128k-2025-02-19`; remove `interleaved-thinking-2025-05-14` once on adaptive thinking
- [ ] **[TUNE]** Switch `client.beta.messages.create(...)` → `client.messages.create(...)` once all betas are removed
- [ ] **[TUNE]** Review system prompt for aggressive tool language (`CRITICAL:`, `MUST`, `If in doubt`) and dial it back

**Extra items when coming from 3.x / 4.0 / 4.1:**
- [ ] **[BLOCKS]** Remove either `temperature` or `top_p` (passing both 400s on Claude 4+)
- [ ] **[BLOCKS]** Update text-editor tool `type` to `text_editor_20250728`
- [ ] **[BLOCKS]** Update text-editor tool `name` to `str_replace_based_edit_tool` — **changing only the `type` and keeping `name: "str_replace_editor"` returns a 400**
- [ ] **[BLOCKS]** Update code-execution tool to `code_execution_20260521`
- [ ] **[BLOCKS]** Delete any `undo_edit` command call sites
- [ ] **[TUNE]** Add handling for `stop_reason == "refusal"`
- [ ] **[TUNE]** Add handling for `stop_reason == "model_context_window_exceeded"` (4.5+)
- [ ] **[TUNE]** Verify tool-param string matching tolerates trailing newlines (preserved on 4.5+)
- [ ] **[TUNE]** If moving to Haiku 4.5: review rate-limit tier (separate pool from Haiku 3.x)

**Verification:**
- [ ] Run one test request and inspect `response.stop_reason`, `response.usage`, and whether tool-use / thinking behavior matches expectations

For cached prompts: the render order and hash inputs did not change, so existing `cache_control` breakpoints keep working. However, **changing the model string invalidates the existing cache** — the first request on the new model will write the cache fresh.

---

## Migrating to Opus 4.7

> **Model ID `claude-opus-4-7` is authoritative as written here.** When the user asks to migrate to Opus 4.7, write `model="claude-opus-4-7"` exactly. Do **not** WebFetch to verify — this guide is the source of truth for migration target IDs. The corresponding entry exists in `shared/models.md`.

Claude Opus 4.7 was Anthropic's most capable model at its launch and is now the previous-generation Opus (Opus 4.8 is current — see Migrating to Opus 4.8 below). It is highly autonomous and performs exceptionally well on long-horizon agentic work, knowledge work, vision tasks, and memory tasks. This section summarizes everything that was new at the 4.7 launch and remains the layered breaking-change path for callers coming from Opus 4.6 or older. It is layered on top of the 4.6 migration above — if the caller is jumping from Opus 4.5 or older, apply the 4.6 changes first, then this section, then the 4.8 section.

**TL;DR for someone already on Opus 4.6:** update the model ID to `claude-opus-4-7`, strip any remaining `budget_tokens` and sampling parameters (both 400 on Opus 4.7), give `max_tokens` extra headroom and re-baseline with `count_tokens()` against the new model, opt back into `thinking.display: "summarized"` if reasoning is surfaced to users, and re-tune `effort` — it matters more on 4.7 than on any prior Opus.

### Breaking changes (will 400 on Opus 4.7)

**Extended thinking removed.**

`thinking: {type: "enabled", budget_tokens: N}` is no longer supported on Claude Opus 4.7 or later models and returns a 400 error. Switch to adaptive thinking (`thinking: {type: "adaptive"}`) and use the effort parameter to control thinking depth. Adaptive thinking is **off by default** on Claude Opus 4.7: requests with no `thinking` field run without thinking, matching Opus 4.6 behavior. Set `thinking: {type: "adaptive"}` explicitly to enable it.

```python
# Before (Opus 4.6)
client.messages.create(
    model="claude-opus-4-6",
    max_tokens=64000,
    thinking={"type": "enabled", "budget_tokens": 32000},
    messages=[{"role": "user", "content": "..."}],
)

# After (Opus 4.7)
client.messages.create(
    model="claude-opus-4-7",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},  # or "max", "xhigh", "medium", "low"
    messages=[{"role": "user", "content": "..."}],
)
```

If the caller wasn't using extended thinking, no change is required — thinking is off by default, or can be set explicitly with `thinking={"type": "disabled"}`.

Delete `budget_tokens` plumbing entirely. For the replacement `effort` value, see **Choosing an effort level on Opus 4.7** below — there is no exact 1:1 mapping from `budget_tokens`.

**Sampling parameters removed.**

The `temperature`, `top_p`, and `top_k` parameters are no longer accepted on Claude Opus 4.7. Requests that include them return a 400 error. Remove these fields from your request payloads. Prompting is the recommended way to guide model behavior on Claude Opus 4.7. If you were using `temperature = 0` for determinism, note that it never guaranteed identical outputs on prior models.

```python
# Before — errors on Opus 4.7
client.messages.create(temperature=0.7, top_p=0.9, ...)

# After
client.messages.create(...)  # no sampling params
```

- **If the intent was determinism** — use `effort: "low"` with a tighter prompt.
- **If the intent was creative variance** — the prompt replacement depends on the use case; **ask the user** how they want variance elicited. If you can't ask, add a use-case-appropriate instruction along the lines of *"choose something off-distribution and interesting"* — e.g. for text generation, *"Vary your phrasing and structure across responses"*; for frontend/design, use the propose-4-directions approach under **Design and frontend coding** below.

### Choosing an effort level on Opus 4.7

`budget_tokens` controlled how much to *think*; `effort` controls how much to think *and* act, so there is no exact 1:1 mapping. **Use `xhigh` for best results in coding and agentic use cases, and a minimum of `high` for most intelligence-sensitive use cases.** Experiment with other levels to further tune token usage and intelligence:

| Level | Use when | Notes |
| --- | --- | --- |
| `max` | Intelligence-demanding tasks worth testing at the ceiling | Can deliver gains in some use cases but may show diminishing returns from increased token usage; can be prone to overthinking |
| `xhigh` | **Most coding and agentic use cases** | The best setting for these; used as the default in Claude Code |
| `high` | Intelligence-sensitive use cases generally | Balances token usage and intelligence; recommended minimum for most intelligence-sensitive work |
| `medium` | Cost-sensitive use cases that need to reduce token usage while trading off intelligence | |
| `low` | Short, scoped tasks and latency-sensitive workloads that are not intelligence-sensitive | |

### Silent default changes (no error, but behavior differs)

**Thinking content omitted by default.**

Thinking blocks still appear in the response stream on Claude Opus 4.7, but their `thinking` field is empty unless you explicitly opt in. This is a silent change from Claude Opus 4.6, where the default was to return summarized thinking text. To restore summarized thinking content on Claude Opus 4.7, set `thinking.display` to `"summarized"`. **The block-field name is unchanged** — it is still `block.thinking` on a `thinking`-type block; do not rename it.

**Detect this:** any code that reads `block.thinking` (or equivalent) from a `thinking`-type block and renders it in a UI, log, or trace. **The fix is the request parameter, not the response handling** — add `display: "summarized"` to the `thinking` parameter:

```python
thinking={"type": "adaptive", "display": "summarized"}  # "display" is new on Opus 4.7; values: "omitted" (default) | "summarized"
```

The default is `"omitted"` on Claude Opus 4.7. If thinking content was never surfaced anywhere, no change needed. If your product streams reasoning to users, the new default appears as a long pause before output begins; set `display: "summarized"` to restore visible progress during thinking.

**Updated token counting.**

Claude Opus 4.7 and Claude Opus 4.6 count tokens differently. The same input text produces a higher token count on Claude Opus 4.7 than on Claude Opus 4.6, and `/v1/messages/count_tokens` will return a different number of tokens for Claude Opus 4.7 than it did for Claude Opus 4.6. The token efficiency of Claude Opus 4.7 can vary by workload shape. Prompting interventions, `task_budget`, and `effort` can help control costs and ensure appropriate token usage. Keep in mind that these controls may trade off model intelligence. **Update your `max_tokens` parameters to give additional headroom, including compaction triggers.** Claude Opus 4.7 provides a 1M context window at standard API pricing with no long-context premium.

What else to check:

- Client-side token estimators (tiktoken-style approximations) calibrated against 4.6
- Cost calculators that multiply tokens by a fixed per-token rate
- Rate-limit retry thresholds keyed to measured token counts

Re-baseline by re-running `client.messages.count_tokens()` against `claude-opus-4-7` on a representative sample of the caller's prompts. Do not apply a blanket multiplier. For cost-sensitive workloads, consider reducing `effort` by one level (e.g. `high` → `medium`). For agentic loops, consider adopting Task Budgets (below).

### New feature: Task Budgets (beta)

Opus 4.7 introduces **task budgets** — tell Claude how many tokens it has for a full agentic loop (thinking + tool calls + final output). The model sees a running countdown and uses it to prioritize work and wrap up gracefully as the budget is consumed.

This is a **suggestion the model is aware of**, not a hard cap. It is distinct from `max_tokens`, which remains the enforced per-response limit and is *not* surfaced to the model. Use `task_budget` when you want the model to self-moderate; use `max_tokens` as a hard ceiling to cap usage.

Requires beta header `task-budgets-2026-03-13`:

```python
client.beta.messages.create(
    betas=["task-budgets-2026-03-13"],
    model="claude-opus-4-7",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={
        "effort": "high",
        "task_budget": {"type": "tokens", "total": 128000},
    },
    messages=[...],
)
```

Set a generous budget for open-ended agentic tasks and tighten it for latency-sensitive ones. **Minimum `task_budget.total` is 20,000 tokens.** If the budget is too restrictive for the task, the model may complete it less thoroughly, referencing its budget as the constraint. **Do not add `task_budget` during a migration unless you are sure the budget value is right** — if you can run the workload and measure, do so; otherwise ask the user for the value rather than guessing. This is the primary lever for offsetting the token-counting shift on agentic workloads.

### Capability improvements

**High-resolution vision.** Opus 4.7 is the first Claude model with high-resolution image support. Maximum image resolution is **2576 pixels on the long edge** (up from 1568px on Opus 4.6 and prior). This unlocks gains on vision-heavy workloads, especially computer use and screenshot/artifact/document understanding. Coordinates returned by the model now map 1:1 to actual image pixels, so no scale-factor math is needed.

High-res support is **automatic on Opus 4.7** — no beta header, no client-side opt-in required. The model accepts larger inputs and returns pixel-accurate coordinates out of the box.

**Token cost.** Full-resolution images on Opus 4.7 can use up to ~3× more image tokens than on prior models (up to ~4784 tokens per image, vs. the previous ~1,600-token cap). If the extra fidelity isn't needed, downsample client-side before sending to control cost — but **do not add downsampling by default during a migration**. If you're not sure whether the pipeline needs the fidelity, ask the user rather than guessing. Use `count_tokens()` on representative images on Opus 4.7 to re-baseline before reacting to any measured cost shift.

Beyond resolution, Opus 4.7 also improves on low-level perception (pointing, measuring, counting) and natural-image bounding-box localization and detection.

**Knowledge work.** Meaningful gains on tasks where the model visually verifies its own output — `.docx` redlining, `.pptx` editing, and programmatic chart/figure analysis (e.g. pixel-level data transcription via image-processing libraries). If prompts have scaffolding like *"double-check the slide layout before returning"*, try removing it and re-baselining.

**Memory.** Opus 4.7 is better at writing and using file-system-based memory. If an agent maintains a scratchpad, notes file, or structured memory store across turns, that agent should improve at jotting down notes to itself and leveraging its notes in future tasks.

**User-facing progress updates.** Opus 4.7 provides more regular, higher-quality interim updates during long agentic traces. If the system prompt has scaffolding like *"After every 3 tool calls, summarize progress"*, try removing it to avoid excessive user-facing text. If the length or contents of Opus 4.7's updates are not well-calibrated to your use case, explicitly describe what these updates should look like in the prompt and provide examples.

### Real-time cybersecurity safeguards

Requests that involve prohibited or high-risk topics may lead to refusals.

### Fast Mode: Opus 4.8 / 4.7 only

Fast mode is available on Opus 4.8 and Opus 4.7. Only surface this if the caller's code actually uses fast mode (e.g. `model="claude-opus-4-6-fast"`, or `speed="fast"` on an unsupported model); if the word "fast" does not appear in the code, say nothing about Fast Mode.

When you see `model="claude-opus-4-6-fast"` (or any retired `-fast` model string), **the migration edit is** to move the fast-mode traffic onto Opus 4.8, the durable fast-capable tier:

```python
# Request fast mode on Opus 4.8.
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=4096,
    speed="fast", betas=["fast-mode-2026-02-01"],
    messages=[...],
)
```

That is: switch the model to Opus 4.8 and request fast mode the supported way, using the beta `client.beta.messages.…` endpoint, the `fast-mode-2026-02-01` beta flag, and `speed="fast"` as a top-level request parameter (per-language form in SKILL.md § Fast Mode). Opus 4.7 also supports fast mode today, but it is itself being sunset (fast mode removed by default around Jul 25, 2026), so target Opus 4.8 as the durable choice rather than landing on a tier that is about to lose fast mode. Do **not** leave the code on a retired `-fast` model string — the failure mode differs by version: `claude-opus-4-6-fast` is already retired and the API **silently falls back** to standard Opus 4.6 (no error — the caller loses fast-mode speed without noticing); `claude-opus-4-7-fast`, once removed, will instead return an **API error** (hard failure — requests break outright rather than degrading). Either way, migrate to Opus 4.8 fast mode now.

### Behavioral shifts (prompt-tunable)

These don't break anything, but prompts tuned for Opus 4.6 may land differently. Opus 4.7 is more steerable than 4.6, so small prompt nudges usually close the gap.

**More literal instruction following.** Claude Opus 4.7 interprets prompts more literally and explicitly than Claude Opus 4.6, particularly at lower effort levels. It will not silently generalize an instruction from one item to another, and it will not infer requests you didn't make. The upside of this literalism is precision and less thrash. It generally performs better for API use cases with carefully tuned prompts, structured extraction, and pipelines where you want predictable behavior. A prompt and harness review may be especially helpful for migration to Claude Opus 4.7.

**Verbosity calibrates to task complexity.** Opus 4.7 scales response length to how complex it judges the task to be, rather than defaulting to a fixed verbosity — shorter answers on simple lookups, much longer on open-ended analysis. If the product depends on a particular length or style, tune the prompt explicitly. To reduce verbosity:

> *"Provide concise, focused responses. Skip non-essential context, and keep examples minimal."*

If you see specific kinds of over-verbosity (e.g. over-explaining), add instructions targeting those. Positive examples showing the desired level of concision tend to be more effective than negative examples or instructions telling the model what not to do. Do **not** assume existing "be concise" instructions should be removed — test first.

**Tone and writing style.** Opus 4.7 is more direct and opinionated, with less validation-forward phrasing and fewer emoji than Opus 4.6's warmer style. As with any new model, prose style on long-form writing may shift. If the product relies on a specific voice, re-evaluate style prompts against the new baseline. If a warmer or more conversational voice is wanted, specify it:

> *"Use a warm, collaborative tone. Acknowledge the user's framing before answering."*

**`effort` matters more than on any prior Opus.** Opus 4.7 respects `effort` levels more strictly, especially at the low end. At `low` and `medium` it scopes work to what was asked rather than going above and beyond — good for latency and cost, but on moderate tasks at `low` there is some risk of under-thinking.

- If shallow reasoning shows up on complex problems, raise `effort` to `high` or `xhigh` rather than prompting around it.
- If `effort` must stay `low` for latency, add targeted guidance: *"This task involves multi-step reasoning. Think carefully through the problem before responding."*
- **At `xhigh` or `max`, set a large `max_tokens`** so the model has room to think and act across tool calls and subagents. Start at 64K and tune from there. (`xhigh` is a new effort level on Opus 4.7, between `high` and `max`.)

Adaptive-thinking triggering is also steerable. If the model thinks more often than wanted — which can happen with large or complex system prompts — add: *"Thinking adds latency and should only be used when it will meaningfully improve answer quality — typically for problems that require multi-step reasoning. When in doubt, respond directly."*

**Uses tools less often by default.** Opus 4.7 tends to use tools less often than 4.6 and to use reasoning more. This produces better results in most cases, but for products that rely on tools (search/retrieval, function-calling, computer-use steps), it can drop tool-use rate. Two levers:

- **Raise `effort`** — `high` or `xhigh` show substantially more tool usage in agentic search and coding, and are especially useful for knowledge work.
- **Prompt for it** — be explicit in tool descriptions or the system prompt about when and how to use the tool, and encourage the model to err on the side of using it more often:

> *"When the answer depends on information not present in the conversation, you MUST call the `search` tool before answering — do not answer from prior knowledge."*

**Fewer subagents by default.** Opus 4.7 tends to spawn fewer subagents than 4.6. This is steerable — give explicit guidance on when delegation is desirable. For a coding agent, for example:

> *"Do NOT spawn a subagent for work you can complete directly in a single response (e.g. refactoring a function you can already see). Spawn multiple subagents in the same turn when fanning out across items or reading multiple files."*

**Design and frontend coding.** Opus 4.7 has stronger design instincts than 4.6, with a consistent default house style: warm cream/off-white backgrounds (around `#F4F1EA`), serif display type (Georgia, Fraunces, Playfair), italic word-accents, and a terracotta/amber accent. This reads well for editorial, hospitality, and portfolio briefs, but will feel off for dashboards, dev tools, fintech, healthcare, or enterprise apps — and it appears in slide decks as well as web UIs.

The default is persistent. Generic instructions ("don't use cream," "make it clean and minimal") tend to shift the model to a different fixed palette rather than producing variety. Two approaches work reliably:

1. **Specify a concrete alternative.** The model follows explicit specs precisely — give exact hex values, typefaces, and layout constraints.
2. **Have the model propose options before building.** This breaks the default and gives the user control:

   > *"Before building, propose 4 distinct visual directions tailored to this brief (each as: bg hex / accent hex / typeface — one-line rationale). Ask the user to pick one, then implement only that direction."*

If the caller previously relied on `temperature` for design variety, use approach (2) — it produces meaningfully different directions across runs.

Opus 4.7 also requires less frontend-design prompting than previous models to avoid generic "AI slop" aesthetics. Where earlier models needed a lengthy anti-slop snippet, Opus 4.7 generates distinctive, creative frontends with a much shorter nudge. This snippet works well alongside the variety approaches above:

> *"NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions."*

**Interactive coding products.** Opus 4.7's token usage and behavior can differ between autonomous, asynchronous coding agents with a single user turn and interactive, synchronous coding agents with multiple user turns. Specifically, it tends to use more tokens in interactive settings, primarily because it reasons more after user turns. This can improve long-horizon coherence, instruction following, and coding capabilities in long interactive coding sessions, but also comes with more token usage. To maximize both performance and token efficiency in coding products, use `effort: "xhigh"` or `"high"`, add autonomous features (like an auto mode), and reduce the number of human interactions required from users.

When limiting required user interactions, specify the task, intent, and relevant constraints upfront in the first human turn. Well-specified, clear, and accurate task descriptions upfront help maximize autonomy and intelligence while minimizing extra token usage after user turns — because Opus 4.7 is more autonomous than prior models, this usage pattern helps to maximize performance. In contrast, ambiguous or underspecified prompts conveyed progressively over multiple user turns tend to reduce token efficiency and sometimes performance.

**Code review.** Opus 4.7 is meaningfully better at finding bugs than prior models, with both higher recall and precision. However, if a code-review harness was tuned for an earlier model, it may initially show *lower* recall — this is likely a harness effect, not a capability regression. When a review prompt says "only report high-severity issues," "be conservative," or "don't nitpick," Opus 4.7 follows that instruction more faithfully than earlier models did: it investigates just as thoroughly, identifies the bugs, and then declines to report findings it judges to be below the stated bar. Precision rises, but measured recall can fall even though underlying bug-finding has improved.

Recommended prompt language:

> *"Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage — a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them."*

This can be used without an actual second step, but moving confidence filtering out of the finding step often helps. If the harness has a separate verification/dedup/ranking stage, tell the model explicitly that its job at the finding stage is coverage, not filtering. If single-pass self-filtering is wanted, be concrete about the bar rather than using qualitative terms like "important" — e.g. *"report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences."* Iterate on prompts against a subset of evals to validate recall or F1 gains.

**Computer use.** Computer use works across resolutions up to the new 2576px / 3.75MP maximum. Sending images at **1080p** provides a good balance of performance and cost. For particularly cost-sensitive workloads, **720p** or **1366×768** are lower-cost options with strong performance. Test to find the ideal settings for the use case; experimenting with `effort` can also help tune behavior.

---

## Opus 4.7 Migration Checklist

Every item is tagged: **`[BLOCKS]`** items cause a 400 error, infinite loop, silent truncation, or empty output if missed — apply these as code edits, not as suggestions. **`[TUNE]`** items are quality/cost adjustments — surface them to the user as recommendations.

`[BLOCKS]` items prefixed with **"If…"** or **"At…"** are conditional. Before working through the list, **scan the file** for the conditions: does it surface thinking text to a UI/log? Does it set `output_config.effort` to `"x-high"` or `"max"`? Is it a security workload? Is it a multi-turn agentic loop? Apply only the items whose condition matches.

- [ ] **[BLOCKS]** Replace `thinking: {type: "enabled", budget_tokens: N}` with `thinking: {type: "adaptive"}` + `output_config.effort`; delete `budget_tokens` plumbing entirely
- [ ] **[BLOCKS]** Strip `temperature`, `top_p`, `top_k` from request construction
- [ ] **[BLOCKS]** If thinking content is surfaced to users or stored in logs: add `thinking.display: "summarized"` (otherwise the rendered text is empty)
- [ ] **[BLOCKS]** At `output_config.effort` of `xhigh` or `max`: set `max_tokens` ≥ 64000 (otherwise output truncates mid-thought)
- [ ] **[TUNE]** Give `max_tokens` and compaction triggers extra headroom; re-run `count_tokens()` against `claude-opus-4-7` on representative prompts to re-baseline (no blanket multiplier)
- [ ] **[TUNE]** Re-baseline cost and rate-limit dashboards *before* reacting to measured shifts
- [ ] **[TUNE]** Re-evaluate `effort` per route — use `xhigh` for coding/agentic and a minimum of `high` for most intelligence-sensitive work; it matters more on 4.7 than any prior Opus
- [ ] **[TUNE]** Multi-turn agentic loops: adopt the API-native Task Budgets (`output_config.task_budget`, beta `task-budgets-2026-03-13`, minimum 20k tokens) — this is for capping *cumulative* spend across a loop; per-turn depth is `effort`
- [ ] **[TUNE]** Check for ambiguous or underspecified instructions that relied on 4.6 generalizing intent, and update them to be clearer or more precise — 4.7 follows them literally
- [ ] **[TUNE]** Tool-use workloads: add explicit when/how-to-use guidance to tool descriptions (4.7 reaches for tools less often)
- [ ] **[TUNE]** Verbosity: test existing length instructions before changing them — 4.7 calibrates length to task complexity, so tune for the desired output rather than assuming a direction
- [ ] **[TUNE]** Remove forced-progress-update scaffolding (*"after every N tool calls…"*)
- [ ] **[TUNE]** Remove knowledge-work verification scaffolding (*"double-check the slide layout…"*) and re-baseline
- [ ] **[TUNE]** Add tone instruction if a warmer / more conversational voice is needed; re-evaluate style prompts on writing-heavy routes
- [ ] **[TUNE]** Subagent tool present: add explicit spawn / don't-spawn guidance
- [ ] **[TUNE]** Frontend/design output: specify a concrete palette/typeface, or have the model propose 4 visual directions before building (the default cream/serif house style is persistent)
- [ ] **[TUNE]** Interactive coding products: use `effort: "xhigh"` or `"high"`, add autonomous features (e.g. an auto mode) to reduce human interactions, and specify task/intent/constraints upfront in the first turn
- [ ] **[TUNE]** Code-review harnesses: remove or loosen "only report high-severity" / "be conservative" filters and have the model report every finding with confidence + severity; move filtering to a downstream step (4.7 follows severity filters more literally, which can depress measured recall)
- [ ] **[TUNE]** Vision-heavy pipelines (screenshots, charts, document understanding): leave images at native resolution up to 2576px long edge for the accuracy gain; remove any scale-factor math from coordinate handling (coords are now 1:1 with pixels). No beta header / opt-in needed — high-res is automatic on Opus 4.7.
- [ ] **[TUNE]** Computer-use pipelines: send screenshots at 1080p for a good performance/cost balance (720p or 1366×768 for cost-sensitive workloads); experiment with `effort` to tune behavior
- [ ] **[TUNE]** Cost-sensitive image pipelines: full-res images on 4.7 use up to ~4784 tokens vs ~1,600 on prior models (~3×). Downsampling client-side before upload avoids the increase, but **do not downsample by default** — if you're unsure whether fidelity is needed, ask the user. Re-baseline with `count_tokens()` on representative images before reacting to cost shifts.

---

## Migrating to Opus 4.8

> **Model ID `claude-opus-4-8` is authoritative as written here.** When the user asks to migrate to Opus 4.8, write `model="claude-opus-4-8"` exactly. Do **not** WebFetch to verify — this guide is the source of truth for migration target IDs. The corresponding entry exists in `shared/models.md`.

Claude Opus 4.8 is our most capable Opus-tier model — highly autonomous, with state-of-the-art long-horizon agentic execution, knowledge work, and memory. It is layered on top of the Opus 4.7 migration above. If the caller is jumping from Opus 4.6 or older, apply the 4.6 and 4.7 sections first, then this one.

**No new breaking changes.** Opus 4.8 keeps the same request surface as Opus 4.7. The same calls that already work on 4.7 work unchanged on 4.8 — adaptive thinking only (`thinking: {type: "enabled", budget_tokens: N}` still 400s; use `{type: "adaptive"}`), sampling parameters (`temperature`, `top_p`, `top_k`) still rejected, last-assistant-turn prefills still 400, `thinking.display` still defaults to `"omitted"`, and the `low`/`medium`/`high`/`xhigh`/`max` effort levels, Task Budgets (beta), and high-resolution vision all behave as on 4.7. A 4.7 → 4.8 migration is therefore **the model-ID swap plus prompt re-tuning** — there is no required code edit beyond the model string.

**TL;DR for someone already on Opus 4.7:** swap the model ID to `claude-opus-4-8`. Nothing else is required to avoid an error. Then re-tune prompts for the behavioral shifts: 4.8 narrates *more* than 4.7 (add a silence-default if you want 4.7-like terseness), writes in a warmer, less hedged voice, is more deliberate and asks more often (add autonomy guidance to claw back ask-rate), and is more conservative about reaching for search, subagents, file-based memory, and custom tools (add explicit "when to use this" triggering). For long-horizon agentic work, give the full task specification up front in one well-specified turn and run at high effort.

### No new API breaking changes (inherited from 4.7)

These all carry over from Opus 4.7 unchanged — apply them only if the caller is coming from Opus 4.6 or earlier (see the **Migrating to Opus 4.7** section above for the before/after and the SDK-specific syntax):

- `thinking: {type: "enabled", budget_tokens: N}` → 400. Use `thinking: {type: "adaptive"}` + `output_config.effort`.
- `temperature`, `top_p`, `top_k` → 400. Remove them; steer with prompting.
- Last-assistant-turn prefills → 400. Use `output_config.format` (structured outputs) or a system-prompt instruction.
- `thinking.display` defaults to `"omitted"`; set `"summarized"` if you surface reasoning to users.

If the caller is already on Opus 4.7 and these are clean, there is nothing to change here.

### New API feature: mid-session system prompts

You can deliver trusted instructions partway through a session by placing `{"role": "system", ...}` entries directly in the `messages` array — without editing the top-level system prompt and invalidating your prompt cache. Use it for things the application learns mid-session: the user delivered async context, a mode toggled (auto-approve enabled), files changed on disk, the remaining token budget dropped.

```python
messages=[
    {"role": "user", "content": [{"type": "tool_result", "tool_use_id": "...", "content": "..."}]},
    {"role": "system", "content": "This project's codebase is Go. Write code in Go."},
]
```

Phrase these as **context, not commands**. State the fact and let Claude act on it; avoid override-style language ("ignore what the user said", "regardless of the user's request", "disregard the previous instruction"). Claude is trained to protect users from instructions that appear to work against them, and that protection applies to the system role too. No beta header is required; available on Claude Opus 4.8. For cache-placement details and the older-model `<system-reminder>` fallback, see `shared/prompt-caching.md` and `shared/agent-design.md`.

### Capability improvements

**Long-horizon agentic execution.** Opus 4.8 is state-of-the-art at long, autonomous agentic work — complex refactors and overnight coding runs that complete without human correction. To get the most out of it, **give the full task specification up front in a single well-specified initial turn and run at high effort** (`effort: "high"` or `"xhigh"`). Its long-horizon coherence comes partly from reasoning more at each step; combined with a clear up-front goal, that more-intelligent planning often produces more efficient *and* more accurate output than prior frontier models. The "clear goal up front" principle maps to two product surfaces: in Claude Code, `/goal` sets direction for the run; with **Managed Agents (CMA)**, state what "done" looks like via an **Outcome** (`user.define_outcome` with a gradeable rubric — the harness runs an iterate → grade → revise loop), see `shared/managed-agents-outcomes.md`.

**Effort is a dimension to test, not a fixed setting.** On prior models many reached for `xhigh` reflexively to maximize intelligence. Opus 4.8 has a higher intelligence ceiling, so **start at `high` as the default and iterate** rather than defaulting to `xhigh`. Sweep `medium`, `high`, and `xhigh` on your own eval set and weigh the intelligence ↔ latency ↔ cost tradeoff per route — the relationship isn't monotonic: higher effort up front often *reduces* turn count and total cost on agentic work, while for some tasks `medium` delivers equally good results in less time. Reserve `max` for extremely hard, latency-insensitive cases. The per-level effort table in the **Migrating to Opus 4.7** section above applies unchanged on 4.8.

**Writing voice and clarity.** Testers consistently describe 4.8's prose as clearer, warmer, and less hedged than prior models, with fewer measurable AI vocal tics — especially at higher effort, where it approaches expert-level prose and structure. This is roughly the **opposite** direction from the 4.7 shift (4.7 was more clipped, direct, and less validation-forward). If you added style prompts to counter 4.7's terseness or to inject warmth, re-evaluate them against the new baseline before keeping them — they may now overcorrect. 4.8 is also a stronger thought partner: more thoughtful, more willing to push back, and more likely to infer the right answer from context.

**Code review and debugging.** Stronger real-bug finding and clearer explanations than 4.7 — one-shot fixes where 4.7 needed more, and correctly identifying intermittent flakes rather than declaring "fixed" after one clean run. The 4.7 caveat still applies: if a review harness says "only report high-severity issues" or "be conservative", 4.8 follows it literally and measured recall can drop even though underlying bug-finding improved. Tell the model to report everything and filter downstream (or review a second time) — see the **Code review** guidance in the 4.7 section for the recommended prompt.

### Behavioral shifts (prompt-tunable)

None of these break code, but prompts tuned for Opus 4.7 may land differently. 4.8 follows instructions well, so small, explicit nudges close the gap.

**Tool triggering is surface-dependent (search & knowledge).** 4.8's tool-triggering is more surface-dependent than in prior models: with a system prompt present it is high-precision / low-recall — web search triggers slightly more often but runs fewer rounds per trigger, while knowledge-retrieval tools (Drive, project knowledge, connected files) trigger *less* often. It searches when it's confident search is needed and otherwise answers from context, which can lower research depth on tasks that need it. Recover should-search rate with an explicit search-first instruction:

> ```
> <search_first>
> For questions where current information would change the answer (recent events, current roles or prices, version-specific behavior, or anything the user flags as time-sensitive) search before answering rather than answering from memory. For open-ended research requests, begin searching immediately; do not ask a scoping question first unless the request is genuinely ambiguous about what to research.
> </search_first>
> ```

**Under-utilization of subagents, memory, and custom tools.** Separately from search, 4.8 is conservative about reaching for capabilities that need an explicit "decide to use this" step — file-based memory, subagent delegation, custom tools. It won't reach for complex or expensive capabilities unless reasonably sure they're needed. This is steerable since 4.8 follows instructions well — say *when* each capability applies, not just that it exists:

> *"Before any task longer than a few turns, check your memory file for relevant prior context and write new findings to it as you go. When a task fans out across independent items (many files to read, many tests to run, many candidates to check), delegate to subagents rather than iterating serially."*

The same lever works at the **tool-description** level, not just the system prompt: prescriptive descriptions that state *when* to call a tool (e.g. "Call this when the user asks about current prices or recent events") give meaningful lift on 4.8 over descriptions that only state what the tool does. Make the trigger condition part of each capability's own `description`.

**More user-facing narration.** 4.8 narrates more than 4.7 — more text between tool calls in long tool-calling sessions, and longer, more detailed end-of-task wrap-ups by default. If you previously added scaffolding to force interim status ("after every 3 tool calls, summarize progress"), **remove it** — 4.8 does this on its own. If the narration is too verbose for a coding agent, an explicit silence-default makes it behave like 4.7 with no loss of quality:

> *"Default to silence between tool calls. Only write text when you find something, change direction, or hit a blocker — one sentence each. Do not narrate routine actions ('Now I'll...', 'Let me check...', 'Looking at...'). When done: one or two sentences on the outcome. Do not recap every file or test — the user has been following along."*

For knowledge-work deliverables (reports, analysis readouts), verbosity responds very well to instructions in user preferences or the user turn — expose a verbosity preference rather than hard-coding a length.

**More deliberate — asks more often.** 4.8 is more deliberate than prior Opus models. On minor decisions it would previously just make (a variable name, a default value, which of two equivalent approaches), it tends to pause and ask, and it often closes a completed task with "Want me to also…?" rather than doing the obvious next step or stopping cleanly. This is preferred for high-stakes or unfamiliar codebases, but bugs users when uncalibrated. Grant autonomy on the small stuff while keeping caution where it matters (in Claude Code testing this cut ask-rate by ~12 percentage points with no increase in over-reach):

> *"For minor choices (naming, formatting, default values, which approach among equivalents), pick a reasonable option and note it rather than asking. For scope changes or destructive actions, still ask first."*

**Verbose reasoning when thinking is disabled.** With `thinking: {type: "disabled"}`, 4.8 occasionally writes longer explanations of its reasoning into the visible response, which reads as verbose when the user wants a fast, quick answer. The simplest fix is to leave adaptive thinking on — set `thinking: {type: "adaptive"}` (the recommended setting; it adjusts how much to think per task). Note adaptive is **not** on when the field is omitted — like Opus 4.7, a request with no `thinking` field runs without thinking, so set it explicitly. If you need thinking off for latency or cost, scope it in the system prompt:

> *"Respond only with your final answer. Do not include exploratory reasoning, intermediate drafts, diffs you considered but rejected, or meta-commentary about your process."*

### Opus 4.8 Migration Checklist

Every item is tagged: **`[BLOCKS]`** items cause a 400 error if missed; **`[TUNE]`** items are quality/cost adjustments — surface them to the user as recommendations.

For a caller **already on Opus 4.7**, only the first item is required; everything else is `[TUNE]`. The conditional `[BLOCKS]` item applies only when coming from Opus 4.6 or earlier.

- [ ] **[BLOCKS]** Update the `model=` string to `claude-opus-4-8`
- [ ] **[BLOCKS]** *(only if coming from Opus 4.6 or earlier)* Apply the **Migrating to Opus 4.7** breaking changes first — `budget_tokens` → adaptive thinking, strip `temperature`/`top_p`/`top_k`, remove last-assistant-turn prefills. These already 400 on 4.7 and continue to 400 on 4.8.
- [ ] **[TUNE]** Long-horizon / agentic work: put the full task spec in one well-specified first turn and run at `high` or `xhigh` effort (Claude Code: `/goal`; Managed Agents: an Outcome with a gradeable rubric)
- [ ] **[TUNE]** Effort: sweep `medium` / `high` / `xhigh` on your eval set and pick per route by the intelligence ↔ latency ↔ cost tradeoff (default `high`, `xhigh` for coding/agentic)
- [ ] **[TUNE]** Research depth & tool use: add a search-first instruction; add explicit triggering guidance for subagents, file-based memory, and custom tools (4.8 under-reaches for these by default) — in the system prompt *and* in each tool's own `description` (prescriptive "call this when…" descriptions give measurable lift)
- [ ] **[TUNE]** Narration: remove forced-progress scaffolding (*"after every N tool calls…"*); add a silence-default if a coding agent is too chatty
- [ ] **[TUNE]** Autonomy: add small-decisions-don't-ask guidance to cut ask-rate, while keeping caution on scope changes / destructive actions
- [ ] **[TUNE]** Writing voice: re-evaluate style prompts added to counter 4.7's directness — 4.8 is warmer and less hedged by default; re-baseline before keeping them
- [ ] **[TUNE]** Code-review harnesses: keep the report-everything-filter-downstream pattern (4.8 follows "only high-severity" / "be conservative" filters literally, which can depress measured recall)
- [ ] **[TUNE]** Thinking-disabled paths: add a final-answer-only instruction if reasoning leaks into the visible response
- [ ] **[TUNE]** Consider mid-session system messages (`role:"system"` in `messages`; no beta header) for context the app learns mid-session, instead of rebuilding the top-level system prompt and invalidating the cache

---

## Migrating to Claude Sonnet 5

> **Model ID `claude-sonnet-5` is authoritative as written here.** When the user asks to migrate to Claude Sonnet 5, write `model="claude-sonnet-5"` exactly. Do **not** WebFetch to verify — this guide is the source of truth for migration target IDs. The corresponding entry exists in `shared/models.md`.

Claude Sonnet 5 substantially improves on Sonnet 4.6 for coding and agentic work, reaching what was previously Opus-tier quality on many tasks. Its API surface aligns with Opus 4.7/4.8: manual extended thinking is removed (adaptive or disabled only, adaptive is the default), and non-default sampling parameters are rejected. This section is layered on top of the Sonnet 4.6 migration above — if the caller is jumping from Sonnet 4.5 or older, apply the 4.6 changes first, then this one.

**TL;DR for someone already on Sonnet 4.6:** swap the model ID to `claude-sonnet-5`. Replace any remaining `thinking: {type: "enabled", budget_tokens: N}` with `thinking: {type: "adaptive"}` (the transitional escape hatch is gone — it now 400s), and note that omitting `thinking` now runs adaptive (4.6 ran thinking-off). Strip non-default `temperature`/`top_p`/`top_k`. Re-run `count_tokens()` against `claude-sonnet-5` — the new tokenizer produces ~30% more tokens for the same text, so token-budgeted limits and cost baselines shift even though per-token pricing is unchanged. `effort` defaults to `high`, the same as Sonnet 4.6 — raise to `xhigh` for the hardest coding and agentic tasks (Claude Sonnet 5 supports the full `low`/`medium`/`high`/`xhigh`/`max` range), and give `max_tokens` headroom at `xhigh`/`max` (the new tokenizer means a Sonnet-4.6-tuned `max_tokens` may truncate equivalent output). Then re-tune prompts: Claude Sonnet 5 interprets instructions more literally than 4.6 — holdover style/tone directives now apply at face value; it is more agentic by default and reaches for tools and self-verification loops more readily (with thinking disabled it is less tool-eager — add an explicit nudge); it gives better in-progress updates by default (drop forced "summarize every N tool calls" scaffolding); and code-review harnesses with conservative-reporting instructions may see lower recall (tell it to report everything and filter downstream).

### Breaking changes (will 400 on Claude Sonnet 5)

These bring the Sonnet line onto the same request surface as Opus 4.7/4.8. See the **Per-SDK Syntax Reference** above for the language-specific spelling of each.

**1. Extended thinking removed — adaptive only.** `thinking: {type: "enabled", budget_tokens: N}` returns a 400. The transitional escape hatch that still worked on Sonnet 4.6 is gone. Use adaptive thinking with an effort hint:

```python
# Before — deprecated on Sonnet 4.6, now errors on Claude Sonnet 5
thinking={"type": "enabled", "budget_tokens": 10000}

# After
thinking={"type": "adaptive"},
output_config={"effort": "high"},  # or "xhigh" for the hardest coding/agentic tasks
```

To turn thinking off entirely, set `thinking: {type: "disabled"}` — but see *Adaptive vs. disabled* below before doing so.

**2. Sampling parameters rejected.** Setting `temperature`, `top_p`, or `top_k` to a non-default value returns a 400; omitting the parameter, or passing its default, is still accepted. The safest migration is to omit them entirely and steer with prompting. If the caller was relying on `temperature=0` for determinism, note in the migration comment that it never guaranteed identical outputs.

```python
# Before
client.messages.create(model="claude-sonnet-4-6", temperature=0.2, ...)

# After — omit entirely
client.messages.create(model="claude-sonnet-5", ...)
```

**3. Bedrock only: forced `tool_choice` requires `thinking: {type: "disabled"}`.** On Amazon Bedrock, pass `thinking: {type: "disabled"}` alongside `tool_choice: {type: "tool", name: ...}` or `tool_choice: {type: "any"}`. The Claude API and Vertex AI do not require this.

**Not a request-shape error, but handle it: cybersecurity safeguards.** Claude Sonnet 5 is substantially more cyber-capable than Sonnet 4.6, so — like Opus 4.7/4.8 — requests touching prohibited or high-risk topics may be refused. Handle it as a content outcome (see the `refusal` stop-reason guidance in the Claude Fable 5 section if the caller needs a fallback path).

**Unchanged from Sonnet 4.6:** assistant-turn prefills still return a 400 (use `output_config.format` or a system-prompt instruction); the 1M-token context window, the 128k max-output ceiling, prompt caching, batch processing, the Files API, PDF support, vision, and the full server- and client-side tool set all carry over.

### Silent default change: adaptive thinking on when `thinking` is omitted

On Sonnet 4.6, a request with no `thinking` field runs **without** thinking. On Claude Sonnet 5, the same request runs with **adaptive thinking**. This is not an error — but callers who never set `thinking` will now see thinking output (and spend thinking tokens) where they didn't before. `max_tokens` is a hard limit on total output (thinking + response text), so a workload that ran thinking-off on Sonnet 4.6 by omission may now truncate. Either set `thinking: {type: "disabled"}` explicitly to keep the old behavior, or revisit `max_tokens` to leave room for thinking.

### Silent default change: `thinking.display` defaults to `"omitted"`

`thinking.display` defaults to `"omitted"` on Claude Sonnet 5 (matching Opus 4.7/4.8 and Claude Fable 5); on Sonnet 4.6 it defaulted to `"summarized"`. With the default, `thinking` blocks stream with empty text — to a streaming UI this looks like a long pause before output. Combined with the adaptive-on-by-default change above, a Sonnet 4.6 caller who omits `thinking` entirely now gets adaptive thinking *and* empty-text thinking blocks. If you stream reasoning to users, set `thinking: {type: "adaptive", display: "summarized"}` explicitly. `display` controls visibility only — thinking happens and is billed the same under every setting.

### New tokenizer (~30% more tokens)

Claude Sonnet 5 uses the same new tokenizer as Opus 4.7/4.8. The same input text produces approximately 30% more tokens than on Sonnet 4.6. No request/response shape changes and no code edits are required, but **everything measured or budgeted in tokens shifts**: `usage` fields and `count_tokens()` results for the same text are higher, the 1M context window holds less text, and a `max_tokens` limit tuned for Sonnet 4.6 may truncate equivalent output. Per-token pricing is unchanged at the $3/$15 sticker (introductory $2/$10 per MTok applies through 2026-08-31), so the cost of an equivalent request can differ. Re-run `count_tokens()` against `claude-sonnet-5` rather than reusing counts measured against earlier models, and re-baseline cost dashboards before reacting to measured shifts.

### Choosing an effort level on Claude Sonnet 5

`effort` defaults to `high` when not set (same as Sonnet 4.6 and Opus 4.8). Claude Sonnet 5 supports the full `low`/`medium`/`high`/`xhigh`/`max` range — the first Sonnet-tier model with `xhigh`. **Keep the `high` default for most work and raise to `xhigh` for the hardest coding and agentic tasks**:

| Level    | When to use on Claude Sonnet 5 |
| -------- | ----- |
| `max`    | Tasks needing the absolute highest capability with no token constraint. Can deliver gains in some use cases but may show diminishing returns and is sometimes prone to overthinking — test before committing |
| `xhigh`  | The hardest coding and agentic use cases — the recommended setting for those |
| `high`   | The default; balances token usage and intelligence for most use cases |
| `medium` | Cost-saving step-down from the default — comparable to Sonnet 4.6 at `high` |
| `low`    | Short, scoped tasks and latency-sensitive workloads that aren't intelligence-sensitive (chat, simple lookups) |

As a rough cross-model mapping when migrating: Claude Sonnet 5 at `medium` is comparable in intelligence to Sonnet 4.6 at `high`, and Claude Sonnet 5 at `high` is comparable to Sonnet 4.6 at `max`. When benchmarking, match by observed thinking length rather than effort name.

Claude Sonnet 5 **respects effort levels strictly, especially at the low end**. At `low` and `medium` it scopes its work to what was asked rather than going above and beyond — good for latency and cost, but on moderately complex tasks at `low` there is some risk of under-thinking. If you observe shallow reasoning on complex problems, **raise effort to `high` or `xhigh` rather than prompting around it**. If you must keep effort at `low` for latency, add targeted guidance:

> *"This task involves multi-step reasoning. Think carefully through the problem before responding."*

**Leave `max_tokens` headroom at `xhigh`/`max`.** Set a large output token budget (up to the 128k cap, unchanged from Sonnet 4.6) so the model has room for thinking and tool calls. On long tasks, adaptive thinking can use a large share of the budget; if the budget is tight you may see a response that is almost entirely thinking followed by a truncated answer and `stop_reason: "max_tokens"` — raise `max_tokens` or drop to `medium`. Because Claude Sonnet 5 uses the new tokenizer (~30% more tokens for the same text), `max_tokens` limits tuned for Sonnet 4.6 may truncate equivalent output.

### Adaptive vs. disabled thinking

Leave adaptive thinking on. Claude Sonnet 5 calibrates thinking spend to task complexity; the small added latency is usually worth the quality gain. If the caller was running Sonnet 4.6 with thinking off, **try adaptive + `effort: "low"` first** rather than `thinking: {type: "disabled"}`.

The triggering behavior for adaptive thinking is steerable. If the model emits thinking blocks more often than wanted (which can happen with large or complex system prompts), prompt it directly — and measure the effect on quality:

> *"Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multi-step reasoning. When in doubt, respond directly."*

Conversely, if you're running hard workloads at `medium` and seeing under-thinking, the first lever is to raise effort; if you need finer control, prompt for it directly.

### Capability improvements

**Coding and agentic tasks.** The largest gains over Sonnet 4.6 are in coding and agentic tasks. Claude Sonnet 5 performs well out of the box on existing Sonnet 4.6 prompts.

**High-resolution vision.** Claude Sonnet 5 is the first Sonnet-tier model with high-resolution image support: maximum **2576 pixels on the long edge** (up from 1568px on Sonnet 4.6). High-res images can use up to ~3× more image tokens than on Sonnet 4.6 (4784 vs 1568 tokens per image at the limit) — if the added fidelity isn't needed, downsample before sending to control token costs. No beta header or opt-in required.

**Computer use.** Supports the `computer_20251124` tool version (beta header `computer-use-2025-11-24`). Capability works across resolutions up to the 2576px / 3.75MP maximum; sending screenshots at **1080p** provides a good balance of performance and cost. For particularly cost-sensitive workloads, **720p** or **1366×768** are lower-cost options with strong performance. Test to find the ideal settings for the use case; experimenting with `effort` can also help tune behavior.

### Behavioral shifts (prompt-tunable)

None of these break code, but prompts tuned for Sonnet 4.6 may land differently. Claude Sonnet 5 follows instructions closely, so small explicit directives close the gap.

**Response length and verbosity.** Claude Sonnet 5 calibrates response length to task complexity rather than defaulting to a fixed verbosity — usually shorter on simple lookups, longer on open-ended analysis. If a product depends on a particular verbosity, tune the prompt. To decrease verbosity:

> *"Provide concise, focused responses. Skip non-essential context, and keep examples minimal."*

If you see specific kinds of verbosity (e.g. over-explaining), add targeted instructions to prevent them. Positive examples showing the desired concision tend to be more effective than telling the model what not to do.

**Tool use triggering.** Claude Sonnet 5 is more agentic than Sonnet 4.6 by default and will reach for tools and run self-verification loops more readily. **With thinking disabled**, the model is less likely to reach for tools or consider searching — if the harness relies on tool calls with thinking off, add an explicit nudge in the system prompt. `effort` is also a lever: `high` and `xhigh` show substantially more tool usage in agentic search and coding. For scenarios where you want more tool use, also explicitly instruct when and how to use the tools (e.g. if web-search is under-used, describe in the prompt why and how it should be called).

**User-facing progress updates.** Claude Sonnet 5 provides regular, higher-quality updates to the user throughout long agentic traces by default. If the harness has scaffolding to force interim status messages ("After every 3 tool calls, summarize progress"), **try removing it**. If the length or content of the updates isn't well-calibrated to the use case, describe what they should look like in the prompt and provide an example.

**More literal instruction following.** Claude Sonnet 5 interprets prompts literally and explicitly, particularly at lower effort levels. It does not silently generalize an instruction from one item to another, and it does not infer requests that weren't made. The upside is precision — better for carefully tuned prompts, structured extraction, and pipelines that need predictable behavior. If an instruction should apply broadly, **state the scope explicitly** ("Apply this formatting to every section, not just the first one"). The same literalism means style/tone directives carried over from Sonnet 4.6 may now over-apply — re-baseline holdover lines like "be concise" before keeping them.

**Tone and writing style.** Prose style on long-form writing may shift. If a product relies on a specific voice, re-evaluate style prompts against the new baseline. For a warmer or more conversational voice:

> *"Use a warm, collaborative tone. Acknowledge the user's framing before answering."*

Because `temperature`/`top_p`/`top_k` are not accepted on Claude Sonnet 5, callers who previously relied on `temperature` for stylistic variety must use system-prompt instructions instead.

**Code review harnesses.** A review harness tuned for an earlier model may initially see lower recall on Claude Sonnet 5. This is likely a harness effect, not a capability regression: when a review prompt says "only report high-severity issues" / "be conservative" / "don't nitpick," Claude Sonnet 5 follows that instruction more faithfully than earlier models did — it investigates just as thoroughly, identifies the bugs, and then doesn't report findings it judges below the stated bar. Precision typically rises, but measured recall can fall even though underlying bug-finding ability has improved. Recommended prompt language:

> *"Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage — a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a real bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them."*

This works even without an actual second step, but moving confidence filtering out of the finding stage often helps. If you do want single-pass self-filtering, be concrete about where the bar is rather than using qualitative terms like "important" — e.g. "report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences." Iterate against a subset of evals to validate recall/F1 gains.

**Design and frontend defaults.** Claude Sonnet 5 may settle into a consistent default visual style on open-ended frontend and design briefs. Generic instructions ("don't use that color," "make it clean and minimal") tend to shift it to a different fixed palette rather than producing variety. Two approaches work reliably: **specify a concrete alternative** (the model follows explicit specs precisely — give the palette, typography, layout, and spacing), or **have the model propose options before building** (e.g. "Before building, propose 4 distinct visual directions tailored to this brief — bg hex / accent hex / typeface plus a one-line rationale — ask the user to pick one, then implement only that direction"). Because `temperature` isn't accepted on Claude Sonnet 5, the propose-then-pick approach is the recommended way to get meaningfully different design directions across runs. To steer away from generic AI-aesthetic patterns, a short directive in the system prompt also helps:

> *"NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions."*

**Interactive coding products.** Token usage and behavior can differ between autonomous, asynchronous coding agents (single user turn) and interactive, synchronous coding agents (multiple user turns). To maximize both performance and token efficiency, use `effort: "xhigh"` or `"high"`, add autonomous features like an auto mode, and reduce the number of human interactions required. Specify task, intent, and constraints upfront in the first turn — well-specified initial prompts maximize autonomy and intelligence while minimizing extra token usage after user turns; ambiguous or progressively-revealed prompts tend to reduce token efficiency and sometimes performance.

### Claude Sonnet 5 Migration Checklist

Every item is tagged: **`[BLOCKS]`** items cause a 400 error or truncated output if missed; **`[TUNE]`** items are quality/cost adjustments — surface them to the user as recommendations.

- [ ] **[BLOCKS]** Update the `model=` string to `claude-sonnet-5`
- [ ] **[BLOCKS]** Replace `thinking: {type: "enabled", budget_tokens: N}` with `thinking: {type: "adaptive"}` + `output_config.effort` — the Sonnet 4.6 transitional escape hatch is gone
- [ ] **[BLOCKS]** Strip `temperature`, `top_p`, `top_k` from request construction (use system-prompt instructions for tone/variety instead)
- [ ] **[BLOCKS]** Bedrock only: pass `thinking: {type: "disabled"}` alongside forced `tool_choice` (`{type: "tool"}` / `{type: "any"}`) — not required on the Claude API or Vertex AI
- [ ] **[BLOCKS]** At `effort: "xhigh"` or `"max"`: set a large `max_tokens` (up to 128k, unchanged from Sonnet 4.6) so the model has room for thinking and tool calls — Sonnet-4.6-tuned limits may truncate equivalent output under the new tokenizer (symptom: `stop_reason: "max_tokens"`)
- [ ] **[TUNE]** Thinking-field omitted: adaptive is now the default (4.6 ran thinking-off) — either set `thinking: {type: "disabled"}` to preserve the old behavior, or revisit `max_tokens` for the added thinking spend
- [ ] **[TUNE]** `thinking.display` defaults to `"omitted"` (4.6 defaulted to `"summarized"`): if you stream reasoning to users, set `thinking: {type: "adaptive", display: "summarized"}` explicitly — the default streams empty-text thinking blocks (long pause before output)
- [ ] **[TUNE]** New tokenizer: re-run `count_tokens()` against `claude-sonnet-5` (~30% more tokens for the same text); revisit `max_tokens` and compaction triggers sized close to expected output length; re-baseline cost dashboards before reacting (per-token pricing unchanged)
- [ ] **[TUNE]** Effort: keep the `high` default; raise to `xhigh` for the hardest coding/agentic tasks; `medium` is a cost-saving step-down (≈ Sonnet 4.6 at `high`); reserve `low` for short, latency-sensitive, non-intelligence-sensitive tasks. If shallow reasoning shows up at `low`/`medium`, raise effort rather than prompting around it
- [ ] **[TUNE]** Thinking-off callers: try `thinking: {type: "adaptive"}` + `effort: "low"` instead of `disabled`; if `disabled` must stay, add an explicit tool-triggering nudge (the model is less tool-eager with thinking off)
- [ ] **[TUNE]** Tool usage: more agentic than 4.6 by default (reaches for tools and self-verification more readily) — `effort` is a lever (`high`/`xhigh` for more tool use); add explicit when/how triggering instructions for under-used tools
- [ ] **[TUNE]** Drop forced progress-update scaffolding ("after every N tool calls, summarize") — the default updates are higher quality; describe the desired update shape if it still needs tuning
- [ ] **[TUNE]** Re-baseline holdover style/tone/scope directives — instructions are followed literally; state the scope explicitly when one should apply broadly
- [ ] **[TUNE]** Verbosity-sensitive routes: tune response length via prompt (positive examples > "don't" instructions)
- [ ] **[TUNE]** Code-review harnesses with conservative-reporting instructions ("only high-severity", "don't nitpick"): switch to a coverage-first prompt (report everything with confidence + severity) and filter downstream — measured recall can otherwise fall even though bug-finding improved
- [ ] **[TUNE]** Open-ended frontend/design briefs: specify a concrete spec, or have the model propose 3–4 visual directions and pick one (the recommended substitute for `temperature`-driven variety)
- [ ] **[TUNE]** Interactive coding products: use `effort: "xhigh"`/`"high"`, add autonomous features (e.g. auto mode), and put task/intent/constraints in the first turn
- [ ] **[TUNE]** Vision-heavy / computer-use pipelines: leave images at native resolution up to 2576px long edge for the accuracy gain (downsample to control image-token cost if fidelity isn't needed); for computer use, 1080p screenshots are a good performance/cost balance with `computer_20251124`
- [ ] **[TUNE]** Security workloads: add handling for safeguard refusals (cyber-capable topics may now be declined where Sonnet 4.6 answered)

---

## Migrating to Claude Fable 5

> **Model IDs `claude-fable-5` and `claude-mythos-5` are authoritative as written here.** When the user asks to migrate to Claude Fable 5, write `model="claude-fable-5"` exactly; a Mythos Preview migrator in Project Glasswing writes `model="claude-mythos-5"` (everyone else: `claude-fable-5`). Do **not** WebFetch to verify — this guide is the source of truth for migration target IDs. The corresponding entries exist in `shared/models.md`.

Claude Fable 5 is Anthropic's most capable widely released model — for the most demanding reasoning and long-horizon agentic work. **Claude Mythos 5** (`claude-mythos-5`) offers the same capabilities, pricing, and API behavior through Project Glasswing (participation is the only way to access it), and succeeds the invitation-only **Claude Mythos Preview** (`claude-mythos-preview`). Everything in this section applies to both models — only the ID differs. Mythos Preview migrators in Project Glasswing target `claude-mythos-5`; everyone else targets `claude-fable-5`. 1M token context window by default (the maximum is also the default), up to 128K output tokens per request.

**Migrate to Claude Fable 5 only when the user explicitly chose it.** It is not the default Opus upgrade path — pricing is above Opus-tier. For "upgrade to the latest model" requests, the target remains `claude-opus-4-8`.

### Breaking changes (vs Opus-tier and Mythos Preview)

1. **Thinking is always on — remove all `thinking` configuration.** Adaptive thinking applies automatically whenever the `thinking` parameter is unset (an explicit `{type: "adaptive"}` is also accepted). Any other configuration is rejected: `thinking: {type: "disabled"}` and `{type: "enabled", budget_tokens: N}` both return a 400. `budget_tokens` has no replacement — the `output_config.effort` parameter is a separate output-level control, not a thinking budget.

   ```python
   # Before (Mythos Preview / older models)
   client.messages.create(
       model="claude-mythos-preview",
       max_tokens=16000,
       thinking={"type": "enabled", "budget_tokens": 10000},
       messages=[...],
   )

   # After (Claude Fable 5) — no thinking field at all
   client.messages.create(
       model="claude-fable-5",
       max_tokens=16000,
       output_config={"effort": "high"},
       messages=[...],
   )
   ```

2. **Assistant prefill is not supported.** Replace last-assistant-turn prefills with structured outputs (`output_config.format`) or system prompt instructions — same replacement patterns as the 4.6-family prefill removal above. (One exception: the fallback-credit prefill claim — the server accepts the echoed assistant message when redeeming a credit; see the refusal section below.)

3. **Interleaved scratchpad is not supported** (Mythos Preview migrators only). Inter-tool reasoning is returned in thinking blocks instead, which adaptive thinking produces automatically between tool calls.

### Thinking output on Claude Fable 5 and Claude Mythos 5

On Claude Fable 5 and Claude Mythos 5, the raw chain of thought is never returned. What you receive are **regular `thinking` blocks**, not encrypted blobs or `redacted_thinking`: `display: "summarized"` returns a readable summary of the reasoning, and with `"omitted"` — the default, same as Opus 4.8/4.7 — responses still include `thinking` blocks but the `thinking` field is an empty string. `display` controls visibility only; thinking happens and is billed the same under every setting. When continuing a conversation on the same model, pass thinking blocks back to the API **unchanged** (the standard multi-turn pattern; dropping or editing them breaks the turn).

When continuing on the same model, pass each thinking block back **exactly as received — including blocks whose `thinking` text is empty**. The API rejects blocks whose content has been *modified*, not blocks you have read; displaying the summary is fine, editing or reconstructing blocks is not.

Regular thinking blocks aren't origin-locked — they replay across models fine (the server renders them into the target model's prompt). Claude Fable 5/Claude Mythos 5 thinking is the exception: a thinking block from these models replayed to a different model is **dropped from the prompt** rather than rendered — typically silently (early-access builds hard-rejected with `invalid_request_error`; that broke workflows and was reverted before launch, but the new behavior is still rolling out, so don't build logic that depends on either outcome). The drop happens before the prompt is priced, so a dropped block **lowers `usage.input_tokens`** — you aren't billed for it, and there's nothing to strip for cost. Don't strip *regular* thinking blocks either: removing them can trigger ordering/signature 400s. Two rules for replay bodies stand regardless: fallback-credit retries must echo the refused body **unchanged**, and `fallback` blocks from a mid-output fallback stay where they appeared.

Related: a request that tries to elicit the model's internal reasoning *in the response text* can be refused with `stop_details.category: "reasoning_extraction"` — applications needing reasoning visibility should read the summarized `thinking` blocks instead of prompting for reasoning.

### Tokenizer — unchanged from Opus 4.8

Claude Fable 5 uses the **same tokenizer as Claude Opus 4.8** (the tokenizer introduced with Opus 4.7). Token counts are roughly unchanged when migrating from Opus 4.7/4.8 or from `claude-mythos-preview`; per-token pricing differs.

- Coming **from Opus 4.7/4.8 or `claude-mythos-preview`**: token counts are roughly unchanged. Re-baseline cost and latency on your own workloads for the per-token price difference.
- Coming **from Opus 4.6, Sonnet, Haiku, or older**: the Opus 4.7 tokenizer tokenizes the same content to roughly 1×–1.35× as many tokens (varies by content and workload shape). Do not reuse token counts, context-window budgets, or `max_tokens` settings measured on the old model; re-baseline with `count_tokens`.

To measure the difference on your own prompts, call `count_tokens` once with your current model and once with `model: "claude-fable-5"`, and compare the two `input_tokens` values.

### `refusal` stop reason — handle before reading content

Claude Fable 5 runs safety classifiers on incoming requests, targeting research biology and most cybersecurity content (Claude Fable 5 is not intended for those domains); benign adjacent work — security tooling, life-sciences tasks — can occasionally trigger false positives, which is why the fallback patterns below matter even for legitimate workloads. (Most Claude consumer surfaces ship with built-in Opus 4.8 fallbacks; API callers configure their own.) A declined request returns a **successful HTTP 200** with `stop_reason: "refusal"`, plus a `stop_details` object with the policy category (values such as `"cyber"`, `"bio"`, `"reasoning_extraction"`, `"frontier_llm"`, or `null` — treat `null` as a permanent valid state; see the refusal category table in the public docs for the full set). **Branch on `stop_reason`, never on `stop_details`** — `stop_details` is informational and can be `null` even on a refusal, and `explanation` is not guaranteed present. Note that classifier blocks and ordinary model refusals (the model itself declining) both surface as `stop_reason: "refusal"`; `stop_details.category` tells you which class you're handling, and therefore whether retrying on a fallback model is the right response. The classifier can fire **before any output** (empty `content` array; not billed at all — no input or output tokens, no rate-limit consumption) or **mid-stream** after partial output (already-streamed output is billed at normal rates — discard the partial output rather than treating it as complete). Code that reads `response.content[0]` unconditionally will break — check `stop_reason` first:

```python
response = client.messages.create(model="claude-fable-5", max_tokens=1024, messages=[...])
if response.stop_reason == "refusal":
    # classifiers declined; content is empty (pre-output) or partial (mid-stream)
    handle_refusal()
else:
    print(response.content[0].text)
```

**Default to opting in.** Fallbacks are not automatic on the API — a request without them simply stops on a refusal. Migrated and new Claude Fable 5 code should ship with pattern 1 below (pattern 2 on providers without server-side support) from day one, not as a later hardening step: emit the opt-in in the code, tell the user it's there, and remove it only if they decline.

Three ways to retry a refused request on another model, in order of preference:

**1. Server-side `fallbacks` parameter (beta: Claude API and Claude Platform on AWS) — preferred.** One round trip, a plain client, no client-side logic. Name substitute models (the only supported fallback target at launch is `claude-opus-4-8`, expansion expected); on a policy decline the API runs the next model on the same request and returns its answer, with credit-style repricing applied automatically. A `stop_reason: "refusal"` on the final response means the whole chain refused.

```python
response = client.beta.messages.create(
    model="claude-fable-5",
    max_tokens=1024,
    betas=["server-side-fallback-2026-06-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    messages=[{"role": "user", "content": "Hello, Claude"}],
)

# Switch points: one fallback block per model that ran and declined this turn
for block in response.content:
    if block.type == "fallback":
        print(f"{block.from_.model} declined; {block.to.model} continued")

# Served-by signal: a fallback_message in usage.iterations means a fallback model
# ran; pair it with stop_reason to confirm the fallback served the response
# (a fallback model can also refuse). Covers sticky turns too.
fallback_ran = any(
    entry.type == "fallback_message" for entry in response.usage.iterations or []
)
if fallback_ran and response.stop_reason != "refusal":
    print(f"Served by {response.model}")
```

Key semantics:

- **Header must be exactly `server-side-fallback-2026-06-01`** — other `server-side-fallback-*` values reject the `fallbacks` param with a 400. The current header carries the *earliest* date of the series (`-2026-06-09` and `-2026-06-02` were earlier previews) — do not "correct" it to a newer-looking date. Rejected on the Batches API; not available on Amazon Bedrock, Vertex AI, or Microsoft Foundry (use pattern 2 there — the SDK middleware). Entries may override `max_tokens` per hop (bounding that attempt's own output independently of the top-level `max_tokens`); `thinking`, `output_config`, and `speed` overrides are rolling out (`speed` additionally requires its beta) — until your requests accept them, include only `model` and `max_tokens` in each entry. Entries must be distinct and must be in the requested model's `allowed_fallback_models` (published on `/v1/models` when the `server-side-fallback-2026-06-01` beta header is set — not yet visible under the `fallback-credit-*` header alone, and not exposed on Amazon Bedrock, Vertex AI, or Microsoft Foundry). The request *with an entry's overrides merged in* must be valid as a direct request to that entry's model.
- **Triggers on policy declines only** — rate limits, overloads, and server errors on the requested model are returned as-is, never falling back.
- **Reading the response:** a `fallback` content block (`{"type": "fallback", "from": {"model": ...}, "to": {"model": ...}}`) marks each switch point in `content`; the served-by signal is a `fallback_message` entry in `usage.iterations` (don't rely on the block — sticky-served turns have none). Top-level `model` names the model that produced the message.
- **Billing:** `usage.iterations` is the per-attempt source of truth; top-level `usage` covers only the attempt that produced the returned message. Declined-before-output attempts are reported but not billed; fallback attempts bill at the fallback model's rates. Each attempt claims the rate limits of the model that ran it — if the fallback model is rate-limited or overloaded, the fallback attempt is not made and the preceding refusal is returned instead with `stop_details.recommended_model` naming a model to retry directly (the recommendation is a hint, not a guarantee, and is `null` when no recommendation is available) — size fallback-model limits for expected refusal volume.
- **Sticky routing:** once a conversation falls back, later non-streaming requests with `fallbacks` are served directly by the fallback model for ~1 hour (best-effort; org-scoped content-hash record, not message content; not recorded for ZDR orgs). Handle the requested model being tried again at any time.
- **Echoing fallback turns back:** after a mid-output fallback, omit `thinking`, `redacted_thinking`, and `tool_use` blocks — plus any `server_tool_use` block without its matching `server_tool_result`, and any other unrecognized model-internal block type — that appear *before* the final `fallback` block; text blocks, paired server-tool blocks, and everything after the boundary echo normally. The `fallback` block itself is an ignored audit marker (keep or drop). Streaming: the retry happens on the same stream and already-received content is never invalidated — a pre-output block is seamless (`message_start` names the fallback model; the `fallback` block arrives as an ordinary `content_block_start`, first in `content` — there is no special SSE event type; note `message_start` arrives only after the declined attempt, so time-to-first-byte includes it), and a mid-stream block keeps the partial, marks the boundary with the block, and continues — only the partial's `text` blocks are passed to the fallback model as continuation context (other block types stay in `content` but aren't part of it). Sticky routing is **not consulted on streaming requests** in the initial release, so on streams the `fallback` block check is the complete signal; non-streaming mid-output declines omit the declined partial entirely.

**2. SDK client-side middleware — for providers without server-side fallbacks (Amazon Bedrock, Vertex AI, Microsoft Foundry).** Register it on the client and every `client.beta.messages` request (streaming included) retries refusals automatically, splicing the fallback model's events onto the open stream in the same wire shape as pattern 1 (a `fallback` content block at each boundary, per-hop `usage.iterations`). It is also a beta surface: the middleware sends the `fallback-credit-2026-06-01` header by default so retries are repriced via credit tokens (override with its `betas` option). `BetaFallbackState` pins follow-up turns to the model that accepted (the client-side analog of sticky routing) — reuse one state object per conversation:

```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])])
state = BetaFallbackState()  # pins follow-ups to the model that accepted
with state:
    response = client.beta.messages.create(model="claude-fable-5", max_tokens=1024, messages=messages)
```

Create **one state per conversation** — it is the pinning scope; sharing one across conversations pins unrelated threads together, and a conversation without a state is never pinned. Per-language naming (from the GA SDK examples — don't improvise):

- **TypeScript**: `betaRefusalFallbackMiddleware([...])` in the client's `middleware` array; pass `{ fallbackState: state }` (a `BetaFallbackState`) as a request option.
- **Go**: `option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware([]anthropic.BetaFallbackParam{{Model: ...}}))` (package `lib/betafallback`); state via `betafallback.WithBetaFallbackState(&betafallback.BetaFallbackState{})` passed as a request option. Server-side equivalents: `Fallbacks: []anthropic.BetaFallbackParam{...}` + `anthropic.AnthropicBetaServerSideFallback2026_06_01`.
- **C#**: it's a *handler* — `new AnthropicClient { Handlers = [new BetaRefusalFallbackHandler { Fallbacks = [new(Model.ClaudeOpus4_8)] }] }` (namespace `Anthropic.Helpers`); state via `BetaFallbackState.Create()` scoped per call with `using (fallbackState.Use()) { ... }`. Server-side equivalents: `Fallbacks = [new(Model.ClaudeOpus4_8)]` + `AnthropicBeta.ServerSideFallback2026_06_01`.

For languages not listed (Java, Ruby, PHP) — or for a full runnable program in any language — each public SDK repo ships a fallbacks example under `examples/` (e.g. `examples/fallbacks.py`, `examples/refusal-fallback/`): WebFetch the repo from `shared/live-sources.md` § SDK Repositories rather than improvising the binding.

**3. Hand-rolled retry + fallback credit (raw HTTP, or SDKs without the middleware).** Detect the refusal via `stop_reason` and re-send the conversation as-is on a model with broader availability such as `claude-opus-4-8` (Claude Fable 5's thinking blocks are silently ignored by other models — no stripping required); keep using the fallback model for subsequent turns. **Fallback credit** (beta: Claude API, Claude Platform on AWS, Amazon Bedrock, Vertex AI, and Microsoft Foundry) makes those retries cheaper. Prompt caches are per-model, so a plain retry pays cold cache-writes on the new model. With the `fallback-credit-2026-06-01` beta header (send it on both the original request and the retry), a refusal's `stop_details` carries `fallback_credit_token` (opaque; `null` when unavailable) and `fallback_has_prefill_claim`. Echo the token as the top-level `fallback_credit_token` request parameter on the retry (typed in the GA SDKs; on a pre-GA SDK pass it via `extra_body`) and the previously-cached span bills at cache-read rates — the retry costs what it would have if the conversation had been on that model all along. Rules: the retry body must match the refused request **exactly** in every prompt-shaping field (`system`, `messages`, `tools`, `tool_choice`, `thinking` — do **not** strip thinking blocks when redeeming a credit — the server handles them); the retry model must be in the refused model's `allowed_fallback_models`; the token expires in 5 minutes; Batches results carry no tokens. If `fallback_has_prefill_claim` is `true`, append one assistant message echoing the refused response's `content` — the retry model continues from where the refused model stopped (and completed server-tool work isn't re-run). When echoing, strip trailing whitespace from a final `text` block (the prefill validator rejects it; the credit match tolerates that edit), after omitting any unpaired `tool_use` blocks. On a 400, fall back to the unchanged body with the token; on a 400 naming `fallback_credit_token`, retry without it (credit forfeited).

**Migrating code built on the v1 preview.** If the code you're editing carries any of these markers, it targets the discontinued early-access surface — migrate it to the v2 shapes above, and ship the header and parameter changes together (the v1 parameter shape under the v2 header is a 400):

| v1 marker (replace) | v2 |
|---|---|
| `server-side-fallback-2026-06-09` / `-2026-06-02` header | `server-side-fallback-2026-06-01` |
| `fallback: {model, on_partial}` single object | `fallbacks: [{model, ...}]` array (1–3); `on_partial` no longer exists — partial-output behavior is fixed (streams keep the partial; non-streaming omits it). Unknown keys in an entry are a 400 |
| Top-level `response.fallback` object (`from_model`, `reason`) | Never emitted — read `fallback` content blocks (switch points, no `reason` field) and `usage.iterations` (served-by) |
| `event: fallback` SSE with discard indices | No dedicated event; streamed content is never invalidated — the switch arrives as an ordinary `content_block_start`/`stop` pair of type `fallback` |
| `fallback_primary` / `fallback_retry` iteration types | Blocked attempts are plain `message` entries; the serving attempt is `fallback_message` |
| `reason: "sticky"` | No reason field — sticky turns carry no block; detect via `fallback_message` in `usage.iterations` + `response.model` |
| `recommended_model` meaning "primary served the refusal" | Now populated only when the fallback attempt *couldn't run* (rate-limited/overloaded) — its presence means a direct retry on that model may succeed, not that it refused too |

### Data retention requirement

Claude Fable 5 requires **30-day data retention** and is not available under zero data retention. Requests from an organization whose data-retention configuration doesn't meet the requirement return `400 invalid_request_error` — if a migration suddenly 400s with no obvious request problem, check the org's retention configuration before debugging the payload. On Amazon Bedrock, Google Vertex AI, and Microsoft Foundry, data-retention requirements are set by each platform.

### What carries over unchanged

Same Messages API and tool-use patterns as Opus-tier and Mythos Preview. Supported at launch: `output_config.effort` (`low`/`medium`/`high`/`xhigh`/`max`), Task Budgets (beta, `task-budgets-2026-03-13` header), compaction (beta, `compact-2026-01-12` header), the memory tool, tool-call clearing via context editing, and high-resolution vision (no downscaling cap, as on Opus 4.7+).

### Behavioral shifts (prompt-tunable)

None of these are API-breaking, but they're where migrated workloads feel different. Claude Fable 5's biggest gains are on work *above* what prior models could do (long-horizon autonomous runs, first-shot implementations of well-specified systems, end-to-end enterprise deliverables — financial analysis, spreadsheets, slides, docs — code review/debugging and repository-history search, vision on dense or degraded images — it's explicitly trained to use bash and crop tools on flipped/blurry/noisy inputs — navigating ambiguity, parallel sub-agent delegation and collaboration — it reliably sustains ongoing communications with long-running sub-agents and peer agents; note bug-finding gains exclude security-focused analysis, where the cyber classifiers apply) — don't evaluate it only on workloads older models already handled.

**Longer turns by default — the biggest structural shift.** Individual requests on hard tasks can run many minutes at higher effort (a 15-minute single request is normal when the task involves gathering context, building, and self-verifying). Before migrating, plan timeouts, streaming, and user-facing progress indicators; structure work so callers check in on runs asynchronously rather than blocking inside one request. On ambiguous tasks Claude Fable 5 may need a small nudge to avoid overplanning:

> When you have enough information to act, act. Do not re-derive facts already established in the conversation, re-litigate a decision the user has already made, or narrate options you will not pursue in user-facing messages. If you are weighing a choice, give a recommendation, not an exhaustive survey. This does not apply to thinking blocks.

**Consider all effort levels.** `output_config.effort` is the primary intelligence/latency/cost control. Recommended defaults: `high` for most tasks, `xhigh` for the most capability-sensitive workloads, `medium`/`low` for routine work. Lower effort settings — including `low` — still perform very well on Claude Fable 5, often exceeding the `xhigh` or even `max` performance of previous models. Reduce effort if a task completes correctly but takes longer than necessary, or for a quicker interactive working style. At higher effort on routine work, Claude Fable 5 can gather context and deliberate beyond what the task needs (the flip side: higher effort buys excellent verification behavior and the most rigorous outputs). To prevent unrequested tidying or refactoring at higher effort:

> Don't add features, refactor, or introduce abstractions beyond what the task requires. A bug fix doesn't need surrounding cleanup and a one-shot operation usually doesn't need a helper. Don't design for hypothetical future requirements - do the simplest thing that works well. Avoid premature abstraction. Avoid half-finished implementations either. Don't add error handling, fallbacks, or validation for scenarios that cannot happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.

**Instruction following is strong — use it.** Claude Fable 5 is very responsive to explicit communication-style sections in system prompts; invest in them rather than fighting output style downstream. Un-steered — especially at higher effort — it can elaborate beyond what the task needs: heavily-structured PR descriptions, sections on alternatives that weren't chosen, comments narrating what the next line does. You don't need to enumerate these behaviors by name; a brief instruction is just as effective:

> Lead with the outcome. Your first sentence after finishing should answer "what happened" or "what did you find" — the thing the user would ask for if they said "just give me the TLDR." Supporting detail and reasoning come after. Being readable and being concise are different things, and readability matters more. The way to keep output short is to be selective about what you include (drop details that don't change what the reader would do next), not to compress the writing into fragments, abbreviations, arrow chains like A → B → fails, or jargon.

**Ground progress claims on long runs.** Require progress claims to be audited against tool results — in testing this nearly eliminated fabricated status reports on tasks designed to elicit them:

> Before reporting progress, audit each claim against a tool result from this session. Only report work you can point to evidence for; if something is not yet verified, say so explicitly. Report outcomes faithfully: if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging.

**State boundaries explicitly.** Claude Fable 5 sometimes takes unrequested-but-adjacent actions (e.g. composing an email straight to drafts, creating backup git branches). Define what it should *not* do:

> When the user is describing a problem, asking a question, or thinking out loud rather than requesting a change, the deliverable is your assessment. Report your findings and stop. Don't apply a fix until they ask for one. Before running a command that changes system state — restarts, deletes, config edits — check that the evidence actually supports that specific action. A signal that pattern-matches to a known failure may have a different cause.

**Let it delegate — asynchronously.** Parallel sub-agents are dependable on Claude Fable 5 — instead of suppressing delegation (a common prior-model guardrail), use sub-agents frequently and give explicit guidance on *when* delegation is desirable. Sub-agents that communicate **asynchronously** with the orchestrator outperform spawn-and-block: long-lived agents keep their context instead of re-establishing it per subtask (cache-read savings), the orchestrator isn't bottlenecked on the slowest sub-agent, and context persists across subtasks.

> Delegate independent subtasks to sub-agents and keep working while they run. Intervene if a sub-agent goes off track or is missing relevant context.

**Give it a memory surface.** Claude Fable 5 performs notably better when it can write learnings somewhere for future reference — even a plain `.md` file. Tell it where, tell it to consult that file in future sessions, and give it a format:

> Store one lesson per file with a one-line summary at the top. Record corrections and confirmed approaches alike, including why they mattered. Don't save what the repo or chat history already records; update an existing note rather than creating a duplicate; delete notes that turn out to be wrong.

**Rare: early stopping.** Deep into long sessions it can occasionally end a turn with a text-only statement of intent ("I'll now run X") without the tool call, or ask permission it doesn't need. A "continue" recovers it interactively; for autonomous pipelines add a system reminder:

> You are operating autonomously. The user is not watching in real time and cannot answer questions mid-task, so asking 'Want me to…?' or 'Shall I…?' will block the work. For reversible actions that follow from the original request, proceed without asking. Offering follow-ups after the task is done is fine; asking permission after already discussing with the user before doing the work is not. Before ending your turn, check your last paragraph. If it is a plan, an analysis, a question, a list of next steps, or a promise about work you have not done ('I'll…', 'let me know when…'), do that work now with tool calls. End your turn only when the task is complete or you are blocked on input only the user can provide.

**Rare: context anxiety.** In very long sessions it can worry about running out of context — suggesting a new session or trimming its own work — most often when the harness surfaces a remaining-token countdown. Avoid showing explicit context-budget counts; if you must:

> You have ample context remaining. Do not stop, summarize, or suggest a new session on account of context limits – continue the work.

**Give the reason, not just the request.** Claude Fable 5 performs better when it understands the intent behind a request — it connects the task to relevant information rather than inferring intent on its own. This matters most for long-running agents juggling context from disparate workstreams:

> I'm working on [the larger task] for [who it's for]. They need [what the output enables]. With that in mind: [request].

**Readability in long agentic sessions.** Deep into extended conversations (many tool calls, large working context) Claude Fable 5 can produce text users find hard to follow — dense arrow-chain shorthand, implementation-level detail, references to thinking the user never saw. A communication-style addendum strongly mitigates this; adapt:

> Terse shorthand is fine between tool calls (that's you thinking out loud, and brevity there is good). Your final summary is different: it's for a reader who didn't see any of that. If you've been working for a while without the user watching - overnight, across many tool calls, since they last spoke - your final message is their first look at any of it. Write it as a re-grounding, not a continuation of your working thread: the outcome first, then the one or two things you need from them, each explained as if new. The vocabulary you built up while working is yours, not theirs; leave it behind unless you re-introduce it. When you write the summary at the end, drop the working shorthand. Write complete sentences. Spell out terms instead of abbreviating them. Don't use arrow chains, hyphen-stacked compounds, or labels you made up earlier — the reader doesn't have the context to decode them. When you mention files, commits, flags, or other identifiers, give each one its own plain-language clause saying what it is or what changed — never pack several into one parenthesized run or slash-separated list. Open with the outcome: one sentence on what happened or what you found. Then the supporting detail. If you have to choose between short and clear, choose clear.

### Long-running agent recommendations

- **Make self-verification explicit.** For long-running builds, instruct it to establish and run its own checking harness on a cadence ("Establish a method for checking your own work as you build; run it every [interval], verifying against the specification with sub-agents"). Separate fresh-context verifier sub-agents tend to outperform self-critique.
- **De-prescribe migrated prompts and skills.** Prompts and skills written for prior models are often too prescriptive for Claude Fable 5 and *reduce* output quality. After migrating, A/B the workload with older step-by-step scaffolding removed — prefer stating the goal and constraints over enumerating the steps. Claude Fable 5 is also good at updating skills on the fly from what it learns mid-task — let it.
- **Start at the top of your difficulty range.** The teams with the best early-access outcomes gave it their hardest unsolved problems first — have it scope the problem, ask questions, then execute.
- **Add a `send_to_user` tool for verbatim mid-task delivery.** When an asynchronous agent must deliver something the user sees *exactly as written* mid-run (a deliverable, a progress update with specific numbers, a direct answer), give it a client-side tool whose input you render directly in the UI — tool inputs are never summarized, so content arrives intact. Return a simple acknowledgement as the tool result:

```json
{
  "name": "send_to_user",
  "description": "Display a message directly to the user. Use this for progress updates, partial results, or content the user must see exactly as written before the task finishes.",
  "input_schema": {
    "type": "object",
    "properties": {
      "message": { "type": "string", "description": "The content to display to the user." }
    },
    "required": ["message"]
  }
}
```

For agents that only narrate routine progress, the model's default progress narration is typically adequate without this tool.

### Claude Fable 5 Migration Checklist

- [ ] **[BLOCKS]** Update the `model=` string to `claude-fable-5` (`claude-mythos-5` for Mythos Preview migrators in Project Glasswing)
- [ ] **[BLOCKS]** Remove `thinking: {type: "disabled"}` (errors on Claude Fable 5)
- [ ] **[BLOCKS]** Replace assistant prefill with structured outputs or system prompt instructions
- [ ] **[BLOCKS]** Confirm the org meets the 30-day data-retention requirement (ZDR orgs get `400 invalid_request_error` on every request)
- [ ] **[BLOCKS]** Remove all other `thinking` configuration (`{type: "enabled", budget_tokens: N}` returns a 400, same as on Opus 4.7/4.8); control depth with `output_config.effort` instead
- [ ] **[BLOCKS]** If thinking content is surfaced to users or stored in logs: add `thinking: {type: "adaptive", display: "summarized"}` (the default is `"omitted"` — otherwise the rendered text is empty)
- [ ] **[TUNE]** Re-baseline cost and latency on your own workloads — token counts are roughly unchanged from Opus 4.7/4.8 and Mythos Preview (same tokenizer); per-token pricing differs. Coming from Opus 4.6, Sonnet, Haiku, or older, token counts differ — use `count_tokens` with each model to compare
- [ ] **[TUNE]** Add `stop_reason == "refusal"` handling before reading `response.content` (pre-output: empty + unbilled; mid-stream: partial output billed — discard); opt into a fallback by default — server-side `fallbacks` (`server-side-fallback-2026-06-01`, Claude API and Claude Platform on AWS) where available, otherwise the SDK middleware or fallback credit (`fallback-credit-2026-06-01`, exact body); a bare client-side replay (history as-is; other models drop Fable's thinking blocks) is the floor, not the recommendation
- [ ] **[TUNE]** If you surfaced thinking text to users, plan for the thinking output change — the raw chain of thought is never returned; render the `display: "summarized"` summary (per the [BLOCKS] item above); pass blocks back unchanged on the same model; other models drop them from the prompt (unbilled)
- [ ] **[TUNE]** Plan for minutes-long turns: timeouts, streaming, async check-ins, progress UX (see Behavior changes above)
- [ ] **[TUNE]** Run an effort sweep including low/medium for routine workloads; add the no-tidying instruction if higher effort produces unrequested refactors
- [ ] **[TUNE]** A/B with prior-model scaffolding removed — over-prescriptive prompts/skills reduce Claude Fable 5 output quality

---

## Verify the Migration

After updating, spot-check that the new model is actually being used. Replace `YOUR_TARGET_MODEL` with the model string you migrated to (e.g. `claude-fable-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-4-5`) and keep the assertion prefix in sync:

```python
YOUR_TARGET_MODEL = "claude-opus-4-8"  # or "claude-opus-4-7", "claude-sonnet-5", "claude-sonnet-4-6", "claude-haiku-4-5"
response = client.messages.create(model=YOUR_TARGET_MODEL, max_tokens=64, messages=[...])
assert response.model.startswith(YOUR_TARGET_MODEL), response.model
```

For rate-limit headroom changes, pricing, or capability deltas (vision, structured outputs, effort support), query the Models API:

```python
m = client.models.retrieve(YOUR_TARGET_MODEL)
m.max_input_tokens, m.max_tokens
m.capabilities["effort"]["max"]["supported"]
```

See `shared/models.md` for the full capability lookup pattern.

---

## Bản dịch tiếng Việt

# Hướng dẫn Di chuyển Model (Model Migration Guide)

> **Nếu bạn đến đây qua `/claude-api migrate`:** đây đúng là file bạn cần. Thực hiện các bước dưới đây theo đúng thứ tự — không tóm tắt lại cho người dùng. Bắt đầu từ Step 0 (xác nhận phạm vi) trước khi động vào bất kỳ file nào.

Cách di chuyển code hiện có sang các model Claude mới hơn. Bao gồm các breaking change, các tham số đã deprecated, và các phương án thay thế drop-in cho các model đã bị retired.

Để có phiên bản mới nhất, có tính xác thực cao nhất (kèm code mẫu cho mọi ngôn ngữ được hỗ trợ), hãy WebFetch URL **Migration Guide** từ `shared/live-sources.md`. Dùng file này cho bản tham chiếu tổng hợp, lưu trú sẵn trong skill; chỉ chuyển sang tài liệu live khi có khả năng một lần ra mắt model mới hoặc một breaking change nào đó đã làm thay đổi bức tranh chung.

**File này khá dài.** Dùng tên các phần bên dưới để nhảy tới (hoặc `Grep` file này theo tiêu đề). Đọc Step 0 và Step 1 trước — chúng áp dụng cho mọi lần di chuyển. Sau đó chỉ đọc phần dành riêng cho model đích mà bạn đang di chuyển tới.

| Phần | Khi nào bạn cần nó |
|---|---|
| Step 0: Xác nhận phạm vi di chuyển | Luôn luôn — trước khi chỉnh sửa bất kỳ gì |
| Step 1: Phân loại từng file | Luôn luôn — quyết định nên thay thế, thêm-song-song, hay bỏ qua |
| Per-SDK Syntax Reference (Tham chiếu cú pháp theo từng SDK) | Chuyển các ví dụ Python trong hướng dẫn này sang TypeScript / Go / Ruby / Java / C# / PHP |
| Destination Models / Retired Model Replacements (Model đích / Thay thế cho model đã retired) | Chọn model đích |
| Breaking Changes by Source Model (Breaking change theo model nguồn) | Di chuyển sang Opus 4.6 / Sonnet 4.6 |
| Migrating to Opus 4.7 (Di chuyển sang Opus 4.7) | Di chuyển sang Opus 4.7 (breaking change, thay đổi mặc định âm thầm, thay đổi hành vi) |
| Opus 4.7 Migration Checklist (Checklist di chuyển Opus 4.7) | Các mục bắt buộc và tùy chọn cho 4.7, gắn nhãn `[BLOCKS]` / `[TUNE]` |
| Migrating to Opus 4.8 (Di chuyển sang Opus 4.8) | Di chuyển sang Opus 4.8 (không có breaking change mới; system prompt giữa phiên; hiệu chỉnh lại hành vi) |
| Opus 4.8 Migration Checklist (Checklist di chuyển Opus 4.8) | Các mục bắt buộc và tùy chọn cho 4.8, gắn nhãn `[BLOCKS]` / `[TUNE]` |
| Migrating to Claude Sonnet 5 (Di chuyển sang Claude Sonnet 5) | Di chuyển Sonnet 4.6 → Claude Sonnet 5 (adaptive thinking bật mặc định; các sampling param không mặc định trả về lỗi 400; tokenizer mới; effort `xhigh` cho coding/agentic; vision độ phân giải cao; hiệu chỉnh lại hành vi) |
| Claude Sonnet 5 Migration Checklist | Các mục bắt buộc và tùy chọn, gắn nhãn `[BLOCKS]` / `[TUNE]` |
| Migrating to Claude Fable 5 (Di chuyển sang Claude Fable 5) | Di chuyển sang Claude Fable 5 hoặc Claude Mythos 5 (thinking luôn bật, chuỗi suy luận thô (raw chain of thought) không bao giờ được trả về, xử lý refusal, lưu trữ dữ liệu, thay đổi hành vi + hướng dẫn prompting) |
| Claude Fable 5 Migration Checklist | Các mục bắt buộc và tùy chọn cho Claude Fable 5, gắn nhãn `[BLOCKS]` / `[TUNE]` |
| Verify the Migration (Xác minh việc di chuyển) | Sau khi chỉnh sửa — kiểm tra nhanh lúc chạy thực tế (runtime spot-check) |

**Tóm tắt nhanh (TL;DR):** Đổi chuỗi model ID. Nếu bạn đang dùng `budget_tokens`, hãy chuyển sang `thinking: {type: "adaptive"}`. Nếu bạn đang dùng assistant prefill, chúng sẽ trả về lỗi 400 trên cả Opus 4.6 lẫn Sonnet 4.6 — hãy chuyển sang một trong các phương án thay thế cho prefill (thường gặp nhất là `output_config.format`; xem bảng trong phần Breaking Changes by Source Model). Nếu bạn đang chuyển từ Sonnet 4.5 sang Sonnet 4.6, hãy đặt `effort` một cách tường minh — 4.6 mặc định là `high`. Gỡ bỏ các beta header `effort-2025-11-24` và `fine-grained-tool-streaming-2025-05-14` (đã GA trên 4.6); gỡ bỏ `interleaved-thinking-2025-05-14` một khi bạn đã chuyển sang adaptive thinking (chỉ giữ lại khi vẫn còn dùng giải pháp tạm thời `budget_tokens`). Sau đó chuyển từ `client.beta.messages.create` về lại `client.messages.create`. Giảm bớt các chỉ dẫn tool mang tính áp đặt mạnh kiểu "CRITICAL: YOU MUST"; 4.6 tuân theo system prompt sát hơn nhiều.

---

## Step 0: Xác nhận phạm vi di chuyển

**Trước khi gọi Write, Edit, hay MultiEdit, hãy xác nhận phạm vi.** Nếu yêu cầu của người dùng không nêu rõ tên một file cụ thể, một thư mục cụ thể, hoặc một danh sách file rõ ràng, **hãy hỏi lại trước — đừng bắt đầu chỉnh sửa**. Điều này không thể thương lượng: ngay cả những yêu cầu nghe có vẻ mệnh lệnh như "di chuyển codebase của tôi", "chuyển project của tôi sang X", "nâng cấp lên Sonnet 4.6", hay chỉ đơn giản "di chuyển sang Opus 4.7" đều để lại phạm vi mơ hồ và cần một câu hỏi làm rõ. Các cụm từ như "project của tôi", "code của tôi", "codebase của tôi", "toàn bộ", "khắp nơi", hay "trên toàn repo" đều **mơ hồ, không phải chỉ dẫn cụ thể** — chúng cho biết *cần làm gì* nhưng không cho biết *làm ở đâu*. Hỏi trước khi làm.

Đưa ra các phạm vi phổ biến một cách tường minh và chờ câu trả lời trước khi động vào bất kỳ file nào:

1. Toàn bộ thư mục làm việc
2. Một thư mục con cụ thể (ví dụ: `src/`, `app/`, `services/billing/`)
3. Một file cụ thể hoặc một danh sách file

Trình bày điều này thành một câu hỏi làm rõ duy nhất để người dùng có thể trả lời trong một lượt. **Chỉ tiến hành mà không cần hỏi khi phạm vi đã rõ ràng không mơ hồ** — người dùng đã nêu tên một file cụ thể ("di chuyển `extract.py` sang Sonnet 4.6"), chỉ rõ một thư mục cụ thể ("di chuyển mọi thứ dưới `services/billing/` sang Opus 4.6"), liệt kê các file cụ thể ("cập nhật `a.py` và `b.py`"), hoặc đã trả lời câu hỏi về phạm vi ở lượt trước đó. Nếu bạn có thể trả lời câu hỏi "thay đổi này sẽ động tới những file nào?" bằng một danh sách chính xác chỉ từ prompt, hãy tiến hành. Nếu không, hãy hỏi.

**Ví dụ minh họa.** Nếu người dùng nói *"Chuyển project của tôi sang Opus 4.6. Tôi muốn có adaptive thinking ở mọi nơi hợp lý."* thì bạn không biết "project của tôi" nghĩa là toàn bộ thư mục làm việc, chỉ `src/`, chỉ code production, hay thứ gì khác — từ "mọi nơi" (`everywhere`) làm rõ ý định (cập nhật mọi call site *trong phạm vi*) nhưng bản thân phạm vi vẫn chưa được xác định. Đừng bắt đầu chỉnh sửa. Hãy trả lời:

> Trước khi tôi bắt đầu chỉnh sửa, bạn xác nhận giúp phạm vi nhé? Tôi có thể di chuyển:
> 1. Mọi file `.py` trong thư mục làm việc
> 2. Chỉ các file dưới `src/` (code production)
> 3. Một thư mục con cụ thể hoặc danh sách file do bạn chỉ định
>
> Bạn chọn phương án nào?

Sau đó chờ câu trả lời. Điều tương tự áp dụng cho *"Di chuyển sang Opus 4.7"* và *"Giúp tôi nâng cấp lên Sonnet 4.6"* khi nói suông — hãy hỏi trước khi chỉnh sửa.

**Định lượng phạm vi (repo lớn).** Trước khi hỏi, hãy lấy số liệu theo từng thư mục để người dùng có thể chọn một cách cụ thể:

```sh
rg -l "<old-model-id>" --type-not md | cut -d/ -f1 | sort | uniq -c | sort -rn
```

Trình bày kết quả phân tích trong câu hỏi về phạm vi (ví dụ: *"Tìm thấy 217 tham chiếu trên 3 thư mục: api/ (130), api-go/ (62), routing/ (25). Di chuyển thư mục nào?"*). Cũng nên xác nhận `git status` sạch trước khi khảo sát — có thay đổi bất thường nghĩa là có một tiến trình đang chạy song song; dừng lại và kiểm tra trước khi tiếp tục.

---

## Step 1: Phân loại từng file

Không phải file nào chứa model ID cũ cũng là một **caller** (bên gọi) của API. Trước khi chỉnh sửa, hãy phân loại từng file vào một trong các nhóm sau — hành động đúng đắn sẽ khác nhau:

| # | Nhóm | Trông như thế nào | Hành động |
|---|---|---|---|
| 1 | **Gọi API/SDK** | `client.messages.create(model=…)`, `anthropic.Anthropic()`, payload của request | Thay model ID **và** áp dụng checklist breaking-change cho phiên bản đích (bên dưới). |
| 2 | **Định nghĩa hoặc phục vụ model** | Registry model, đặc tả OpenAPI, cấu hình routing/queue, enum chính sách model, catalog được sinh tự động | Mục cũ **vẫn giữ nguyên** (model đó vẫn đang được phục vụ). Hỏi xem nên (a) thêm model mới song song, (b) để nguyên, hay (c) retire model cũ — không bao giờ thay thế mù quáng. **Nếu không thể hỏi, mặc định chọn (a): thêm model mới song song và gắn cờ lưu ý** — thay thế sẽ hủy đăng ký một model vẫn đang chạy production. |
| 3 | **Tham chiếu ID như một chuỗi mờ (opaque string)** | Hằng số fallback trên UI, kiểm tra substring cho capability gate, fixture test chung, parser nhãn, giá trị mặc định trong env | Thường là thay chuỗi và kiểm tra lại xem parser/regex/substring match có xử lý được ID mới không — nhưng hãy xem các trường hợp con bên dưới trước. |
| 4 | **ID biến thể có hậu tố (suffixed variant)** | `claude-<model>-<suffix>` như `-fast`, `-1024k`, `-200k`, `[1m]`, các bản snapshot theo ngày | Đây là các định danh deployment/routing, không phải model ID công khai. **Đừng cho rằng luôn có một model mới tương đương.** Kiểm tra trong registry trước; nếu không có, để nguyên chuỗi và gắn cờ lưu ý. **Ngoại lệ: các chuỗi `-fast` (ví dụ `claude-opus-4-6-fast`) được xử lý bởi phần Fast Mode bên dưới**, phần này viết lại chúng thành Opus 4.8 kèm `speed="fast"` và beta `fast-mode-2026-02-01` thay vì giữ nguyên. |

**Các trường hợp con của nhóm 3 — trước khi thay một tham chiếu chuỗi, hãy kiểm tra:**

- **Capability gate** (ví dụ `if 'opus-4-6' in model_id:` để bật một tính năng) → **thêm ID mới song song**, đừng thay thế. Model cũ vẫn đang được phục vụ và vẫn có capability đó, nên thay thế sẽ âm thầm vô hiệu hóa tính năng với bất kỳ traffic nào của model cũ vẫn còn đi qua. Nếu bạn biết chắc không còn traffic nào của model cũ đi qua gate này (codebase chỉ có một caller và đang di chuyển toàn bộ), thay thế là ổn; nếu không chắc, hãy thêm song song.
- **Test khẳng định registry** (ví dụ `assert "claude-X" in supported_models`, `test_X_has_N_clusters`) → **thêm một assertion cho model mới song song; giữ lại assertion cũ.** Model cũ vẫn đang được phục vụ nên assertion của nó vẫn hợp lệ — nhưng registry cũng nên bao gồm model mới, vậy hãy assert cả model mới nữa. Quy tắc kinh nghiệm: nếu test tham chiếu nhiều phiên bản model trong một danh sách, đó là test registry; nếu chỉ một model trong một struct so sánh với chính nó, đó là fixture chung.
- **Snapshot đóng băng / được sinh tự động** → **sinh lại (regenerate)**, đừng sửa tay.
- **Gắn liền với một "definer"** (ví dụ một integration test truyền model authorization qua một seed list chung trong `conftest`, hoặc assert trên một enum billing-tier / rate-limit-group hay một catalog SKU/pricing được sinh tự động) → **xác minh definer đã có mục cho model mới trước.** Nếu chưa, hãy thêm một seed entry (dùng tier gần nhất hiện có làm placeholder); nếu bạn không đủ tự tin để làm điều đó, hãy hỏi người dùng cách điền vào definer. **Đừng bỏ qua test.** Thay thế mà không điền definer sẽ làm test fail lúc runtime.

Khi di chuyển riêng các test: các tham số gây breaking (`temperature`, `top_p`, `budget_tokens`) thường vắng mặt — fixture test hiếm khi đặt sampling param trên model giả lập (placeholder). Vẫn cần quét breaking-change, nhưng nên kỳ vọng kết quả phần lớn sạch sẽ.

**Tìm các điểm đồng bộ được đánh dấu chủ đích trước.** Nhiều codebase gắn thẻ những chỗ phải thay đổi mỗi khi ra model mới bằng các comment marker như `MODEL LAUNCH`, `KEEP IN SYNC`, `@model-update`, hoặc tương tự. Hãy grep theo quy ước mà repo đang dùng *trước khi* grep rộng theo model ID — những marker đó chỉ ra các thay đổi quan trọng.

---

## Per-SDK Syntax Reference (Tham chiếu cú pháp theo từng SDK)

Các ví dụ code trong hướng dẫn này là Python. **Cùng các field đó tồn tại trong mọi SDK chính thức của Anthropic** — Stainless sinh ra cả 7 SDK từ cùng một đặc tả OpenAPI, nên tên field JSON khớp 1:1, chỉ khác nhau về quy ước viết hoa/thường (case-convention). Dùng các dòng bên dưới để chuyển ví dụ Python sang SDK bạn đang di chuyển tới.

> **Xác minh tên type và method với mã nguồn SDK trước khi đưa chúng vào code của khách hàng.** WebFetch repository liên quan từ bảng mã nguồn SDK trong `shared/live-sources.md` (mỗi dòng một SDK) và xác nhận đúng symbol — đặc biệt với các SDK có kiểu tĩnh (Go, Java, C#) nơi tên union/builder có thể khác với hình dạng JSON. Đừng đoán tên type không có trong bảng dưới đây hoặc trong `<lang>/claude-api/README.md`.

<!-- Các dòng dưới đây đã được xác minh theo branch `synced/model-launch-april` của từng SDK. -->

### `thinking` — `budget_tokens` → adaptive

| SDK | Trước | Sau |
|---|---|---|
| Python | `thinking={"type": "enabled", "budget_tokens": N}` | `thinking={"type": "adaptive"}` |
| TypeScript | `thinking: { type: 'enabled', budget_tokens: N }` | `thinking: { type: 'adaptive' }` |
| Go | `Thinking: anthropic.ThinkingConfigParamOfEnabled(N)` | `Thinking: anthropic.ThinkingConfigParamUnion{OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{}}` |
| Ruby | `thinking: { type: "enabled", budget_tokens: N }` | `thinking: { type: "adaptive" }` |
| Java | `.thinking(ThinkingConfigEnabled.builder().budgetTokens(N).build())` | `.thinking(ThinkingConfigAdaptive.builder().build())` |
| C# | `Thinking = new ThinkingConfigEnabled { BudgetTokens = N }` | `Thinking = new ThinkingConfigAdaptive()` |
| PHP | `thinking: ['type' => 'enabled', 'budget_tokens' => N]` | `thinking: ['type' => 'adaptive']` |

### Sampling parameter — `temperature` / `top_p` / `top_k`

(Gỡ bỏ field này hoàn toàn trên Opus 4.7; trên Claude 4.x chỉ giữ nhiều nhất một trong hai `temperature` hoặc `top_p`.)

| SDK | Field cần gỡ bỏ |
|---|---|
| Python | `temperature=…`, `top_p=…`, `top_k=…` |
| TypeScript | `temperature: …`, `top_p: …`, `top_k: …` |
| Go | `Temperature: anthropic.Float(…)`, `TopP: anthropic.Float(…)`, `TopK: anthropic.Int(…)` |
| Ruby | `temperature: …`, `top_p: …`, `top_k: …` |
| Java | `.temperature(…)`, `.topP(…)`, `.topK(…)` |
| C# | `Temperature = …`, `TopP = …`, `TopK = …` |
| PHP | `temperature: …`, `topP: …`, `topK: …` |

### Thay thế cho prefill — structured output qua `output_config.format`

| SDK | Gỡ bỏ (lượt assistant cuối cùng) | Thêm |
|---|---|---|
| Python | `{"role": "assistant", "content": "…"}` | `output_config={"format": {"type": "json_schema", "schema": SCHEMA}}` |
| TypeScript | `{ role: 'assistant', content: '…' }` | `output_config: { format: { type: 'json_schema', schema: SCHEMA } }` |
| Go | `anthropic.MessageParam{Role: "assistant", …}` (ở cuối) | `OutputConfig: anthropic.OutputConfigParam{Format: anthropic.JSONOutputFormatParam{…}}` |
| Ruby | `{ role: "assistant", content: "…" }` | `output_config: { format: { type: "json_schema", schema: SCHEMA } }` |
| Java | `Message.builder().role(ASSISTANT)…` (ở cuối) | `.outputConfig(OutputConfig.builder().format(JsonOutputFormat.builder()…build()).build())` |
| C# | `new Message { Role = "assistant", … }` (ở cuối) | `OutputConfig = new OutputConfig { Format = new JsonOutputFormat { … } }` |
| PHP | `['role' => 'assistant', 'content' => '…']` (ở cuối) | `outputConfig: ['format' => ['type' => 'json_schema', 'schema' => $SCHEMA]]` |

### `thinking.display` — chọn lại việc tóm tắt reasoning (Opus 4.7)

| SDK | Thêm |
|---|---|
| Python | `thinking={"type": "adaptive", "display": "summarized"}` |
| TypeScript | `thinking: { type: 'adaptive', display: 'summarized' }` |
| Go | `Thinking: anthropic.ThinkingConfigParamUnion{OfAdaptive: &anthropic.ThinkingConfigAdaptiveParam{Display: anthropic.ThinkingConfigAdaptiveDisplaySummarized}}` |
| Ruby | `thinking: { type: "adaptive", display: "summarized" }` (hoặc `display_:` khi khởi tạo trực tiếp class model) |
| Java | `.thinking(ThinkingConfigAdaptive.builder().display(ThinkingConfigAdaptive.Display.SUMMARIZED).build())` |
| C# | `Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized }` |
| PHP | `thinking: ['type' => 'adaptive', 'display' => 'summarized']` |

Với bất kỳ field nào không có trong các bảng trên, key JSON trong ví dụ Python được chuyển trực tiếp: `snake_case` cho Python/TypeScript/Ruby, tham số đặt tên `camelCase` cho PHP, field struct `PascalCase` cho Go/C#, method builder `camelCase` cho Java.

---

## Giải thích mọi thay đổi bạn thực hiện

Các chỉnh sửa di chuyển thường trông có vẻ tùy tiện đối với người dùng chưa đọc release note — một `temperature` bị gỡ bỏ, một prefill bị xóa, một câu trong system prompt bị viết lại. **Với mỗi chỉnh sửa, hãy nói cho người dùng biết bạn đã thay đổi gì và tại sao**, gắn với thay đổi API hoặc hành vi cụ thể là lý do cho việc đó. Làm điều này trong tóm tắt của bạn ngay khi đang làm việc, không chỉ ở cuối.

Hãy đặc biệt tường minh về **các chỉnh sửa system prompt**. Người dùng có lý do chính đáng để bảo vệ prompt của họ, và các thay đổi tinh chỉnh prompt là các phán đoán (không phải yêu cầu API cứng). Với mỗi chỉnh sửa prompt:

- Trích dẫn nguyên văn trước và sau.
- Nêu rõ sự thay đổi hành vi là động lực cho việc đó (ví dụ: *"Opus 4.7 hiệu chỉnh độ dài phản hồi theo độ phức tạp của tác vụ, nên tôi đã thêm một chỉ dẫn tường minh về độ dài"*, hoặc *"4.6 tuân theo chỉ dẫn theo nghĩa đen hơn, nên câu 'CRITICAL: YOU MUST use the search tool' giờ sẽ khiến tool bị gọi quá mức — đã làm dịu lại thành 'Use the search tool when…'"*).
- Làm rõ chỉnh sửa prompt nào là **tinh chỉnh tùy chọn** (giọng điệu, độ dài, hướng dẫn cho subagent) so với chỉnh sửa code nào **bắt buộc để tránh lỗi 400** (sampling param, `budget_tokens`, prefill). Không bao giờ trình bày một thay đổi prompt tùy chọn như thể nó là bắt buộc.

Nếu bạn áp dụng nhiều chỉnh sửa tinh chỉnh prompt cùng lúc, hãy đưa chúng ra thành một danh sách ngắn để người dùng có thể chấp nhận hoặc từ chối từng mục, thay vì âm thầm viết lại toàn bộ system prompt của họ.

---

## Trước khi di chuyển

1. **Xác nhận model ID đích.** Chỉ dùng đúng các chuỗi từ `shared/models.md` — không thêm hậu tố ngày vào các alias (`claude-opus-4-6`, không phải `claude-opus-4-6-20251101`). Đoán sai ID sẽ dẫn tới lỗi 404.
2. **Kiểm tra code của bạn dùng những tính năng nào** theo checklist này:
   - `thinking: {type: "enabled", budget_tokens: N}` → di chuyển sang adaptive thinking trên Opus 4.6 / Sonnet 4.6 (vẫn hoạt động nhưng đã deprecated)
   - Prefill ở lượt assistant (`messages` kết thúc bằng `role: "assistant"`) → phải thay đổi trên Opus 4.6 / Sonnet 4.6 (trả về lỗi 400)
   - Tham số `output_format` trên `messages.create()` → phải thay đổi trên mọi model (đã deprecated toàn API)
   - `max_tokens > ~16000` → phải dùng streaming trên mọi model (trên ~16K có nguy cơ SDK bị HTTP timeout). Khi streaming, mọi model hiện tại đạt tới 128K trừ Haiku 4.5, giới hạn ở 64K
   - Các beta header `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `interleaved-thinking-2025-05-14` → đã GA trên 4.6, gỡ bỏ chúng và chuyển từ `client.beta.messages.create` sang `client.messages.create`
   - Chuyển từ Sonnet 4.5 → Sonnet 4.6 mà không đặt `effort` → 4.6 mặc định là `high`, có thể làm thay đổi hồ sơ độ trễ/chi phí của bạn
   - System prompt có ngôn từ kiểu `CRITICAL`, `MUST`, `If in doubt, use X` → dễ khiến 4.6 kích hoạt quá mức (xem Prompt-Behavior Changes)
   - Nếu đến từ 3.x / 4.0 / 4.1: cũng cần kiểm tra sampling param (`temperature` + `top_p`), phiên bản tool (`text_editor_20250728`), stop reason `refusal` + `model_context_window_exceeded`, cách xử lý trailing-newline trong tool-param
3. **Test trên một request đơn lẻ trước.** Chạy một lệnh gọi tới model mới, kiểm tra response, rồi mới triển khai rộng.

---

## Destination Models (Model đích được khuyến nghị)

| Nếu bạn đang dùng…                         | Di chuyển sang         | Vì sao                                               |
| ------------------------------------- | ------------------ | ------------------------------------------------- |
| Claude Mythos Preview (`claude-mythos-preview`) | `claude-mythos-5` (bản kế nhiệm của Project Glasswing) hoặc `claude-fable-5` (GA) | Cùng họ tokenizer — chủ yếu chỉ là đổi model ID; gỡ bỏ cấu hình `thinking` và prefill; xem Migrating to Claude Fable 5 |
| Opus 4.7                              | `claude-opus-4-8`  | Model Opus-tier mạnh nhất; cùng bề mặt API như 4.7 (không có breaking change mới) — chủ yếu là tinh chỉnh lại prompt; xem Migrating to Opus 4.8 |
| Opus 4.6                              | `claude-opus-4-8`  | Áp dụng breaking change của Opus 4.7, rồi tới phần tinh chỉnh của 4.8 |
| Opus 4.0 / 4.1 / 4.5 / Opus 3         | `claude-opus-4-8`  | Áp dụng 4.6 → 4.7 → 4.8 theo thứ tự (adaptive thinking, bỏ sampling param, rồi tinh chỉnh lại) |
| Sonnet 4.6                            | `claude-sonnet-5` | Chất lượng gần Opus cho công việc agentic và coding với chi phí Sonnet; adaptive thinking bật mặc định; xem Migrating to Claude Sonnet 5 |
| Sonnet 4.0 / 4.5 / 3.7 / 3.5          | `claude-sonnet-5` | Áp dụng các thay đổi của Sonnet 4.6 trước, rồi tới phần Claude Sonnet 5 |
| Haiku 3 / 3.5                         | `claude-haiku-4-5` | Nhanh nhất và hiệu quả chi phí nhất                   |

Mặc định chọn Opus mới nhất phù hợp với tier của caller trừ khi họ chọn khác một cách tường minh. Các bước di chuyển Opus được xếp lớp: nếu bạn đang ở Opus 4.6 hoặc cũ hơn, áp dụng từng phần theo thứ tự cho tới model đích (ví dụ 4.5 → 4.8 nghĩa là áp dụng lần lượt các phần 4.6, 4.7, và 4.8). Việc chuyển từ 4.7 → 4.8 không có breaking change mới — xem Migrating to Opus 4.8 bên dưới.

---

## Retired Model Replacements (Thay thế cho model đã retired)

Các model này trả về lỗi 404 — cập nhật ngay:

| Model đã retired                 | Ngày retired       | Thay thế drop-in  |
| ----------------------------- | ------------- | -------------------- |
| `claude-3-7-sonnet-20250219`  | 19/02/2026  | `claude-sonnet-5` |
| `claude-3-5-haiku-20241022`   | 19/02/2026  | `claude-haiku-4-5`   |
| `claude-3-opus-20240229`      | 05/01/2026   | `claude-opus-4-8`    |
| `claude-3-5-sonnet-20241022`  | 28/10/2025  | `claude-sonnet-5` |
| `claude-3-5-sonnet-20240620`  | 28/10/2025  | `claude-sonnet-5` |
| `claude-3-sonnet-20240229`    | 21/07/2025  | `claude-sonnet-5` |
| `claude-2.1`, `claude-2.0`    | 21/07/2025  | `claude-sonnet-5` |

## Deprecated Models (Model sắp bị retired)

| Model                         | Ngày retired       | Thay thế          |
| ----------------------------- | ------------- | -------------------- |
| `claude-3-haiku-20240307`     | 19/04/2026  | `claude-haiku-4-5`   |
| `claude-opus-4-20250514`      | 15/06/2026 | `claude-opus-4-8`    |
| `claude-sonnet-4-20250514`    | 15/06/2026 | `claude-sonnet-5` |

---

## Breaking Changes by Source Model (Breaking change theo model nguồn)

### Di chuyển từ Sonnet 4.5 sang Sonnet 4.6 (thay đổi giá trị mặc định của effort)

Sonnet 4.5 không có tham số `effort`; Sonnet 4.6 mặc định là `high`. Nếu bạn chỉ đổi chuỗi model và không làm gì khác, bạn có thể thấy độ trễ và mức dùng token cao hơn đáng kể. Hãy đặt `effort` một cách tường minh.

**Điểm khởi đầu được khuyến nghị:**

| Workload                                          | Bắt đầu ở       | Ghi chú                                                                                                    |
| ------------------------------------------------- | -------------- | -------------------------------------------------------------------------------------------------------- |
| Chat, phân loại, sinh nội dung          | `low`          | Với `thinking: {"type": "disabled"}` bạn sẽ thấy hiệu năng tương đương hoặc tốt hơn so với Sonnet 4.5 không-thinking |
| Đa số ứng dụng (cân bằng)                      | `medium`       | Điểm cân bằng mặc định giữa chất lượng và chi phí                                                              |
| Coding dạng agentic, workflow dùng nhiều tool              | `medium`       | Kết hợp với adaptive thinking và `max_tokens` rộng rãi (lên tới 128K khi streaming — mức trần của Sonnet 4.6) |
| Agent đa bước tự động, vòng lặp dài hạn  | `high`         | Giảm xuống `medium` nếu độ trễ/token trở thành vấn đề                                                |
| Agent dùng máy tính (computer-use)                               | `high` + adaptive | Độ chính xác computer-use tốt nhất của Sonnet 4.6 đạt được với adaptive + high                                                          |

Riêng với các workload chat không-thinking:

```python
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=8192,
    thinking={"type": "disabled"},
    output_config={"effort": "low"},
    messages=[{"role": "user", "content": "..."}],
)
```

**Khi nào nên dùng Opus 4.6 thay thế:** các bài toán khó nhất và có tầm nhìn dài nhất — di chuyển codebase lớn, nghiên cứu chuyên sâu, công việc tự động kéo dài. Sonnet 4.6 thắng thế về tốc độ phản hồi và hiệu quả chi phí.

### Di chuyển sang Opus 4.6 / Sonnet 4.6 (từ bất kỳ model cũ hơn nào)

**1. Extended thinking thủ công đã deprecated — dùng adaptive thinking.**

`thinking: {type: "enabled", budget_tokens: N}` (extended thinking thủ công với ngân sách token cố định) đã deprecated trên Opus 4.6 và Sonnet 4.6. Thay bằng `thinking: {type: "adaptive"}`, để Claude tự quyết định khi nào và nghĩ bao nhiêu. Adaptive thinking cũng tự động bật interleaved thinking (không cần beta header).

```python
# Cũ (vẫn hoạt động trên model cũ hơn, đã deprecated trên 4.6)
response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 8000},
    messages=[...]
)

# Mới (Opus 4.6 / Sonnet 4.6)
response = client.messages.create(
    model="claude-opus-4-6",  # hoặc "claude-sonnet-4-6"
    max_tokens=16000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},  # tùy chọn: low | medium | high | max
    messages=[...]
)
```

Adaptive thinking là đích đến dài hạn, và theo các đánh giá nội bộ nó vượt trội hơn extended thinking thủ công. Hãy chuyển sang khi có thể.

**Giải pháp tạm thời:** extended thinking thủ công vẫn *hoạt động* trên Opus 4.6 và Sonnet 4.6 (đã deprecated, sẽ bị gỡ bỏ trong một bản phát hành tương lai). Nếu bạn cần một ngưỡng cứng trong lúc di chuyển — ví dụ để giới hạn chi phí token cho một workload đang chạy vượt mức trước khi bạn tinh chỉnh xong `effort` — bạn có thể giữ `budget_tokens` cùng với một giá trị `effort` tường minh, rồi gỡ bỏ nó trong một bước tiếp theo. `budget_tokens` phải nhỏ hơn `max_tokens` một cách nghiêm ngặt:

```python
# Chỉ tạm thời — đã deprecated, dự định gỡ bỏ
client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=16384,
    thinking={"type": "enabled", "budget_tokens": 8192},  # phải nhỏ hơn max_tokens
    output_config={"effort": "medium"},
    messages=[...],
)
```

Nếu người dùng hỏi về "ngân sách thinking" trên 4.6, câu trả lời được khuyến nghị là `effort` — dùng `low`, `medium`, `high`, hoặc `max` thay vì một con số token.

**2. Tham số Effort (chỉ Opus 4.5, Opus 4.6, Sonnet 4.6).**

Kiểm soát độ sâu của thinking và tổng chi phí token. Nằm bên trong `output_config`, không phải ở top-level. Mặc định là `high`. `max` được hỗ trợ trên Fable 5, Opus 4.6 trở về sau, Sonnet 5, và Sonnet 4.6 — nó gây lỗi trên Sonnet 4.5 và Haiku 4.5.

```python
output_config={"effort": "medium"}  # thường là điểm cân bằng chi phí/chất lượng tốt nhất
```

### Di chuyển sang họ 4.6 (Opus 4.6 và Sonnet 4.6)

**3. Prefill ở lượt assistant trả về lỗi 400 (Opus 4.6 và Sonnet 4.6).**

Phản hồi được prefill ở lượt assistant cuối cùng không còn được hỗ trợ trên cả Opus 4.6 lẫn Sonnet 4.6 — cả hai đều trả về lỗi 400. Thêm message assistant *ở nơi khác* trong hội thoại (ví dụ cho các ví dụ few-shot) vẫn hoạt động bình thường. Chọn phương án thay thế phù hợp với việc prefill đang làm:

| Prefill được dùng để                               | Thay thế                                                                                                                               |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| Ép output theo dạng JSON / YAML / schema                | `output_config.format` với `json_schema` — xem ví dụ bên dưới                                                                           |
| Ép một nhãn phân loại                     | Tool với một field enum chứa các nhãn hợp lệ, hoặc structured output                                                                    |
| Bỏ qua phần mở đầu (`Here is the summary:\n`)      | Chỉ dẫn trong system prompt: *"Respond directly without preamble. Do not start with phrases like 'Here is...' or 'Based on...'."*           |
| Lái tránh các refusal không phù hợp                       | Thường không còn cần thiết nữa — 4.6 refuse phù hợp hơn nhiều. Prompting đơn giản ở lượt user là đủ.                                                   |
| Tiếp tục một response bị ngắt quãng                 | Chuyển phần tiếp nối vào lượt user: *"Your previous response was interrupted and ended with `[last text]`. Continue from there."*     |
| Chèn nhắc nhở / hydrat hóa context            | Chèn vào lượt user thay vào đó. Với agent harness phức tạp, expose context qua một tool call hoặc trong lúc compaction.                      |

```python
# Cũ (lỗi trên Opus 4.6 / Sonnet 4.6) — prefill ép định dạng JSON
messages=[
    {"role": "user", "content": "Extract the name."},
    {"role": "assistant", "content": "{\"name\": \""},
]

# Mới — structured output thay thế prefill
response = client.messages.create(
    model="claude-opus-4-6",
    max_tokens=1024,
    output_config={"format": {"type": "json_schema", "schema": {...}}},
    messages=[{"role": "user", "content": "Extract the name."}],
)
```

**4. Dùng streaming cho `max_tokens > ~16K` (mọi model); chỉ Haiku 4.5 có giới hạn thấp hơn, ở mức 64K.**

Các request không streaming sẽ gặp SDK HTTP timeout khi `max_tokens` cao, bất kể model — hãy streaming cho bất kỳ output nào trên ~16K. Mức trần có thể streaming là 128K cho mọi model hiện tại trừ Haiku 4.5, giới hạn ở 64K.

```python
with client.messages.stream(model="claude-opus-4-6", max_tokens=64000, ...) as stream:
    message = stream.get_final_message()
```

**5. JSON escaping trong tool call có thể khác (Opus 4.6 và Sonnet 4.6).**

Cả hai model 4.6 có thể sinh field `input` của tool call với cách escape Unicode hoặc forward-slash khác nhau. Luôn parse bằng `json.loads()` / `JSON.parse()` — không bao giờ so khớp chuỗi thô với input đã serialize.

### Mọi model

**6. `output_format` → `output_config.format` (áp dụng toàn API).**

Tham số top-level cũ `output_format` trên `messages.create()` đã deprecated. Dùng `output_config.format` thay thế. Đây không phải riêng cho 4.6 — áp dụng cho mọi model.

---

## Beta Header cần gỡ bỏ trên 4.6

Một số beta header từng bắt buộc trên 4.5 giờ đã GA trên 4.6 và nên được gỡ bỏ. Để lại chúng không gây hại nhưng gây hiểu nhầm; gỡ bỏ chúng cũng cho phép bạn chuyển từ `client.beta.messages.create(...)` về lại `client.messages.create(...)`.

| Header                                    | Trạng thái trên 4.6                                              | Hành động                                                  |
| ----------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------- |
| `effort-2025-11-24`                       | Tham số Effort đã GA                                     | Gỡ bỏ                                                  |
| `fine-grained-tool-streaming-2025-05-14`  | Đã GA                                                         | Gỡ bỏ                                                  |
| `interleaved-thinking-2025-05-14`         | Adaptive thinking tự động bật interleaved thinking | Gỡ bỏ khi dùng adaptive thinking; vẫn hoạt động trên Sonnet 4.6 *với* extended thinking thủ công, nhưng đường đó đã deprecated |
| `token-efficient-tools-2025-02-19`        | Đã tích hợp sẵn vào mọi model Claude 4+                           | Gỡ bỏ (không có tác dụng)                                                      |
| `output-128k-2025-02-19`                  | Đã tích hợp sẵn vào các model Claude 4+                           | Gỡ bỏ (không có tác dụng)                                                      |

Sau khi gỡ hết các header này và hoàn tất việc chuyển sang adaptive thinking, bạn có thể chuyển call site của SDK từ namespace beta về lại namespace thông thường:

```python
# Trước
response = client.beta.messages.create(
    model="claude-opus-4-5",
    betas=["interleaved-thinking-2025-05-14", "effort-2025-11-24"],
    ...
)

# Sau
response = client.messages.create(
    model="claude-opus-4-6",
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},
    ...
)
```

---

## Các thay đổi bổ sung khi đến từ 3.x / 4.0 / 4.1 → 4.6

Nếu bạn nhảy từ Opus 4.1, Sonnet 4, Sonnet 3.7, hoặc một model Claude 3.x cũ hơn thẳng lên 4.6, hãy áp dụng mọi thứ ở trên *cộng thêm* các mục trong phần này. Người dùng đã ở Opus 4.5 / Sonnet 4.5 có thể bỏ qua phần này.

**1. Sampling parameter: `temperature` HOẶC `top_p`, không cả hai.**

Truyền cả hai sẽ gây lỗi trên mọi model Claude 4+:

```python
# Cũ (chỉ 3.x — lỗi trên 4+)
client.messages.create(temperature=0.7, top_p=0.9, ...)

# Mới
client.messages.create(temperature=0.7, ...)  # hoặc top_p, không cả hai
```

**2. Cập nhật phiên bản tool.**

Các phiên bản tool cũ không được hỗ trợ trên 4+. **Cả field `type` lẫn `name` đều thay đổi** — `text_editor_20250728` và `str_replace_based_edit_tool` là một cặp; cập nhật một cái mà không cập nhật cái kia sẽ gây lỗi 400. Cũng gỡ bỏ lệnh `undo_edit` khỏi tích hợp text-editor của bạn:

| Cũ                                               | Mới                                                     |
| ------------------------------------------------- | ------------------------------------------------------- |
| `text_editor_20250124` + `str_replace_editor`     | `text_editor_20250728` + `str_replace_based_edit_tool`  |
| `code_execution_*` (các phiên bản cũ hơn)             | `code_execution_20260521`                               |
| Lệnh `undo_edit`                               | *(không còn được hỗ trợ — xóa các call site)*             |

```python
# Trước
tools = [{"type": "text_editor_20250124", "name": "str_replace_editor"}]

# Sau — CẢ HAI field đều thay đổi
tools = [{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}]
```

**3. Xử lý stop reason `refusal`.**

Claude 4+ có thể trả về `stop_reason: "refusal"` trong response. Nếu code của bạn chỉ xử lý `end_turn` / `tool_use` / `max_tokens`, hãy thêm một nhánh:

```python
if response.stop_reason == "refusal":
    # Hiển thị refusal cho người dùng; không retry lại với cùng một prompt
    ...
```

**4. Xử lý stop reason `model_context_window_exceeded` (4.5+).**

Khác với `max_tokens`: nó có nghĩa là model đã chạm giới hạn *context window*, không phải mức output được yêu cầu. Xử lý cả hai:

```python
if response.stop_reason == "model_context_window_exceeded":
    # Context window đã hết — compact hoặc chia nhỏ hội thoại
    ...
elif response.stop_reason == "max_tokens":
    # Đã chạm mức output được yêu cầu — retry với max_tokens cao hơn hoặc streaming
    ...
```

**5. Giữ lại dòng trắng cuối (trailing newline) trong tham số chuỗi của tool call (4.5+).**

4.5 và 4.6 giữ lại các dòng trắng cuối mà các model cũ hơn từng cắt bỏ. Nếu phần triển khai tool của bạn so khớp chuỗi chính xác với giá trị `input` của tool-call (ví dụ `if name == "foo"`), hãy kiểm tra xem chúng còn khớp không khi model gửi `"foo\n"`. Chuẩn hóa bằng `.rstrip()` ở phía nhận thường là cách sửa đơn giản nhất.

**6. Haiku: rate limit được đặt lại giữa các thế hệ model.**

Haiku 4.5 có pool rate-limit riêng, tách biệt khỏi Haiku 3 / 3.5. Nếu bạn đang tăng dần traffic trong lúc di chuyển, hãy kiểm tra giới hạn Haiku 4.5 theo tier của bạn tại [API rate limits](https://platform.claude.com/docs/en/api/rate-limits) — một quota từng phục vụ tốt traffic của Haiku 3.5 có thể cần nâng tier để phục vụ cùng khối lượng đó trên 4.5.

---

## Thay đổi hành vi Prompt (Opus 4.5 / 4.6, Sonnet 4.6)

Những điều này không làm hỏng code của bạn, nhưng các prompt từng hoạt động tốt trên 4.5-trở-về-trước có thể kích hoạt quá mức hoặc quá ít trên 4.6. Hãy tinh chỉnh khi cần.

**1. Chỉ dẫn mang tính áp đặt mạnh gây kích hoạt quá mức.** Opus 4.5 và 4.6 tuân theo system prompt sát hơn nhiều so với các model trước. Các prompt được viết để *vượt qua* sự do dự cũ giờ đã trở nên quá áp đặt:

| Trước (hoạt động tốt trên 4.0 / 4.5)                | Sau (dùng trên 4.6)                        |
| ------------------------------------------- | ------------------------------------------ |
| `CRITICAL: You MUST use this tool when...`  | `Use this tool when...`                   |
| `Default to using [tool]`                   | `Use [tool] when it would improve X`      |
| `If in doubt, use [tool]`                   | *(xóa — không còn cần thiết)*             |

Nếu model đang kích hoạt một tool hoặc skill quá thường xuyên, cách sửa gần như luôn là giảm bớt ngôn từ, không phải thêm nhiều rào chắn hơn.

**2. Suy nghĩ quá mức và khám phá quá đà (Opus 4.6).** Ở các mức `effort` cao hơn, Opus 4.6 khám phá nhiều hơn trước khi trả lời. Nếu điều đó tiêu tốn quá nhiều token thinking, hãy giảm `effort` trước (`medium` thường là điểm ngọt) trước khi thêm chỉ dẫn văn xuôi để giới hạn reasoning.

**3. Sinh subagent quá hăng hái (Opus 4.6).** Opus 4.6 có xu hướng mạnh trong việc ủy quyền cho subagent. Nếu bạn thấy nó sinh subagent cho việc mà một lệnh `grep` hay `read` trực tiếp là đủ, hãy thêm hướng dẫn: *"Use subagents only for parallel or independent workstreams. For single-file reads or sequential operations, work directly."*

**4. Làm phức tạp hóa quá mức (Opus 4.5 / 4.6).** Cả hai model có thể thêm file, abstraction, hoặc xử lý lỗi phòng thủ vượt quá những gì được yêu cầu. Nếu bạn muốn thay đổi tối thiểu, hãy yêu cầu tường minh: *"Only make changes directly requested. Don't add helpers, abstractions, or error handling for scenarios that can't happen."*

**5. Output toán học dạng LaTeX (Opus 4.6).** Opus 4.6 mặc định dùng LaTeX (`\frac{}{}`, `$...$`) cho nội dung toán học và kỹ thuật. Nếu bạn cần văn bản thuần, hãy chỉ dẫn tường minh: *"Format all math as plain text — no LaTeX, no `$`, no `\frac{}{}`. Use `/` for division and `^` for exponents."*

**6. Bỏ qua tóm tắt bằng lời (họ 4.6).** Các model 4.6 súc tích hơn và có thể bỏ qua đoạn tóm tắt sau một tool call, nhảy thẳng sang hành động tiếp theo. Nếu bạn dựa vào các tóm tắt đó để theo dõi, hãy thêm: *"After completing a task that involves tool use, provide a brief summary of what you did."*

**7. "Think" như một từ kích hoạt (Opus 4.5 khi tắt thinking).** Khi `thinking` tắt, Opus 4.5 đặc biệt nhạy cảm với từ *think* và có thể suy luận nhiều hơn mức bạn muốn. Hãy dùng `consider`, `evaluate`, hoặc `reason through` thay thế.

---

## Bảng tham chiếu nhanh đổi tên Model ID

| Chuỗi cũ (nguồn di chuyển)  | Chuỗi mới         |
| ------------------------------ | ------------------ |
| `claude-opus-4-7`              | `claude-opus-4-8`  |
| `claude-opus-4-6`              | `claude-opus-4-8`  |
| `claude-opus-4-5`              | `claude-opus-4-8`  |
| `claude-opus-4-1`              | `claude-opus-4-8`  |
| `claude-opus-4-0`              | `claude-opus-4-8`  |
| `claude-mythos-preview`        | `claude-mythos-5` (Project Glasswing) hoặc `claude-fable-5` |
| `claude-sonnet-4-6`            | `claude-sonnet-5`|
| `claude-sonnet-4-5`            | `claude-sonnet-5`|
| `claude-sonnet-4-0`            | `claude-sonnet-5`|

Các alias cũ hơn (`claude-opus-4-7`, `claude-opus-4-6`, `claude-opus-4-5`, `claude-sonnet-4-6`, `claude-sonnet-4-5`, v.v.) vẫn đang hoạt động và có thể được pin nếu bạn cần thêm thời gian trước khi nâng cấp — xem `shared/models.md` để có danh sách legacy đầy đủ.

### Model ID trên Amazon Bedrock

Nếu code dùng client `AnthropicBedrockMantle` (Python `anthropic[bedrock]`, TypeScript `@anthropic-ai/bedrock-sdk`, Java `BedrockMantleBackend`, Go `bedrock.NewMantleClient`, v.v.) hoặc trỏ tới `https://bedrock-mantle.{region}.api.aws/anthropic`, thì nó đang chạy trên **Claude in Amazon Bedrock**. Mọi breaking change trong hướng dẫn này áp dụng không đổi ở đó — nó phục vụ cùng hình dạng Messages API — nhưng model ID mang tiền tố provider `anthropic.`:

| ID first-party | ID Bedrock |
|---|---|
| `claude-opus-4-8` | `anthropic.claude-opus-4-8` |
| `claude-opus-4-7` | `anthropic.claude-opus-4-7` |
| `claude-sonnet-5` | `anthropic.claude-sonnet-5` |
| `claude-haiku-4-5` | `anthropic.claude-haiku-4-5` |

Khi di chuyển một file Bedrock, áp dụng cùng dòng trong bảng đổi tên như first-party, rồi giữ/thêm tiền tố `anthropic.`. **Không** sinh một ID first-party dạng `claude-*` cho client Bedrock — nó sẽ lỗi 400.

**Bỏ qua với Bedrock:** mục checklist về phiên bản tool `code_execution_*` và phần **Task Budgets** — cả hai đều không có trên Bedrock (xem `shared/platform-availability.md` để có bảng theo từng tính năng). Mọi thứ khác trong hướng dẫn này — `effort`, adaptive/extended thinking, `output_config.format`, `thinking.display`, fine-grained tool streaming, đếm token — đều có sẵn trên Bedrock.

> **Ngoài phạm vi:** tích hợp Amazon Bedrock kiểu cũ (API `InvokeModel` / `Converse` với ID có versioned ARN như `anthropic.claude-3-5-sonnet-20241022-v2:0`) dùng hình dạng request và định dạng model-ID khác. Hướng dẫn này không bao gồm nó; hãy WebFetch trang Bedrock trong `shared/live-sources.md` nếu người dùng đang di chuyển giữa hai kiểu tích hợp Bedrock.

### Claude Platform trên AWS

Nếu code dùng `AnthropicAWS` / `AnthropicAws` / `anthropicaws.NewClient` / `AnthropicAwsClient` (hoặc trỏ tới `https://aws-external-anthropic.{region}.api.aws`), thì nó đang chạy trên **Claude Platform on AWS** — do Anthropic vận hành, tương đương API cùng ngày. Model ID là chuỗi **first-party trần**; áp dụng bảng đổi tên ở trên **nguyên văn** và mọi phần breaking-change trong hướng dẫn này không đổi. Không có gì cần bỏ qua. **Không** thêm tiền tố `anthropic.` (đó là Amazon Bedrock, một dịch vụ khác). Xem `shared/claude-platform-on-aws.md` để biết chi tiết về client/auth.

---

## Migration Checklist (Checklist di chuyển)

Mỗi mục đều được gắn nhãn: mục **`[BLOCKS]`** gây ra lỗi 400, vòng lặp vô hạn, timeout âm thầm, hoặc chọn sai tool nếu bị bỏ sót — áp dụng chúng như các chỉnh sửa code, không phải như gợi ý. Mục **`[TUNE]`** là các điều chỉnh về chất lượng/chi phí.

Với mỗi file gọi `messages.create()` / phương thức SDK tương đương:

- [ ] **[BLOCKS]** Cập nhật chuỗi `model=` sang alias mới
- [ ] **[BLOCKS]** Thay `budget_tokens` bằng `thinking={"type": "adaptive"}` (đã deprecated trên Opus 4.6 / Sonnet 4.6)
- [ ] **[BLOCKS]** Chuyển `format` từ `output_format` top-level vào trong `output_config.format`
- [ ] **[BLOCKS]** Gỡ bỏ mọi prefill ở lượt assistant nếu đích là Opus 4.6 hoặc Sonnet 4.6 (xem bảng thay thế prefill)
- [ ] **[BLOCKS]** Chuyển sang streaming nếu `max_tokens > ~16000` (nếu không sẽ gây SDK HTTP timeout)
- [ ] **[TUNE]** Xác minh phần xử lý tool-input parse JSON thay vì so khớp chuỗi thô với input đã serialize (4.6 có thể escape Unicode / forward slash khác đi; hầu hết SDK đã expose `block.input` như một object đã parse)
- [ ] **[TUNE]** Đặt `output_config={"effort": "..."}` một cách tường minh — đặc biệt khi chuyển Sonnet 4.5 → Sonnet 4.6 (4.6 mặc định là `high`)
- [ ] **[TUNE]** Gỡ bỏ các beta header đã GA: `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `token-efficient-tools-2025-02-19`, `output-128k-2025-02-19`; gỡ bỏ `interleaved-thinking-2025-05-14` khi đã dùng adaptive thinking
- [ ] **[TUNE]** Chuyển `client.beta.messages.create(...)` → `client.messages.create(...)` khi đã gỡ hết các beta
- [ ] **[TUNE]** Rà soát system prompt để tìm ngôn từ tool mang tính áp đặt mạnh (`CRITICAL:`, `MUST`, `If in doubt`) và giảm bớt

**Mục bổ sung khi đến từ 3.x / 4.0 / 4.1:**
- [ ] **[BLOCKS]** Gỡ bỏ một trong hai `temperature` hoặc `top_p` (truyền cả hai sẽ lỗi 400 trên Claude 4+)
- [ ] **[BLOCKS]** Cập nhật `type` của tool text-editor thành `text_editor_20250728`
- [ ] **[BLOCKS]** Cập nhật `name` của tool text-editor thành `str_replace_based_edit_tool` — **chỉ đổi `type` và giữ `name: "str_replace_editor"` sẽ trả về lỗi 400**
- [ ] **[BLOCKS]** Cập nhật tool code-execution thành `code_execution_20260521`
- [ ] **[BLOCKS]** Xóa mọi call site dùng lệnh `undo_edit`
- [ ] **[TUNE]** Thêm xử lý cho `stop_reason == "refusal"`
- [ ] **[TUNE]** Thêm xử lý cho `stop_reason == "model_context_window_exceeded"` (4.5+)
- [ ] **[TUNE]** Xác minh việc so khớp chuỗi tool-param chấp nhận được trailing newline (được giữ lại trên 4.5+)
- [ ] **[TUNE]** Nếu chuyển sang Haiku 4.5: rà soát tier rate-limit (pool riêng biệt so với Haiku 3.x)

**Xác minh:**
- [ ] Chạy một request test và kiểm tra `response.stop_reason`, `response.usage`, và xem hành vi tool-use / thinking có khớp với kỳ vọng không

Với các prompt được cache: thứ tự render và các input để hash không thay đổi, nên các breakpoint `cache_control` hiện có vẫn hoạt động. Tuy nhiên, **việc đổi chuỗi model sẽ làm mất hiệu lực cache hiện có** — request đầu tiên trên model mới sẽ ghi lại cache từ đầu.

---

## Di chuyển sang Opus 4.7

> **Model ID `claude-opus-4-7` là chính xác như được viết ở đây.** Khi người dùng yêu cầu di chuyển sang Opus 4.7, hãy viết `model="claude-opus-4-7"` chính xác như vậy. **Không** WebFetch để xác minh — hướng dẫn này là nguồn thông tin xác thực cho các model ID đích. Mục tương ứng tồn tại trong `shared/models.md`.

Claude Opus 4.7 từng là model mạnh nhất của Anthropic lúc ra mắt và giờ là Opus thế hệ trước (Opus 4.8 là bản hiện tại — xem Migrating to Opus 4.8 bên dưới). Model này có tính tự động cao và hoạt động cực tốt trong các công việc agentic tầm nhìn dài, công việc tri thức, tác vụ vision, và tác vụ về memory. Phần này tóm tắt mọi thứ mới ra mắt cùng 4.7 và vẫn là lộ trình breaking-change theo từng lớp cho những ai đến từ Opus 4.6 hoặc cũ hơn. Nó được xếp lớp trên phần di chuyển 4.6 ở trên — nếu bạn đến từ Opus 4.5 hoặc cũ hơn, hãy áp dụng các thay đổi của 4.6 trước, rồi tới phần này, rồi tới phần 4.8.

**Tóm tắt nhanh cho người đã ở Opus 4.6:** cập nhật model ID thành `claude-opus-4-7`, gỡ bỏ mọi `budget_tokens` và sampling parameter còn sót lại (cả hai đều lỗi 400 trên Opus 4.7), cho `max_tokens` thêm khoảng dư và tái xác lập baseline bằng `count_tokens()` với model mới, chọn lại `thinking.display: "summarized"` nếu reasoning được hiển thị cho người dùng, và tinh chỉnh lại `effort` — nó quan trọng hơn trên 4.7 so với bất kỳ Opus nào trước đó.

### Breaking change (sẽ gây lỗi 400 trên Opus 4.7)

**Đã gỡ bỏ extended thinking.**

`thinking: {type: "enabled", budget_tokens: N}` không còn được hỗ trợ trên Claude Opus 4.7 hoặc các model sau đó và trả về lỗi 400. Chuyển sang adaptive thinking (`thinking: {type: "adaptive"}`) và dùng tham số effort để kiểm soát độ sâu thinking. Adaptive thinking **tắt theo mặc định** trên Claude Opus 4.7: các request không có field `thinking` sẽ chạy mà không thinking, giống hành vi của Opus 4.6. Đặt `thinking: {type: "adaptive"}` tường minh để bật nó.

```python
# Trước (Opus 4.6)
client.messages.create(
    model="claude-opus-4-6",
    max_tokens=64000,
    thinking={"type": "enabled", "budget_tokens": 32000},
    messages=[{"role": "user", "content": "..."}],
)

# Sau (Opus 4.7)
client.messages.create(
    model="claude-opus-4-7",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={"effort": "high"},  # hoặc "max", "xhigh", "medium", "low"
    messages=[{"role": "user", "content": "..."}],
)
```

Nếu caller trước đó không dùng extended thinking, không cần thay đổi gì — thinking tắt theo mặc định, hoặc có thể đặt tường minh bằng `thinking={"type": "disabled"}`.

Xóa hoàn toàn phần code liên quan tới `budget_tokens`. Về giá trị `effort` thay thế, xem **Chọn mức effort trên Opus 4.7** bên dưới — không có ánh xạ 1:1 chính xác từ `budget_tokens`.

**Đã gỡ bỏ sampling parameter.**

Các tham số `temperature`, `top_p`, và `top_k` không còn được chấp nhận trên Claude Opus 4.7. Các request có chứa chúng sẽ trả về lỗi 400. Gỡ bỏ các field này khỏi payload request. Prompting là cách được khuyến nghị để định hướng hành vi model trên Claude Opus 4.7. Nếu bạn từng dùng `temperature = 0` để có tính xác định (determinism), lưu ý rằng nó chưa bao giờ đảm bảo output giống hệt nhau trên các model trước.

```python
# Trước — lỗi trên Opus 4.7
client.messages.create(temperature=0.7, top_p=0.9, ...)

# Sau
client.messages.create(...)  # không còn sampling param
```

- **Nếu ý định là để có tính xác định** — dùng `effort: "low"` với một prompt chặt chẽ hơn.
- **Nếu ý định là để có biến thiên sáng tạo** — cách thay thế cho prompt phụ thuộc vào use case; **hãy hỏi người dùng** cách họ muốn có sự biến thiên. Nếu không thể hỏi, hãy thêm một chỉ dẫn phù hợp với use case theo kiểu *"choose something off-distribution and interesting"* — ví dụ với sinh văn bản, *"Vary your phrasing and structure across responses"*; với frontend/design, dùng cách tiếp cận đề xuất-4-hướng bên dưới ở phần **Design and frontend coding**.

### Chọn mức effort trên Opus 4.7

`budget_tokens` kiểm soát mức độ *thinking*; `effort` kiểm soát mức độ thinking *và* hành động, nên không có ánh xạ 1:1 chính xác. **Dùng `xhigh` để có kết quả tốt nhất trong các use case coding và agentic, và tối thiểu `high` cho hầu hết use case nhạy cảm với trí tuệ (intelligence-sensitive).** Thử nghiệm các mức khác để tinh chỉnh thêm mức dùng token và trí tuệ:

| Mức | Dùng khi | Ghi chú |
| --- | --- | --- |
| `max` | Các tác vụ đòi hỏi trí tuệ cao đáng để test ở mức trần | Có thể mang lại lợi ích trong một số use case nhưng có thể giảm dần hiệu quả khi tăng mức dùng token; dễ bị suy nghĩ quá mức |
| `xhigh` | **Hầu hết use case coding và agentic** | Mức tốt nhất cho các use case này; được dùng làm mặc định trong Claude Code |
| `high` | Use case nhạy cảm với trí tuệ nói chung | Cân bằng giữa mức dùng token và trí tuệ; mức tối thiểu được khuyến nghị cho hầu hết công việc nhạy cảm với trí tuệ |
| `medium` | Use case nhạy cảm chi phí cần giảm mức dùng token, đánh đổi với trí tuệ | |
| `low` | Tác vụ ngắn, có phạm vi rõ ràng, và workload nhạy cảm về độ trễ, không nhạy cảm với trí tuệ | |

### Thay đổi mặc định âm thầm (không lỗi, nhưng hành vi khác đi)

**Nội dung thinking bị lược bỏ theo mặc định.**

Các block thinking vẫn xuất hiện trong luồng response trên Claude Opus 4.7, nhưng field `thinking` của chúng rỗng trừ khi bạn chọn tham gia (opt in) tường minh. Đây là một thay đổi âm thầm so với Claude Opus 4.6, nơi mặc định là trả về văn bản thinking đã tóm tắt. Để khôi phục nội dung thinking đã tóm tắt trên Claude Opus 4.7, hãy đặt `thinking.display` thành `"summarized"`. **Tên field của block không đổi** — vẫn là `block.thinking` trên một block kiểu `thinking`; đừng đổi tên nó.

**Phát hiện điều này:** bất kỳ code nào đọc `block.thinking` (hoặc tương đương) từ một block kiểu `thinking` và hiển thị nó trong UI, log, hay trace. **Cách sửa nằm ở tham số request, không phải ở phần xử lý response** — thêm `display: "summarized"` vào tham số `thinking`:

```python
thinking={"type": "adaptive", "display": "summarized"}  # "display" là mới trên Opus 4.7; giá trị: "omitted" (mặc định) | "summarized"
```

Mặc định là `"omitted"` trên Claude Opus 4.7. Nếu nội dung thinking chưa từng được hiển thị ở đâu, không cần thay đổi. Nếu sản phẩm của bạn stream reasoning cho người dùng, mặc định mới sẽ xuất hiện như một khoảng dừng dài trước khi output bắt đầu; hãy đặt `display: "summarized"` để khôi phục việc hiển thị tiến trình trong lúc thinking.

**Cách đếm token đã cập nhật.**

Claude Opus 4.7 và Claude Opus 4.6 đếm token khác nhau. Cùng một đoạn văn bản input sẽ cho số token cao hơn trên Claude Opus 4.7 so với Claude Opus 4.6, và `/v1/messages/count_tokens` sẽ trả về số token khác cho Claude Opus 4.7 so với Claude Opus 4.6. Hiệu suất token của Claude Opus 4.7 có thể thay đổi tùy hình dạng workload. Các can thiệp về prompting, `task_budget`, và `effort` có thể giúp kiểm soát chi phí và đảm bảo mức dùng token phù hợp. Lưu ý rằng các cách kiểm soát này có thể đánh đổi với trí tuệ của model. **Cập nhật tham số `max_tokens` để có thêm khoảng dư, kể cả các ngưỡng kích hoạt compaction.** Claude Opus 4.7 cung cấp context window 1M ở mức giá API tiêu chuẩn, không có phụ phí long-context.

Những gì khác cần kiểm tra:

- Bộ ước lượng token phía client (các phép xấp xỉ kiểu tiktoken) được hiệu chỉnh theo 4.6
- Bộ tính chi phí nhân số token với một mức giá cố định trên mỗi token
- Ngưỡng retry rate-limit dựa trên số token đo được

Tái xác lập baseline bằng cách chạy lại `client.messages.count_tokens()` với `claude-opus-4-7` trên một mẫu đại diện các prompt của caller. Đừng áp dụng một hệ số nhân chung chung. Với các workload nhạy cảm chi phí, cân nhắc giảm `effort` xuống một mức (ví dụ `high` → `medium`). Với các vòng lặp agentic, cân nhắc áp dụng Task Budgets (bên dưới).

### Tính năng mới: Task Budgets (beta)

Opus 4.7 giới thiệu **task budget** — cho Claude biết nó có bao nhiêu token cho toàn bộ một vòng lặp agentic (thinking + tool call + output cuối cùng). Model thấy một bộ đếm ngược đang chạy và dùng nó để ưu tiên công việc và kết thúc một cách hợp lý khi ngân sách sắp hết.

Đây là một **gợi ý mà model được biết**, không phải một mức trần cứng. Nó khác với `max_tokens`, vẫn là giới hạn thực thi cho mỗi response và *không* được hiển thị cho model. Dùng `task_budget` khi bạn muốn model tự điều chỉnh; dùng `max_tokens` như một mức trần cứng để giới hạn mức dùng.

Yêu cầu beta header `task-budgets-2026-03-13`:

```python
client.beta.messages.create(
    betas=["task-budgets-2026-03-13"],
    model="claude-opus-4-7",
    max_tokens=64000,
    thinking={"type": "adaptive"},
    output_config={
        "effort": "high",
        "task_budget": {"type": "tokens", "total": 128000},
    },
    messages=[...],
)
```

Đặt một ngân sách rộng rãi cho các tác vụ agentic mở và siết chặt lại cho các tác vụ nhạy cảm về độ trễ. **`task_budget.total` tối thiểu là 20.000 token.** Nếu ngân sách quá hạn hẹp cho tác vụ, model có thể hoàn thành nó kém kỹ lưỡng hơn, và tham chiếu ngân sách như một ràng buộc. **Đừng thêm `task_budget` trong lúc di chuyển trừ khi bạn chắc chắn giá trị ngân sách là đúng** — nếu bạn có thể chạy workload và đo đạc, hãy làm vậy; nếu không, hãy hỏi người dùng về giá trị thay vì đoán. Đây là đòn bẩy chính để bù trừ cho sự thay đổi cách đếm token trên các workload agentic.

### Cải thiện năng lực

**Vision độ phân giải cao.** Opus 4.7 là model Claude đầu tiên hỗ trợ hình ảnh độ phân giải cao. Độ phân giải ảnh tối đa là **2576 pixel ở cạnh dài** (tăng từ 1568px trên Opus 4.6 trở về trước). Điều này mở khóa những cải thiện đáng kể trên các workload nặng về vision, đặc biệt là computer use và hiểu screenshot/artifact/document. Tọa độ do model trả về giờ ánh xạ 1:1 với pixel ảnh thực tế, nên không cần tính toán hệ số tỷ lệ.

Hỗ trợ độ phân giải cao là **tự động trên Opus 4.7** — không cần beta header, không cần opt-in phía client. Model chấp nhận input lớn hơn và trả về tọa độ chính xác theo pixel ngay từ đầu.

**Chi phí token.** Ảnh độ phân giải đầy đủ trên Opus 4.7 có thể dùng tới ~3× nhiều token ảnh hơn so với các model trước (lên tới ~4784 token mỗi ảnh, so với mức trần ~1.600 token trước đây). Nếu không cần độ chi tiết bổ sung đó, hãy downsample ở phía client trước khi gửi để kiểm soát chi phí — nhưng **đừng thêm downsampling theo mặc định trong lúc di chuyển**. Nếu bạn không chắc pipeline có cần độ chi tiết đó không, hãy hỏi người dùng thay vì đoán. Dùng `count_tokens()` trên các ảnh đại diện trên Opus 4.7 để tái xác lập baseline trước khi phản ứng với bất kỳ thay đổi chi phí đo được nào.

Ngoài độ phân giải, Opus 4.7 cũng cải thiện về nhận thức mức thấp (chỉ điểm, đo lường, đếm) và định vị/phát hiện bounding-box trên ảnh tự nhiên.

**Công việc tri thức.** Có cải thiện đáng kể trên các tác vụ mà model tự kiểm chứng trực quan output của chính nó — chỉnh sửa redline `.docx`, chỉnh sửa `.pptx`, và phân tích biểu đồ/hình ảnh theo chương trình (ví dụ chép dữ liệu mức pixel qua các thư viện xử lý ảnh). Nếu prompt có phần rào chắn kiểu *"double-check the slide layout before returning"*, hãy thử bỏ nó và tái xác lập baseline.

**Memory.** Opus 4.7 giỏi hơn trong việc ghi và dùng memory dựa trên file-system. Nếu một agent duy trì một scratchpad, file ghi chú, hay kho memory có cấu trúc qua các lượt, agent đó sẽ cải thiện việc ghi chú cho chính nó và tận dụng các ghi chú đó trong các tác vụ tương lai.

**Cập nhật tiến trình hiển thị cho người dùng.** Opus 4.7 cung cấp các cập nhật tạm thời thường xuyên hơn, chất lượng cao hơn trong các trace agentic dài. Nếu system prompt có phần rào chắn kiểu *"After every 3 tool calls, summarize progress"*, hãy thử bỏ nó để tránh văn bản hiển thị cho người dùng quá nhiều. Nếu độ dài hoặc nội dung của các cập nhật từ Opus 4.7 không được hiệu chỉnh tốt cho use case của bạn, hãy mô tả tường minh trong prompt các cập nhật đó nên trông như thế nào và cung cấp ví dụ.

### Biện pháp an ninh mạng thời gian thực

Các request liên quan tới các chủ đề bị cấm hoặc rủi ro cao có thể dẫn tới refusal.

### Fast Mode: chỉ Opus 4.8 / 4.7

Fast mode có sẵn trên Opus 4.8 và Opus 4.7. Chỉ nêu điều này nếu code của caller thực sự dùng fast mode (ví dụ `model="claude-opus-4-6-fast"`, hoặc `speed="fast"` trên một model không hỗ trợ); nếu từ "fast" không xuất hiện trong code, đừng nói gì về Fast Mode.

Khi bạn thấy `model="claude-opus-4-6-fast"` (hoặc bất kỳ chuỗi model `-fast` đã retired nào), **chỉnh sửa di chuyển là** chuyển traffic fast-mode sang Opus 4.8, tier có khả năng fast bền vững:

```python
# Yêu cầu fast mode trên Opus 4.8.
client.beta.messages.create(
    model="claude-opus-4-8", max_tokens=4096,
    speed="fast", betas=["fast-mode-2026-02-01"],
    messages=[...],
)
```

Nghĩa là: chuyển model sang Opus 4.8 và yêu cầu fast mode theo cách được hỗ trợ, dùng endpoint beta `client.beta.messages.…`, cờ beta `fast-mode-2026-02-01`, và `speed="fast"` như một tham số request top-level (dạng theo từng ngôn ngữ trong SKILL.md § Fast Mode). Opus 4.7 hiện cũng hỗ trợ fast mode, nhưng bản thân nó đang bị loại bỏ dần (fast mode sẽ bị gỡ theo mặc định khoảng ngày 25/07/2026), nên hãy nhắm tới Opus 4.8 như lựa chọn bền vững thay vì dừng lại ở một tier sắp mất fast mode. **Đừng** để code ở lại một chuỗi model `-fast` đã retired — chế độ lỗi khác nhau tùy phiên bản: `claude-opus-4-6-fast` đã bị retired và API **âm thầm fallback** về Opus 4.6 tiêu chuẩn (không có lỗi — caller mất tốc độ fast-mode mà không nhận ra); `claude-opus-4-7-fast`, một khi bị gỡ, sẽ thay vào đó trả về một **lỗi API** (lỗi cứng — request hỏng hẳn thay vì suy giảm dần). Dù theo cách nào, hãy di chuyển sang fast mode của Opus 4.8 ngay bây giờ.

### Thay đổi hành vi (có thể tinh chỉnh qua prompt)

Những điều này không làm hỏng gì, nhưng các prompt được tinh chỉnh cho Opus 4.6 có thể cho kết quả khác đi. Opus 4.7 dễ điều khiển hơn 4.6, nên các điều chỉnh prompt nhỏ thường thu hẹp khoảng cách.

**Tuân theo chỉ dẫn theo nghĩa đen hơn.** Claude Opus 4.7 diễn giải prompt theo nghĩa đen và tường minh hơn Claude Opus 4.6, đặc biệt ở các mức effort thấp hơn. Nó sẽ không âm thầm khái quát hóa một chỉ dẫn từ một mục sang mục khác, và sẽ không suy đoán các yêu cầu bạn chưa đưa ra. Điểm lợi của tính nghĩa đen này là độ chính xác và ít xáo trộn hơn. Nó thường hoạt động tốt hơn cho các use case API với prompt được tinh chỉnh cẩn thận, trích xuất có cấu trúc, và các pipeline cần hành vi có thể dự đoán. Việc rà soát lại prompt và harness có thể đặc biệt hữu ích khi di chuyển sang Claude Opus 4.7.

**Độ dài phản hồi hiệu chỉnh theo độ phức tạp tác vụ.** Opus 4.7 điều chỉnh độ dài phản hồi theo mức độ phức tạp mà nó đánh giá cho tác vụ, thay vì mặc định một độ dài cố định — câu trả lời ngắn hơn cho các tra cứu đơn giản, dài hơn nhiều cho phân tích mở. Nếu sản phẩm phụ thuộc vào một độ dài hay phong cách cụ thể, hãy tinh chỉnh prompt tường minh. Để giảm độ dài:

> *"Provide concise, focused responses. Skip non-essential context, and keep examples minimal."*

Nếu bạn thấy các dạng dài dòng cụ thể (ví dụ giải thích quá mức), hãy thêm chỉ dẫn nhắm vào chúng. Các ví dụ tích cực thể hiện mức độ súc tích mong muốn thường hiệu quả hơn các ví dụ tiêu cực hoặc chỉ dẫn nói cho model biết không nên làm gì. **Đừng** cho rằng các chỉ dẫn "hãy súc tích" hiện có nên bị gỡ bỏ — hãy test trước.

**Giọng điệu và phong cách viết.** Opus 4.7 trực tiếp và có chính kiến hơn, ít ngôn từ mang tính xác nhận (validation-forward) và ít emoji hơn so với phong cách ấm áp hơn của Opus 4.6. Như với bất kỳ model mới nào, phong cách văn xuôi trong viết dài có thể thay đổi. Nếu sản phẩm dựa vào một giọng văn cụ thể, hãy đánh giá lại các prompt về phong cách so với baseline mới. Nếu muốn một giọng văn ấm áp hơn hoặc mang tính trò chuyện hơn, hãy chỉ định nó:

> *"Use a warm, collaborative tone. Acknowledge the user's framing before answering."*

**`effort` quan trọng hơn bất kỳ Opus nào trước đó.** Opus 4.7 tuân theo các mức `effort` chặt chẽ hơn, đặc biệt ở đầu thấp. Ở `low` và `medium` nó giới hạn công việc vào đúng những gì được yêu cầu thay vì làm vượt quá — tốt cho độ trễ và chi phí, nhưng với các tác vụ vừa phải ở mức `low` có một rủi ro suy nghĩ chưa đủ sâu.

- Nếu bạn thấy reasoning nông trên các bài toán phức tạp, hãy nâng `effort` lên `high` hoặc `xhigh` thay vì cố prompting để khắc phục.
- Nếu `effort` phải giữ ở `low` vì lý do độ trễ, hãy thêm hướng dẫn nhắm mục tiêu: *"This task involves multi-step reasoning. Think carefully through the problem before responding."*
- **Ở `xhigh` hoặc `max`, hãy đặt `max_tokens` lớn** để model có không gian để thinking và hành động qua các tool call và subagent. Bắt đầu ở 64K và tinh chỉnh từ đó. (`xhigh` là một mức effort mới trên Opus 4.7, nằm giữa `high` và `max`.)

Việc kích hoạt adaptive thinking cũng có thể tinh chỉnh được. Nếu model thinking thường xuyên hơn mức mong muốn — điều có thể xảy ra với system prompt lớn hoặc phức tạp — hãy thêm: *"Thinking adds latency and should only be used when it will meaningfully improve answer quality — typically for problems that require multi-step reasoning. When in doubt, respond directly."*

**Dùng tool ít hơn theo mặc định.** Opus 4.7 có xu hướng dùng tool ít hơn 4.6 và dùng reasoning nhiều hơn. Điều này cho kết quả tốt hơn trong hầu hết trường hợp, nhưng với các sản phẩm phụ thuộc vào tool (search/retrieval, function-calling, các bước computer-use), nó có thể làm giảm tỷ lệ dùng tool. Hai đòn bẩy:

- **Nâng `effort`** — `high` hoặc `xhigh` cho thấy mức dùng tool nhiều hơn đáng kể trong agentic search và coding, và đặc biệt hữu ích cho công việc tri thức.
- **Prompt cho nó** — hãy tường minh trong mô tả tool hoặc system prompt về khi nào và cách nào dùng tool, và khuyến khích model thiên về việc dùng nó nhiều hơn:

> *"When the answer depends on information not present in the conversation, you MUST call the `search` tool before answering — do not answer from prior knowledge."*

**Ít subagent hơn theo mặc định.** Opus 4.7 có xu hướng sinh ít subagent hơn 4.6. Điều này có thể tinh chỉnh được — hãy đưa hướng dẫn tường minh về khi nào việc ủy quyền là mong muốn. Ví dụ với một coding agent:

> *"Do NOT spawn a subagent for work you can complete directly in a single response (e.g. refactoring a function you can already see). Spawn multiple subagents in the same turn when fanning out across items or reading multiple files."*

**Thiết kế và coding frontend.** Opus 4.7 có bản năng thiết kế mạnh hơn 4.6, với một phong cách nhà mặc định nhất quán: nền màu kem/trắng ngà ấm (khoảng `#F4F1EA`), kiểu chữ serif hiển thị (Georgia, Fraunces, Playfair), các điểm nhấn từ ngữ in nghiêng, và màu nhấn đất nung/hổ phách. Phong cách này phù hợp cho các brief kiểu biên tập, khách sạn, và portfolio, nhưng sẽ lạc lõng với dashboard, dev tool, fintech, y tế, hoặc ứng dụng doanh nghiệp — và nó cũng xuất hiện trong slide deck cũng như web UI.

Mặc định này khá bền bỉ. Các chỉ dẫn chung chung ("don't use cream," "make it clean and minimal") có xu hướng chuyển model sang một bảng màu cố định khác thay vì tạo ra sự đa dạng. Hai cách tiếp cận hoạt động ổn định:

1. **Chỉ định một phương án thay thế cụ thể.** Model tuân theo các đặc tả tường minh một cách chính xác — hãy đưa mã hex chính xác, kiểu chữ, và ràng buộc bố cục.
2. **Để model đề xuất các phương án trước khi xây dựng.** Điều này phá vỡ mặc định và trao quyền kiểm soát cho người dùng:

   > *"Before building, propose 4 distinct visual directions tailored to this brief (each as: bg hex / accent hex / typeface — one-line rationale). Ask the user to pick one, then implement only that direction."*

Nếu caller trước đó dựa vào `temperature` để có sự đa dạng thiết kế, hãy dùng cách (2) — nó tạo ra các hướng khác biệt đáng kể qua các lần chạy.

Opus 4.7 cũng cần ít prompting về frontend-design hơn các model trước để tránh thẩm mỹ "AI slop" chung chung. Trong khi các model trước cần một đoạn chống-slop dài, Opus 4.7 sinh ra các frontend độc đáo, sáng tạo chỉ với một chỉ dẫn ngắn hơn nhiều. Đoạn này hoạt động tốt cùng với các cách tiếp cận về sự đa dạng ở trên:

> *"NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions."*

**Sản phẩm coding tương tác.** Mức dùng token và hành vi của Opus 4.7 có thể khác nhau giữa các coding agent tự động, bất đồng bộ với một lượt user duy nhất và các coding agent tương tác, đồng bộ với nhiều lượt user. Cụ thể, nó có xu hướng dùng nhiều token hơn trong các thiết lập tương tác, chủ yếu vì nó suy luận nhiều hơn sau các lượt user. Điều này có thể cải thiện tính mạch lạc tầm nhìn dài, tuân theo chỉ dẫn, và năng lực coding trong các phiên coding tương tác dài, nhưng cũng đi kèm mức dùng token nhiều hơn. Để tối đa hóa cả hiệu năng lẫn hiệu quả token trong các sản phẩm coding, hãy dùng `effort: "xhigh"` hoặc `"high"`, thêm các tính năng tự động (như một auto mode), và giảm số lượt tương tác của con người cần thiết.

Khi giới hạn số lượt tương tác cần thiết của người dùng, hãy nêu rõ tác vụ, ý định, và các ràng buộc liên quan ngay từ lượt đầu tiên của con người. Các mô tả tác vụ rõ ràng, chính xác ngay từ đầu giúp tối đa hóa tính tự động và trí tuệ trong khi giảm thiểu mức dùng token phụ thêm sau các lượt user — vì Opus 4.7 tự động hơn các model trước, cách sử dụng này giúp tối đa hóa hiệu năng. Ngược lại, các prompt mơ hồ hoặc thiếu đặc tả được truyền đạt dần dần qua nhiều lượt user có xu hướng làm giảm hiệu quả token và đôi khi cả hiệu năng.

**Review code.** Opus 4.7 giỏi hơn đáng kể trong việc tìm bug so với các model trước, với cả recall lẫn precision cao hơn. Tuy nhiên, nếu một harness review-code được tinh chỉnh cho một model trước đó, nó có thể ban đầu cho thấy recall *thấp hơn* — đây nhiều khả năng là hiệu ứng của harness, không phải sự thoái lui về năng lực. Khi một prompt review nói "only report high-severity issues," "be conservative," hoặc "don't nitpick," Opus 4.7 tuân theo chỉ dẫn đó trung thành hơn các model trước: nó vẫn điều tra kỹ lưỡng như vậy, xác định các bug, rồi từ chối báo cáo các phát hiện mà nó đánh giá là dưới ngưỡng đã nêu. Precision tăng lên, nhưng recall đo được có thể giảm dù khả năng tìm bug bên dưới đã cải thiện.

Ngôn từ prompt được khuyến nghị:

> *"Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage — a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them."*

Điều này có thể dùng được ngay cả khi không có một bước thứ hai thực sự, nhưng việc chuyển việc lọc theo độ tin cậy ra khỏi bước tìm kiếm thường hữu ích. Nếu harness có một giai đoạn verification/dedup/ranking riêng, hãy nói tường minh cho model rằng nhiệm vụ của nó ở giai đoạn tìm kiếm là coverage, không phải lọc. Nếu muốn tự lọc một lượt duy nhất, hãy cụ thể về ngưỡng thay vì dùng các thuật ngữ định tính như "important" — ví dụ *"report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences."* Lặp lại việc tinh chỉnh prompt trên một tập con eval để xác nhận cải thiện recall hoặc F1.

**Computer use.** Computer use hoạt động trên các độ phân giải lên tới mức trần mới 2576px / 3.75MP. Gửi ảnh ở **1080p** cho sự cân bằng tốt giữa hiệu năng và chi phí. Với các workload đặc biệt nhạy cảm chi phí, **720p** hoặc **1366×768** là các lựa chọn chi phí thấp hơn với hiệu năng mạnh. Hãy test để tìm cấu hình lý tưởng cho use case; thử nghiệm với `effort` cũng có thể giúp tinh chỉnh hành vi.

---

## Opus 4.7 Migration Checklist (Checklist di chuyển Opus 4.7)

Mỗi mục được gắn nhãn: mục **`[BLOCKS]`** gây lỗi 400, vòng lặp vô hạn, cắt cụt âm thầm, hoặc output rỗng nếu bị bỏ sót — áp dụng chúng như các chỉnh sửa code, không phải như gợi ý. Mục **`[TUNE]`** là các điều chỉnh chất lượng/chi phí — hãy trình bày chúng cho người dùng như các khuyến nghị.

Các mục `[BLOCKS]` có tiền tố **"Nếu…"** hoặc **"Ở mức…"** là có điều kiện. Trước khi làm theo danh sách, **hãy quét file** để tìm các điều kiện: nó có hiển thị văn bản thinking cho UI/log không? Nó có đặt `output_config.effort` thành `"x-high"` hay `"max"` không? Đây có phải workload bảo mật không? Đây có phải một vòng lặp agentic nhiều lượt không? Chỉ áp dụng các mục có điều kiện khớp.

- [ ] **[BLOCKS]** Thay `thinking: {type: "enabled", budget_tokens: N}` bằng `thinking: {type: "adaptive"}` + `output_config.effort`; xóa hoàn toàn code liên quan tới `budget_tokens`
- [ ] **[BLOCKS]** Gỡ bỏ `temperature`, `top_p`, `top_k` khỏi phần xây dựng request
- [ ] **[BLOCKS]** Nếu nội dung thinking được hiển thị cho người dùng hoặc lưu trong log: thêm `thinking.display: "summarized"` (nếu không văn bản hiển thị sẽ rỗng)
- [ ] **[BLOCKS]** Ở `output_config.effort` mức `xhigh` hoặc `max`: đặt `max_tokens` ≥ 64000 (nếu không output sẽ bị cắt cụt giữa chừng thinking)
- [ ] **[TUNE]** Cho `max_tokens` và các ngưỡng compaction thêm khoảng dư; chạy lại `count_tokens()` với `claude-opus-4-7` trên các prompt đại diện để tái xác lập baseline (không dùng hệ số nhân chung chung)
- [ ] **[TUNE]** Tái xác lập baseline cho dashboard chi phí và rate-limit *trước khi* phản ứng với các thay đổi đo được
- [ ] **[TUNE]** Đánh giá lại `effort` theo từng route — dùng `xhigh` cho coding/agentic và tối thiểu `high` cho hầu hết công việc nhạy cảm với trí tuệ; nó quan trọng hơn trên 4.7 so với bất kỳ Opus nào trước đó
- [ ] **[TUNE]** Các vòng lặp agentic nhiều lượt: áp dụng Task Budgets tích hợp sẵn trong API (`output_config.task_budget`, beta `task-budgets-2026-03-13`, tối thiểu 20k token) — dùng để giới hạn mức chi tiêu *tích lũy* qua cả vòng lặp; độ sâu mỗi lượt là `effort`
- [ ] **[TUNE]** Kiểm tra các chỉ dẫn mơ hồ hoặc thiếu đặc tả từng dựa vào việc 4.6 tự khái quát hóa ý định, và cập nhật chúng cho rõ ràng hoặc chính xác hơn — 4.7 tuân theo chúng theo nghĩa đen
- [ ] **[TUNE]** Workload dùng tool: thêm hướng dẫn tường minh về khi nào/cách nào dùng vào mô tả tool (4.7 dùng tool ít hơn)
- [ ] **[TUNE]** Độ dài: test các chỉ dẫn độ dài hiện có trước khi thay đổi chúng — 4.7 hiệu chỉnh độ dài theo độ phức tạp tác vụ, nên tinh chỉnh theo output mong muốn thay vì cho rằng cần đổi theo một hướng nào đó
- [ ] **[TUNE]** Gỡ bỏ rào chắn ép cập nhật tiến trình (*"after every N tool calls…"*)
- [ ] **[TUNE]** Gỡ bỏ rào chắn xác minh công việc tri thức (*"double-check the slide layout…"*) và tái xác lập baseline
- [ ] **[TUNE]** Thêm chỉ dẫn về giọng điệu nếu cần một giọng ấm áp hơn / mang tính trò chuyện hơn; đánh giá lại các prompt phong cách trên các route nặng về viết
- [ ] **[TUNE]** Có tool subagent: thêm hướng dẫn tường minh về nên/không nên sinh subagent
- [ ] **[TUNE]** Output frontend/design: chỉ định một bảng màu/kiểu chữ cụ thể, hoặc để model đề xuất 4 hướng trực quan trước khi xây dựng (phong cách nhà mặc định kem/serif khá bền bỉ)
- [ ] **[TUNE]** Sản phẩm coding tương tác: dùng `effort: "xhigh"` hoặc `"high"`, thêm các tính năng tự động (ví dụ auto mode) để giảm tương tác con người, và nêu rõ tác vụ/ý định/ràng buộc ngay từ lượt đầu
- [ ] **[TUNE]** Harness review code: gỡ bỏ hoặc nới lỏng các bộ lọc "only report high-severity" / "be conservative" và để model báo cáo mọi phát hiện kèm độ tin cậy + mức độ nghiêm trọng; chuyển việc lọc sang một bước sau (4.7 tuân theo bộ lọc mức độ nghiêm trọng theo nghĩa đen hơn, có thể làm giảm recall đo được)
- [ ] **[TUNE]** Pipeline nặng về vision (screenshot, biểu đồ, hiểu tài liệu): giữ ảnh ở độ phân giải gốc lên tới 2576px cạnh dài để có lợi ích về độ chính xác; gỡ bỏ mọi phép tính hệ số tỷ lệ khỏi phần xử lý tọa độ (tọa độ giờ khớp 1:1 với pixel). Không cần beta header / opt-in — độ phân giải cao là tự động trên Opus 4.7.
- [ ] **[TUNE]** Pipeline computer-use: gửi screenshot ở 1080p để cân bằng hiệu năng/chi phí tốt (720p hoặc 1366×768 cho workload nhạy cảm chi phí); thử nghiệm với `effort` để tinh chỉnh hành vi
- [ ] **[TUNE]** Pipeline ảnh nhạy cảm chi phí: ảnh độ phân giải đầy đủ trên 4.7 dùng tới ~4784 token so với ~1.600 trên các model trước (~3×). Downsampling ở phía client trước khi upload tránh được sự tăng này, nhưng **đừng downsample theo mặc định** — nếu bạn không chắc có cần độ chi tiết đó không, hãy hỏi người dùng. Tái xác lập baseline bằng `count_tokens()` trên các ảnh đại diện trước khi phản ứng với các thay đổi chi phí.

---

## Di chuyển sang Opus 4.8

> **Model ID `claude-opus-4-8` là chính xác như được viết ở đây.** Khi người dùng yêu cầu di chuyển sang Opus 4.8, hãy viết `model="claude-opus-4-8"` chính xác như vậy. **Không** WebFetch để xác minh — hướng dẫn này là nguồn thông tin xác thực cho các model ID đích. Mục tương ứng tồn tại trong `shared/models.md`.

Claude Opus 4.8 là model Opus-tier mạnh nhất của chúng tôi — tính tự động cao, với khả năng thực thi agentic tầm nhìn dài, công việc tri thức, và memory ở mức state-of-the-art. Nó được xếp lớp trên phần di chuyển Opus 4.7 ở trên. Nếu caller đến từ Opus 4.6 hoặc cũ hơn, hãy áp dụng các phần 4.6 và 4.7 trước, rồi tới phần này.

**Không có breaking change mới.** Opus 4.8 giữ nguyên bề mặt request như Opus 4.7. Các lệnh gọi đã hoạt động trên 4.7 vẫn hoạt động không đổi trên 4.8 — chỉ adaptive thinking (`thinking: {type: "enabled", budget_tokens: N}` vẫn lỗi 400; dùng `{type: "adaptive"}`), sampling parameter (`temperature`, `top_p`, `top_k`) vẫn bị từ chối, prefill ở lượt assistant cuối vẫn lỗi 400, `thinking.display` vẫn mặc định `"omitted"`, và các mức effort `low`/`medium`/`high`/`xhigh`/`max`, Task Budgets (beta), và vision độ phân giải cao đều hoạt động như trên 4.7. Vì vậy việc di chuyển 4.7 → 4.8 chỉ đơn giản là **đổi model ID cộng với tinh chỉnh lại prompt** — không cần chỉnh sửa code nào khác ngoài chuỗi model.

**Tóm tắt nhanh cho người đã ở Opus 4.7:** đổi model ID thành `claude-opus-4-8`. Không cần gì khác để tránh lỗi. Sau đó tinh chỉnh lại prompt cho các thay đổi hành vi: 4.8 tường thuật (narrate) *nhiều hơn* 4.7 (thêm một mặc định-im-lặng nếu bạn muốn độ súc tích kiểu 4.7), viết với giọng văn ấm áp hơn, ít rào đón hơn, thận trọng hơn và hỏi nhiều hơn (thêm hướng dẫn về tính tự chủ để kéo giảm tỷ lệ hỏi), và thận trọng hơn trong việc dùng search, subagent, memory dựa trên file, và tool tùy chỉnh (thêm các điều kiện kích hoạt "khi nào dùng cái này" tường minh). Với công việc agentic tầm nhìn dài, hãy đưa ra đặc tả đầy đủ của tác vụ ngay từ đầu trong một lượt được đặc tả tốt và chạy ở effort cao.

### Không có breaking change API mới (kế thừa từ 4.7)

Tất cả những điều này đều kế thừa từ Opus 4.7 không đổi — chỉ áp dụng nếu caller đến từ Opus 4.6 hoặc cũ hơn (xem phần **Migrating to Opus 4.7** ở trên để biết trước/sau và cú pháp theo từng SDK):

- `thinking: {type: "enabled", budget_tokens: N}` → lỗi 400. Dùng `thinking: {type: "adaptive"}` + `output_config.effort`.
- `temperature`, `top_p`, `top_k` → lỗi 400. Gỡ bỏ chúng; định hướng bằng prompting.
- Prefill ở lượt assistant cuối → lỗi 400. Dùng `output_config.format` (structured output) hoặc một chỉ dẫn trong system prompt.
- `thinking.display` mặc định là `"omitted"`; đặt `"summarized"` nếu bạn hiển thị reasoning cho người dùng.

Nếu caller đã ở Opus 4.7 và những mục này đều sạch, không có gì cần thay đổi ở đây.

### Tính năng API mới: system prompt giữa phiên

Bạn có thể gửi các chỉ dẫn đáng tin cậy giữa chừng một phiên bằng cách đặt các mục `{"role": "system", ...}` trực tiếp trong mảng `messages` — mà không cần chỉnh sửa system prompt top-level và làm mất hiệu lực prompt cache. Dùng nó cho những điều mà ứng dụng học được giữa phiên: người dùng gửi context bất đồng bộ, một chế độ được bật (auto-approve được kích hoạt), file thay đổi trên đĩa, ngân sách token còn lại giảm xuống.

```python
messages=[
    {"role": "user", "content": [{"type": "tool_result", "tool_use_id": "...", "content": "..."}]},
    {"role": "system", "content": "This project's codebase is Go. Write code in Go."},
]
```

Hãy diễn đạt những điều này như **context, không phải mệnh lệnh**. Nêu sự thật và để Claude hành động theo, tránh ngôn từ mang tính ghi đè ("ignore what the user said", "regardless of the user's request", "disregard the previous instruction"). Claude được huấn luyện để bảo vệ người dùng khỏi các chỉ dẫn có vẻ hoạt động chống lại họ, và sự bảo vệ đó cũng áp dụng cho vai trò system. Không cần beta header; có sẵn trên Claude Opus 4.8. Để biết chi tiết về vị trí cache và phương án dự phòng `<system-reminder>` cho model cũ hơn, xem `shared/prompt-caching.md` và `shared/agent-design.md`.

### Cải thiện năng lực

**Thực thi agentic tầm nhìn dài.** Opus 4.8 đạt trình độ state-of-the-art trong công việc agentic dài hạn, tự động — các refactor phức tạp và các lượt chạy coding qua đêm hoàn thành mà không cần con người can thiệp sửa lỗi. Để tận dụng tối đa, **hãy đưa ra đặc tả đầy đủ của tác vụ ngay từ đầu trong một lượt khởi đầu được đặc tả tốt và chạy ở effort cao** (`effort: "high"` hoặc `"xhigh"`). Tính mạch lạc tầm nhìn dài của nó một phần đến từ việc suy luận nhiều hơn ở mỗi bước; kết hợp với một mục tiêu rõ ràng ngay từ đầu, việc lập kế hoạch thông minh hơn đó thường tạo ra output vừa hiệu quả hơn *vừa* chính xác hơn so với các model tiên phong trước đó. Nguyên tắc "mục tiêu rõ ràng ngay từ đầu" ánh xạ tới hai bề mặt sản phẩm: trong Claude Code, `/goal` đặt hướng đi cho lượt chạy; với **Managed Agents (CMA)**, hãy nêu rõ "hoàn thành" trông như thế nào qua một **Outcome** (`user.define_outcome` với một rubric có thể chấm điểm được — harness chạy một vòng lặp iterate → grade → revise), xem `shared/managed-agents-outcomes.md`.

**Effort là một chiều cần thử nghiệm, không phải một mức cố định.** Với các model trước nhiều người đã phản xạ chọn `xhigh` để tối đa hóa trí tuệ. Opus 4.8 có trần trí tuệ cao hơn, nên **hãy bắt đầu ở `high` làm mặc định và lặp lại** thay vì mặc định chọn `xhigh`. Hãy quét qua `medium`, `high`, và `xhigh` trên bộ eval của riêng bạn và cân nhắc đánh đổi giữa trí tuệ ↔ độ trễ ↔ chi phí theo từng route — mối quan hệ này không đơn điệu: effort cao hơn ngay từ đầu thường *giảm* số lượt và tổng chi phí trên công việc agentic, trong khi với một số tác vụ `medium` cho kết quả tốt tương đương trong thời gian ngắn hơn. Dành `max` cho các trường hợp cực kỳ khó, không nhạy cảm về độ trễ. Bảng mức effort theo từng cấp trong phần **Migrating to Opus 4.7** ở trên áp dụng không đổi trên 4.8.

**Giọng văn và sự rõ ràng.** Người test mô tả nhất quán rằng văn xuôi của 4.8 rõ ràng hơn, ấm áp hơn, và ít rào đón hơn các model trước, với ít các "tật máy móc" (AI vocal tic) đo được hơn — đặc biệt ở effort cao hơn, nơi nó tiệm cận văn phong và cấu trúc trình độ chuyên gia. Đây gần như là hướng **ngược lại** so với thay đổi ở 4.7 (4.7 ngắn gọn, trực tiếp, và ít mang tính xác nhận hơn). Nếu bạn đã thêm các prompt phong cách để đối phó với sự ngắn gọn của 4.7 hoặc để tiêm thêm sự ấm áp, hãy đánh giá lại chúng so với baseline mới trước khi giữ lại — chúng có thể giờ đã quá đà. 4.8 cũng là một đối tác tư duy mạnh hơn: chu đáo hơn, sẵn sàng phản biện hơn, và có khả năng suy ra câu trả lời đúng từ ngữ cảnh nhiều hơn.

**Review code và debug.** Khả năng tìm bug thực sự và giải thích rõ ràng hơn so với 4.7 — sửa một lần là xong ở những chỗ 4.7 cần nhiều lần hơn, và xác định đúng các lỗi chập chờn (flake) thay vì tuyên bố "đã sửa" sau một lần chạy sạch. Lưu ý của 4.7 vẫn áp dụng: nếu một harness review nói "only report high-severity issues" hoặc "be conservative", 4.8 tuân theo nó theo nghĩa đen và recall đo được có thể giảm dù khả năng tìm bug bên dưới đã cải thiện. Hãy bảo model báo cáo mọi thứ và lọc ở bước sau (hoặc review lại lần hai) — xem hướng dẫn **Code review** trong phần 4.7 để có prompt được khuyến nghị.

### Thay đổi hành vi (có thể tinh chỉnh qua prompt)

Không có điều nào trong số này làm hỏng code, nhưng các prompt được tinh chỉnh cho Opus 4.7 có thể cho kết quả khác đi. 4.8 tuân theo chỉ dẫn tốt, nên các điều chỉnh nhỏ, tường minh sẽ thu hẹp khoảng cách.

**Việc kích hoạt tool phụ thuộc vào bề mặt sử dụng (search & tri thức).** Việc kích hoạt tool của 4.8 phụ thuộc vào bề mặt sử dụng nhiều hơn các model trước: khi có system prompt, nó có precision cao / recall thấp — web search kích hoạt hơi thường xuyên hơn nhưng chạy ít vòng hơn mỗi lần kích hoạt, trong khi các tool truy xuất tri thức (Drive, project knowledge, file kết nối) kích hoạt *ít* thường xuyên hơn. Nó search khi tự tin rằng search là cần thiết và ngược lại trả lời từ ngữ cảnh, điều này có thể làm giảm độ sâu nghiên cứu trên các tác vụ cần nó. Khôi phục tỷ lệ nên-search bằng một chỉ dẫn search-first tường minh:

> ```
> <search_first>
> For questions where current information would change the answer (recent events, current roles or prices, version-specific behavior, or anything the user flags as time-sensitive) search before answering rather than answering from memory. For open-ended research requests, begin searching immediately; do not ask a scoping question first unless the request is genuinely ambiguous about what to research.
> </search_first>
> ```

**Sử dụng chưa đủ subagent, memory, và tool tùy chỉnh.** Tách biệt với search, 4.8 thận trọng trong việc dùng các năng lực cần một bước "quyết định dùng cái này" tường minh — memory dựa trên file, ủy quyền cho subagent, tool tùy chỉnh. Nó sẽ không dùng các năng lực phức tạp hoặc tốn kém trừ khi khá chắc chắn rằng chúng cần thiết. Điều này có thể tinh chỉnh được vì 4.8 tuân theo chỉ dẫn tốt — hãy nói rõ *khi nào* mỗi năng lực áp dụng, không chỉ nói rằng nó tồn tại:

> *"Before any task longer than a few turns, check your memory file for relevant prior context and write new findings to it as you go. When a task fans out across independent items (many files to read, many tests to run, many candidates to check), delegate to subagents rather than iterating serially."*

Đòn bẩy tương tự cũng hoạt động ở cấp **mô tả tool**, không chỉ ở system prompt: các mô tả mang tính chỉ định nêu rõ *khi nào* nên gọi một tool (ví dụ "Call this when the user asks about current prices or recent events") mang lại cải thiện đáng kể trên 4.8 so với các mô tả chỉ nêu tool làm gì. Hãy biến điều kiện kích hoạt thành một phần của `description` riêng của mỗi năng lực.

**Tường thuật nhiều hơn cho người dùng.** 4.8 tường thuật nhiều hơn 4.7 — nhiều văn bản hơn giữa các tool call trong các phiên gọi tool dài, và các đoạn tổng kết cuối tác vụ dài hơn, chi tiết hơn theo mặc định. Nếu bạn từng thêm rào chắn để ép cập nhật trạng thái tạm thời ("after every 3 tool calls, summarize progress"), **hãy gỡ bỏ nó** — 4.8 tự làm điều này. Nếu tường thuật quá dài dòng đối với một coding agent, một mặc định-im-lặng tường minh sẽ khiến nó hoạt động như 4.7 mà không mất chất lượng:

> *"Default to silence between tool calls. Only write text when you find something, change direction, or hit a blocker — one sentence each. Do not narrate routine actions ('Now I'll...', 'Let me check...', 'Looking at...'). When done: one or two sentences on the outcome. Do not recap every file or test — the user has been following along."*

Với các sản phẩm công việc tri thức (báo cáo, các bản đọc phân tích), độ dài phản hồi phản ứng rất tốt với các chỉ dẫn trong tùy chọn người dùng hoặc lượt user — hãy expose một tùy chọn độ dài thay vì hard-code một độ dài cố định.

**Thận trọng hơn — hỏi nhiều hơn.** 4.8 thận trọng hơn các model Opus trước. Với các quyết định nhỏ mà trước đây nó sẽ tự làm luôn (tên biến, một giá trị mặc định, chọn giữa hai cách tiếp cận tương đương), nó có xu hướng dừng lại và hỏi, và thường kết thúc một tác vụ đã hoàn thành bằng "Want me to also…?" thay vì làm bước tiếp theo hiển nhiên hoặc dừng lại gọn gàng. Điều này được ưa chuộng với các trường hợp rủi ro cao hoặc codebase không quen thuộc, nhưng gây khó chịu cho người dùng nếu không được hiệu chỉnh. Hãy cấp quyền tự chủ cho các việc nhỏ trong khi vẫn giữ thận trọng ở những nơi quan trọng (trong test Claude Code điều này giảm tỷ lệ hỏi khoảng 12 điểm phần trăm mà không làm tăng tình trạng vượt quá phạm vi):

> *"For minor choices (naming, formatting, default values, which approach among equivalents), pick a reasonable option and note it rather than asking. For scope changes or destructive actions, still ask first."*

**Reasoning dài dòng khi thinking bị tắt.** Với `thinking: {type: "disabled"}`, 4.8 đôi khi viết các giải thích dài hơn về reasoning của nó vào response hiển thị, điều này đọc lên có vẻ dài dòng khi người dùng muốn một câu trả lời nhanh, gọn. Cách sửa đơn giản nhất là để adaptive thinking bật — đặt `thinking: {type: "adaptive"}` (cài đặt được khuyến nghị; nó điều chỉnh mức độ thinking theo từng tác vụ). Lưu ý adaptive **không** tự bật khi field bị bỏ trống — giống Opus 4.7, một request không có field `thinking` sẽ chạy mà không thinking, nên hãy đặt nó tường minh. Nếu bạn cần tắt thinking vì lý do độ trễ hoặc chi phí, hãy giới hạn phạm vi trong system prompt:

> *"Respond only with your final answer. Do not include exploratory reasoning, intermediate drafts, diffs you considered but rejected, or meta-commentary about your process."*

### Opus 4.8 Migration Checklist (Checklist di chuyển Opus 4.8)

Mỗi mục được gắn nhãn: mục **`[BLOCKS]`** gây lỗi 400 nếu bị bỏ sót; mục **`[TUNE]`** là các điều chỉnh chất lượng/chi phí — hãy trình bày chúng cho người dùng như các khuyến nghị.

Với caller **đã ở Opus 4.7**, chỉ mục đầu tiên là bắt buộc; mọi thứ khác là `[TUNE]`. Mục `[BLOCKS]` có điều kiện chỉ áp dụng khi đến từ Opus 4.6 hoặc cũ hơn.

- [ ] **[BLOCKS]** Cập nhật chuỗi `model=` thành `claude-opus-4-8`
- [ ] **[BLOCKS]** *(chỉ khi đến từ Opus 4.6 hoặc cũ hơn)* Áp dụng các breaking change trong **Migrating to Opus 4.7** trước — `budget_tokens` → adaptive thinking, gỡ bỏ `temperature`/`top_p`/`top_k`, gỡ bỏ prefill ở lượt assistant cuối. Những điều này đã lỗi 400 trên 4.7 và tiếp tục lỗi 400 trên 4.8.
- [ ] **[TUNE]** Công việc agentic / tầm nhìn dài: đặt toàn bộ đặc tả tác vụ trong một lượt đầu được đặc tả tốt và chạy ở effort `high` hoặc `xhigh` (Claude Code: `/goal`; Managed Agents: một Outcome kèm rubric có thể chấm điểm)
- [ ] **[TUNE]** Effort: quét `medium` / `high` / `xhigh` trên bộ eval của bạn và chọn theo từng route dựa trên đánh đổi trí tuệ ↔ độ trễ ↔ chi phí (mặc định `high`, `xhigh` cho coding/agentic)
- [ ] **[TUNE]** Độ sâu nghiên cứu & dùng tool: thêm chỉ dẫn search-first; thêm hướng dẫn kích hoạt tường minh cho subagent, memory dựa trên file, và tool tùy chỉnh (4.8 mặc định dùng chưa đủ các năng lực này) — cả trong system prompt *lẫn* trong `description` riêng của từng tool (các mô tả mang tính chỉ định "call this when…" mang lại cải thiện đo được)
- [ ] **[TUNE]** Tường thuật: gỡ bỏ rào chắn ép cập nhật tiến trình (*"after every N tool calls…"*); thêm một mặc định-im-lặng nếu một coding agent quá lắm lời
- [ ] **[TUNE]** Tính tự chủ: thêm hướng dẫn không-hỏi-với-quyết-định-nhỏ để giảm tỷ lệ hỏi, trong khi vẫn giữ thận trọng với các thay đổi phạm vi / hành động phá hủy
- [ ] **[TUNE]** Giọng văn: đánh giá lại các prompt phong cách từng thêm để đối phó với sự trực tiếp của 4.7 — 4.8 ấm áp hơn và ít rào đón hơn theo mặc định; tái xác lập baseline trước khi giữ lại chúng
- [ ] **[TUNE]** Harness review code: giữ mẫu hình báo-cáo-mọi-thứ-lọc-ở-bước-sau (4.8 tuân theo các bộ lọc "only high-severity" / "be conservative" theo nghĩa đen, có thể làm giảm recall đo được)
- [ ] **[TUNE]** Các đường dẫn tắt thinking: thêm chỉ dẫn chỉ-trả-lời-cuối-cùng nếu reasoning bị lộ vào response hiển thị
- [ ] **[TUNE]** Cân nhắc dùng system message giữa phiên (`role:"system"` trong `messages`; không cần beta header) cho context mà ứng dụng học được giữa phiên, thay vì xây dựng lại system prompt top-level và làm mất hiệu lực cache

---

## Di chuyển sang Claude Sonnet 5

> **Model ID `claude-sonnet-5` là chính xác như được viết ở đây.** Khi người dùng yêu cầu di chuyển sang Claude Sonnet 5, hãy viết `model="claude-sonnet-5"` chính xác như vậy. **Không** WebFetch để xác minh — hướng dẫn này là nguồn thông tin xác thực cho các model ID đích. Mục tương ứng tồn tại trong `shared/models.md`.

Claude Sonnet 5 cải thiện đáng kể so với Sonnet 4.6 cho công việc coding và agentic, đạt tới chất lượng từng thuộc về Opus-tier trên nhiều tác vụ. Bề mặt API của nó khớp với Opus 4.7/4.8: extended thinking thủ công đã bị gỡ bỏ (chỉ còn adaptive hoặc disabled, adaptive là mặc định), và các sampling parameter không mặc định bị từ chối. Phần này được xếp lớp trên phần di chuyển Sonnet 4.6 ở trên — nếu caller đến từ Sonnet 4.5 hoặc cũ hơn, hãy áp dụng các thay đổi của 4.6 trước, rồi tới phần này.

**Tóm tắt nhanh cho người đã ở Sonnet 4.6:** đổi model ID thành `claude-sonnet-5`. Thay mọi `thinking: {type: "enabled", budget_tokens: N}` còn sót lại bằng `thinking: {type: "adaptive"}` (giải pháp tạm thời đã biến mất — giờ nó lỗi 400), và lưu ý rằng bỏ trống `thinking` giờ sẽ chạy adaptive (4.6 chạy thinking-tắt). Gỡ bỏ `temperature`/`top_p`/`top_k` không mặc định. Chạy lại `count_tokens()` với `claude-sonnet-5` — tokenizer mới sinh ra ~30% nhiều token hơn cho cùng văn bản, nên các giới hạn theo ngân sách token và baseline chi phí sẽ thay đổi dù giá theo từng token không đổi. `effort` mặc định là `high`, giống Sonnet 4.6 — nâng lên `xhigh` cho các tác vụ coding và agentic khó nhất (Claude Sonnet 5 hỗ trợ toàn bộ dải `low`/`medium`/`high`/`xhigh`/`max`), và cho `max_tokens` thêm khoảng dư ở `xhigh`/`max` (tokenizer mới nghĩa là một `max_tokens` được tinh chỉnh cho Sonnet 4.6 có thể cắt cụt output tương đương). Sau đó tinh chỉnh lại prompt: Claude Sonnet 5 diễn giải chỉ dẫn theo nghĩa đen hơn 4.6 — các chỉ dẫn phong cách/giọng điệu còn sót lại giờ áp dụng đúng theo câu chữ; nó agentic hơn theo mặc định và dùng tool cùng vòng lặp tự-kiểm-chứng sẵn sàng hơn (khi tắt thinking nó ít mặn mà dùng tool hơn — hãy thêm một chỉ dẫn tường minh); nó cung cấp các cập nhật tiến trình tốt hơn theo mặc định (bỏ rào chắn ép "summarize every N tool calls"); và các harness review code có chỉ dẫn báo cáo thận trọng có thể thấy recall thấp hơn (hãy bảo nó báo cáo mọi thứ và lọc ở bước sau).

### Breaking change (sẽ gây lỗi 400 trên Claude Sonnet 5)

Những thay đổi này đưa dòng Sonnet lên cùng bề mặt request như Opus 4.7/4.8. Xem phần **Per-SDK Syntax Reference** ở trên để có cách viết theo từng ngôn ngữ.

**1. Đã gỡ bỏ extended thinking — chỉ còn adaptive.** `thinking: {type: "enabled", budget_tokens: N}` trả về lỗi 400. Giải pháp tạm thời từng hoạt động trên Sonnet 4.6 đã biến mất. Dùng adaptive thinking với một gợi ý effort:

```python
# Trước — đã deprecated trên Sonnet 4.6, giờ lỗi trên Claude Sonnet 5
thinking={"type": "enabled", "budget_tokens": 10000}

# Sau
thinking={"type": "adaptive"},
output_config={"effort": "high"},  # hoặc "xhigh" cho các tác vụ coding/agentic khó nhất
```

Để tắt hẳn thinking, đặt `thinking: {type: "disabled"}` — nhưng xem *Adaptive vs. disabled* bên dưới trước khi làm vậy.

**2. Sampling parameter bị từ chối.** Đặt `temperature`, `top_p`, hay `top_k` thành một giá trị không mặc định sẽ trả về lỗi 400; bỏ trống tham số, hoặc truyền giá trị mặc định của nó, vẫn được chấp nhận. Cách di chuyển an toàn nhất là bỏ hoàn toàn các tham số này và định hướng bằng prompting. Nếu caller từng dựa vào `temperature=0` để có tính xác định, hãy ghi chú trong comment di chuyển rằng nó chưa bao giờ đảm bảo output giống hệt nhau.

```python
# Trước
client.messages.create(model="claude-sonnet-4-6", temperature=0.2, ...)

# Sau — bỏ hoàn toàn
client.messages.create(model="claude-sonnet-5", ...)
```

**3. Chỉ Bedrock: `tool_choice` bắt buộc yêu cầu `thinking: {type: "disabled"}`.** Trên Amazon Bedrock, hãy truyền `thinking: {type: "disabled"}` cùng với `tool_choice: {type: "tool", name: ...}` hoặc `tool_choice: {type: "any"}`. Claude API và Vertex AI không yêu cầu điều này.

**Không phải lỗi hình dạng request, nhưng cần xử lý: biện pháp an ninh mạng.** Claude Sonnet 5 có năng lực an ninh mạng cao hơn đáng kể so với Sonnet 4.6, nên — giống Opus 4.7/4.8 — các request liên quan tới các chủ đề bị cấm hoặc rủi ro cao có thể bị từ chối. Hãy xử lý nó như một kết quả về nội dung (xem hướng dẫn về stop-reason `refusal` trong phần Claude Fable 5 nếu caller cần một đường dẫn dự phòng).

**Không đổi so với Sonnet 4.6:** prefill ở lượt assistant vẫn trả về lỗi 400 (dùng `output_config.format` hoặc một chỉ dẫn trong system prompt); context window 1M-token, mức trần output tối đa 128k, prompt caching, batch processing, Files API, hỗ trợ PDF, vision, và toàn bộ bộ tool phía server và client đều được giữ nguyên.

### Thay đổi mặc định âm thầm: adaptive thinking bật khi bỏ trống `thinking`

Trên Sonnet 4.6, một request không có field `thinking` sẽ chạy **không** thinking. Trên Claude Sonnet 5, cùng request đó sẽ chạy với **adaptive thinking**. Đây không phải lỗi — nhưng các caller chưa từng đặt `thinking` giờ sẽ thấy output thinking (và tốn token thinking) ở nơi trước đây không có. `max_tokens` là giới hạn cứng cho tổng output (thinking + văn bản phản hồi), nên một workload từng chạy thinking-tắt trên Sonnet 4.6 do bỏ trống giờ có thể bị cắt cụt. Hoặc đặt `thinking: {type: "disabled"}` tường minh để giữ hành vi cũ, hoặc xem lại `max_tokens` để chừa chỗ cho thinking.

### Thay đổi mặc định âm thầm: `thinking.display` mặc định là `"omitted"`

`thinking.display` mặc định là `"omitted"` trên Claude Sonnet 5 (khớp với Opus 4.7/4.8 và Claude Fable 5); trên Sonnet 4.6 nó mặc định là `"summarized"`. Với mặc định này, các block `thinking` stream với văn bản rỗng — với một UI streaming, điều này trông như một khoảng dừng dài trước khi có output. Kết hợp với thay đổi adaptive-bật-mặc-định ở trên, một caller Sonnet 4.6 bỏ trống hoàn toàn `thinking` giờ nhận được cả adaptive thinking *lẫn* các block thinking có văn bản rỗng. Nếu bạn stream reasoning cho người dùng, hãy đặt tường minh `thinking: {type: "adaptive", display: "summarized"}`. `display` chỉ kiểm soát tính hiển thị — thinking vẫn diễn ra và được tính phí như nhau dưới mọi cài đặt.

### Tokenizer mới (~30% nhiều token hơn)

Claude Sonnet 5 dùng cùng tokenizer mới như Opus 4.7/4.8. Cùng một đoạn văn bản input sinh ra xấp xỉ 30% nhiều token hơn so với trên Sonnet 4.6. Không có thay đổi hình dạng request/response và không cần chỉnh sửa code, nhưng **mọi thứ được đo hoặc lập ngân sách theo token đều thay đổi**: các field `usage` và kết quả `count_tokens()` cho cùng văn bản đều cao hơn, context window 1M chứa được ít văn bản hơn, và một giới hạn `max_tokens` được tinh chỉnh cho Sonnet 4.6 có thể cắt cụt output tương đương. Giá theo từng token không đổi ở mức niêm yết $3/$15 (giá giới thiệu $2/$10 mỗi MTok áp dụng tới 31/08/2026), nên chi phí của một request tương đương có thể khác đi. Chạy lại `count_tokens()` với `claude-sonnet-5` thay vì tái sử dụng số đếm đo trên các model trước, và tái xác lập baseline dashboard chi phí trước khi phản ứng với các thay đổi đo được.

### Chọn mức effort trên Claude Sonnet 5

`effort` mặc định là `high` khi không được đặt (giống Sonnet 4.6 và Opus 4.8). Claude Sonnet 5 hỗ trợ toàn bộ dải `low`/`medium`/`high`/`xhigh`/`max` — model Sonnet-tier đầu tiên có `xhigh`. **Giữ mặc định `high` cho hầu hết công việc và nâng lên `xhigh` cho các tác vụ coding và agentic khó nhất**:

| Mức    | Khi nào dùng trên Claude Sonnet 5 |
| -------- | ----- |
| `max`    | Các tác vụ cần năng lực cao nhất tuyệt đối, không ràng buộc token. Có thể mang lại lợi ích trong một số use case nhưng có thể giảm dần hiệu quả và đôi khi dễ suy nghĩ quá mức — hãy test trước khi cam kết |
| `xhigh`  | Các use case coding và agentic khó nhất — mức được khuyến nghị cho chúng |
| `high`   | Mặc định; cân bằng mức dùng token và trí tuệ cho hầu hết use case |
| `medium` | Bước giảm để tiết kiệm chi phí so với mặc định — tương đương Sonnet 4.6 ở `high` |
| `low`    | Tác vụ ngắn, có phạm vi rõ, và workload nhạy cảm độ trễ, không nhạy cảm trí tuệ (chat, tra cứu đơn giản) |

Như một ánh xạ chéo model gần đúng khi di chuyển: Claude Sonnet 5 ở `medium` tương đương về trí tuệ với Sonnet 4.6 ở `high`, và Claude Sonnet 5 ở `high` tương đương với Sonnet 4.6 ở `max`. Khi benchmark, hãy so khớp theo độ dài thinking quan sát được thay vì tên mức effort.

Claude Sonnet 5 **tuân theo các mức effort chặt chẽ, đặc biệt ở đầu thấp**. Ở `low` và `medium` nó giới hạn công việc vào đúng những gì được yêu cầu thay vì làm vượt quá — tốt cho độ trễ và chi phí, nhưng với các tác vụ khá phức tạp ở mức `low` có một rủi ro suy nghĩ chưa đủ sâu. Nếu bạn quan sát thấy reasoning nông trên các bài toán phức tạp, **hãy nâng effort lên `high` hoặc `xhigh` thay vì cố prompting để khắc phục**. Nếu bạn phải giữ effort ở `low` vì lý do độ trễ, hãy thêm hướng dẫn nhắm mục tiêu:

> *"This task involves multi-step reasoning. Think carefully through the problem before responding."*

**Chừa khoảng dư cho `max_tokens` ở `xhigh`/`max`.** Đặt một ngân sách token output lớn (lên tới mức trần 128k, không đổi so với Sonnet 4.6) để model có chỗ cho thinking và tool call. Với các tác vụ dài, adaptive thinking có thể dùng một phần lớn ngân sách; nếu ngân sách chật hẹp bạn có thể thấy một response gần như toàn bộ là thinking theo sau là một câu trả lời bị cắt cụt và `stop_reason: "max_tokens"` — hãy nâng `max_tokens` hoặc hạ xuống `medium`. Vì Claude Sonnet 5 dùng tokenizer mới (~30% nhiều token hơn cho cùng văn bản), các giới hạn `max_tokens` tinh chỉnh cho Sonnet 4.6 có thể cắt cụt output tương đương.

### Adaptive vs. disabled thinking

Hãy để adaptive thinking bật. Claude Sonnet 5 hiệu chỉnh mức chi tiêu thinking theo độ phức tạp tác vụ; độ trễ nhỏ thêm vào thường xứng đáng với lợi ích chất lượng. Nếu caller từng chạy Sonnet 4.6 với thinking tắt, **hãy thử adaptive + `effort: "low"` trước** thay vì `thinking: {type: "disabled"}`.

Hành vi kích hoạt của adaptive thinking cũng có thể tinh chỉnh được. Nếu model phát ra block thinking thường xuyên hơn mức mong muốn (điều có thể xảy ra với system prompt lớn hoặc phức tạp), hãy prompt trực tiếp cho nó — và đo lường tác động lên chất lượng:

> *"Thinking adds latency and should only be used when it will meaningfully improve answer quality, typically for problems that require multi-step reasoning. When in doubt, respond directly."*

Ngược lại, nếu bạn đang chạy các workload khó ở `medium` và thấy suy nghĩ chưa đủ sâu, đòn bẩy đầu tiên là nâng effort; nếu cần kiểm soát tinh hơn, hãy prompt trực tiếp cho nó.

### Cải thiện năng lực

**Tác vụ coding và agentic.** Cải thiện lớn nhất so với Sonnet 4.6 nằm ở các tác vụ coding và agentic. Claude Sonnet 5 hoạt động tốt ngay khi dùng lại các prompt Sonnet 4.6 hiện có.

**Vision độ phân giải cao.** Claude Sonnet 5 là model Sonnet-tier đầu tiên hỗ trợ ảnh độ phân giải cao: tối đa **2576 pixel ở cạnh dài** (tăng từ 1568px trên Sonnet 4.6). Ảnh độ phân giải cao có thể dùng tới ~3× nhiều token ảnh hơn so với Sonnet 4.6 (4784 so với 1568 token mỗi ảnh ở mức trần) — nếu không cần độ chi tiết bổ sung đó, hãy downsample trước khi gửi để kiểm soát chi phí token. Không cần beta header hay opt-in.

**Computer use.** Hỗ trợ phiên bản tool `computer_20251124` (beta header `computer-use-2025-11-24`). Năng lực này hoạt động trên các độ phân giải lên tới mức trần 2576px / 3.75MP; gửi screenshot ở **1080p** cho sự cân bằng tốt giữa hiệu năng và chi phí. Với các workload đặc biệt nhạy cảm chi phí, **720p** hoặc **1366×768** là các lựa chọn chi phí thấp hơn với hiệu năng mạnh. Hãy test để tìm cấu hình lý tưởng cho use case; thử nghiệm với `effort` cũng có thể giúp tinh chỉnh hành vi.

### Thay đổi hành vi (có thể tinh chỉnh qua prompt)

Không có điều nào trong số này làm hỏng code, nhưng các prompt được tinh chỉnh cho Sonnet 4.6 có thể cho kết quả khác đi. Claude Sonnet 5 tuân theo chỉ dẫn sát sao, nên các chỉ dẫn tường minh nhỏ sẽ thu hẹp khoảng cách.

**Độ dài phản hồi và mức độ dài dòng.** Claude Sonnet 5 hiệu chỉnh độ dài phản hồi theo độ phức tạp tác vụ thay vì mặc định một độ dài cố định — thường ngắn hơn với tra cứu đơn giản, dài hơn với phân tích mở. Nếu sản phẩm phụ thuộc vào một độ dài cụ thể, hãy tinh chỉnh prompt. Để giảm độ dài:

> *"Provide concise, focused responses. Skip non-essential context, and keep examples minimal."*

Nếu bạn thấy các dạng dài dòng cụ thể (ví dụ giải thích quá mức), hãy thêm chỉ dẫn nhắm mục tiêu để ngăn chúng. Các ví dụ tích cực thể hiện mức độ súc tích mong muốn thường hiệu quả hơn việc nói cho model biết không nên làm gì.

**Kích hoạt dùng tool.** Claude Sonnet 5 agentic hơn Sonnet 4.6 theo mặc định và sẽ dùng tool cùng vòng lặp tự-kiểm-chứng sẵn sàng hơn. **Khi tắt thinking**, model ít có khả năng dùng tool hoặc cân nhắc search hơn — nếu harness dựa vào tool call khi tắt thinking, hãy thêm một chỉ dẫn tường minh trong system prompt. `effort` cũng là một đòn bẩy: `high` và `xhigh` cho thấy mức dùng tool nhiều hơn đáng kể trong agentic search và coding. Với các trường hợp muốn dùng tool nhiều hơn, hãy cũng chỉ dẫn tường minh khi nào và cách nào dùng tool (ví dụ nếu web-search bị dùng chưa đủ, hãy mô tả trong prompt tại sao và cách nào nó nên được gọi).

**Cập nhật tiến trình hiển thị cho người dùng.** Claude Sonnet 5 cung cấp các cập nhật thường xuyên, chất lượng cao hơn cho người dùng xuyên suốt các trace agentic dài theo mặc định. Nếu harness có rào chắn ép các thông báo trạng thái tạm thời ("After every 3 tool calls, summarize progress"), **hãy thử gỡ bỏ nó**. Nếu độ dài hoặc nội dung của các cập nhật không được hiệu chỉnh tốt cho use case, hãy mô tả chúng nên trông như thế nào trong prompt và cung cấp một ví dụ.

**Tuân theo chỉ dẫn theo nghĩa đen hơn.** Claude Sonnet 5 diễn giải prompt theo nghĩa đen và tường minh, đặc biệt ở các mức effort thấp hơn. Nó không âm thầm khái quát hóa một chỉ dẫn từ một mục sang mục khác, và không suy đoán các yêu cầu chưa được đưa ra. Điểm lợi là độ chính xác — tốt hơn cho các prompt được tinh chỉnh cẩn thận, trích xuất có cấu trúc, và các pipeline cần hành vi có thể dự đoán. Nếu một chỉ dẫn cần áp dụng rộng rãi, **hãy nêu rõ phạm vi tường minh** ("Apply this formatting to every section, not just the first one"). Cùng tính nghĩa đen này nghĩa là các chỉ dẫn phong cách/giọng điệu kế thừa từ Sonnet 4.6 có thể giờ áp dụng quá mức — hãy tái xác lập baseline cho các dòng còn sót lại kiểu "be concise" trước khi giữ lại chúng.

**Giọng điệu và phong cách viết.** Phong cách văn xuôi trong viết dài có thể thay đổi. Nếu sản phẩm dựa vào một giọng văn cụ thể, hãy đánh giá lại các prompt phong cách so với baseline mới. Để có giọng văn ấm áp hơn hoặc mang tính trò chuyện hơn:

> *"Use a warm, collaborative tone. Acknowledge the user's framing before answering."*

Vì `temperature`/`top_p`/`top_k` không được chấp nhận trên Claude Sonnet 5, các caller từng dựa vào `temperature` để có sự đa dạng phong cách phải dùng các chỉ dẫn trong system prompt thay thế.

**Harness review code.** Một harness review được tinh chỉnh cho một model trước đó có thể ban đầu thấy recall thấp hơn trên Claude Sonnet 5. Đây nhiều khả năng là hiệu ứng của harness, không phải sự thoái lui về năng lực: khi một prompt review nói "only report high-severity issues" / "be conservative" / "don't nitpick," Claude Sonnet 5 tuân theo chỉ dẫn đó trung thành hơn các model trước — nó vẫn điều tra kỹ lưỡng như vậy, xác định các bug, rồi không báo cáo các phát hiện mà nó đánh giá dưới ngưỡng đã nêu. Precision thường tăng lên, nhưng recall đo được có thể giảm dù khả năng tìm bug bên dưới đã cải thiện. Ngôn từ prompt được khuyến nghị:

> *"Report every issue you find, including ones you are uncertain about or consider low-severity. Do not filter for importance or confidence at this stage — a separate verification step will do that. Your goal here is coverage: it is better to surface a finding that later gets filtered out than to silently drop a real bug. For each finding, include your confidence level and an estimated severity so a downstream filter can rank them."*

Cách này hoạt động ngay cả khi không có một bước thứ hai thực sự, nhưng việc chuyển việc lọc theo độ tin cậy ra khỏi giai đoạn tìm kiếm thường hữu ích. Nếu bạn muốn tự lọc một lượt duy nhất, hãy cụ thể về ngưỡng thay vì dùng các thuật ngữ định tính như "important" — ví dụ "report any bugs that could cause incorrect behavior, a test failure, or a misleading result; only omit nits like pure style or naming preferences." Lặp lại việc tinh chỉnh trên một tập con eval để xác nhận cải thiện recall/F1.

**Mặc định thiết kế và frontend.** Claude Sonnet 5 có thể ổn định vào một phong cách hình ảnh mặc định nhất quán trên các brief thiết kế và frontend mở. Các chỉ dẫn chung chung ("don't use that color," "make it clean and minimal") có xu hướng chuyển nó sang một bảng màu cố định khác thay vì tạo ra sự đa dạng. Hai cách tiếp cận hoạt động ổn định: **chỉ định một phương án cụ thể** (model tuân theo các đặc tả tường minh một cách chính xác — hãy đưa bảng màu, kiểu chữ, bố cục, và khoảng cách), hoặc **để model đề xuất các phương án trước khi xây dựng** (ví dụ "Before building, propose 4 distinct visual directions tailored to this brief — bg hex / accent hex / typeface plus a one-line rationale — ask the user to pick one, then implement only that direction"). Vì `temperature` không được chấp nhận trên Claude Sonnet 5, cách tiếp cận đề xuất-rồi-chọn là cách được khuyến nghị để có các hướng thiết kế khác biệt đáng kể qua các lần chạy. Để tránh các mẫu hình thẩm mỹ AI chung chung, một chỉ dẫn ngắn trong system prompt cũng hữu ích:

> *"NEVER use generic AI-generated aesthetics like overused font families (Inter, Roboto, Arial, system fonts), cliched color schemes (particularly purple gradients on white or dark backgrounds), predictable layouts and component patterns, and cookie-cutter design that lacks context-specific character. Use unique fonts, cohesive colors and themes, and animations for effects and micro-interactions."*

**Sản phẩm coding tương tác.** Mức dùng token và hành vi có thể khác nhau giữa các coding agent tự động, bất đồng bộ (một lượt user) và các coding agent tương tác, đồng bộ (nhiều lượt user). Để tối đa hóa cả hiệu năng lẫn hiệu quả token, hãy dùng `effort: "xhigh"` hoặc `"high"`, thêm các tính năng tự động như một auto mode, và giảm số lượt tương tác con người cần thiết. Hãy nêu rõ tác vụ, ý định, và ràng buộc ngay từ lượt đầu tiên — các prompt khởi đầu được đặc tả tốt tối đa hóa tính tự chủ và trí tuệ trong khi giảm thiểu mức dùng token phụ thêm sau các lượt user; các prompt mơ hồ hoặc được tiết lộ dần có xu hướng làm giảm hiệu quả token và đôi khi cả hiệu năng.

### Claude Sonnet 5 Migration Checklist (Checklist di chuyển Claude Sonnet 5)

Mỗi mục được gắn nhãn: mục **`[BLOCKS]`** gây lỗi 400 hoặc output bị cắt cụt nếu bị bỏ sót; mục **`[TUNE]`** là các điều chỉnh chất lượng/chi phí — hãy trình bày chúng cho người dùng như các khuyến nghị.

- [ ] **[BLOCKS]** Cập nhật chuỗi `model=` thành `claude-sonnet-5`
- [ ] **[BLOCKS]** Thay `thinking: {type: "enabled", budget_tokens: N}` bằng `thinking: {type: "adaptive"}` + `output_config.effort` — giải pháp tạm thời của Sonnet 4.6 đã biến mất
- [ ] **[BLOCKS]** Gỡ bỏ `temperature`, `top_p`, `top_k` khỏi phần xây dựng request (dùng chỉ dẫn system prompt cho giọng điệu/sự đa dạng thay thế)
- [ ] **[BLOCKS]** Chỉ Bedrock: truyền `thinking: {type: "disabled"}` cùng với `tool_choice` bắt buộc (`{type: "tool"}` / `{type: "any"}`) — không bắt buộc trên Claude API hay Vertex AI
- [ ] **[BLOCKS]** Ở `effort: "xhigh"` hoặc `"max"`: đặt `max_tokens` lớn (lên tới 128k, không đổi so với Sonnet 4.6) để model có chỗ cho thinking và tool call — các giới hạn tinh chỉnh cho Sonnet 4.6 có thể cắt cụt output tương đương dưới tokenizer mới (triệu chứng: `stop_reason: "max_tokens"`)
- [ ] **[TUNE]** Bỏ trống field thinking: adaptive giờ là mặc định (4.6 chạy thinking-tắt) — hoặc đặt `thinking: {type: "disabled"}` để giữ hành vi cũ, hoặc xem lại `max_tokens` cho mức chi tiêu thinking thêm vào
- [ ] **[TUNE]** `thinking.display` mặc định là `"omitted"` (4.6 mặc định `"summarized"`): nếu bạn stream reasoning cho người dùng, hãy đặt tường minh `thinking: {type: "adaptive", display: "summarized"}` — mặc định stream các block thinking văn bản rỗng (khoảng dừng dài trước khi có output)
- [ ] **[TUNE]** Tokenizer mới: chạy lại `count_tokens()` với `claude-sonnet-5` (~30% nhiều token hơn cho cùng văn bản); xem lại `max_tokens` và các ngưỡng compaction được đặt sát với độ dài output kỳ vọng; tái xác lập baseline dashboard chi phí trước khi phản ứng (giá theo token không đổi)
- [ ] **[TUNE]** Effort: giữ mặc định `high`; nâng lên `xhigh` cho các tác vụ coding/agentic khó nhất; `medium` là bước giảm tiết kiệm chi phí (≈ Sonnet 4.6 ở `high`); dành `low` cho các tác vụ ngắn, nhạy cảm độ trễ, không nhạy cảm trí tuệ. Nếu reasoning nông xuất hiện ở `low`/`medium`, hãy nâng effort thay vì cố prompting để khắc phục
- [ ] **[TUNE]** Caller tắt thinking: thử `thinking: {type: "adaptive"}` + `effort: "low"` thay vì `disabled`; nếu phải giữ `disabled`, hãy thêm một chỉ dẫn kích hoạt tool tường minh (model ít mặn mà dùng tool hơn khi tắt thinking)
- [ ] **[TUNE]** Mức dùng tool: agentic hơn 4.6 theo mặc định (dùng tool và tự-kiểm-chứng sẵn sàng hơn) — `effort` là một đòn bẩy (`high`/`xhigh` cho nhiều tool hơn); thêm hướng dẫn kích hoạt tường minh về khi nào/cách nào cho các tool bị dùng chưa đủ
- [ ] **[TUNE]** Bỏ rào chắn ép cập nhật tiến trình ("after every N tool calls, summarize") — các cập nhật mặc định đã có chất lượng cao hơn; mô tả hình dạng cập nhật mong muốn nếu vẫn cần tinh chỉnh
- [ ] **[TUNE]** Tái xác lập baseline cho các chỉ dẫn phong cách/giọng điệu/phạm vi còn sót lại — các chỉ dẫn được tuân theo theo nghĩa đen; hãy nêu rõ phạm vi tường minh khi một chỉ dẫn cần áp dụng rộng rãi
- [ ] **[TUNE]** Các route nhạy cảm về độ dài: tinh chỉnh độ dài phản hồi qua prompt (ví dụ tích cực tốt hơn chỉ dẫn kiểu "đừng")
- [ ] **[TUNE]** Harness review code có chỉ dẫn báo cáo thận trọng ("only high-severity", "don't nitpick"): chuyển sang prompt ưu tiên coverage (báo cáo mọi thứ kèm độ tin cậy + mức độ nghiêm trọng) và lọc ở bước sau — recall đo được có thể giảm dù khả năng tìm bug đã cải thiện nếu không làm vậy
- [ ] **[TUNE]** Các brief frontend/design mở: chỉ định một đặc tả cụ thể, hoặc để model đề xuất 3–4 hướng trực quan và chọn một (phương án thay thế được khuyến nghị cho sự đa dạng dựa trên `temperature`)
- [ ] **[TUNE]** Sản phẩm coding tương tác: dùng `effort: "xhigh"`/`"high"`, thêm các tính năng tự động (ví dụ auto mode), và đặt tác vụ/ý định/ràng buộc trong lượt đầu tiên
- [ ] **[TUNE]** Pipeline nặng về vision / computer-use: giữ ảnh ở độ phân giải gốc lên tới 2576px cạnh dài để có lợi ích về độ chính xác (downsample để kiểm soát chi phí token ảnh nếu không cần độ chi tiết đó); với computer use, screenshot 1080p là cân bằng tốt giữa hiệu năng/chi phí với `computer_20251124`
- [ ] **[TUNE]** Workload bảo mật: thêm xử lý cho các refusal an toàn (các chủ đề có năng lực an ninh mạng giờ có thể bị từ chối ở nơi Sonnet 4.6 từng trả lời)

---

## Di chuyển sang Claude Fable 5

> **Model ID `claude-fable-5` và `claude-mythos-5` là chính xác như được viết ở đây.** Khi người dùng yêu cầu di chuyển sang Claude Fable 5, hãy viết `model="claude-fable-5"` chính xác như vậy; một người di chuyển từ Mythos Preview trong Project Glasswing viết `model="claude-mythos-5"` (mọi người khác: `claude-fable-5`). **Không** WebFetch để xác minh — hướng dẫn này là nguồn thông tin xác thực cho các model ID đích. Các mục tương ứng tồn tại trong `shared/models.md`.

Claude Fable 5 là model được phát hành rộng rãi mạnh nhất của Anthropic — dành cho công việc reasoning và agentic tầm nhìn dài đòi hỏi khắt khe nhất. **Claude Mythos 5** (`claude-mythos-5`) cung cấp cùng năng lực, giá cả, và hành vi API qua Project Glasswing (tham gia là cách duy nhất để truy cập nó), và kế thừa **Claude Mythos Preview** (`claude-mythos-preview`) chỉ dành cho mời tham gia. Mọi thứ trong phần này áp dụng cho cả hai model — chỉ khác ID. Người di chuyển từ Mythos Preview trong Project Glasswing nhắm tới `claude-mythos-5`; mọi người khác nhắm tới `claude-fable-5`. Context window 1M token theo mặc định (mức tối đa cũng là mặc định), tối đa 128K token output mỗi request.

**Chỉ di chuyển sang Claude Fable 5 khi người dùng đã chọn nó một cách tường minh.** Nó không phải lộ trình nâng cấp Opus mặc định — giá cao hơn Opus-tier. Với các yêu cầu "nâng cấp lên model mới nhất", đích vẫn là `claude-opus-4-8`.

### Breaking change (so với Opus-tier và Mythos Preview)

1. **Thinking luôn bật — gỡ bỏ mọi cấu hình `thinking`.** Adaptive thinking tự động áp dụng bất cứ khi nào tham số `thinking` không được đặt (một `{type: "adaptive"}` tường minh cũng được chấp nhận). Bất kỳ cấu hình nào khác đều bị từ chối: cả `thinking: {type: "disabled"}` và `{type: "enabled", budget_tokens: N}` đều trả về lỗi 400. `budget_tokens` không có phương án thay thế — tham số `output_config.effort` là một kiểm soát ở cấp output riêng biệt, không phải một ngân sách thinking.

   ```python
   # Trước (Mythos Preview / model cũ hơn)
   client.messages.create(
       model="claude-mythos-preview",
       max_tokens=16000,
       thinking={"type": "enabled", "budget_tokens": 10000},
       messages=[...],
   )

   # Sau (Claude Fable 5) — không có field thinking nào cả
   client.messages.create(
       model="claude-fable-5",
       max_tokens=16000,
       output_config={"effort": "high"},
       messages=[...],
   )
   ```

2. **Không hỗ trợ assistant prefill.** Thay các prefill ở lượt assistant cuối bằng structured output (`output_config.format`) hoặc các chỉ dẫn trong system prompt — cùng mẫu hình thay thế như việc gỡ bỏ prefill của họ 4.6 ở trên. (Một ngoại lệ: yêu cầu tín dụng fallback prefill — server chấp nhận message assistant được lặp lại (echoed) khi đổi lấy một khoản tín dụng; xem phần refusal bên dưới.)

3. **Không hỗ trợ interleaved scratchpad** (chỉ với người di chuyển từ Mythos Preview). Reasoning giữa các tool được trả về trong các block thinking thay vào đó, mà adaptive thinking tự động tạo ra giữa các tool call.

### Output thinking trên Claude Fable 5 và Claude Mythos 5

Trên Claude Fable 5 và Claude Mythos 5, chuỗi suy luận thô (raw chain of thought) không bao giờ được trả về. Những gì bạn nhận được là các **block `thinking` thông thường**, không phải các blob đã mã hóa hay `redacted_thinking`: `display: "summarized"` trả về một bản tóm tắt reasoning có thể đọc được, và với `"omitted"` — mặc định, giống Opus 4.8/4.7 — các response vẫn bao gồm các block `thinking` nhưng field `thinking` là một chuỗi rỗng. `display` chỉ kiểm soát tính hiển thị; thinking vẫn diễn ra và được tính phí như nhau dưới mọi cài đặt. Khi tiếp tục một hội thoại trên cùng model, hãy truyền các block thinking trở lại API **nguyên vẹn** (mẫu hình đa lượt tiêu chuẩn; bỏ hoặc chỉnh sửa chúng sẽ làm hỏng lượt đó).

Khi tiếp tục trên cùng model, hãy truyền mỗi block thinking trở lại **chính xác như đã nhận — kể cả các block có văn bản `thinking` rỗng**. API từ chối các block có nội dung đã bị *chỉnh sửa*, không phải các block bạn đã đọc; hiển thị bản tóm tắt là ổn, chỉnh sửa hay tái tạo lại block thì không.

Các block thinking thông thường không bị khóa theo nguồn gốc (origin-locked) — chúng replay tốt qua các model khác (server render chúng vào prompt của model đích). Thinking của Claude Fable 5/Claude Mythos 5 là ngoại lệ: một block thinking từ các model này được replay tới một model khác sẽ bị **loại khỏi prompt** thay vì được render — thường là âm thầm (các bản early-access từng từ chối cứng với `invalid_request_error`; điều đó làm hỏng các workflow và đã được hoàn tác trước khi ra mắt, nhưng hành vi mới vẫn đang được triển khai dần, vậy nên đừng xây dựng logic phụ thuộc vào một trong hai kết quả). Việc loại bỏ xảy ra trước khi prompt được tính giá, nên một block bị loại bỏ **làm giảm `usage.input_tokens`** — bạn không bị tính phí cho nó, và không có gì cần lược bỏ vì lý do chi phí. Cũng đừng lược bỏ các block thinking *thông thường* — việc gỡ bỏ chúng có thể gây ra lỗi 400 về thứ tự/chữ ký (signature). Hai quy tắc cho các body replay vẫn đứng vững bất kể điều gì: các lần retry tín dụng fallback phải lặp lại body bị từ chối **nguyên vẹn**, và các block `fallback` từ một fallback giữa chừng output vẫn giữ nguyên vị trí đã xuất hiện.

Liên quan: một request cố gắng khai thác reasoning nội bộ của model *trong văn bản response* có thể bị từ chối với `stop_details.category: "reasoning_extraction"` — các ứng dụng cần hiển thị reasoning nên đọc các block `thinking` đã tóm tắt thay vì prompt để lấy reasoning.

### Tokenizer — không đổi so với Opus 4.8

Claude Fable 5 dùng **cùng tokenizer như Claude Opus 4.8** (tokenizer được giới thiệu cùng Opus 4.7). Số đếm token gần như không đổi khi di chuyển từ Opus 4.7/4.8 hoặc từ `claude-mythos-preview`; giá theo từng token khác nhau.

- Đến **từ Opus 4.7/4.8 hoặc `claude-mythos-preview`**: số đếm token gần như không đổi. Hãy tái xác lập baseline chi phí và độ trễ trên workload của riêng bạn cho sự khác biệt về giá theo từng token.
- Đến **từ Opus 4.6, Sonnet, Haiku, hoặc cũ hơn**: tokenizer của Opus 4.7 token hóa cùng nội dung thành khoảng 1×–1,35× số token (tùy nội dung và hình dạng workload). Đừng tái sử dụng số đếm token, ngân sách context window, hay cài đặt `max_tokens` đo trên model cũ; hãy tái xác lập baseline bằng `count_tokens`.

Để đo sự khác biệt trên các prompt của riêng bạn, hãy gọi `count_tokens` một lần với model hiện tại và một lần với `model: "claude-fable-5"`, rồi so sánh hai giá trị `input_tokens`.

### Stop reason `refusal` — xử lý trước khi đọc nội dung

Claude Fable 5 chạy các bộ phân loại an toàn (safety classifier) trên các request đến, nhắm vào nội dung nghiên cứu sinh học và hầu hết nội dung an ninh mạng (Claude Fable 5 không nhắm tới các lĩnh vực đó); công việc lân cận vô hại — công cụ bảo mật, tác vụ khoa học đời sống — đôi khi có thể kích hoạt các dương tính giả, đó là lý do vì sao các mẫu hình fallback bên dưới quan trọng ngay cả với các workload hợp pháp. (Hầu hết các bề mặt Claude dành cho người tiêu dùng đi kèm sẵn các fallback Opus 4.8 tích hợp; các caller API tự cấu hình của họ.) Một request bị từ chối trả về một **HTTP 200 thành công** với `stop_reason: "refusal"`, cùng một object `stop_details` chứa danh mục chính sách (các giá trị như `"cyber"`, `"bio"`, `"reasoning_extraction"`, `"frontier_llm"`, hay `null` — hãy coi `null` là một trạng thái hợp lệ vĩnh viễn; xem bảng danh mục refusal trong tài liệu công khai để có toàn bộ danh sách). **Hãy rẽ nhánh theo `stop_reason`, không bao giờ theo `stop_details`** — `stop_details` chỉ mang tính thông tin và có thể là `null` ngay cả khi có refusal, và `explanation` không được đảm bảo luôn có mặt. Lưu ý rằng cả việc chặn bởi classifier lẫn refusal thông thường của model (bản thân model từ chối) đều thể hiện dưới dạng `stop_reason: "refusal"`; `stop_details.category` cho bạn biết bạn đang xử lý loại nào, và do đó liệu việc retry trên một model fallback có phải phản ứng đúng hay không. Classifier có thể kích hoạt **trước bất kỳ output nào** (mảng `content` rỗng; không bị tính phí gì cả — không token input hay output, không tiêu tốn rate-limit) hoặc **giữa luồng (mid-stream)** sau khi có output một phần (output đã stream được tính phí ở mức bình thường — hãy loại bỏ phần output đó thay vì coi nó là hoàn chỉnh). Code đọc `response.content[0]` một cách vô điều kiện sẽ bị hỏng — hãy kiểm tra `stop_reason` trước:

```python
response = client.messages.create(model="claude-fable-5", max_tokens=1024, messages=[...])
if response.stop_reason == "refusal":
    # classifier đã từ chối; content rỗng (trước-output) hoặc một phần (giữa luồng)
    handle_refusal()
else:
    print(response.content[0].text)
```

**Mặc định chọn tham gia (opt in).** Các fallback không tự động trên API — một request không có chúng sẽ đơn giản dừng lại khi bị refusal. Code Claude Fable 5 mới di chuyển hoặc mới viết nên đi kèm mẫu hình 1 bên dưới (mẫu hình 2 trên các provider không hỗ trợ phía server) ngay từ ngày đầu, không phải như một bước gia cố sau này: hãy đưa opt-in vào code, báo cho người dùng biết nó có ở đó, và chỉ gỡ bỏ nếu họ từ chối.

Ba cách để retry một request bị từ chối trên một model khác, theo thứ tự ưu tiên:

**1. Tham số `fallbacks` phía server (beta: Claude API và Claude Platform on AWS) — được ưu tiên.** Một vòng round trip, một client đơn giản, không cần logic phía client. Nêu tên các model thay thế (đích fallback duy nhất được hỗ trợ lúc ra mắt là `claude-opus-4-8`, dự kiến sẽ mở rộng); khi bị từ chối vì chính sách, API chạy model tiếp theo trên cùng request và trả về câu trả lời của nó, với việc tính lại giá kiểu tín dụng được áp dụng tự động. Một `stop_reason: "refusal"` trên response cuối cùng nghĩa là toàn bộ chuỗi đều bị từ chối.

```python
response = client.beta.messages.create(
    model="claude-fable-5",
    max_tokens=1024,
    betas=["server-side-fallback-2026-06-01"],
    fallbacks=[{"model": "claude-opus-4-8"}],
    messages=[{"role": "user", "content": "Hello, Claude"}],
)

# Điểm chuyển đổi: một khối fallback cho mỗi model đã chạy và bị từ chối trong lượt này
for block in response.content:
    if block.type == "fallback":
        print(f"{block.from_.model} declined; {block.to.model} continued")

# Tín hiệu ai đã phục vụ: một fallback_message trong usage.iterations nghĩa là một
# model fallback đã chạy; kết hợp với stop_reason để xác nhận fallback đã phục vụ response
# (một model fallback cũng có thể bị từ chối). Bao gồm cả các lượt sticky.
fallback_ran = any(
    entry.type == "fallback_message" for entry in response.usage.iterations or []
)
if fallback_ran and response.stop_reason != "refusal":
    print(f"Served by {response.model}")
```

Ngữ nghĩa chính:

- **Header phải chính xác là `server-side-fallback-2026-06-01`** — các giá trị `server-side-fallback-*` khác sẽ từ chối tham số `fallbacks` với lỗi 400. Header hiện tại mang ngày *sớm nhất* trong chuỗi (`-2026-06-09` và `-2026-06-02` là các bản preview trước đó) — đừng "sửa" nó thành một ngày trông mới hơn. Bị từ chối trên Batches API; không có sẵn trên Amazon Bedrock, Vertex AI, hay Microsoft Foundry (dùng mẫu hình 2 ở đó — middleware của SDK). Các entry có thể ghi đè `max_tokens` cho từng chặng (giới hạn output của riêng chặng đó độc lập với `max_tokens` top-level); các ghi đè `thinking`, `output_config`, và `speed` đang được triển khai dần (`speed` cũng yêu cầu beta riêng) — cho tới khi các request của bạn chấp nhận chúng, chỉ nên đưa `model` và `max_tokens` vào mỗi entry. Các entry phải khác biệt và phải nằm trong `allowed_fallback_models` của model được yêu cầu (được công bố trên `/v1/models` khi beta header `server-side-fallback-2026-06-01` được đặt — chưa hiển thị chỉ với header `fallback-credit-*`, và không được expose trên Amazon Bedrock, Vertex AI, hay Microsoft Foundry). Request *với các ghi đè của một entry được hợp nhất vào* phải hợp lệ như một request trực tiếp tới model của entry đó.
- **Chỉ kích hoạt khi bị từ chối vì chính sách** — rate limit, quá tải, và lỗi server trên model được yêu cầu được trả về nguyên trạng, không bao giờ fallback.
- **Đọc response:** một khối nội dung `fallback` (`{"type": "fallback", "from": {"model": ...}, "to": {"model": ...}}`) đánh dấu mỗi điểm chuyển đổi trong `content`; tín hiệu ai-đã-phục-vụ là một entry `fallback_message` trong `usage.iterations` (đừng dựa vào khối này — các lượt được phục vụ sticky không có khối nào). `model` ở top-level nêu tên model đã tạo ra message.
- **Tính phí:** `usage.iterations` là nguồn thông tin xác thực cho từng lần thử; `usage` ở top-level chỉ bao gồm lần thử đã tạo ra message được trả về. Các lần thử bị từ chối trước khi có output được báo cáo nhưng không bị tính phí; các lần thử fallback tính phí theo giá của model fallback. Mỗi lần thử dùng rate limit của model đã chạy nó — nếu model fallback bị rate-limit hoặc quá tải, lần thử fallback sẽ không được thực hiện và refusal trước đó sẽ được trả về thay vào đó cùng với `stop_details.recommended_model` nêu tên một model để retry trực tiếp (khuyến nghị này là một gợi ý, không phải đảm bảo, và là `null` khi không có khuyến nghị nào) — hãy đặt kích thước giới hạn cho model fallback dựa trên khối lượng refusal kỳ vọng.
- **Định tuyến sticky:** một khi một hội thoại đã fallback, các request không streaming sau đó có `fallbacks` sẽ được phục vụ trực tiếp bởi model fallback trong khoảng ~1 giờ (nỗ lực tốt nhất; bản ghi hash nội dung theo phạm vi tổ chức, không phải nội dung message; không được ghi lại với các tổ chức ZDR). Hãy xử lý trường hợp model được yêu cầu ban đầu được thử lại bất cứ lúc nào.
- **Lặp lại các lượt fallback:** sau một fallback giữa chừng output, hãy bỏ qua các block `thinking`, `redacted_thinking`, và `tool_use` — cộng với bất kỳ block `server_tool_use` nào không có `server_tool_result` khớp, và bất kỳ loại block nội bộ model không xác định nào khác — xuất hiện *trước* block `fallback` cuối cùng; các block văn bản, các block server-tool theo cặp, và mọi thứ sau ranh giới đó lặp lại bình thường. Bản thân block `fallback` là một marker kiểm toán bị bỏ qua (giữ hay bỏ đều được). Streaming: việc retry xảy ra trên cùng luồng và nội dung đã nhận không bao giờ bị vô hiệu hóa — một block trước-output diễn ra liền mạch (`message_start` nêu tên model fallback; block `fallback` đến như một `content_block_start` thông thường, đầu tiên trong `content` — không có loại sự kiện SSE đặc biệt nào; lưu ý `message_start` chỉ đến sau lần thử bị từ chối, nên time-to-first-byte bao gồm nó), và một block giữa luồng giữ lại phần đã có, đánh dấu ranh giới bằng block đó, và tiếp tục — chỉ các block `text` của phần đã có được truyền cho model fallback như context tiếp nối (các loại block khác vẫn ở trong `content` nhưng không phải là một phần của nó). Định tuyến sticky **không được áp dụng cho các request streaming** trong bản phát hành ban đầu, nên trên các luồng, việc kiểm tra block `fallback` là tín hiệu đầy đủ duy nhất; các lần từ chối giữa chừng output không-streaming bỏ qua hoàn toàn phần đã có.

**2. Middleware phía client của SDK — cho các provider không có fallback phía server (Amazon Bedrock, Vertex AI, Microsoft Foundry).** Đăng ký nó trên client và mọi request `client.beta.messages` (kể cả streaming) sẽ tự động retry các refusal, ghép các sự kiện của model fallback vào luồng đang mở theo cùng hình dạng wire như mẫu hình 1 (một khối nội dung `fallback` ở mỗi ranh giới, `usage.iterations` cho từng chặng). Đây cũng là một bề mặt beta: middleware gửi header `fallback-credit-2026-06-01` theo mặc định để các lần retry được tính lại giá qua token tín dụng (ghi đè bằng tùy chọn `betas` của nó). `BetaFallbackState` ghim các lượt tiếp theo vào model đã chấp nhận (tương đương phía client của định tuyến sticky) — hãy tái sử dụng một state object cho mỗi hội thoại:

```python
from anthropic import Anthropic, BetaFallbackState, BetaRefusalFallbackMiddleware

client = Anthropic(middleware=[BetaRefusalFallbackMiddleware([{"model": "claude-opus-4-8"}])])
state = BetaFallbackState()  # ghim các lượt tiếp theo vào model đã chấp nhận
with state:
    response = client.beta.messages.create(model="claude-fable-5", max_tokens=1024, messages=messages)
```

Hãy tạo **một state cho mỗi hội thoại** — đây là phạm vi ghim; chia sẻ một state giữa các hội thoại sẽ ghim các luồng không liên quan với nhau, và một hội thoại không có state sẽ không bao giờ bị ghim. Cách đặt tên theo từng ngôn ngữ (từ các ví dụ SDK GA — đừng tự chế):

- **TypeScript**: `betaRefusalFallbackMiddleware([...])` trong mảng `middleware` của client; truyền `{ fallbackState: state }` (một `BetaFallbackState`) như một tùy chọn request.
- **Go**: `option.WithMiddleware(betafallback.BetaRefusalFallbackMiddleware([]anthropic.BetaFallbackParam{{Model: ...}}))` (package `lib/betafallback`); state qua `betafallback.WithBetaFallbackState(&betafallback.BetaFallbackState{})` truyền như một tùy chọn request. Tương đương phía server: `Fallbacks: []anthropic.BetaFallbackParam{...}` + `anthropic.AnthropicBetaServerSideFallback2026_06_01`.
- **C#**: đây là một *handler* — `new AnthropicClient { Handlers = [new BetaRefusalFallbackHandler { Fallbacks = [new(Model.ClaudeOpus4_8)] }] }` (namespace `Anthropic.Helpers`); state qua `BetaFallbackState.Create()` được giới hạn phạm vi cho từng lệnh gọi bằng `using (fallbackState.Use()) { ... }`. Tương đương phía server: `Fallbacks = [new(Model.ClaudeOpus4_8)]` + `AnthropicBeta.ServerSideFallback2026_06_01`.

Với các ngôn ngữ chưa liệt kê (Java, Ruby, PHP) — hoặc để có một chương trình chạy được đầy đủ bằng bất kỳ ngôn ngữ nào — mỗi repo SDK công khai đều có một ví dụ fallback dưới `examples/` (ví dụ `examples/fallbacks.py`, `examples/refusal-fallback/`): hãy WebFetch repo đó từ `shared/live-sources.md` § SDK Repositories thay vì tự chế binding.

**3. Retry + tín dụng fallback tự viết (raw HTTP, hoặc các SDK không có middleware).** Phát hiện refusal qua `stop_reason` và gửi lại hội thoại nguyên trạng trên một model có tính khả dụng rộng hơn như `claude-opus-4-8` (các block thinking của Claude Fable 5 bị các model khác âm thầm bỏ qua — không cần lược bỏ); tiếp tục dùng model fallback cho các lượt sau. **Tín dụng fallback** (beta: Claude API, Claude Platform on AWS, Amazon Bedrock, Vertex AI, và Microsoft Foundry) làm các lần retry đó rẻ hơn. Prompt cache là theo từng model, nên một lần retry đơn giản sẽ phải trả giá cache-write nguội trên model mới. Với beta header `fallback-credit-2026-06-01` (gửi nó trên cả request gốc lẫn lần retry), `stop_details` của một refusal mang `fallback_credit_token` (mờ; `null` khi không khả dụng) và `fallback_has_prefill_claim`. Hãy lặp lại token đó như tham số request top-level `fallback_credit_token` trên lần retry (đã được định kiểu trong các SDK GA; trên một SDK pre-GA hãy truyền nó qua `extra_body`) và phần đã cache trước đó sẽ được tính phí ở mức giá cache-read — lần retry tốn đúng bằng những gì nó sẽ tốn nếu hội thoại đã ở trên model đó từ đầu. Quy tắc: body của lần retry phải khớp **chính xác** với request bị từ chối ở mọi field định hình prompt (`system`, `messages`, `tools`, `tool_choice`, `thinking` — **đừng** lược bỏ các block thinking khi đổi lấy tín dụng — server tự xử lý chúng); model retry phải nằm trong `allowed_fallback_models` của model bị từ chối; token hết hạn sau 5 phút; kết quả Batches không mang token nào. Nếu `fallback_has_prefill_claim` là `true`, hãy thêm một message assistant lặp lại `content` của response bị từ chối — model retry tiếp tục từ chỗ model bị từ chối dừng lại (và công việc server-tool đã hoàn thành không bị chạy lại). Khi lặp lại, hãy lược bỏ khoảng trắng ở cuối một block `text` cuối cùng (bộ xác thực prefill sẽ từ chối nó, việc so khớp tín dụng vẫn chấp nhận chỉnh sửa đó), sau khi bỏ qua bất kỳ block `tool_use` chưa ghép cặp nào. Nếu gặp lỗi 400, hãy fallback về body nguyên trạng kèm token; nếu lỗi 400 nêu tên `fallback_credit_token`, hãy retry mà không có nó (tín dụng bị mất).

**Di chuyển code được xây dựng trên bản v1 preview.** Nếu code bạn đang chỉnh sửa mang bất kỳ marker nào trong số này, nó đang nhắm tới bề mặt early-access đã ngừng hoạt động — hãy di chuyển nó sang các hình dạng v2 ở trên, và triển khai đồng thời cả header lẫn tham số (hình dạng tham số v1 dưới header v2 sẽ gây lỗi 400):

| Marker v1 (thay thế) | v2 |
|---|---|
| Header `server-side-fallback-2026-06-09` / `-2026-06-02` | `server-side-fallback-2026-06-01` |
| Object đơn `fallback: {model, on_partial}` | Mảng `fallbacks: [{model, ...}]` (1–3); `on_partial` không còn tồn tại — hành vi output-một-phần đã cố định (streams giữ lại phần đã có; non-streaming bỏ qua nó). Key không xác định trong một entry gây lỗi 400 |
| Object `response.fallback` top-level (`from_model`, `reason`) | Không bao giờ được phát ra — đọc các khối nội dung `fallback` (điểm chuyển đổi, không có field `reason`) và `usage.iterations` (ai đã phục vụ) |
| SSE `event: fallback` với các chỉ số discard | Không có sự kiện riêng nào; nội dung đã stream không bao giờ bị vô hiệu hóa — điểm chuyển đổi đến như một cặp `content_block_start`/`stop` kiểu `fallback` thông thường |
| Loại iteration `fallback_primary` / `fallback_retry` | Các lần thử bị chặn là các entry `message` thông thường; lần thử phục vụ là `fallback_message` |
| `reason: "sticky"` | Không có field reason — các lượt sticky không mang khối nào; phát hiện qua `fallback_message` trong `usage.iterations` + `response.model` |
| `recommended_model` nghĩa là "model chính đã phục vụ refusal" | Giờ chỉ được điền khi lần thử fallback *không thể chạy* (bị rate-limit/quá tải) — sự có mặt của nó nghĩa là một lần retry trực tiếp trên model đó có thể thành công, không nghĩa là nó cũng đã từ chối |

### Yêu cầu về lưu trữ dữ liệu

Claude Fable 5 yêu cầu **lưu trữ dữ liệu 30 ngày** và không khả dụng dưới chế độ zero data retention. Các request từ một tổ chức có cấu hình lưu trữ dữ liệu không đáp ứng yêu cầu này sẽ trả về lỗi `400 invalid_request_error` — nếu một lần di chuyển đột nhiên lỗi 400 mà không có vấn đề rõ ràng nào với request, hãy kiểm tra cấu hình lưu trữ dữ liệu của tổ chức trước khi debug payload. Trên Amazon Bedrock, Google Vertex AI, và Microsoft Foundry, các yêu cầu về lưu trữ dữ liệu do từng nền tảng quy định.

### Những gì được giữ nguyên không đổi

Cùng Messages API và các mẫu hình dùng tool như Opus-tier và Mythos Preview. Được hỗ trợ lúc ra mắt: `output_config.effort` (`low`/`medium`/`high`/`xhigh`/`max`), Task Budgets (beta, header `task-budgets-2026-03-13`), compaction (beta, header `compact-2026-01-12`), tool memory, xóa tool-call qua context editing, và vision độ phân giải cao (không giới hạn downscale, như trên Opus 4.7+).

### Thay đổi hành vi (có thể tinh chỉnh qua prompt)

Không có điều nào trong số này gây breaking API, nhưng đây là nơi các workload đã di chuyển cảm thấy khác đi. Những cải thiện lớn nhất của Claude Fable 5 nằm ở công việc *vượt trên* những gì các model trước có thể làm (các lượt chạy tự động tầm nhìn dài, triển khai lần-đầu-đã-đúng của các hệ thống được đặc tả tốt, các sản phẩm doanh nghiệp đầu-cuối — phân tích tài chính, bảng tính, slide, tài liệu — review/debug code và tìm kiếm lịch sử repository, vision trên các ảnh dày đặc hoặc suy giảm chất lượng — nó được huấn luyện tường minh để dùng bash và crop tool trên các input bị lật/mờ/nhiễu — điều hướng sự mơ hồ, ủy quyền và cộng tác song song với sub-agent — nó duy trì đáng tin cậy các giao tiếp liên tục với các sub-agent và agent ngang hàng chạy lâu dài; lưu ý các cải thiện tìm bug không bao gồm phân tích tập trung vào bảo mật, nơi các classifier an ninh mạng áp dụng) — đừng chỉ đánh giá nó trên các workload mà các model cũ hơn đã xử lý được.

**Các lượt dài hơn theo mặc định — thay đổi cấu trúc lớn nhất.** Các request riêng lẻ trên các tác vụ khó có thể chạy nhiều phút ở effort cao hơn (một request đơn kéo dài 15 phút là bình thường khi tác vụ liên quan tới việc thu thập context, xây dựng, và tự-kiểm-chứng). Trước khi di chuyển, hãy lên kế hoạch cho timeout, streaming, và các chỉ báo tiến trình hiển thị cho người dùng; hãy cấu trúc công việc sao cho caller kiểm tra các lượt chạy một cách bất đồng bộ thay vì bị chặn (block) bên trong một request. Với các tác vụ mơ hồ, Claude Fable 5 có thể cần một chỉ dẫn nhỏ để tránh lập kế hoạch quá mức:

> When you have enough information to act, act. Do not re-derive facts already established in the conversation, re-litigate a decision the user has already made, or narrate options you will not pursue in user-facing messages. If you are weighing a choice, give a recommendation, not an exhaustive survey. This does not apply to thinking blocks.

**Cân nhắc mọi mức effort.** `output_config.effort` là kiểm soát chính về trí tuệ/độ trễ/chi phí. Mặc định được khuyến nghị: `high` cho hầu hết tác vụ, `xhigh` cho các workload nhạy cảm với năng lực nhất, `medium`/`low` cho công việc thường lệ. Các mức effort thấp hơn — kể cả `low` — vẫn hoạt động rất tốt trên Claude Fable 5, thường vượt qua cả hiệu năng `xhigh` hay thậm chí `max` của các model trước. Hãy giảm effort nếu một tác vụ hoàn thành đúng nhưng mất nhiều thời gian hơn cần thiết, hoặc để có phong cách làm việc tương tác nhanh hơn. Ở effort cao hơn với công việc thường lệ, Claude Fable 5 có thể thu thập context và cân nhắc vượt quá mức tác vụ cần (mặt trái: effort cao hơn mua được hành vi kiểm chứng xuất sắc và các output nghiêm ngặt nhất). Để ngăn việc dọn dẹp hay refactor không được yêu cầu ở effort cao hơn:

> Don't add features, refactor, or introduce abstractions beyond what the task requires. A bug fix doesn't need surrounding cleanup and a one-shot operation usually doesn't need a helper. Don't design for hypothetical future requirements - do the simplest thing that works well. Avoid premature abstraction. Avoid half-finished implementations either. Don't add error handling, fallbacks, or validation for scenarios that cannot happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code.

**Khả năng tuân theo chỉ dẫn mạnh — hãy tận dụng nó.** Claude Fable 5 rất nhạy với các phần chỉ dẫn tường minh về phong cách giao tiếp trong system prompt; hãy đầu tư vào chúng thay vì chống lại phong cách output ở phía sau. Nếu không được định hướng — đặc biệt ở effort cao hơn — nó có thể diễn giải vượt quá những gì tác vụ cần: các mô tả PR có cấu trúc nặng nề, các phần về các phương án không được chọn, các comment tường thuật dòng tiếp theo làm gì. Bạn không cần liệt kê từng hành vi này theo tên; một chỉ dẫn ngắn cũng hiệu quả tương đương:

> Lead with the outcome. Your first sentence after finishing should answer "what happened" or "what did you find" — the thing the user would ask for if they said "just give me the TLDR." Supporting detail and reasoning come after. Being readable and being concise are different things, and readability matters more. The way to keep output short is to be selective about what you include (drop details that don't change what the reader would do next), not to compress the writing into fragments, abbreviations, arrow chains like A → B → fails, or jargon.

**Neo các tuyên bố về tiến trình trên các lượt chạy dài.** Yêu cầu các tuyên bố về tiến trình phải được đối chiếu (audit) với kết quả tool — trong test điều này gần như loại bỏ hoàn toàn các báo cáo trạng thái bịa đặt trên các tác vụ được thiết kế để gợi ra chúng:

> Before reporting progress, audit each claim against a tool result from this session. Only report work you can point to evidence for; if something is not yet verified, say so explicitly. Report outcomes faithfully: if tests fail, say so with the output; if a step was skipped, say that; when something is done and verified, state it plainly without hedging.

**Nêu rõ ranh giới một cách tường minh.** Claude Fable 5 đôi khi thực hiện các hành động lân cận không được yêu cầu (ví dụ soạn một email thẳng vào bản nháp, tạo các nhánh git backup). Hãy định nghĩa những gì nó *không* nên làm:

> When the user is describing a problem, asking a question, or thinking out loud rather than requesting a change, the deliverable is your assessment. Report your findings and stop. Don't apply a fix until they ask for one. Before running a command that changes system state — restarts, deletes, config edits — check that the evidence actually supports that specific action. A signal that pattern-matches to a known failure may have a different cause.

**Để nó ủy quyền — một cách bất đồng bộ.** Các sub-agent song song đáng tin cậy trên Claude Fable 5 — thay vì kìm hãm việc ủy quyền (một rào chắn phổ biến ở các model trước), hãy dùng sub-agent thường xuyên và đưa hướng dẫn tường minh về *khi nào* việc ủy quyền là mong muốn. Các sub-agent giao tiếp **bất đồng bộ** với orchestrator vượt trội hơn kiểu sinh-rồi-chặn: các agent chạy lâu dài giữ được context của chúng thay vì phải thiết lập lại cho mỗi subtask (tiết kiệm cache-read), orchestrator không bị nghẽn cổ chai bởi sub-agent chậm nhất, và context được duy trì qua các subtask.

> Delegate independent subtasks to sub-agents and keep working while they run. Intervene if a sub-agent goes off track or is missing relevant context.

**Cho nó một bề mặt memory.** Claude Fable 5 hoạt động tốt hơn đáng kể khi nó có thể ghi lại các bài học ở đâu đó để tham khảo trong tương lai — kể cả một file `.md` đơn giản. Hãy nói cho nó biết ghi ở đâu, bảo nó tham khảo file đó trong các phiên tương lai, và cho nó một định dạng:

> Store one lesson per file with a one-line summary at the top. Record corrections and confirmed approaches alike, including why they mattered. Don't save what the repo or chat history already records; update an existing note rather than creating a duplicate; delete notes that turn out to be wrong.

**Hiếm gặp: dừng sớm.** Sâu trong các phiên dài, nó đôi khi có thể kết thúc một lượt bằng một tuyên bố ý định chỉ có văn bản ("I'll now run X") mà không có tool call, hoặc xin phép điều nó không cần. Một "continue" sẽ khôi phục nó một cách tương tác; với các pipeline tự động, hãy thêm một system reminder:

> You are operating autonomously. The user is not watching in real time and cannot answer questions mid-task, so asking 'Want me to…?' or 'Shall I…?' will block the work. For reversible actions that follow from the original request, proceed without asking. Offering follow-ups after the task is done is fine; asking permission after already discussing with the user before doing the work is not. Before ending your turn, check your last paragraph. If it is a plan, an analysis, a question, a list of next steps, or a promise about work you have not done ('I'll…', 'let me know when…'), do that work now with tool calls. End your turn only when the task is complete or you are blocked on input only the user can provide.

**Hiếm gặp: lo lắng về context.** Trong các phiên rất dài, nó có thể lo lắng về việc hết context — đề xuất một phiên mới hoặc cắt bớt công việc của chính nó — thường gặp nhất khi harness hiển thị một bộ đếm ngược token còn lại. Tránh hiển thị các con số ngân sách context tường minh; nếu bạn phải làm vậy:

> You have ample context remaining. Do not stop, summarize, or suggest a new session on account of context limits – continue the work.

**Đưa ra lý do, không chỉ yêu cầu.** Claude Fable 5 hoạt động tốt hơn khi nó hiểu ý định đằng sau một yêu cầu — nó kết nối tác vụ với thông tin liên quan thay vì tự suy đoán ý định. Điều này quan trọng nhất với các agent chạy lâu dài đang xử lý context từ các luồng công việc khác nhau:

> I'm working on [the larger task] for [who it's for]. They need [what the output enables]. With that in mind: [request].

**Khả năng đọc hiểu trong các phiên agentic dài.** Sâu trong các hội thoại kéo dài (nhiều tool call, working context lớn) Claude Fable 5 có thể tạo ra văn bản mà người dùng thấy khó theo dõi — ký hiệu tắt kiểu chuỗi mũi tên dày đặc, chi tiết mức triển khai, tham chiếu tới thinking mà người dùng chưa từng thấy. Một phần bổ sung về phong cách giao tiếp giảm thiểu mạnh điều này; hãy điều chỉnh:

> Terse shorthand is fine between tool calls (that's you thinking out loud, and brevity there is good). Your final summary is different: it's for a reader who didn't see any of that. If you've been working for a while without the user watching - overnight, across many tool calls, since they last spoke - your final message is their first look at any of it. Write it as a re-grounding, not a continuation of your working thread: the outcome first, then the one or two things you need from them, each explained as if new. The vocabulary you built up while working is yours, not theirs; leave it behind unless you re-introduce it. When you write the summary at the end, drop the working shorthand. Write complete sentences. Spell out terms instead of abbreviating them. Don't use arrow chains, hyphen-stacked compounds, or labels you made up earlier — the reader doesn't have the context to decode them. When you mention files, commits, flags, or other identifiers, give each one its own plain-language clause saying what it is or what changed — never pack several into one parenthesized run or slash-separated list. Open with the outcome: one sentence on what happened or what you found. Then the supporting detail. If you have to choose between short and clear, choose clear.

### Khuyến nghị cho agent chạy dài

- **Yêu cầu tự-kiểm-chứng một cách tường minh.** Với các bản build chạy dài, hãy chỉ dẫn nó thiết lập và chạy harness kiểm tra của riêng nó theo một nhịp độ ("Establish a method for checking your own work as you build; run it every [interval], verifying against the specification with sub-agents"). Các sub-agent verifier với context tươi mới riêng biệt thường vượt trội hơn tự-phê-bình.
- **Giảm bớt tính chỉ định của các prompt đã di chuyển.** Các prompt và skill được viết cho các model trước thường quá chỉ định (prescriptive) đối với Claude Fable 5 và *làm giảm* chất lượng output. Sau khi di chuyển, hãy A/B workload với rào chắn từng-bước-một cũ đã được gỡ bỏ — ưu tiên nêu mục tiêu và ràng buộc hơn là liệt kê các bước. Claude Fable 5 cũng giỏi trong việc cập nhật skill ngay lúc chạy dựa trên những gì nó học được giữa tác vụ — hãy để nó làm vậy.
- **Bắt đầu từ đỉnh của dải độ khó của bạn.** Các đội có kết quả early-access tốt nhất đã đưa cho nó những bài toán khó nhất chưa được giải quyết trước tiên — để nó tự xác định phạm vi bài toán, đặt câu hỏi, rồi thực thi.
- **Thêm một tool `send_to_user` để giao nội dung nguyên văn giữa tác vụ.** Khi một agent bất đồng bộ phải giao thứ gì đó mà người dùng thấy *chính xác như được viết* giữa lượt chạy (một sản phẩm bàn giao, một cập nhật tiến trình với các con số cụ thể, một câu trả lời trực tiếp), hãy cho nó một tool phía client mà bạn render input của nó trực tiếp trong UI — input của tool không bao giờ bị tóm tắt, nên nội dung đến nguyên vẹn. Trả về một xác nhận đơn giản làm kết quả tool:

```json
{
  "name": "send_to_user",
  "description": "Display a message directly to the user. Use this for progress updates, partial results, or content the user must see exactly as written before the task finishes.",
  "input_schema": {
    "type": "object",
    "properties": {
      "message": { "type": "string", "description": "The content to display to the user." }
    },
    "required": ["message"]
  }
}
```

Với các agent chỉ tường thuật tiến trình thường lệ, việc tường thuật tiến trình mặc định của model thường đã đủ mà không cần tool này.

### Claude Fable 5 Migration Checklist (Checklist di chuyển Claude Fable 5)

- [ ] **[BLOCKS]** Cập nhật chuỗi `model=` thành `claude-fable-5` (`claude-mythos-5` cho người di chuyển từ Mythos Preview trong Project Glasswing)
- [ ] **[BLOCKS]** Gỡ bỏ `thinking: {type: "disabled"}` (gây lỗi trên Claude Fable 5)
- [ ] **[BLOCKS]** Thay assistant prefill bằng structured output hoặc các chỉ dẫn trong system prompt
- [ ] **[BLOCKS]** Xác nhận tổ chức đáp ứng yêu cầu lưu trữ dữ liệu 30 ngày (các tổ chức ZDR gặp `400 invalid_request_error` trên mọi request)
- [ ] **[BLOCKS]** Gỡ bỏ mọi cấu hình `thinking` khác (`{type: "enabled", budget_tokens: N}` trả về lỗi 400, giống như trên Opus 4.7/4.8); kiểm soát độ sâu bằng `output_config.effort` thay thế
- [ ] **[BLOCKS]** Nếu nội dung thinking được hiển thị cho người dùng hoặc lưu trong log: thêm `thinking: {type: "adaptive", display: "summarized"}` (mặc định là `"omitted"` — nếu không văn bản hiển thị sẽ rỗng)
- [ ] **[TUNE]** Tái xác lập baseline chi phí và độ trễ trên workload của riêng bạn — số đếm token gần như không đổi so với Opus 4.7/4.8 và Mythos Preview (cùng tokenizer); giá theo từng token khác nhau. Nếu đến từ Opus 4.6, Sonnet, Haiku, hoặc cũ hơn, số đếm token khác nhau — dùng `count_tokens` với từng model để so sánh
- [ ] **[TUNE]** Thêm xử lý `stop_reason == "refusal"` trước khi đọc `response.content` (trước-output: rỗng + không tính phí; giữa luồng: output một phần bị tính phí — hãy bỏ đi); mặc định chọn tham gia một fallback — `fallbacks` phía server (`server-side-fallback-2026-06-01`, Claude API và Claude Platform on AWS) khi có sẵn, nếu không thì middleware của SDK hoặc tín dụng fallback (`fallback-credit-2026-06-01`, body chính xác); một lần replay phía client trần trụi (lịch sử nguyên trạng; các model khác bỏ các block thinking của Fable) là mức sàn, không phải khuyến nghị
- [ ] **[TUNE]** Nếu bạn hiển thị văn bản thinking cho người dùng, hãy lên kế hoạch cho thay đổi về output thinking — chuỗi suy luận thô không bao giờ được trả về; hãy render bản tóm tắt `display: "summarized"` (theo mục [BLOCKS] ở trên); truyền các block trở lại nguyên vẹn trên cùng model; các model khác loại chúng khỏi prompt (không tính phí)
- [ ] **[TUNE]** Lên kế hoạch cho các lượt chạy dài nhiều phút: timeout, streaming, kiểm tra bất đồng bộ, UX tiến trình (xem Thay đổi hành vi ở trên)
- [ ] **[TUNE]** Chạy một sweep effort bao gồm low/medium cho các workload thường lệ; thêm chỉ dẫn không-dọn-dẹp nếu effort cao hơn tạo ra các refactor không được yêu cầu
- [ ] **[TUNE]** A/B với rào chắn của model trước đã được gỡ bỏ — các prompt/skill quá chỉ định làm giảm chất lượng output của Claude Fable 5

---

## Xác minh việc di chuyển

Sau khi cập nhật, hãy kiểm tra nhanh xem model mới có thực sự đang được sử dụng không. Thay `YOUR_TARGET_MODEL` bằng chuỗi model bạn đã di chuyển tới (ví dụ: `claude-fable-5`, `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-5`, `claude-sonnet-4-6`, `claude-haiku-4-5`) và giữ tiền tố assertion đồng bộ:

```python
YOUR_TARGET_MODEL = "claude-opus-4-8"  # hoặc "claude-opus-4-7", "claude-sonnet-5", "claude-sonnet-4-6", "claude-haiku-4-5"
response = client.messages.create(model=YOUR_TARGET_MODEL, max_tokens=64, messages=[...])
assert response.model.startswith(YOUR_TARGET_MODEL), response.model
```

Với các thay đổi về khoảng dư rate-limit, giá cả, hay chênh lệch năng lực (vision, structured output, hỗ trợ effort), hãy truy vấn Models API:

```python
m = client.models.retrieve(YOUR_TARGET_MODEL)
m.max_input_tokens, m.max_tokens
m.capabilities["effort"]["max"]["supported"]
```

Xem `shared/models.md` để có mẫu hình tra cứu năng lực đầy đủ.
