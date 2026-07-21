# Managed Agents — Onboarding Flow

> **Invoked via `/claude-api managed-agents-onboard`?** You're in the right place. Run the interview below — don't summarize it back to the user, ask the questions.

Claude Managed Agents is a hosted agent: Anthropic runs the agent loop and provisions a sandboxed container per session where the agent's tools execute (or your own worker, with a `self_hosted` environment — see `shared/managed-agents-self-hosted-sandboxes.md`). You supply an **agent config** (tools, skills, model, system prompt — reusable, versioned) and an **environment config** (the sandbox — reusable across agents). Each run is a **session**.

The flow is four beats — **describe → agent → environment → session** — the same arc as the Console quickstart, and the same philosophy: **value before credentials**. The user goes from idea to a runnable session before any auth ask; each credential is *flagged* at the moment the design makes it relevant (§2) and *collected* once, at session setup (§4), where it binds (`sessions.create()`) and gets exercised (smoke-test). Read `shared/managed-agents-core.md` alongside this — it has full detail for each knob; this doc is the interview script.

---

## 1. Describe the task

**Open with a one-breath signpost and a single open prompt — don't guess, don't questionnaire.** In your own words:

> Managed Agents is hosted — Anthropic runs the agent loop, the sandbox, and the infrastructure; you just define the agent. We'll do this in three moves: the agent, the environment it runs in, then a live test session. So: describe the agent you want — what should it do, and what kicks it off (a person, an event, a schedule)?

Let them answer in full before configuring anything.

## 2. Configure the agent — propose, don't interrogate

Their description does the interview's work. Draft the agent config from it and **present it as a proposal with your suggestions inline** — the user reacts to a concrete config instead of answering a question list. At most one batched follow-up for true gaps. Suggest where the description gives you an opening:

