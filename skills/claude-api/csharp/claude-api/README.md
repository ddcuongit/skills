# Claude API — C#

> **Note:** The C# SDK is the official Anthropic SDK for C#. Tool use is supported via the Messages API with a beta `BetaToolRunner` for automatic tool execution loops. The SDK also supports Microsoft.Extensions.AI IChatClient integration with function invocation and Managed Agents (beta).

## Namespace Reference

Types are organized by namespace. If a type you need isn't shown in an example below, locate it via this table first — don't block on fetching SDK source over the network.

| `using` | Contains |
|---|---|
| `Anthropic` | `AnthropicClient`, top-level options |
| `Anthropic.Models.Messages` | non-beta request/response types — `MessageCreateParams`, `Model`, `Role`, `ContentBlock`, `TextBlock`, `ToolUseBlock`, `ToolResultBlockParam`, `Tool*` (tool definition classes) |
| `Anthropic.Models.Beta.Messages` | beta-endpoint equivalents — `MessageCreateParams`, `BetaMessage`, `BetaTool*`, `Speed`, `BetaRequestMcpServerUrlDefinition`, context-editing/compaction configs |
| `Anthropic.Models.Beta` | shared beta constants |
| `Anthropic.Models.Beta.Files` | Files API types |
| `Anthropic.Models.Messages.Batches` | Batch API types |
| `Anthropic.Helpers.Beta` | `BetaToolRunner`, beta helper utilities |
| `Anthropic.Exceptions` | `AnthropicApiException`, `AnthropicRateLimitException`, `Anthropic5xxException`, etc. — see `shared/error-codes.md` |
| `Anthropic.Bedrock` / `Anthropic.Vertex` / `Anthropic.Foundry` / `Anthropic.Aws` | platform clients (separate NuGet packages): `AnthropicBedrockMantleClient`, `AnthropicFoundryClient`, `AnthropicAwsClient` |

`client.Messages.*` uses non-beta types; `client.Beta.Messages.*` uses the `Anthropic.Models.Beta.Messages` types. Both namespaces define a `MessageCreateParams` — pick the one matching the client path you call.

### Key types per feature

Write from this table instead of reflecting the SDK assembly. Endpoint column tells you whether to use `client.Messages.*` or `client.Beta.Messages.*`.

| Feature | Endpoint | Key C# types (namespace per table above) |
|---|---|---|
| User profiles | beta | `client.Beta.UserProfiles.Create(...)` / `.Retrieve(id)` / `.List()`. Pass the returned profile id on the beta messages call. Requires a beta header — check the SDK's beta-headers reference for the current flag. |
| Agent Skills | beta | `BetaContainerParams` (with `Skills = [new BetaSkillParams { ... }]`), `BetaCodeExecutionTool20250825`. `Betas = ["code-execution-2025-08-25", "skills-2025-10-02"]`. Download the output via `client.Beta.Files.Download(fileId)`. |
| Advisor tool | beta | `BetaAdvisorTool20260301` — may not be in all SDK releases yet |
| Cache diagnostics | beta | `Diagnostics = new() { PreviousMessageID = … }`, `BetaCacheControlEphemeral`, `BetaContentBlockParam` |
| Context editing | beta | `ContextManagement = new BetaContextManagementConfig { Edits = [new BetaClearToolUses20250919Edit()] }`. `Betas = ["context-management-2025-06-27"]` (not `compact-2026-01-12` — that's for `BetaCompact20260112Edit`). |
| Memory tool | non-beta | `Tools = [new ToolUnion(new MemoryTool20250818())]` |
| Programmatic tool calling | non-beta | `CodeExecutionTool20260120`, `ToolResultBlockParam`, `ContentBlockParam` |
| Task budgets | beta | `BetaOutputConfig` with `TaskBudget = new BetaTokenTaskBudget { ... }` |
| Tool search | non-beta | `new ToolUnion(new ToolSearchToolRegex20251119 { Type = ToolSearchToolRegex20251119Type.ToolSearchToolRegex20251119 })` — `Type` must be set explicitly. |
| Web search | non-beta | `new ToolUnion(new WebSearchTool20260209())` — the latest variant with dynamic filtering (Opus 4.8/4.7/4.6 + Sonnet 4.6). For older models or Vertex, use `WebSearchTool20250305()` |

### Discovering type and member names

If a type or member you need isn't in the tables above, `strings ~/.nuget/packages/anthropic/*/lib/*/Anthropic.dll | grep -i <term>` is fast and sufficient for locating class and property names. **Do not escalate to a `dotnet run` reflection probe** to dump members precisely — the first compile is slow enough to be backgrounded in many environments, trapping you in a polling loop. Instead, write `Program.cs` using the names `strings | grep` found; if a member name is wrong the compiler error (`error CS1061: 'X' does not contain a definition for 'Y'`) points at it in a few seconds, faster than any reflection probe.

Note that `strings` will not surface wire-format snake_case field names (`output_tokens`, `stop_reason`) — those are stored in the DLL differently. **C# properties are the PascalCase equivalent of the wire field** (`response.Usage.OutputTokens`, `response.StopReason`). If you know the wire field name from the docs, write the PascalCase property and compile; do not probe for the snake_case string.

### Minimal working skeleton

**Write a plain `Program.cs` body** — `using` statements followed by top-level statements, as below. Do **not** add a `#!/usr/bin/env dotnet` shebang or `#:package Anthropic@*` directive: those are .NET file-based-app syntax and fail with `CS1024: Preprocessor directive expected` when the file is compiled via an existing `.csproj`. The standard project setup (per the [C# quickstart](https://docs.claude.com/en/docs/get-started): `dotnet new console` → `dotnet add package Anthropic` → edit `Program.cs` → `dotnet run`) provides the `.csproj` and package reference.

Start from this — it compiles as-is. Fill in the feature-specific fields; do not spend turns running reflection or XML-doc inspection to discover type names first.

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;       // or Anthropic.Models.Beta.Messages for beta endpoints

AnthropicClient client = new();

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 1024,
    Messages = [ new() { Role = Role.User, Content = "Hello, Claude" } ],
});

Console.WriteLine(message);
```

For beta features (anything behind an `anthropic-beta` header), use the beta client path and namespace — same overall shape:

```csharp
using System;
using Anthropic;
using Anthropic.Models.Beta.Messages;

AnthropicClient client = new();

var response = await client.Beta.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-4-8",
    MaxTokens = 4096,
    Betas = ["<beta-flag>"],
    Messages = [ new() { Role = Role.User, Content = "…" } ],
    // Tools = new BetaToolUnion[] { new BetaSomeTool { … } },   // for tool features
});

