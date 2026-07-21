# Agent Design Patterns

This file covers decision heuristics for building agents on the Claude API: which primitives to reach for, how to design your tool surface, and how to manage context and cost over long runs. For per-tool mechanics and code examples, see `tool-use-concepts.md` and the language-specific folders.

---

## Model Parameters

| Parameter | When to use it | What to expect |
| --- | --- | --- |
| **Adaptive thinking** (`thinking: {type: "adaptive"}`) | When you want Claude to control when and how much to think. | Claude determines thinking depth per request and automatically interleaves thinking between tool calls. No token budget to tune. |
| **Effort** (`output_config: {effort: ...}`) | When adjusting the tradeoff between thoroughness and token efficiency. | Lower effort → fewer and more-consolidated tool calls, less preamble, terser confirmations. `medium` is often a favorable balance. Use `max` when correctness matters more than cost. |

See `SKILL.md` §Thinking & Effort for model support and parameter details.

---

## Designing Your Tool Surface

### Bash vs. dedicated tools

Claude doesn't know your application's security boundary, approval policy, or UX surface. Claude emits tool calls; your harness handles them. The shape of those tool calls determines what the harness can do.

A **bash tool** gives Claude broad programmatic leverage — it can perform almost any action. But it gives the harness only an opaque command string, the same shape for every action. Promoting an action to a **dedicated tool** gives the harness an action-specific hook with typed arguments it can intercept, gate, render, or audit.

**When to promote an action to a dedicated tool:**

- **Security boundary.** Actions that require gating are natural candidates. Reversibility is a useful criterion: hard-to-reverse actions (external API calls, sending messages, deleting data) can be gated behind user confirmation. A `send_email` tool is easy to gate; `bash -c "curl -X POST ..."` is not.
- **Staleness checks.** A dedicated `edit` tool can reject writes if the file changed since Claude last read it. Bash can't enforce that invariant.
- **Rendering.** Some actions benefit from custom UI. Claude Code promotes question-asking to a tool so it can render as a modal, present options, and block the agent loop until answered.
- **Scheduling.** Read-only tools like `glob` and `grep` can be marked parallel-safe. When the same actions run through bash, the harness can't tell a parallel-safe `grep` from a parallel-unsafe `git push`, so it must serialize.

**Rule of thumb:** Start with bash for breadth. Promote to dedicated tools when you need to gate, render, audit, or parallelize the action.

---

## Anthropic-Provided Tools

| Tool | Side | When to use it | What to expect |
| --- | --- | --- | --- |
| **Bash** | Client | Claude needs to execute shell commands. | Claude emits commands; your harness executes them. Reference implementation provided. |
| **Text editor** | Client | Claude needs to read or edit files. | Claude views, creates, and edits files via your implementation. Reference implementation provided. |
| **Computer use** | Client or Server | Claude needs to interact with GUIs, web apps, or visual interfaces. | Claude takes screenshots and issues mouse/keyboard commands. Can be self-hosted (you run the environment) or Anthropic-hosted. |
| **Code execution** | Server | Claude needs to run code in a sandbox you don't want to manage. | Anthropic-hosted container with built-in file and bash sub-tools. No client-side execution. |
| **Web search / fetch** | Server | Claude needs information past its training cutoff (news, current events, recent docs) or the content of a specific URL. | Claude issues a query or URL; Anthropic executes it and returns results with citations. |
| **Memory** | Client | Claude needs to save context across sessions. | Claude reads/writes a `/memories` directory. You implement the storage backend. |