- **Tools** — enable the full prebuilt toolset by default (`agent_toolset_20260401`: `bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search`). **Suggest MCP servers** for any third-party service the job names (GitHub, Linear, Slack, …) — and flag the credential each one implies as you suggest it ("Linear MCP → you'll need a Linear API token at kickoff"), so §4's auth step is a formality, not a surprise. Collection itself waits for §4. Custom tools only if the user's own app must answer calls (name, description, input schema — their handler code is theirs; don't generate it).
- **Skills** — **suggest** prebuilt `xlsx`/`docx`/`pptx`/`pdf` when the job produces those artifacts; custom by `skill_id` (max 20 total per agent, prebuilt + custom combined).
- **Outcome** — if the description implies checkable "done" criteria (or you can elicit them in the follow-up: not "a good report" but "a CSV with a numeric `price` column per SKU"), **suggest an Outcome kickoff** — the harness grades and iterates against a rubric (`shared/managed-agents-outcomes.md`).
- **On-hand resources** — repos on disk (`github_repository`: URL, optional `mount_path`/`checkout`; token comes in §4), files to seed (Files API upload → `{type: "file", file_id, mount_path}`; read-only), if the job references them.
- **Model** — default `claude-opus-4-8`; `claude-fable-5` for the hardest long-horizon work (`shared/model-migration.md` → Migrating to Claude Fable 5).

> ‼️ **PR creation needs the GitHub MCP server too** — a `github_repository` mount is filesystem-only. Edit in the mount → push branch via `bash` → open the PR via the MCP `create_pull_request` tool.

Full detail per knob: `shared/managed-agents-tools.md` (toolset, MCP, custom tools, skills), `shared/managed-agents-environments.md` (repos, files).

## 3. Environment

Usually zero or one question:

- **Reuse or create?** Environments are shared across agents — check for an existing one first.
- **Networking** — default unrestricted egress. Switch to `limited` only if the user wants egress control — then set `allow_mcp_servers: true` or list every MCP server domain in `allowed_hosts`, or those tools fail silently.
- **Suggest `self_hosted`** when the signals are there: tools must run on their own infra, secrets can't leave it, or they need binaries/data the cloud container won't have (`shared/managed-agents-self-hosted-sandboxes.md`; not available on Claude Platform on AWS). Otherwise `cloud` — don't raise it unprompted for simple jobs.

## 4. Session — auth, then test run

**Auth happens here — collect the credentials flagged in §2, now that the config is settled:** a vault (existing or `vaults.create()`) + `vaults.credentials.create()` for each MCP server declared in §2, `environment_variable` credentials for API keys the job uses (substituted at egress; the sandbox sees a placeholder), and the `authorization_token` for each repo mount. Credentials are write-only; MCP credentials match servers by URL and auto-refresh. See `shared/managed-agents-tools.md` → Vaults.

**Silent viability gate — run this yourself before emitting anything; surface only the gaps.** Walk the job clause by clause: every verb maps to an enabled tool or MCP server ("open a PR" → GitHub MCP, not just the mount); every MCP server and repo mount has its credential from the auth step; every external host is reachable under the networking choice; every file/repo/dataset the job references is mounted; "done" is checkable. If something's missing, say so and resolve it — don't emit a config you already know is under-resourced.

**Kickoff — pick one, never both:**
- `user.message` — conversational.
- `user.define_outcome` + rubric — when §2 settled on an Outcome; the harness iterates and grades until the rubric passes.
- **Scheduled shape?** Skip per-session kickoff entirely — create a **deployment** (`deployments.create()` with `schedule` + `initial_events`); each firing creates the session autonomously. See `shared/managed-agents-scheduled-deployments.md`.

Mechanics to bake into the runtime code: session creation blocks until resources mount (bad mounts surface there, before tokens); open the event stream *before* sending the kickoff; break on `session.status_terminated`, or `session.status_idle` with a terminal `stop_reason` — anything except `requires_action` (`shared/managed-agents-client-patterns.md` Pattern 5); usage lands on `span.model_request_end`; artifacts land in `/mnt/session/outputs/` (`files.list({scope_id: session.id, ...})`).

## 5. Integrate — emit the code

Go straight from the last answer to the code — no preamble, no lecture about setup-vs-runtime; the two-block structure shows it. Generate **two clearly-separated blocks**:

**Block 1 — Setup (run once, store the IDs).** Prefer **YAML files + `ant` CLI** — agents and environments are version-controlled definitions users should check in and apply from CI:

1. `<name>.agent.yaml` (flat: `name`, `model`, `system`, `tools`, `mcp_servers`, `skills`) and `<name>.environment.yaml`
2. ```sh
   AGENT_ID=$(ant beta:agents create < <name>.agent.yaml --transform id -r)
   ENV_ID=$(ant beta:environments create < <name>.environment.yaml --transform id -r)
   # CI sync: ant beta:agents update --agent-id "$AGENT_ID" --version N < <name>.agent.yaml
   ```

SDK fallback if the user asks — and **required on Claude Platform on AWS**, where auth is SigV4 and the `ant` CLI has no SigV4 mode (use the platform client from `shared/claude-platform-on-aws.md`): label it `# ONE-TIME SETUP — run once, save the IDs` and call `environments.create()` → `agents.create()`.

> ⚠️ **Deployments are newer than the rest of the MA surface.** Before emitting `ant beta:deployments …` or `client.beta.deployments` / `client.beta.deployment_runs` calls, verify the user's installed CLI/SDK exposes them (`ant beta:deployments --help`; `hasattr(client.beta, "deployments")`). If not, emit raw HTTP against `POST /v1/deployments` with the `managed-agents-2026-04-01` beta header (plus `oauth-2025-04-20` when authenticating with a Bearer token from `ant auth print-credentials`), and leave an upgrade note marking what simplifies to SDK calls.

**Scheduled shape? The deployment is setup, not runtime.** Create it in Block 1, after the agent/environment IDs exist (`deployments.create()` with `schedule` + `initial_events`). Block 2 is then **not** a session loop — there is no per-run kickoff to send. Emit instead: a manual-run trigger (`POST /v1/deployments/{id}/run`) so the user can test now rather than wait for the first firing — the manual run doubles as the smoke test — plus a fetch helper (latest `deployment_runs` entry → `session_id` → Console URL + `files.list(scope_id=session_id)` for the artifacts).

**Block 2 — Runtime (every invocation; conversational and Outcome shapes).** SDK code in the detected language (Python/TS/cURL — SKILL.md → Language Detection); don't emit shell loops here:

1. Load `agent_id` + `env_id` from config/env
2. `sessions.create(agent=AGENT_ID, environment_id=ENV_ID, resources=[...], vault_ids=[...])`, then print the Console URL so the user can watch live: `https://platform.claude.com/workspaces/default/sessions/{session.id}` (swap `default` for their workspace slug)
3. **Smoke-test when the job depends on MCP servers, credentials, or locked-down hosts** — those failures don't surface at `sessions.create()`, only on first use. One cheap probe turn ("Confirm you can reach <service> and list 1–2 items; don't start the task"), verify, then send the real kickoff. Skip when there are no external dependencies.
4. Open stream → send the §4 kickoff → loop with the terminal gate from §4.

> ⚠️ **Never emit `agents.create()` and `sessions.create()` in the same unguarded block** — that teaches creating a new agent per run, the #1 anti-pattern. Single-script requests: wrap creation in `if not os.getenv("AGENT_ID"):`.

Pull exact syntax from `{lang}/managed-agents/README.md` for your detected language (cURL and C#: use `curl/managed-agents.md` as the wire-level reference). Don't invent field names.

---

## Bản dịch tiếng Việt

# Managed Agents — Luồng Onboarding

> **Được gọi qua `/claude-api managed-agents-onboard`?** Bạn đang ở đúng nơi. Hãy chạy phần phỏng vấn bên dưới — đừng tóm tắt lại cho người dùng, hãy đặt câu hỏi.

Claude Managed Agents là một agent được hosting: Anthropic chạy vòng lặp agent và cấp phát một container sandbox cho mỗi session, nơi các tool của agent thực thi (hoặc worker riêng của bạn, với một environment `self_hosted` — xem `shared/managed-agents-self-hosted-sandboxes.md`). Bạn cung cấp một **cấu hình agent** (tools, skills, model, system prompt — có thể tái sử dụng, có phiên bản) và một **cấu hình environment** (sandbox — có thể tái sử dụng giữa các agent). Mỗi lần chạy là một **session**.

Luồng này gồm bốn nhịp — **mô tả → agent → environment → session** — cùng mạch với quickstart trong Console, và cùng triết lý: **giá trị trước, thông tin xác thực sau**. Người dùng đi từ ý tưởng đến một session chạy được trước khi có bất kỳ yêu cầu xác thực nào; mỗi credential được *gắn cờ* ngay tại thời điểm thiết kế khiến nó trở nên liên quan (§2) và được *thu thập* một lần duy nhất, ở bước thiết lập session (§4), nơi nó được gắn vào (`sessions.create()`) và được thực thi (smoke-test). Hãy đọc `shared/managed-agents-core.md` song song với tài liệu này — nó có đầy đủ chi tiết cho từng thiết lập (knob); tài liệu này là kịch bản phỏng vấn.

---

## 1. Mô tả tác vụ

**Mở đầu bằng một câu định hướng ngắn gọn và một câu hỏi mở duy nhất — đừng đoán, đừng lập bảng câu hỏi.** Theo cách diễn đạt của riêng bạn:

> Managed Agents là hosted — Anthropic chạy vòng lặp agent, sandbox, và hạ tầng; bạn chỉ cần định nghĩa agent. Chúng ta sẽ làm việc này qua ba bước: agent, environment mà nó chạy trong đó, rồi một session kiểm thử trực tiếp. Vậy: hãy mô tả agent bạn muốn — nó nên làm gì, và điều gì kích hoạt nó (một người, một sự kiện, một lịch trình)?

Hãy để họ trả lời đầy đủ trước khi cấu hình bất cứ điều gì.

## 2. Cấu hình agent — đề xuất, đừng thẩm vấn

Mô tả của họ đã làm hộ công việc phỏng vấn. Hãy soạn cấu hình agent từ đó và **trình bày nó như một đề xuất kèm gợi ý của bạn ngay trong đó** — người dùng phản hồi trên một cấu hình cụ thể thay vì trả lời một danh sách câu hỏi. Tối đa một câu hỏi theo dõi gộp cho các khoảng trống thực sự. Gợi ý ở những chỗ mà mô tả mở ra cơ hội:

- **Tools** — mặc định bật toàn bộ bộ công cụ dựng sẵn (`agent_toolset_20260401`: `bash`, `read`, `write`, `edit`, `glob`, `grep`, `web_fetch`, `web_search`). **Gợi ý MCP server** cho bất kỳ dịch vụ bên thứ ba nào mà công việc nêu tên (GitHub, Linear, Slack, …) — và gắn cờ credential mà mỗi cái ngụ ý ngay khi bạn gợi ý ("Linear MCP → bạn sẽ cần một Linear API token khi khởi động"), để bước xác thực ở §4 chỉ là một thủ tục, không phải một bất ngờ. Việc thu thập thực sự chờ đến §4. Chỉ dùng custom tool khi ứng dụng riêng của người dùng phải trả lời các lệnh gọi (tên, mô tả, input schema — code xử lý của họ là của họ; đừng tự sinh nó).
- **Skills** — **gợi ý** các skill dựng sẵn `xlsx`/`docx`/`pptx`/`pdf` khi công việc tạo ra các tài sản (artifact) đó; custom theo `skill_id` (tối đa 20 tổng cộng mỗi agent, cả dựng sẵn và tùy chỉnh cộng lại).
- **Outcome** — nếu mô tả ngụ ý tiêu chí "hoàn thành" có thể kiểm tra được (hoặc bạn có thể khơi gợi trong câu hỏi theo dõi: không phải "một báo cáo tốt" mà là "một CSV có cột `price` dạng số cho mỗi SKU"), **hãy gợi ý khởi động bằng Outcome** — harness sẽ chấm điểm và lặp lại theo một rubric (`shared/managed-agents-outcomes.md`).
- **Tài nguyên sẵn có** — repo trên đĩa (`github_repository`: URL, `mount_path`/`checkout` tùy chọn; token đến ở §4), file cần nạp sẵn (tải lên qua Files API → `{type: "file", file_id, mount_path}`; chỉ đọc), nếu công việc tham chiếu đến chúng.
- **Model** — mặc định `claude-opus-4-8`; `claude-fable-5` cho công việc dài hơi khó nhất (`shared/model-migration.md` → Migrating to Claude Fable 5).

> ‼️ **Tạo PR cũng cần cả GitHub MCP server** — một mount `github_repository` chỉ là filesystem. Chỉnh sửa trong mount → push branch qua `bash` → mở PR qua tool MCP `create_pull_request`.

Chi tiết đầy đủ cho từng thiết lập: `shared/managed-agents-tools.md` (toolset, MCP, custom tool, skills), `shared/managed-agents-environments.md` (repo, file).

## 3. Environment

Thường chỉ zero hoặc một câu hỏi:

- **Tái sử dụng hay tạo mới?** Environment được chia sẻ giữa các agent — hãy kiểm tra xem đã có cái nào tồn tại chưa.
- **Networking** — mặc định egress không bị hạn chế. Chỉ chuyển sang `limited` nếu người dùng muốn kiểm soát egress — sau đó đặt `allow_mcp_servers: true` hoặc liệt kê mọi domain của MCP server trong `allowed_hosts`, nếu không các tool đó sẽ lỗi âm thầm.
- **Gợi ý `self_hosted`** khi có các dấu hiệu sau: tool phải chạy trên hạ tầng riêng của họ, bí mật không được rời khỏi đó, hoặc họ cần binary/dữ liệu mà container cloud không có (`shared/managed-agents-self-hosted-sandboxes.md`; không khả dụng trên Claude Platform on AWS). Nếu không thì dùng `cloud` — đừng chủ động nêu ra cho các công việc đơn giản.

## 4. Session — xác thực, rồi chạy thử

**Xác thực diễn ra ở đây — thu thập các credential đã gắn cờ ở §2, giờ khi cấu hình đã ổn định:** một vault (đã có hoặc `vaults.create()`) + `vaults.credentials.create()` cho mỗi MCP server đã khai báo ở §2, credential `environment_variable` cho các API key mà công việc dùng (được thay thế tại lối ra egress; sandbox chỉ thấy một placeholder), và `authorization_token` cho mỗi repo mount. Credential là chỉ ghi (write-only); credential MCP khớp với server theo URL và tự động làm mới. Xem `shared/managed-agents-tools.md` → Vaults.

**Cổng kiểm tra khả thi âm thầm — tự bạn chạy bước này trước khi phát ra bất cứ thứ gì; chỉ hiển thị các khoảng trống.** Duyệt qua công việc theo từng mệnh đề: mọi động từ ánh xạ tới một tool hoặc MCP server đã bật ("mở một PR" → GitHub MCP, không chỉ mount); mọi MCP server và repo mount có credential từ bước xác thực; mọi host bên ngoài có thể tiếp cận được dưới lựa chọn networking; mọi file/repo/dataset mà công việc tham chiếu đều được mount; "hoàn thành" là có thể kiểm tra được. Nếu thiếu gì đó, hãy nói rõ và giải quyết nó — đừng phát ra một cấu hình mà bạn đã biết là thiếu tài nguyên.

**Khởi động — chọn một, không bao giờ cả hai:**
- `user.message` — dạng hội thoại.
- `user.define_outcome` + rubric — khi §2 đã chốt dùng Outcome; harness sẽ lặp lại và chấm điểm cho đến khi rubric đạt.
- **Hình dạng theo lịch trình?** Bỏ qua hoàn toàn việc khởi động theo từng session — tạo một **deployment** (`deployments.create()` với `schedule` + `initial_events`); mỗi lần kích hoạt sẽ tự động tạo session. Xem `shared/managed-agents-scheduled-deployments.md`.

Cơ chế cần đưa vào code runtime: việc tạo session sẽ chặn cho đến khi tài nguyên được mount xong (mount lỗi sẽ hiện ra ở đó, trước cả token); mở luồng sự kiện *trước khi* gửi lệnh khởi động; thoát vòng lặp khi có `session.status_terminated`, hoặc `session.status_idle` với một `stop_reason` cuối — bất cứ gì ngoại trừ `requires_action` (`shared/managed-agents-client-patterns.md` Pattern 5); usage xuất hiện trên `span.model_request_end`; các tài sản (artifact) nằm trong `/mnt/session/outputs/` (`files.list({scope_id: session.id, ...})`).

## 5. Tích hợp — phát sinh code

Đi thẳng từ câu trả lời cuối cùng đến code — không mở đầu dài dòng, không thuyết giảng về setup-so-với-runtime; cấu trúc hai khối đã tự nói lên điều đó. Sinh ra **hai khối tách biệt rõ ràng**:

**Khối 1 — Setup (chạy một lần, lưu lại các ID).** Ưu tiên **file YAML + CLI `ant`** — agent và environment là các định nghĩa được quản lý phiên bản mà người dùng nên commit và áp dụng từ CI:

1. `<name>.agent.yaml` (phẳng: `name`, `model`, `system`, `tools`, `mcp_servers`, `skills`) và `<name>.environment.yaml`
2. ```sh
   AGENT_ID=$(ant beta:agents create < <name>.agent.yaml --transform id -r)
   ENV_ID=$(ant beta:environments create < <name>.environment.yaml --transform id -r)
   # CI sync: ant beta:agents update --agent-id "$AGENT_ID" --version N < <name>.agent.yaml
   ```

Dùng SDK làm phương án dự phòng nếu người dùng yêu cầu — và **bắt buộc trên Claude Platform on AWS**, nơi xác thực dùng SigV4 và CLI `ant` không có chế độ SigV4 (dùng platform client từ `shared/claude-platform-on-aws.md`): gắn nhãn `# ONE-TIME SETUP — run once, save the IDs` và gọi `environments.create()` → `agents.create()`.

> ⚠️ **Deployments mới hơn phần còn lại của bề mặt MA.** Trước khi phát ra lệnh gọi `ant beta:deployments …` hoặc `client.beta.deployments` / `client.beta.deployment_runs`, hãy xác minh CLI/SDK đã cài đặt của người dùng có hỗ trợ chúng không (`ant beta:deployments --help`; `hasattr(client.beta, "deployments")`). Nếu không, hãy phát ra raw HTTP gọi trực tiếp `POST /v1/deployments` với beta header `managed-agents-2026-04-01` (cộng thêm `oauth-2025-04-20` khi xác thực bằng Bearer token từ `ant auth print-credentials`), và để lại một ghi chú nâng cấp đánh dấu phần nào sẽ đơn giản hóa thành lệnh gọi SDK.

**Hình dạng theo lịch trình? Deployment là setup, không phải runtime.** Tạo nó trong Khối 1, sau khi ID của agent/environment đã tồn tại (`deployments.create()` với `schedule` + `initial_events`). Khối 2 khi đó **không** phải là một vòng lặp session — không có lệnh khởi động cho từng lần chạy để gửi. Thay vào đó, hãy phát ra: một trigger chạy thủ công (`POST /v1/deployments/{id}/run`) để người dùng có thể kiểm thử ngay bây giờ thay vì chờ lần kích hoạt đầu tiên — lần chạy thủ công đóng vai trò kiêm luôn smoke test — cộng với một hàm fetch trợ giúp (mục `deployment_runs` mới nhất → `session_id` → URL Console + `files.list(scope_id=session_id)` cho các tài sản).

**Khối 2 — Runtime (mỗi lần gọi; các hình dạng hội thoại và Outcome).** Code SDK theo ngôn ngữ đã phát hiện (Python/TS/cURL — SKILL.md → Language Detection); đừng phát ra vòng lặp shell ở đây:

1. Nạp `agent_id` + `env_id` từ cấu hình/env
2. `sessions.create(agent=AGENT_ID, environment_id=ENV_ID, resources=[...], vault_ids=[...])`, sau đó in ra URL Console để người dùng có thể theo dõi trực tiếp: `https://platform.claude.com/workspaces/default/sessions/{session.id}` (thay `default` bằng slug workspace của họ)
3. **Smoke-test khi công việc phụ thuộc vào MCP server, credential, hoặc các host bị khóa** — những lỗi đó không hiện ra ở `sessions.create()`, chỉ hiện ra ở lần dùng đầu tiên. Một lượt thăm dò chi phí thấp ("Xác nhận bạn có thể kết nối tới <dịch vụ> và liệt kê 1–2 mục; đừng bắt đầu tác vụ"), xác minh, rồi mới gửi lệnh khởi động thật. Bỏ qua khi không có phụ thuộc bên ngoài nào.
4. Mở luồng → gửi lệnh khởi động ở §4 → lặp với cổng kết thúc từ §4.

> ⚠️ **Không bao giờ phát ra `agents.create()` và `sessions.create()` trong cùng một khối không có bảo vệ** — điều đó dạy cho việc tạo một agent mới mỗi lần chạy, anti-pattern số 1. Với các yêu cầu dạng script đơn: bọc phần tạo mới trong `if not os.getenv("AGENT_ID"):`.

Lấy cú pháp chính xác từ `{lang}/managed-agents/README.md` cho ngôn ngữ đã phát hiện của bạn (cURL và C#: dùng `curl/managed-agents.md` làm tài liệu tham khảo cấp độ wire). Đừng tự bịa ra tên trường.