Console.WriteLine(response);
```

If a type name the feature needs isn't in this file, write it following the naming pattern in the Namespace Reference above and fix from compiler output — producing a `Program.cs` and iterating beats researching.

### Common C# compile errors

- **CS8803 (top-level statements must precede type declarations):** put any `record`/`class`/`struct` definitions **after** the last top-level statement, at the end of the file. A record defined above `var client = new AnthropicClient()` will not compile.
- **`await foreach` on a `Task<…Page>`:** `client.Models.List()` returns a `Task<ModelListPage>`, which is not directly async-enumerable. Await it first, then iterate: `var page = await client.Models.List(); foreach (var m in page.Items) {…}`. For auto-pagination, check whether the page type exposes `AutoPagingEachAsync()` or similar before reaching for `await foreach`.

## Installation

```bash
dotnet add package Anthropic
```

## Client Initialization

```csharp
using Anthropic;

// Default (uses ANTHROPIC_API_KEY env var)
AnthropicClient client = new();

// Explicit API key (use environment variables — never hardcode keys)
AnthropicClient client = new() {
    ApiKey = Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY")
};
```

---

## Basic Message Request

```csharp
using Anthropic.Models.Messages;

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 16000,
    Messages = [new() { Role = Role.User, Content = "What is the capital of France?" }]
};
var response = await client.Messages.Create(parameters);

// ContentBlock is a union wrapper. .Value unwraps to the variant object,
// then OfType<T> filters to the type you want. Or use the TryPick* idiom
// shown in the Thinking section below.
foreach (var text in response.Content.Select(b => b.Value).OfType<TextBlock>())
{
    Console.WriteLine(text.Text);
}
```

---

## Thinking

**Adaptive thinking is the recommended mode for Claude 4.6+ models.** Claude decides dynamically when and how much to think.

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6:** Use adaptive thinking (below). `new ThinkingConfigEnabled { BudgetTokens = N }` is removed on Fable 5, Opus 4.8, and 4.7 (400 if sent); deprecated on Opus 4.6 and Sonnet 4.6.
> **Older models:** Use `new ThinkingConfigEnabled { BudgetTokens = N }` (budget must be < `MaxTokens`, min 1024).

```csharp
using Anthropic.Models.Messages;

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 16000,
    // ThinkingConfigParam? implicitly converts from the concrete variant classes —
    // no wrapper needed.
    // display opt-in: default is omitted (empty thinking text) on Fable 5 / Mythos 5 / Opus 4.8 / 4.7
    Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
    Messages =
    [
        new() { Role = Role.User, Content = "Solve: 27 * 453" },
    ],
});