**Client-side** tools are defined by Anthropic (name, schema, Claude's usage pattern) but executed by your harness. Anthropic provides reference implementations. **Server-side** tools run entirely on Anthropic infrastructure — declare them in `tools` and Claude handles the rest.

---

## Composing Tool Calls: Programmatic Tool Calling

With standard tool use, each tool call is a round trip: Claude calls the tool, the result lands in Claude's context, Claude reasons about it, then calls the next tool. Three sequential actions (read profile → look up orders → check inventory) means three round trips. Each adds latency and tokens, and most of the intermediate data is never needed again.

**Programmatic tool calling (PTC)** lets Claude compose those calls into a script instead. The script runs in the code execution container. When the script calls a tool, the container pauses, the call is executed (client-side or server-side), and the result returns to the running code — not to Claude's context. The script processes it with normal control flow (loops, filters, branches). Only the script's final output returns to Claude.

| When to use it | What to expect |
| --- | --- |
| Many sequential tool calls, or large intermediate results you want filtered before they hit the context window. | Claude writes code that invokes tools as functions. Runs in the code execution container. Token cost scales with final output, not intermediate results. |

---

## Scaling the Tool and Instruction Set

| Feature | When to use it | What to expect |
| --- | --- | --- |
| **Tool search** | Many tools available, but only a few relevant per request. Don't want all schemas in context upfront. | Claude searches the tool set and loads only relevant schemas. Tool definitions are appended, not swapped — preserves cache (see Caching below). |
| **Skills** | Task-specific instructions Claude should load only when relevant. | Each skill is a folder with a `SKILL.md`. The skill's description sits in context by default; Claude reads the full file when the task calls for it. |

Both patterns keep the fixed context small and load detail on demand.

---

## Long-Running Agents: Managing Context

| Pattern | When to use it | What to expect |
| --- | --- | --- |
| **Context editing** | Context grows stale over many turns (old tool results, completed thinking). | Tool results and thinking blocks are cleared based on configurable thresholds. Keeps the transcript lean without summarizing. |
| **Compaction** | Conversation likely to reach or exceed the context window limit. | Earlier context is summarized into a compaction block server-side. See `SKILL.md` §Compaction for the critical `response.content` handling. |
| **Memory** | State must persist across sessions (not just within one conversation). | Claude reads/writes files in a memory directory. Survives process restarts. |

**Choosing between them:** Context editing and compaction operate within a session — editing prunes stale turns, compaction summarizes when you're near the limit. Memory is for cross-session persistence. Many long-running agents use all three.

---

## Caching for Agents

**Read `prompt-caching.md` first.** It covers the prefix-match invariant, breakpoint placement, the silent-invalidator audit, and why changing tools or models mid-session breaks the cache. This section covers only the agent-specific workarounds for those constraints.

| Constraint (from `prompt-caching.md`) | Agent-specific workaround |
| --- | --- |
| Editing the system prompt mid-session invalidates the cache. | Append a `{"role": "system", ...}` message to `messages[]` instead (no beta header; on supporting models — see `prompt-caching.md` § Mid-conversation system messages). The cached prefix stays intact, and the model treats it as an operator-authority instruction rather than user text. On models that don't support it, fall back to a `<system-reminder>` text block in the user turn. |
| Switching models mid-session invalidates the cache. | Spawn a **subagent** with the cheaper model for the sub-task; keep the main loop on one model. |
| Adding/removing tools mid-session invalidates the cache. | Use **tool search** for dynamic discovery — it appends tool schemas rather than swapping them, so the existing prefix is preserved. |

For multi-turn breakpoint placement, use top-level auto-caching — see `prompt-caching.md` §Placement patterns.

---

For live documentation on any of these features, see `live-sources.md`.

---

## Bản dịch tiếng Việt

# Các mẫu thiết kế Agent (Agent Design Patterns)

File này trình bày các nguyên tắc quyết định (decision heuristics) cho việc xây dựng agent trên Claude API: nên dùng primitive nào, cách thiết kế bề mặt tool (tool surface), và cách quản lý context cũng như chi phí trong các lần chạy dài. Để biết cơ chế chi tiết theo từng tool và ví dụ code, xem `tool-use-concepts.md` và các thư mục theo từng ngôn ngữ.

---

## Các tham số của Model

| Tham số | Khi nào dùng | Điều gì sẽ xảy ra |
| --- | --- | --- |
| **Adaptive thinking** (`thinking: {type: "adaptive"}`) | Khi bạn muốn Claude tự kiểm soát thời điểm và mức độ suy nghĩ (thinking). | Claude tự xác định độ sâu suy nghĩ cho mỗi request và tự động xen kẽ (interleave) thinking giữa các lần gọi tool. Không có ngân sách token nào cần điều chỉnh. |
| **Effort** (`output_config: {effort: ...}`) | Khi điều chỉnh sự đánh đổi giữa mức độ kỹ lưỡng và hiệu quả token. | Effort thấp hơn → ít lệnh gọi tool hơn và được gộp lại nhiều hơn, ít lời mở đầu (preamble) hơn, xác nhận ngắn gọn hơn. `medium` thường là một điểm cân bằng tốt. Dùng `max` khi độ chính xác quan trọng hơn chi phí. |

Xem `SKILL.md` §Thinking & Effort để biết model nào hỗ trợ và chi tiết tham số.

---

## Thiết kế bề mặt Tool của bạn

### Bash so với các tool chuyên biệt

Claude không biết ranh giới bảo mật, chính sách phê duyệt, hay bề mặt UX của ứng dụng của bạn. Claude phát ra các lệnh gọi tool; harness của bạn xử lý chúng. Hình dạng của các lệnh gọi tool đó quyết định harness có thể làm gì.

Một **bash tool** cho Claude đòn bẩy lập trình rộng — nó có thể thực hiện gần như mọi hành động. Nhưng nó chỉ cho harness một chuỗi lệnh mờ đục (opaque), cùng một hình dạng cho mọi hành động. Nâng cấp một hành động thành một **tool chuyên biệt** cho harness một hook riêng cho hành động đó với các tham số có kiểu (typed) mà nó có thể chặn lại, gác cổng (gate), hiển thị (render), hoặc kiểm toán (audit).

**Khi nào nên nâng cấp một hành động thành tool chuyên biệt:**

- **Ranh giới bảo mật.** Các hành động cần gác cổng là ứng viên tự nhiên. Khả năng đảo ngược (reversibility) là một tiêu chí hữu ích: các hành động khó đảo ngược (gọi API bên ngoài, gửi tin nhắn, xóa dữ liệu) có thể được gác cổng bằng xác nhận của người dùng. Một tool `send_email` dễ gác cổng; `bash -c "curl -X POST ..."` thì không.
- **Kiểm tra tính cũ (staleness checks).** Một tool `edit` chuyên biệt có thể từ chối ghi nếu file đã thay đổi kể từ lần Claude đọc gần nhất. Bash không thể thực thi ràng buộc đó.
- **Hiển thị (Rendering).** Một số hành động được lợi từ UI tùy chỉnh. Claude Code nâng cấp việc đặt câu hỏi thành một tool để nó có thể hiển thị dưới dạng modal, trình bày các lựa chọn, và chặn vòng lặp agent cho đến khi được trả lời.
- **Lập lịch (Scheduling).** Các tool chỉ đọc như `glob` và `grep` có thể được đánh dấu là an toàn để chạy song song (parallel-safe). Khi cùng những hành động đó chạy qua bash, harness không thể phân biệt một `grep` an toàn song song với một `git push` không an toàn song song, nên nó phải chạy tuần tự.

**Quy tắc chung:** Bắt đầu với bash để có độ bao phủ rộng. Nâng cấp lên các tool chuyên biệt khi bạn cần gác cổng, hiển thị, kiểm toán, hoặc song song hóa hành động.

---

## Các Tool do Anthropic cung cấp

| Tool | Phía (Side) | Khi nào dùng | Điều gì sẽ xảy ra |
| --- | --- | --- | --- |
| **Bash** | Client | Claude cần thực thi lệnh shell. | Claude phát ra lệnh; harness của bạn thực thi chúng. Có sẵn triển khai tham chiếu (reference implementation). |
| **Text editor** | Client | Claude cần đọc hoặc chỉnh sửa file. | Claude xem, tạo, và chỉnh sửa file thông qua triển khai của bạn. Có sẵn triển khai tham chiếu. |
| **Computer use** | Client hoặc Server | Claude cần tương tác với GUI, ứng dụng web, hoặc giao diện trực quan. | Claude chụp ảnh màn hình và phát ra lệnh chuột/bàn phím. Có thể tự host (bạn chạy môi trường) hoặc do Anthropic host. |
| **Code execution** | Server | Claude cần chạy code trong một sandbox mà bạn không muốn tự quản lý. | Container do Anthropic host với các sub-tool file và bash được tích hợp sẵn. Không có thực thi phía client. |
| **Web search / fetch** | Server | Claude cần thông tin sau thời điểm cắt dữ liệu huấn luyện (tin tức, sự kiện hiện tại, tài liệu gần đây) hoặc nội dung của một URL cụ thể. | Claude phát ra một truy vấn hoặc URL; Anthropic thực thi nó và trả về kết quả kèm citation. |
| **Memory** | Client | Claude cần lưu context qua các session. | Claude đọc/ghi một thư mục `/memories`. Bạn tự triển khai backend lưu trữ. |

Các tool **phía client (client-side)** được định nghĩa bởi Anthropic (tên, schema, cách Claude sử dụng) nhưng được thực thi bởi harness của bạn. Anthropic cung cấp các triển khai tham chiếu. Các tool **phía server (server-side)** chạy hoàn toàn trên hạ tầng của Anthropic — chỉ cần khai báo chúng trong `tools` và Claude sẽ xử lý phần còn lại.

---

## Kết hợp các lệnh gọi Tool: Programmatic Tool Calling

Với cách dùng tool tiêu chuẩn, mỗi lệnh gọi tool là một vòng round trip: Claude gọi tool, kết quả đi vào context của Claude, Claude suy luận về nó, rồi gọi tool tiếp theo. Ba hành động tuần tự (đọc hồ sơ → tra cứu đơn hàng → kiểm tra tồn kho) nghĩa là ba round trip. Mỗi vòng thêm độ trễ và token, và phần lớn dữ liệu trung gian không bao giờ cần dùng lại.

**Programmatic tool calling (PTC)** cho phép Claude kết hợp các lệnh gọi đó thành một script thay vì vậy. Script chạy trong container thực thi code. Khi script gọi một tool, container tạm dừng, lệnh gọi được thực thi (phía client hoặc phía server), và kết quả trả về cho code đang chạy — không phải cho context của Claude. Script xử lý nó bằng luồng điều khiển thông thường (vòng lặp, bộ lọc, nhánh rẽ). Chỉ có đầu ra cuối cùng của script được trả về cho Claude.

| Khi nào dùng | Điều gì sẽ xảy ra |
| --- | --- |
| Nhiều lệnh gọi tool tuần tự, hoặc kết quả trung gian lớn mà bạn muốn lọc trước khi chúng vào context window. | Claude viết code gọi các tool như những hàm (function). Chạy trong container thực thi code. Chi phí token tỷ lệ theo đầu ra cuối cùng, không phải theo kết quả trung gian. |

---

## Mở rộng bộ Tool và bộ Chỉ dẫn (Instruction Set)

| Tính năng | Khi nào dùng | Điều gì sẽ xảy ra |
| --- | --- | --- |
| **Tool search** | Có nhiều tool khả dụng, nhưng chỉ một vài liên quan cho mỗi request. Không muốn tất cả schema nằm sẵn trong context. | Claude tìm kiếm trong bộ tool và chỉ nạp các schema liên quan. Định nghĩa tool được thêm vào (append), không thay thế (swap) — bảo toàn cache (xem phần Caching bên dưới). |
| **Skills** | Các chỉ dẫn dành riêng cho tác vụ mà Claude chỉ nên nạp khi liên quan. | Mỗi skill là một thư mục với một `SKILL.md`. Mô tả của skill nằm sẵn trong context theo mặc định; Claude đọc toàn bộ file khi tác vụ cần đến. |

Cả hai mẫu đều giữ context cố định nhỏ gọn và nạp chi tiết theo yêu cầu.

---

## Agent chạy dài: Quản lý Context

| Mẫu (Pattern) | Khi nào dùng | Điều gì sẽ xảy ra |
| --- | --- | --- |
| **Context editing** | Context trở nên cũ qua nhiều lượt (kết quả tool cũ, thinking block đã hoàn thành). | Kết quả tool và các khối thinking được xóa dựa trên các ngưỡng có thể cấu hình. Giữ transcript gọn gàng mà không cần tóm tắt. |
| **Compaction** | Cuộc hội thoại có khả năng đạt hoặc vượt giới hạn context window. | Context trước đó được tóm tắt thành một khối compaction ở phía server. Xem `SKILL.md` §Compaction để biết cách xử lý `response.content` quan trọng. |
| **Memory** | Trạng thái phải tồn tại qua các session (không chỉ trong một cuộc hội thoại). | Claude đọc/ghi file trong một thư mục memory. Tồn tại qua cả việc khởi động lại tiến trình (process restart). |

**Lựa chọn giữa các phương án:** Context editing và compaction hoạt động trong phạm vi một session — editing cắt tỉa các lượt cũ, compaction tóm tắt khi bạn gần đạt giới hạn. Memory dành cho việc duy trì trạng thái qua các session. Nhiều agent chạy dài dùng cả ba.

---

## Caching cho Agent

**Hãy đọc `prompt-caching.md` trước.** Nó bao gồm bất biến khớp tiền tố (prefix-match invariant), vị trí đặt breakpoint, việc kiểm toán các yếu tố âm thầm làm mất hiệu lực cache (silent-invalidator audit), và lý do vì sao thay đổi tool hoặc model giữa chừng session sẽ phá vỡ cache. Phần này chỉ đề cập đến các giải pháp thay thế (workaround) đặc thù cho agent đối với các ràng buộc đó.

| Ràng buộc (từ `prompt-caching.md`) | Giải pháp đặc thù cho Agent |
| --- | --- |
| Chỉnh sửa system prompt giữa session làm mất hiệu lực cache. | Thay vào đó, thêm một message `{"role": "system", ...}` vào `messages[]` (không cần beta header, trên các model hỗ trợ — xem `prompt-caching.md` § Mid-conversation system messages). Tiền tố đã cache vẫn nguyên vẹn, và model coi đó là một chỉ dẫn có thẩm quyền từ operator thay vì văn bản của người dùng. Trên các model không hỗ trợ, dùng phương án dự phòng là một khối văn bản `<system-reminder>` trong lượt của người dùng. |
| Chuyển đổi model giữa session làm mất hiệu lực cache. | Sinh một **subagent** dùng model rẻ hơn cho tác vụ con; giữ vòng lặp chính trên một model. |
| Thêm/bớt tool giữa session làm mất hiệu lực cache. | Dùng **tool search** để khám phá động — nó thêm vào (append) schema tool thay vì thay thế (swap) chúng, nên tiền tố hiện có được bảo toàn. |

Để đặt breakpoint cho nhiều lượt, hãy dùng auto-caching cấp cao nhất — xem `prompt-caching.md` §Placement patterns.

---

Để xem tài liệu trực tuyến (live) về bất kỳ tính năng nào trong số này, xem `live-sources.md`.