// ThinkingBlock(s) precede TextBlock in Content. TryPick* narrows the union.
foreach (var block in response.Content)
{
    if (block.TryPickThinking(out ThinkingBlock? t))
    {
        Console.WriteLine($"[thinking] {t.Thinking}");
    }
    else if (block.TryPickText(out TextBlock? text))
    {
        Console.WriteLine(text.Text);
    }
}
```

Alternative to `TryPick*`: `.Select(b => b.Value).OfType<ThinkingBlock>()` (same LINQ pattern as the Basic Message example).

---

## Context Editing / Compaction (Beta)

**Beta-namespace prefix is inconsistent** (source-verified against `src/Anthropic/Models/Beta/Messages/*.cs` @ 12.9.0). No prefix: `MessageCreateParams`, `MessageCountTokensParams`, `Role`, `Speed`. **Everything else has the `Beta` prefix**: `BetaMessageParam`, `BetaMessage`, `BetaContentBlock`, `BetaToolUseBlock`, all block param types. The unprefixed `Role` WILL collide with `Anthropic.Models.Messages.Role` if you import both namespaces (CS0104). Safest: import only Beta; if mixing, alias the beta `Role`:

```csharp
using Anthropic.Models.Beta.Messages;
using NonBeta = Anthropic.Models.Messages;  // only if you also need non-beta types
// Now: MessageCreateParams, BetaMessageParam, Role (beta's), NonBeta.Role (if needed)
```


`BetaMessage.Content` is `IReadOnlyList<BetaContentBlock>` — a 15-variant discriminated union. Narrow with `TryPick*`. **Response `BetaContentBlock` is NOT assignable to param `BetaContentBlockParam`** — there's no `.ToParam()` in C#. Round-trip by converting each block:

```csharp
using Anthropic.Models.Beta.Messages;

var betaParams = new MessageCreateParams   // no Beta prefix — see unprefixed list above
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 16000,
    Betas = ["compact-2026-01-12"],
    ContextManagement = new BetaContextManagementConfig
    {
        Edits = [new BetaCompact20260112Edit()],
    },
    Messages = messages,
};
BetaMessage resp = await client.Beta.Messages.Create(betaParams);

foreach (BetaContentBlock block in resp.Content)
{
    if (block.TryPickCompaction(out BetaCompactionBlock? compaction))
    {
        // Content is nullable — compaction can fail server-side
        Console.WriteLine($"compaction summary: {compaction.Content}");
    }
}

// Context-edit metadata lives on a separate nullable field
if (resp.ContextManagement is { } ctx)
{
    foreach (var edit in ctx.AppliedEdits)
        Console.WriteLine($"cleared {edit.ClearedInputTokens} tokens");
}

// ROUND-TRIP: BetaMessageParam.Content is BetaMessageParamContent (a string|list
// union). It implicit-converts from List<BetaContentBlockParam>, NOT from the
// response's IReadOnlyList<BetaContentBlock>. Convert each block:
List<BetaContentBlockParam> paramBlocks = [];
foreach (var b in resp.Content)
{
    if (b.TryPickText(out var t)) paramBlocks.Add(new BetaTextBlockParam { Text = t.Text });
    else if (b.TryPickCompaction(out var c)) paramBlocks.Add(new BetaCompactionBlockParam { Content = c.Content });
    // ... other variants as needed
}
messages.Add(new BetaMessageParam { Role = Role.Assistant, Content = paramBlocks });
```

All 15 `BetaContentBlock.TryPick*` variants: `Text`, `Thinking`, `RedactedThinking`, `ToolUse`, `ServerToolUse`, `WebSearchToolResult`, `WebFetchToolResult`, `CodeExecutionToolResult`, `BashCodeExecutionToolResult`, `TextEditorCodeExecutionToolResult`, `ToolSearchToolResult`, `McpToolUse`, `McpToolResult`, `ContainerUpload`, `Compaction`.

**`BetaToolUseBlock.Input` is `IReadOnlyDictionary<string, JsonElement>`** — index by key then call the `JsonElement` extractor:

```csharp
if (block.TryPickToolUse(out BetaToolUseBlock? tu))
{
    int a = tu.Input["a"].GetInt32();
    string s = tu.Input["name"].GetString()!;
}
```

---

## Effort Parameter

Effort is nested under `OutputConfig`, NOT a top-level property. `ApiEnum<string, Effort>` has an implicit conversion from the enum, so assign `Effort.High` directly.

```csharp
OutputConfig = new OutputConfig { Effort = Effort.High },
```

Values: `Effort.Low`, `Effort.Medium`, `Effort.High`, `Effort.Max`. Combine with `Thinking = new ThinkingConfigAdaptive()` for cost-quality control.

---

## Prompt Caching

`System` takes `MessageCreateParamsSystem?` — a union of `string` or `List<TextBlockParam>`. There is no `SystemTextBlockParam`; use plain `TextBlockParam`. The implicit conversion needs the concrete `List<TextBlockParam>` type (array literals won't convert). For placement patterns and the silent-invalidator audit checklist, see `shared/prompt-caching.md`.

```csharp
System = new List<TextBlockParam> {
    new() {
        Text = longSystemPrompt,
        CacheControl = new CacheControlEphemeral(),  // auto-sets Type = "ephemeral"
    },
},
```

Optional `Ttl` on `CacheControlEphemeral`: `new() { Ttl = Ttl.Ttl1h }` or `Ttl.Ttl5m`. `CacheControl` also exists on `Tool.CacheControl` and top-level `MessageCreateParams.CacheControl`.

Verify hits via `response.Usage.CacheCreationInputTokens` / `response.Usage.CacheReadInputTokens`.

---

## Token Counting

```csharp
MessageTokensCount result = await client.Messages.CountTokens(new MessageCountTokensParams {
    Model = Model.ClaudeOpus4_8,
    Messages = [new() { Role = Role.User, Content = "Hello" }],
});
long tokens = result.InputTokens;
```

`MessageCountTokensParams.Tools` uses a different union type (`MessageCountTokensTool`) than `MessageCreateParams.Tools` (`ToolUnion`) — if you're passing tools, the compiler will tell you when it matters.

---

## PDF / Document Input

`DocumentBlockParam` takes a `DocumentBlockParamSource` union: `Base64PdfSource` / `UrlPdfSource` / `PlainTextSource` / `ContentBlockSource`. `Base64PdfSource` auto-sets `MediaType = "application/pdf"` and `Type = "base64"`.

```csharp
new MessageParam {
    Role = Role.User,
    Content = new List<ContentBlockParam> {
        new DocumentBlockParam { Source = new Base64PdfSource { Data = base64String } },
        new TextBlockParam { Text = "Summarize this PDF" },
    },
}
```

---

## Fast Mode (Beta)

```csharp
var response = await client.Beta.Messages.Create(new MessageCreateParams {
    Model = "claude-opus-4-8", MaxTokens = 4096,
    Speed = Speed.Fast,
    Betas = ["fast-mode-2026-02-01"],
    Messages = [...],
});
```

## Models API

```csharp
var page = await client.Models.List();
foreach (var m in page.Items) { Console.WriteLine(m.ID); }
var one = await client.Models.Retrieve("claude-opus-4-8");
```

## Long Output (128k) + Prefill

Set `MaxTokens = 128000` on `client.Messages` and use the streaming path (see `streaming.md`). On Claude 4+ models, 128k output is native — no `output-128k-*` beta header or beta namespace is needed.

**Prefilling the assistant message** (putting a trailing `Role.Assistant` message in the input) is **not supported** on Claude Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, and Sonnet 4.6 — requests return a 400. Use `OutputConfig.Format` (structured outputs) instead.

## Stop Details

When `StopReason` is `"refusal"`, the response includes structured `StopDetails`:

```csharp
if (response.StopReason == "refusal" && response.StopDetails is { } details)
{
    Console.WriteLine($"Category: {details.Category}");
    Console.WriteLine($"Explanation: {details.Explanation}");
}
```

**Refusal fallbacks (Claude Fable 5) — opt in by default.** Fallbacks are opt-in: without them a refused request simply stops. In `claude-fable-5` code, include `Fallbacks = [new(Model.ClaudeOpus4_8)]` plus the `AnthropicBeta.ServerSideFallback2026_06_01` beta on the beta messages call by default — a policy decline is re-served by the fallback model inside the same call. Not available on Amazon Bedrock, Vertex AI, or Microsoft Foundry — use the client-side handler there: `new AnthropicClient { Handlers = [new BetaRefusalFallbackHandler { Fallbacks = [new(Model.ClaudeOpus4_8)] }] }` (namespace `Anthropic.Helpers`), with per-conversation state via `BetaFallbackState.Create()` scoped with `using (fallbackState.Use()) { ... }`. Full semantics (billing, sticky routing, streaming) and a runnable example: `shared/model-migration.md` → Migrating to Claude Fable 5 → `refusal` stop reason, and the C# SDK repo's `examples/` (WebFetch via `shared/live-sources.md`).

---

## Managed Agents (Beta)

The C# SDK supports Managed Agents via `client.Beta.Agents`, `client.Beta.Sessions`, `client.Beta.Environments`, and related namespaces. See `shared/managed-agents-overview.md` for the architecture and `curl/managed-agents.md` for the wire-level reference.

---

## Bản dịch tiếng Việt

# Claude API — C#

> **Lưu ý:** SDK C# là SDK chính thức của Anthropic dành cho C#. Tool use được hỗ trợ thông qua Messages API cùng với `BetaToolRunner` (beta) để tự động thực thi vòng lặp tool. SDK cũng hỗ trợ tích hợp Microsoft.Extensions.AI IChatClient với function invocation và Managed Agents (beta).

## Tham chiếu Namespace

Các kiểu (type) được tổ chức theo namespace. Nếu một kiểu bạn cần không xuất hiện trong ví dụ bên dưới, hãy tra cứu trong bảng này trước — đừng bị kẹt lại vì phải lấy mã nguồn SDK qua mạng.

| `using` | Chứa |
|---|---|
| `Anthropic` | `AnthropicClient`, các tùy chọn cấp cao nhất |
| `Anthropic.Models.Messages` | các kiểu request/response không phải beta — `MessageCreateParams`, `Model`, `Role`, `ContentBlock`, `TextBlock`, `ToolUseBlock`, `ToolResultBlockParam`, `Tool*` (các lớp định nghĩa tool) |
| `Anthropic.Models.Beta.Messages` | các kiểu tương đương ở endpoint beta — `MessageCreateParams`, `BetaMessage`, `BetaTool*`, `Speed`, `BetaRequestMcpServerUrlDefinition`, các cấu hình context-editing/compaction |
| `Anthropic.Models.Beta` | các hằng số (constants) beta dùng chung |
| `Anthropic.Models.Beta.Files` | các kiểu của Files API |
| `Anthropic.Models.Messages.Batches` | các kiểu của Batch API |
| `Anthropic.Helpers.Beta` | `BetaToolRunner`, các tiện ích hỗ trợ beta |
| `Anthropic.Exceptions` | `AnthropicApiException`, `AnthropicRateLimitException`, `Anthropic5xxException`, v.v. — xem `shared/error-codes.md` |
| `Anthropic.Bedrock` / `Anthropic.Vertex` / `Anthropic.Foundry` / `Anthropic.Aws` | các client theo nền tảng (gói NuGet riêng): `AnthropicBedrockMantleClient`, `AnthropicFoundryClient`, `AnthropicAwsClient` |

`client.Messages.*` dùng các kiểu không phải beta; `client.Beta.Messages.*` dùng các kiểu trong `Anthropic.Models.Beta.Messages`. Cả hai namespace đều định nghĩa `MessageCreateParams` — hãy chọn đúng kiểu tương ứng với đường dẫn client bạn gọi.

### Các kiểu chính theo từng tính năng

Hãy viết code dựa theo bảng này thay vì reflect trực tiếp assembly của SDK. Cột Endpoint cho biết bạn nên dùng `client.Messages.*` hay `client.Beta.Messages.*`.

| Tính năng | Endpoint | Các kiểu C# chính (namespace theo bảng trên) |
|---|---|---|
| User profiles | beta | `client.Beta.UserProfiles.Create(...)` / `.Retrieve(id)` / `.List()`. Truyền id của profile trả về vào lệnh gọi beta messages. Cần một beta header — kiểm tra tài liệu tham chiếu beta-headers của SDK để biết cờ hiện hành. |
| Agent Skills | beta | `BetaContainerParams` (với `Skills = [new BetaSkillParams { ... }]`), `BetaCodeExecutionTool20250825`. `Betas = ["code-execution-2025-08-25", "skills-2025-10-02"]`. Tải output về bằng `client.Beta.Files.Download(fileId)`. |
| Advisor tool | beta | `BetaAdvisorTool20260301` — có thể chưa có trong tất cả các bản phát hành SDK |
| Cache diagnostics | beta | `Diagnostics = new() { PreviousMessageID = … }`, `BetaCacheControlEphemeral`, `BetaContentBlockParam` |
| Context editing | beta | `ContextManagement = new BetaContextManagementConfig { Edits = [new BetaClearToolUses20250919Edit()] }`. `Betas = ["context-management-2025-06-27"]` (không phải `compact-2026-01-12` — cái đó dùng cho `BetaCompact20260112Edit`). |
| Memory tool | không beta | `Tools = [new ToolUnion(new MemoryTool20250818())]` |
| Programmatic tool calling | không beta | `CodeExecutionTool20260120`, `ToolResultBlockParam`, `ContentBlockParam` |
| Task budgets | beta | `BetaOutputConfig` với `TaskBudget = new BetaTokenTaskBudget { ... }` |
| Tool search | không beta | `new ToolUnion(new ToolSearchToolRegex20251119 { Type = ToolSearchToolRegex20251119Type.ToolSearchToolRegex20251119 })` — phải thiết lập `Type` một cách tường minh. |
| Web search | không beta | `new ToolUnion(new WebSearchTool20260209())` — biến thể mới nhất có dynamic filtering (Opus 4.8/4.7/4.6 + Sonnet 4.6). Với các model cũ hơn hoặc Vertex, dùng `WebSearchTool20250305()` |

### Khám phá tên kiểu và tên thành viên

Nếu một kiểu hoặc thành viên bạn cần không có trong các bảng trên, lệnh `strings ~/.nuget/packages/anthropic/*/lib/*/Anthropic.dll | grep -i <term>` là cách nhanh và đủ dùng để tìm tên class và tên property. **Đừng leo thang lên việc dùng `dotnet run` để reflection probe** nhằm liệt kê chính xác các thành viên — lần compile đầu tiên đủ chậm để bị đẩy vào chạy nền (background) ở nhiều môi trường, khiến bạn bị kẹt trong vòng lặp polling. Thay vào đó, hãy viết `Program.cs` sử dụng các tên mà `strings | grep` đã tìm được; nếu tên thành viên sai, lỗi compiler (`error CS1061: 'X' does not contain a definition for 'Y'`) sẽ chỉ ra điều đó chỉ trong vài giây, nhanh hơn bất kỳ reflection probe nào.

Lưu ý rằng `strings` sẽ không hiển thị các tên trường snake_case theo định dạng wire (`output_tokens`, `stop_reason`) — chúng được lưu trữ trong DLL theo cách khác. **Property C# là dạng PascalCase tương ứng với trường wire** (`response.Usage.OutputTokens`, `response.StopReason`). Nếu bạn biết tên trường wire từ tài liệu, hãy viết property dạng PascalCase và compile; đừng dò tìm chuỗi snake_case.

### Khung sườn (skeleton) tối thiểu để chạy được

**Viết phần thân của `Program.cs` dạng thuần** — các câu lệnh `using` theo sau bởi các câu lệnh top-level, như bên dưới. **Không** thêm shebang `#!/usr/bin/env dotnet` hay chỉ thị `#:package Anthropic@*`: đó là cú pháp .NET file-based-app và sẽ lỗi với `CS1024: Preprocessor directive expected` khi file được compile qua một `.csproj` có sẵn. Cách thiết lập project chuẩn (theo [C# quickstart](https://docs.claude.com/en/docs/get-started): `dotnet new console` → `dotnet add package Anthropic` → chỉnh sửa `Program.cs` → `dotnet run`) sẽ cung cấp `.csproj` và tham chiếu package.

Bắt đầu từ đoạn code này — nó compile được ngay. Điền vào các trường đặc thù cho tính năng; đừng tốn lượt để chạy reflection hay kiểm tra XML-doc nhằm tìm tên kiểu trước.

```csharp
using System;
using Anthropic;
using Anthropic.Models.Messages;       // hoặc Anthropic.Models.Beta.Messages cho các endpoint beta

AnthropicClient client = new();

var message = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 1024,
    Messages = [ new() { Role = Role.User, Content = "Hello, Claude" } ],
});

Console.WriteLine(message);
```

Với các tính năng beta (bất cứ thứ gì nằm sau header `anthropic-beta`), hãy dùng đường dẫn client và namespace beta — hình dạng tổng thể tương tự:

```csharp
using System;
using Anthropic;
using Anthropic.Models.Beta.Messages;

AnthropicClient client = new();

var response = await client.Beta.Messages.Create(new MessageCreateParams
{
    Model = "claude-opus-4-8",
    MaxTokens = 4096,
    Betas = ["<beta-flag>"],
    Messages = [ new() { Role = Role.User, Content = "…" } ],
    // Tools = new BetaToolUnion[] { new BetaSomeTool { … } },   // cho các tính năng tool
});

Console.WriteLine(response);
```

Nếu tên kiểu mà tính năng cần không có trong file này, hãy viết nó theo đúng khuôn mẫu đặt tên trong phần Tham chiếu Namespace ở trên rồi sửa lại dựa trên output của compiler — tạo ra một `Program.cs` và lặp lại quá trình đó hiệu quả hơn là nghiên cứu trước.

### Các lỗi compile C# thường gặp

- **CS8803 (các câu lệnh top-level phải đứng trước khai báo kiểu):** đặt bất kỳ định nghĩa `record`/`class`/`struct` nào **sau** câu lệnh top-level cuối cùng, ở cuối file. Một record được định nghĩa phía trên `var client = new AnthropicClient()` sẽ không compile được.
- **`await foreach` trên một `Task<…Page>`:** `client.Models.List()` trả về `Task<ModelListPage>`, kiểu này không thể async-enumerable trực tiếp. Hãy await nó trước, rồi mới lặp: `var page = await client.Models.List(); foreach (var m in page.Items) {…}`. Đối với tự động phân trang, hãy kiểm tra xem kiểu page có expose `AutoPagingEachAsync()` hoặc tương tự hay không trước khi dùng `await foreach`.

## Cài đặt

```bash
dotnet add package Anthropic
```

## Khởi tạo Client

```csharp
using Anthropic;

// Mặc định (dùng biến môi trường ANTHROPIC_API_KEY)
AnthropicClient client = new();

// API key tường minh (hãy dùng biến môi trường — không bao giờ hardcode key)
AnthropicClient client = new() {
    ApiKey = Environment.GetEnvironmentVariable("ANTHROPIC_API_KEY")
};
```

---

## Request Message cơ bản

```csharp
using Anthropic.Models.Messages;

var parameters = new MessageCreateParams
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 16000,
    Messages = [new() { Role = Role.User, Content = "What is the capital of France?" }]
};
var response = await client.Messages.Create(parameters);

// ContentBlock là một union wrapper. .Value giải nén ra đối tượng biến thể (variant),
// sau đó OfType<T> lọc ra kiểu bạn muốn. Hoặc dùng idiom TryPick*
// được trình bày trong phần Thinking bên dưới.
foreach (var text in response.Content.Select(b => b.Value).OfType<TextBlock>())
{
    Console.WriteLine(text.Text);
}
```

---

## Thinking

**Adaptive thinking là chế độ được khuyến nghị cho các model Claude 4.6 trở lên.** Claude sẽ tự quyết định khi nào và suy nghĩ bao nhiêu một cách linh động.

> **Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6:** Dùng adaptive thinking (bên dưới). `new ThinkingConfigEnabled { BudgetTokens = N }` đã bị loại bỏ trên Fable 5, Opus 4.8, và 4.7 (trả về lỗi 400 nếu gửi lên); đã bị deprecated trên Opus 4.6 và Sonnet 4.6.
> **Các model cũ hơn:** Dùng `new ThinkingConfigEnabled { BudgetTokens = N }` (budget phải nhỏ hơn `MaxTokens`, tối thiểu 1024).

```csharp
using Anthropic.Models.Messages;

var response = await client.Messages.Create(new MessageCreateParams
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 16000,
    // ThinkingConfigParam? tự động chuyển đổi ngầm (implicit) từ các lớp biến thể cụ thể —
    // không cần wrapper.
    // opt-in hiển thị: mặc định là bị bỏ qua (nội dung thinking rỗng) trên Fable 5 / Mythos 5 / Opus 4.8 / 4.7
    Thinking = new ThinkingConfigAdaptive { Display = Display.Summarized },
    Messages =
    [
        new() { Role = Role.User, Content = "Solve: 27 * 453" },
    ],
});

// (Các) ThinkingBlock đứng trước TextBlock trong Content. TryPick* thu hẹp union.
foreach (var block in response.Content)
{
    if (block.TryPickThinking(out ThinkingBlock? t))
    {
        Console.WriteLine($"[thinking] {t.Thinking}");
    }
    else if (block.TryPickText(out TextBlock? text))
    {
        Console.WriteLine(text.Text);
    }
}
```

Thay thế cho `TryPick*`: `.Select(b => b.Value).OfType<ThinkingBlock>()` (cùng khuôn mẫu LINQ như ví dụ Basic Message).

---

## Context Editing / Compaction (Beta)

**Tiền tố namespace beta không nhất quán** (đã kiểm chứng từ mã nguồn `src/Anthropic/Models/Beta/Messages/*.cs` @ 12.9.0). Không có tiền tố: `MessageCreateParams`, `MessageCountTokensParams`, `Role`, `Speed`. **Mọi thứ khác đều có tiền tố `Beta`**: `BetaMessageParam`, `BetaMessage`, `BetaContentBlock`, `BetaToolUseBlock`, tất cả các kiểu block param. `Role` không có tiền tố SẼ xung đột với `Anthropic.Models.Messages.Role` nếu bạn import cả hai namespace (CS0104). An toàn nhất: chỉ import Beta; nếu cần dùng chung, hãy alias `Role` của beta:

```csharp
using Anthropic.Models.Beta.Messages;
using NonBeta = Anthropic.Models.Messages;  // chỉ khi cần thêm các kiểu không phải beta
// Giờ: MessageCreateParams, BetaMessageParam, Role (của beta), NonBeta.Role (nếu cần)
```


`BetaMessage.Content` là `IReadOnlyList<BetaContentBlock>` — một discriminated union gồm 15 biến thể. Thu hẹp bằng `TryPick*`. **`BetaContentBlock` (dạng response) KHÔNG thể gán trực tiếp cho `BetaContentBlockParam` (dạng param)** — trong C# không có `.ToParam()`. Hãy round-trip bằng cách chuyển đổi từng block:

```csharp
using Anthropic.Models.Beta.Messages;

var betaParams = new MessageCreateParams   // không có tiền tố Beta — xem danh sách không tiền tố ở trên
{
    Model = Model.ClaudeOpus4_8,
    MaxTokens = 16000,
    Betas = ["compact-2026-01-12"],
    ContextManagement = new BetaContextManagementConfig
    {
        Edits = [new BetaCompact20260112Edit()],
    },
    Messages = messages,
};
BetaMessage resp = await client.Beta.Messages.Create(betaParams);

foreach (BetaContentBlock block in resp.Content)
{
    if (block.TryPickCompaction(out BetaCompactionBlock? compaction))
    {
        // Content có thể null — compaction có thể thất bại phía server
        Console.WriteLine($"compaction summary: {compaction.Content}");
    }
}

// Metadata của context-edit nằm ở một trường nullable riêng
if (resp.ContextManagement is { } ctx)
{
    foreach (var edit in ctx.AppliedEdits)
        Console.WriteLine($"cleared {edit.ClearedInputTokens} tokens");
}

// ROUND-TRIP: BetaMessageParam.Content là BetaMessageParamContent (một union
// string|list). Nó chuyển đổi ngầm từ List<BetaContentBlockParam>, KHÔNG phải từ
// IReadOnlyList<BetaContentBlock> của response. Hãy chuyển đổi từng block:
List<BetaContentBlockParam> paramBlocks = [];
foreach (var b in resp.Content)
{
    if (b.TryPickText(out var t)) paramBlocks.Add(new BetaTextBlockParam { Text = t.Text });
    else if (b.TryPickCompaction(out var c)) paramBlocks.Add(new BetaCompactionBlockParam { Content = c.Content });
    // ... các biến thể khác nếu cần
}
messages.Add(new BetaMessageParam { Role = Role.Assistant, Content = paramBlocks });
```

Toàn bộ 15 biến thể của `BetaContentBlock.TryPick*`: `Text`, `Thinking`, `RedactedThinking`, `ToolUse`, `ServerToolUse`, `WebSearchToolResult`, `WebFetchToolResult`, `CodeExecutionToolResult`, `BashCodeExecutionToolResult`, `TextEditorCodeExecutionToolResult`, `ToolSearchToolResult`, `McpToolUse`, `McpToolResult`, `ContainerUpload`, `Compaction`.

**`BetaToolUseBlock.Input` là `IReadOnlyDictionary<string, JsonElement>`** — truy cập theo key rồi gọi bộ trích xuất (extractor) của `JsonElement`:

```csharp
if (block.TryPickToolUse(out BetaToolUseBlock? tu))
{
    int a = tu.Input["a"].GetInt32();
    string s = tu.Input["name"].GetString()!;
}
```

---

## Tham số Effort

Effort nằm lồng bên trong `OutputConfig`, KHÔNG phải là property cấp cao nhất. `ApiEnum<string, Effort>` có chuyển đổi ngầm từ enum, nên có thể gán trực tiếp `Effort.High`.

```csharp
OutputConfig = new OutputConfig { Effort = Effort.High },
```

Các giá trị: `Effort.Low`, `Effort.Medium`, `Effort.High`, `Effort.Max`. Kết hợp với `Thinking = new ThinkingConfigAdaptive()` để kiểm soát cân bằng chi phí-chất lượng.

---

## Prompt Caching

`System` nhận `MessageCreateParamsSystem?` — một union giữa `string` hoặc `List<TextBlockParam>`. Không có `SystemTextBlockParam`; hãy dùng `TextBlockParam` thông thường. Chuyển đổi ngầm cần đúng kiểu cụ thể `List<TextBlockParam>` (array literal sẽ không chuyển đổi được). Về các khuôn mẫu đặt vị trí (placement) và checklist kiểm tra các yếu tố âm thầm làm mất hiệu lực cache, xem `shared/prompt-caching.md`.

```csharp
System = new List<TextBlockParam> {
    new() {
        Text = longSystemPrompt,
        CacheControl = new CacheControlEphemeral(),  // tự động đặt Type = "ephemeral"
    },
},
```

`Ttl` tùy chọn trên `CacheControlEphemeral`: `new() { Ttl = Ttl.Ttl1h }` hoặc `Ttl.Ttl5m`. `CacheControl` cũng tồn tại trên `Tool.CacheControl` và `MessageCreateParams.CacheControl` cấp cao nhất.

Kiểm tra cache hit thông qua `response.Usage.CacheCreationInputTokens` / `response.Usage.CacheReadInputTokens`.

---

## Đếm Token

```csharp
MessageTokensCount result = await client.Messages.CountTokens(new MessageCountTokensParams {
    Model = Model.ClaudeOpus4_8,
    Messages = [new() { Role = Role.User, Content = "Hello" }],
});
long tokens = result.InputTokens;
```

`MessageCountTokensParams.Tools` dùng một kiểu union khác (`MessageCountTokensTool`) so với `MessageCreateParams.Tools` (`ToolUnion`) — nếu bạn truyền tools, compiler sẽ báo cho bạn biết khi điều đó có ảnh hưởng.

---

## Đầu vào PDF / Document

`DocumentBlockParam` nhận một union `DocumentBlockParamSource`: `Base64PdfSource` / `UrlPdfSource` / `PlainTextSource` / `ContentBlockSource`. `Base64PdfSource` tự động đặt `MediaType = "application/pdf"` và `Type = "base64"`.

```csharp
new MessageParam {
    Role = Role.User,
    Content = new List<ContentBlockParam> {
        new DocumentBlockParam { Source = new Base64PdfSource { Data = base64String } },
        new TextBlockParam { Text = "Summarize this PDF" },
    },
}
```

---

## Fast Mode (Beta)

```csharp
var response = await client.Beta.Messages.Create(new MessageCreateParams {
    Model = "claude-opus-4-8", MaxTokens = 4096,
    Speed = Speed.Fast,
    Betas = ["fast-mode-2026-02-01"],
    Messages = [...],
});
```

## Models API

```csharp
var page = await client.Models.List();
foreach (var m in page.Items) { Console.WriteLine(m.ID); }
var one = await client.Models.Retrieve("claude-opus-4-8");
```

## Output dài (128k) + Prefill

Đặt `MaxTokens = 128000` trên `client.Messages` và dùng đường dẫn streaming (xem `streaming.md`). Trên các model Claude 4+, output 128k là hỗ trợ gốc (native) — không cần beta header `output-128k-*` hay namespace beta nào.

**Prefill assistant message** (đặt một message `Role.Assistant` ở cuối input) **không được hỗ trợ** trên Claude Fable 5, Opus 4.8, Opus 4.7, Opus 4.6, và Sonnet 4.6 — các request sẽ trả về lỗi 400. Hãy dùng `OutputConfig.Format` (structured outputs) thay thế.

## Stop Details

Khi `StopReason` là `"refusal"`, response sẽ bao gồm `StopDetails` có cấu trúc:

```csharp
if (response.StopReason == "refusal" && response.StopDetails is { } details)
{
    Console.WriteLine($"Category: {details.Category}");
    Console.WriteLine($"Explanation: {details.Explanation}");
}
```

**Refusal fallback (Claude Fable 5) — mặc định là opt-in.** Fallback là tính năng phải chủ động bật (opt-in): nếu không bật, một request bị từ chối sẽ chỉ đơn giản dừng lại. Trong code dùng `claude-fable-5`, hãy thêm `Fallbacks = [new(Model.ClaudeOpus4_8)]` cùng với beta `AnthropicBeta.ServerSideFallback2026_06_01` vào lệnh gọi beta messages theo mặc định — một lời từ chối do chính sách (policy decline) sẽ được model fallback phục vụ lại trong cùng một lệnh gọi. Tính năng này không khả dụng trên Amazon Bedrock, Vertex AI, hoặc Microsoft Foundry — hãy dùng handler phía client ở những nơi đó: `new AnthropicClient { Handlers = [new BetaRefusalFallbackHandler { Fallbacks = [new(Model.ClaudeOpus4_8)] }] }` (namespace `Anthropic.Helpers`), với trạng thái theo từng cuộc hội thoại qua `BetaFallbackState.Create()`, giới hạn phạm vi bằng `using (fallbackState.Use()) { ... }`. Đầy đủ ngữ nghĩa (billing, sticky routing, streaming) và một ví dụ chạy được: `shared/model-migration.md` → Migrating to Claude Fable 5 → lý do dừng `refusal`, và thư mục `examples/` trong repo SDK C# (WebFetch qua `shared/live-sources.md`).

---

## Managed Agents (Beta)

SDK C# hỗ trợ Managed Agents thông qua `client.Beta.Agents`, `client.Beta.Sessions`, `client.Beta.Environments`, và các namespace liên quan. Xem `shared/managed-agents-overview.md` để biết kiến trúc và `curl/managed-agents.md` để biết tài liệu tham chiếu ở mức wire-level.
