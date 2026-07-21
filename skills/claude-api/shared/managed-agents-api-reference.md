# Managed Agents — Endpoint Reference

All endpoints require `x-api-key` and `anthropic-version: 2023-06-01` headers. Managed Agents endpoints additionally require the `anthropic-beta` header.

## Beta Headers

```
anthropic-beta: managed-agents-2026-04-01
```

The SDK adds this header automatically for all `client.beta.{agents,environments,sessions,vaults,memory_stores,deployments,deployment_runs}.*` calls. Skills endpoints use `skills-2025-10-02`; Files endpoints use `files-api-2025-04-14`.

---

## SDK Method Reference

All resources are under the `beta` namespace. Python and TypeScript share identical method names.

| Resource | Python / TypeScript (`client.beta.*`) | Go (`client.Beta.*`) |
| --- | --- | --- |
| Agents | `agents.create` / `retrieve` / `update` / `list` / `archive` | `Agents.New` / `Get` / `Update` / `List` / `Archive` |
| Agent Versions | `agents.versions.list` | `Agents.Versions.List` |
| Environments | `environments.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Environments.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Environment Work (self-hosted) | `environments.work.poller` / `stats` / `stop` | See `shared/managed-agents-self-hosted-sandboxes.md` |
| Sessions | `sessions.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Sessions.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Session Events | `sessions.events.list` / `send` / `stream` | `Sessions.Events.List` / `Send` / `StreamEvents` |
| Session Threads | `sessions.threads.list` / `retrieve` / `archive`; `sessions.threads.events.list` / `stream` | `Sessions.Threads.List` / `Get` / `Archive`; `Sessions.Threads.Events.List` / `StreamEvents` |
| Session Resources | `sessions.resources.add` / `retrieve` / `update` / `list` / `delete` | `Sessions.Resources.Add` / `Get` / `Update` / `List` / `Delete` |
| Deployments | `deployments.create` / `pause` / `unpause` / `archive` / `run` | Not yet documented — WebFetch the SDK repo (`shared/live-sources.md`) |
| Deployment Runs | `deployment_runs.list` / `retrieve` (TS: `deploymentRuns.*`) | Not yet documented — WebFetch the SDK repo (`shared/live-sources.md`) |
| Vaults | `vaults.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Vaults.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Credentials | `vaults.credentials.create` / `retrieve` / `update` / `list` / `delete` / `archive` / `mcp_oauth_validate` | `Vaults.Credentials.New` / `Get` / `Update` / `List` / `Delete` / `Archive` / `McpOauthValidate` |
| Memory Stores | `memory_stores.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `MemoryStores.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Memories | `memory_stores.memories.create` / `retrieve` / `update` / `list` / `delete` | `MemoryStores.Memories.New` / `Get` / `Update` / `List` / `Delete` |
| Memory Versions | `memory_stores.memory_versions.list` / `retrieve` / `redact` | `MemoryStores.MemoryVersions.List` / `Get` / `Redact` |

**Naming quirks to watch for:**
- Agents and Session Threads have **no delete** — only `archive`. Archive is **permanent**: the agent becomes read-only, new sessions cannot reference it, and there is no unarchive. Confirm with the user before archiving a production agent. Environments, Sessions, Vaults, Credentials, and Memory Stores have both `delete` and `archive`; Session Resources, Files, Skills, and Memories are `delete`-only; Memory Versions have neither — only `redact`.
- Session resources use `add` (not `create`).
- Go's event stream is `StreamEvents` (not `Stream`).
- The self-hosted worker is **not** under `client.beta.*` — it's `EnvironmentWorker` from `anthropic.lib.environments` / `@anthropic-ai/sdk/helpers/beta/environments`; only `environments.work.poller/stats/stop` are client methods.

**Agent shorthand:** `agent` on session create accepts three forms — a bare string (`agent="agent_abc123"`, latest version), a pinned reference `{type: "agent", id, version}`, or `{type: "agent_with_overrides", id, version?, model?, system?, tools?, mcp_servers?, skills?}` to override those fields for this session only (see `shared/managed-agents-core.md` → Override agent configuration for a session).

**Model shorthand:** `model` on agent create accepts either a bare string (`model="claude-opus-4-8"` — uses `standard` speed) or the full config object (`{id: "claude-opus-4-8", speed: "fast"}`). Note: `speed: "fast"` is supported only on Opus 4.8 and Opus 4.7. Opus 4.7 fast mode is deprecated; after removal, `speed: "fast"` on Opus 4.7 returns an error. Opus 4.8 is the durable fast-capable tier.

---

## Agents

**Step one of every flow.** Sessions require a pre-created agent — there is no inline agent config under `managed-agents-2026-04-01`.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/agents` | ListAgents | List agents |
| `POST` | `/v1/agents` | CreateAgent | Create a saved agent configuration |
| `GET` | `/v1/agents/{agent_id}` | GetAgent | Get agent details |
| `POST` | `/v1/agents/{agent_id}` | UpdateAgent | Update agent configuration |
| `POST` | `/v1/agents/{agent_id}/archive` | ArchiveAgent | Archive an agent. Makes it **read-only**; existing sessions continue, new sessions cannot reference it. No unarchive — this is the terminal state. |
| `GET` | `/v1/agents/{agent_id}/versions` | ListAgentVersions | List agent versions |

## Sessions

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions` | ListSessions | List sessions (paginated) |
| `POST` | `/v1/sessions` | CreateSession | Create a new session |
| `GET` | `/v1/sessions/{session_id}` | GetSession | Get session details |
| `POST` | `/v1/sessions/{session_id}` | UpdateSession | Update session `metadata`/`title`, or `agent.tools`/`agent.mcp_servers`/`vault_ids` (session-local override; session must be `idle`). See `shared/managed-agents-core.md` → Updating the agent configuration mid-session. |
| `DELETE` | `/v1/sessions/{session_id}` | DeleteSession | Delete a session |
| `POST` | `/v1/sessions/{session_id}/archive` | ArchiveSession | Archive a session |

## Events

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/events` | ListEvents | List events (polling, paginated) |
| `POST` | `/v1/sessions/{session_id}/events` | SendEvents | Send events (user message, tool result) |
| `GET` | `/v1/sessions/{session_id}/events/stream` | StreamEvents | Stream events via SSE. Optional `event_deltas[]=agent.message` / `agent.thinking` opts in to live-preview `event_start`/`event_delta` events — see `shared/managed-agents-events.md` § Live previews. |

## Session Threads

Per-subagent event streams in multiagent sessions. See `shared/managed-agents-multiagent.md`.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/threads` | ListThreads | List threads (paginated) |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}` | GetThread | Retrieve one thread (carries `agent` snapshot, `status`, `parent_thread_id`, `stats`, `usage`) |
| `POST` | `/v1/sessions/{session_id}/threads/{thread_id}/archive` | ArchiveThread | Archive a thread |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}/events` | ListThreadEvents | List past events for one thread (paginated) |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}/stream` | StreamThreadEvents | Stream one thread via SSE (SDK: `threads.events.stream`) |

## Session Resources

| Method   | Path                                                    | Operation        | Description                              |
| -------- | ------------------------------------------------------- | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/resources` | ListResources | List resources attached to session |
| `POST` | `/v1/sessions/{session_id}/resources` | AddResource | Attach `file` or `github_repository` resource (SDK method: `add`, not `create`). `memory_store` resources attach at session-create time only. |
| `GET` | `/v1/sessions/{session_id}/resources/{resource_id}` | GetResource | Get a single resource |
| `POST` | `/v1/sessions/{session_id}/resources/{resource_id}` | UpdateResource | Update resource |
| `DELETE` | `/v1/sessions/{session_id}/resources/{resource_id}` | DeleteResource | Remove resource from session |

## Environments

| Method   | Path                                                             | Operation            | Description                         |
| -------- | ---------------------------------------------------------------- | -------------------- | ----------------------------------- |
| `POST`   | `/v1/environments`                                     | CreateEnvironment    | Create environment                  |
| `GET`    | `/v1/environments`                                     | ListEnvironments     | List environments                   |
| `GET`    | `/v1/environments/{environment_id}`                    | GetEnvironment       | Get environment details             |
| `POST`   | `/v1/environments/{environment_id}`                    | UpdateEnvironment    | Update environment                  |
| `DELETE` | `/v1/environments/{environment_id}`                    | DeleteEnvironment    | Delete environment. Returns 204. |
| `POST`   | `/v1/environments/{environment_id}/archive`            | ArchiveEnvironment   | Archive environment. Makes it **read-only**; existing sessions continue, new sessions cannot reference it. No unarchive — this is the terminal state. |
| `GET`    | `/v1/environments/{environment_id}/work/stats`         | WorkQueueStats       | Self-hosted work-queue depth/pending/workers. `x-api-key` auth. See `shared/managed-agents-self-hosted-sandboxes.md`. |
| `POST`   | `/v1/environments/{environment_id}/work/{work_id}/stop` | StopWork            | Self-hosted: stop a claimed work item. `x-api-key` auth. |

For `type: "self_hosted"`, `config` is the bare `{"type": "self_hosted"}` — `networking` and `packages` do not apply.

## Deployments

Scheduled deployments (`depl_` IDs) run an agent on a recurring cron schedule — each firing creates a session. See `shared/managed-agents-scheduled-deployments.md` for the conceptual guide (cron/DST semantics, failure behavior, lifecycle).

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/deployments`                                | CreateDeployment | Create a scheduled deployment            |
| `POST`   | `/v1/deployments/{deployment_id}/pause`          | PauseDeployment  | Suppress scheduled triggers (reversible; manual runs still allowed) |
| `POST`   | `/v1/deployments/{deployment_id}/unpause`        | UnpauseDeployment | Resume from the next occurrence (no backfill) |
| `POST`   | `/v1/deployments/{deployment_id}/archive`        | ArchiveDeployment | **Terminal** — schedule stops, deployment becomes immutable |
| `POST`   | `/v1/deployments/{deployment_id}/run`            | RunDeployment    | Trigger a manual run immediately (`trigger_context.type: "manual"`); works while paused |

## Deployment Runs

Each trigger attempt (scheduled or manual) writes a `deployment_run` record (`drun_` IDs) carrying either the created `session_id` or an `error.type` (`environment_archived`, `agent_archived`, `vault_not_found`, `session_rate_limited`, `service_unavailable`).

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET`    | `/v1/deployment_runs?deployment_id=...`          | ListDeploymentRuns | List runs for a deployment (paginated; filter failures with `has_error=true`) |
| `GET`    | `/v1/deployment_runs/{deployment_run_id}`        | GetDeploymentRun   | Retrieve a single run by ID (a `deployment_run.*` webhook event carries this as `data.id`) |

## Vaults

Vaults store credentials that Anthropic manages on your behalf — MCP credentials (OAuth with auto-refresh, or static bearer tokens) and `environment_variable` credentials substituted into outbound requests at egress. Attach to sessions via `vault_ids`. See `managed-agents-tools.md` §Vaults for the conceptual guide and credential shapes.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/vaults`                                     | CreateVault      | Create a vault                           |
| `GET`    | `/v1/vaults`                                     | ListVaults       | List vaults                              |
| `GET`    | `/v1/vaults/{vault_id}`                          | GetVault         | Get vault details                        |
| `POST`   | `/v1/vaults/{vault_id}`                          | UpdateVault      | Update vault                             |
| `DELETE` | `/v1/vaults/{vault_id}`                          | DeleteVault      | Delete vault                             |
| `POST`   | `/v1/vaults/{vault_id}/archive`                  | ArchiveVault     | Archive vault                            |

## Credentials

Credentials are individual secrets stored inside a vault.

| Method   | Path                                                              | Operation          | Description                  |
| -------- | ----------------------------------------------------------------- | ------------------ | ---------------------------- |
| `POST`   | `/v1/vaults/{vault_id}/credentials`                               | CreateCredential   | Create a credential          |
| `GET`    | `/v1/vaults/{vault_id}/credentials`                               | ListCredentials    | List credentials in vault    |
| `GET`    | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | GetCredential      | Get credential metadata      |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | UpdateCredential   | Update credential            |
| `DELETE` | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | DeleteCredential   | Delete credential            |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}/archive`       | ArchiveCredential  | Archive credential           |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate` | McpOauthValidate | Validate an MCP OAuth credential |

## Memory Stores

Workspace-scoped persistent memory that survives across sessions. Attach to a session via a `{"type": "memory_store", "memory_store_id": ...}` entry in `resources[]` (session-create time only). See `shared/managed-agents-memory.md` for the conceptual guide, the FUSE-mount agent interface, preconditions, and versioning.

| Method   | Path                                             | Operation          | Description                              |
| -------- | ------------------------------------------------ | ------------------ | ---------------------------------------- |
| `POST`   | `/v1/memory_stores`                              | CreateMemoryStore  | Create a store (`name`, `description`, `metadata`) |
| `GET`    | `/v1/memory_stores`                              | ListMemoryStores   | List stores (`include_archived`, `created_at_{gte,lte}`) |
| `GET`    | `/v1/memory_stores/{memory_store_id}`            | GetMemoryStore     | Get store details                        |
| `POST`   | `/v1/memory_stores/{memory_store_id}`            | UpdateMemoryStore  | Update store                             |
| `DELETE` | `/v1/memory_stores/{memory_store_id}`            | DeleteMemoryStore  | Delete store                             |
| `POST`   | `/v1/memory_stores/{memory_store_id}/archive`    | ArchiveMemoryStore | Archive store. Makes it **read-only**; existing sessions continue, new sessions cannot reference it. No unarchive. |

## Memories

Individual text documents inside a store (≤ 100KB each). `create` creates at a `path` and returns `409` (`memory_path_conflict_error`, with `conflicting_memory_id`) if the path is occupied; `update` mutates by `mem_...` ID (rename and/or content). Only `update` accepts a `precondition` (`{"type": "content_sha256", "content_sha256": ...}`) — on mismatch returns `409` (`memory_precondition_failed_error`). List endpoints accept `view: "basic"|"full"` (controls whether `content` is populated; `retrieve` defaults to `full`).

| Method   | Path                                                              | Operation      | Description                              |
| -------- | ----------------------------------------------------------------- | -------------- | ---------------------------------------- |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memories`                    | ListMemories   | Returns `Memory \| MemoryPrefix`; filter by `path_prefix`, `depth`, `order_by`/`order` |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memories`                    | CreateMemory   | Create at `path` (SDK: `memories.create`); `409 memory_path_conflict_error` if occupied |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | GetMemory      | Read one memory (defaults to `view="full"`) |
| `PATCH`  | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | UpdateMemory   | Change `content`, `path`, or both by ID; optional `precondition` |
| `DELETE` | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | DeleteMemory   | Delete (optional `expected_content_sha256`) |

## Memory Versions

Immutable per-mutation snapshots (`memver_...`) — the audit and rollback surface. `operation` ∈ `created` / `modified` / `deleted`.

| Method   | Path                                                                          | Operation             | Description                              |
| -------- | ----------------------------------------------------------------------------- | --------------------- | ---------------------------------------- |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memory_versions`                         | ListMemoryVersions    | Newest-first; filter by `memory_id`, `operation`, `session_id`, `api_key_id`, `created_at_{gte,lte}` |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memory_versions/{version_id}`            | GetMemoryVersion      | List fields + full `content`             |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memory_versions/{version_id}/redact`     | RedactMemoryVersion   | Clear `content`/`content_sha256`/`content_size_bytes`/`path`; preserve actor + timestamps |

## Files

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/files`                            | UploadFile       | Upload a file                            |
| `GET`    | `/v1/files`                            | ListFiles        | List files                               |
| `GET`    | `/v1/files/{file_id}`                  | GetFile          | Get file metadata (SDK method: `retrieve_metadata`) |
| `GET`    | `/v1/files/{file_id}/content`          | DownloadFile     | Download file content                    |
| `DELETE` | `/v1/files/{file_id}`                  | DeleteFile       | Delete a file                            |

## Skills

| Method   | Path                                                            | Operation          | Description                  |
| -------- | --------------------------------------------------------------- | ------------------ | ---------------------------- |
| `POST`   | `/v1/skills`                                          | CreateSkill        | Create a skill               |
| `GET`    | `/v1/skills`                                          | ListSkills         | List skills                  |
| `GET`    | `/v1/skills/{skill_id}`                               | GetSkill           | Get skill details            |
| `DELETE` | `/v1/skills/{skill_id}`                               | DeleteSkill        | Delete a skill               |
| `POST`   | `/v1/skills/{skill_id}/versions`                      | CreateVersion      | Create skill version         |
| `GET`    | `/v1/skills/{skill_id}/versions`                      | ListVersions       | List skill versions          |
| `GET`    | `/v1/skills/{skill_id}/versions/{version}`            | GetVersion         | Get skill version            |
| `DELETE` | `/v1/skills/{skill_id}/versions/{version}`            | DeleteVersion      | Delete skill version         |

---

## Request/Response Schema Quick Reference

### CreateAgent Request Body

**Always start here.** `model`, `system`, `tools`, `mcp_servers`, `skills` are top-level fields on this object — they do NOT go on the session.

```json
{
  "name": "string (required, 1-256 chars)",
  "model": "claude-opus-4-8 (required — bare string, or {id, speed} object)",
  "description": "string (optional, up to 2048 chars)",
  "system": "string (optional, up to 100,000 chars)",
  "tools": [
    { "type": "agent_toolset_20260401" }
  ],
  "skills": [
    { "type": "anthropic", "skill_id": "xlsx" },
    { "type": "custom", "skill_id": "skill_abc123", "version": "1" }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "name": "github",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  ],
  "multiagent": {
    "type": "coordinator",
    "agents": [
      "agent_abc123",
      { "type": "agent", "id": "agent_def456", "version": 4 },
      { "type": "self" }
    ]
  },
  "metadata": {
    "key": "value (max 16 pairs, keys ≤64 chars, values ≤512 chars)"
  }
}
```

> Limits: `tools` max 128, `skills` max 20, `mcp_servers` max 20 (unique names). `multiagent.agents` 1–20 entries (string ID | `{type:"agent",id,version?}` | `{type:"self"}`) — see `shared/managed-agents-multiagent.md`.

### CreateSession Request Body

```json
{
  "agent": "agent_abc123 (required — string shorthand for latest version, or {type: \"agent\", id, version} object)",
  "environment_id": "env_abc123 (required)",
  "title": "string (optional)",
  "resources": [
    {
      "type": "github_repository",
      "url": "https://github.com/owner/repo (required)",
      "authorization_token": "ghp_... (required)",
      "mount_path": "/workspace/repo (optional — defaults to /workspace/<repo-name>)",
      "checkout": { "type": "branch", "name": "main" }
    }
  ],
  "vault_ids": ["vlt_abc123 (optional — vault credentials: MCP auth + environment variables)"],
  "metadata": {
    "key": "value"
  }
}
```

> The `agent` field accepts a string ID, `{type: "agent", id, version}`, or `{type: "agent_with_overrides", id, version?, ...}` for session-local overrides of `model`/`system`/`tools`/`mcp_servers`/`skills`. Outside the overrides form, those fields live on the agent, not here.
>
> **`checkout`** accepts `{type: "branch", name: "..."}` or `{type: "commit", sha: "..."}`. Omit for the repo's default branch.

### CreateEnvironment Request Body

```json
{
  "name": "string (required)",
  "description": "string (optional)",
  "config": {
    "type": "cloud | self_hosted",
    "networking": {
      "type": "unrestricted | limited (union — see SDK types)"
    },
    "packages": { }
  },
  "metadata": { "key": "value" }
}
```

### CreateDeployment Request Body

```json
{
  "name": "Weekly compliance scan",
  "agent": "agent_abc123 (required — same shapes as CreateSession)",
  "environment_id": "env_abc123 (required)",
  "initial_events": [
    { "type": "user.message", "content": [{ "type": "text", "text": "Run the weekly compliance scan." }] }
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York"
  }
}
```

> Optional session config (`resources`, `vault_ids`, etc.) is supported the same way as on CreateSession. Response includes `status`, `paused_reason`, and `schedule.upcoming_runs_at` (next fire times). See `shared/managed-agents-scheduled-deployments.md`.

### SendEvents Request Body

```json
{
  "events": [
    {
      "type": "user.message",
      "content": [
        {
          "type": "text",
          "text": "Hello"
        }
      ]
    }
  ]
}
```

> `system.message` events (update the system prompt between turns) use the same envelope with `type: "system.message"` — Claude Opus 4.8 only; see `shared/managed-agents-events.md` § Updating the system prompt mid-session.

### Define Outcome Event

```json
{
  "type": "user.define_outcome",
  "description": "Build a DCF model for Costco in .xlsx",
  "rubric": { "type": "file", "file_id": "file_01..." },
  "max_iterations": 5
}
```

> `rubric` is required: `{type: "text", content}` or `{type: "file", file_id}`. `max_iterations` default 3, max 20. Echoed back with `outcome_id` + `processed_at`. See `shared/managed-agents-outcomes.md`.

### Tool Result Event

```json
{
  "type": "user.custom_tool_result",
  "custom_tool_use_id": "sevt_abc123",
  "content": [{ "type": "text", "text": "Result data" }],
  "is_error": false
}
```

---

## Error Handling

Managed Agents endpoints use the standard Anthropic API error format. Errors are returned with an HTTP status code and a JSON body containing `type`, `error`, and `request_id`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "Description of what went wrong"
  },
  "request_id": "req_011CRv1W3XQ8XpFikNYG7RnE"
}
```

Include the `request_id` when reporting issues to Anthropic — it lets us trace the request end-to-end. The inner `error.type` is one of the following:

| Status | Error type | Description |
|---|---|---|
| 400 | `invalid_request_error` | The request was malformed or missing required parameters |
| 401 | `authentication_error` | Invalid or missing API key |
| 403 | `permission_error` | The API key doesn't have permission for this operation |
| 404 | `not_found_error` | The requested resource doesn't exist |
| 409 | `invalid_request_error` | The request conflicts with the resource's current state (e.g., sending to an archived session) |
| 413 | `request_too_large` | The request body exceeds the maximum allowed size |
| 429 | `rate_limit_error` | Too many requests — check rate limit headers for retry timing |
| 500 | `api_error` | An internal server error occurred |
| 529 | `overloaded_error` | The service is temporarily overloaded — retry with backoff |

Note that `409 Conflict` carries `error.type: "invalid_request_error"` (there is no separate `conflict_error` type); inspect both the HTTP status and the `message` to distinguish conflicts from other invalid requests.

---

## Pagination

Most Managed Agents list endpoints use the `page` / `next_page` cursor scheme:

| Field | Where | Notes |
|---|---|---|
| `limit` | query | Max items per page |
| `page` | query | Opaque cursor from a previous response — pass a `next_page` or `prev_page` value here |
| `order` | query | `asc` / `desc` on endpoints that support sorting. A cursor encodes the `order` of the request that produced it — reusing it with a different `order` returns 400. Other params (filters, `limit`) can change between paginated requests. |
| `next_page` | response | Cursor for the next page; `null` when there are no more results |
| `prev_page` | response | Cursor for the previous page on endpoints that support backward pagination — currently **only `GET /v1/sessions`**. `null` on the first page. On endpoints that don't support it, the field is **absent** (not `null`). |

Every SDK exposes an auto-paginating iterator that follows `next_page`. In Python and TypeScript, iterate the list result directly; the other SDKs expose the iterator via a separate method (iterating the plain list result returns one page). SDK auto-pagination is **forward-only** — to go back a page, read `prev_page` from the response and pass it back as the `page` parameter yourself.

> ⚠️ Some endpoints use a **different** cursor scheme: Message Batches, Files, Models, and several Admin API endpoints take `after_id`/`before_id` and return `has_more`/`first_id`/`last_id` instead of `page`/`next_page`. Some `page`-scheme endpoints (e.g. `GET /v1/skills`) also return a `has_more` boolean alongside `next_page`. Check the endpoint's reference page for its exact pagination fields.

---

## Rate Limits

Managed Agents endpoints have per-organization request-per-minute (RPM) limits, separate from your [Messages API token limits](https://platform.claude.com/docs/en/api/rate-limits). Model inference inside a session still draws from your organization's standard ITPM/OTPM limits.

| Endpoint group | Scope | RPM | Max concurrent |
|---|---|---|---|
| Create operations (Agents, Sessions, Vaults) | organization | 300 | — |
| All other operations (Agents, Sessions, Vaults) | organization | 600 | — |
| All operations (Environments) | organization | 60 | 5 |

Files and Skills endpoints use the standard tier-based [rate limits](https://platform.claude.com/docs/en/api/rate-limits).

When a limit is exceeded the API returns `429` with a `rate_limit_error` (see [Error Handling](#error-handling) for the response envelope) and a `retry-after` header indicating how many seconds to wait before retrying. The Anthropic SDK reads this header and retries automatically.

---

## Bản dịch tiếng Việt

# Managed Agents — Tài liệu tham chiếu Endpoint

Tất cả các endpoint đều yêu cầu header `x-api-key` và `anthropic-version: 2023-06-01`. Các endpoint của Managed Agents còn yêu cầu thêm header `anthropic-beta`.

## Beta Headers

```
anthropic-beta: managed-agents-2026-04-01
```

SDK tự động thêm header này cho tất cả các lệnh gọi `client.beta.{agents,environments,sessions,vaults,memory_stores,deployments,deployment_runs}.*`. Các endpoint Skills sử dụng `skills-2025-10-02`; các endpoint Files sử dụng `files-api-2025-04-14`.

---

## SDK Method Reference (Tham chiếu phương thức SDK)

Tất cả các resource đều nằm dưới namespace `beta`. Python và TypeScript dùng chung tên phương thức.

| Resource | Python / TypeScript (`client.beta.*`) | Go (`client.Beta.*`) |
| --- | --- | --- |
| Agents | `agents.create` / `retrieve` / `update` / `list` / `archive` | `Agents.New` / `Get` / `Update` / `List` / `Archive` |
| Agent Versions | `agents.versions.list` | `Agents.Versions.List` |
| Environments | `environments.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Environments.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Environment Work (self-hosted) | `environments.work.poller` / `stats` / `stop` | Xem `shared/managed-agents-self-hosted-sandboxes.md` |
| Sessions | `sessions.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Sessions.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Session Events | `sessions.events.list` / `send` / `stream` | `Sessions.Events.List` / `Send` / `StreamEvents` |
| Session Threads | `sessions.threads.list` / `retrieve` / `archive`; `sessions.threads.events.list` / `stream` | `Sessions.Threads.List` / `Get` / `Archive`; `Sessions.Threads.Events.List` / `StreamEvents` |
| Session Resources | `sessions.resources.add` / `retrieve` / `update` / `list` / `delete` | `Sessions.Resources.Add` / `Get` / `Update` / `List` / `Delete` |
| Deployments | `deployments.create` / `pause` / `unpause` / `archive` / `run` | Chưa có tài liệu — dùng WebFetch trên repo SDK (`shared/live-sources.md`) |
| Deployment Runs | `deployment_runs.list` / `retrieve` (TS: `deploymentRuns.*`) | Chưa có tài liệu — dùng WebFetch trên repo SDK (`shared/live-sources.md`) |
| Vaults | `vaults.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `Vaults.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Credentials | `vaults.credentials.create` / `retrieve` / `update` / `list` / `delete` / `archive` / `mcp_oauth_validate` | `Vaults.Credentials.New` / `Get` / `Update` / `List` / `Delete` / `Archive` / `McpOauthValidate` |
| Memory Stores | `memory_stores.create` / `retrieve` / `update` / `list` / `delete` / `archive` | `MemoryStores.New` / `Get` / `Update` / `List` / `Delete` / `Archive` |
| Memories | `memory_stores.memories.create` / `retrieve` / `update` / `list` / `delete` | `MemoryStores.Memories.New` / `Get` / `Update` / `List` / `Delete` |
| Memory Versions | `memory_stores.memory_versions.list` / `retrieve` / `redact` | `MemoryStores.MemoryVersions.List` / `Get` / `Redact` |

**Những điểm cần lưu ý về cách đặt tên:**
- Agents và Session Threads **không có delete** — chỉ có `archive`. Archive là hành động **vĩnh viễn**: agent trở thành chỉ đọc (read-only), các session mới không thể tham chiếu tới nó, và không có thao tác unarchive. Hãy xác nhận với người dùng trước khi archive một agent đang chạy production. Environments, Sessions, Vaults, Credentials, và Memory Stores có cả `delete` lẫn `archive`; Session Resources, Files, Skills, và Memories chỉ có `delete`; Memory Versions không có cả hai — chỉ có `redact`.
- Session resources dùng `add` (không phải `create`).
- Event stream của Go là `StreamEvents` (không phải `Stream`).
- Worker self-hosted **không** nằm dưới `client.beta.*` — nó là `EnvironmentWorker` từ `anthropic.lib.environments` / `@anthropic-ai/sdk/helpers/beta/environments`; chỉ có `environments.work.poller/stats/stop` là các phương thức của client.

**Cách viết tắt cho Agent:** `agent` trên session create chấp nhận ba dạng — một chuỗi thuần (`agent="agent_abc123"`, phiên bản mới nhất), một tham chiếu cố định `{type: "agent", id, version}`, hoặc `{type: "agent_with_overrides", id, version?, model?, system?, tools?, mcp_servers?, skills?}` để ghi đè các trường đó chỉ cho session này (xem `shared/managed-agents-core.md` → Override agent configuration for a session).

**Cách viết tắt cho Model:** `model` trên agent create chấp nhận một chuỗi thuần (`model="claude-opus-4-8"` — dùng tốc độ `standard`) hoặc object cấu hình đầy đủ (`{id: "claude-opus-4-8", speed: "fast"}`). Lưu ý: `speed: "fast"` chỉ được hỗ trợ trên Opus 4.8 và Opus 4.7. Chế độ fast của Opus 4.7 đã deprecated; sau khi bị gỡ bỏ, `speed: "fast"` trên Opus 4.7 sẽ trả về lỗi. Opus 4.8 là tier hỗ trợ fast lâu dài.

---

## Agents

**Bước đầu tiên của mọi luồng.** Sessions yêu cầu một agent đã được tạo trước — không có cấu hình agent inline dưới `managed-agents-2026-04-01`.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/agents` | ListAgents | Liệt kê các agent |
| `POST` | `/v1/agents` | CreateAgent | Tạo một cấu hình agent đã lưu |
| `GET` | `/v1/agents/{agent_id}` | GetAgent | Lấy chi tiết agent |
| `POST` | `/v1/agents/{agent_id}` | UpdateAgent | Cập nhật cấu hình agent |
| `POST` | `/v1/agents/{agent_id}/archive` | ArchiveAgent | Archive một agent. Khiến nó trở thành **read-only**; các session hiện có vẫn tiếp tục, session mới không thể tham chiếu tới nó. Không có unarchive — đây là trạng thái cuối cùng. |
| `GET` | `/v1/agents/{agent_id}/versions` | ListAgentVersions | Liệt kê các phiên bản agent |

## Sessions

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions` | ListSessions | Liệt kê các session (có phân trang) |
| `POST` | `/v1/sessions` | CreateSession | Tạo một session mới |
| `GET` | `/v1/sessions/{session_id}` | GetSession | Lấy chi tiết session |
| `POST` | `/v1/sessions/{session_id}` | UpdateSession | Cập nhật `metadata`/`title` của session, hoặc `agent.tools`/`agent.mcp_servers`/`vault_ids` (ghi đè cục bộ trong session; session phải ở trạng thái `idle`). Xem `shared/managed-agents-core.md` → Updating the agent configuration mid-session. |
| `DELETE` | `/v1/sessions/{session_id}` | DeleteSession | Xóa một session |
| `POST` | `/v1/sessions/{session_id}/archive` | ArchiveSession | Archive một session |

## Events

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/events` | ListEvents | Liệt kê các event (polling, có phân trang) |
| `POST` | `/v1/sessions/{session_id}/events` | SendEvents | Gửi event (tin nhắn của user, kết quả tool) |
| `GET` | `/v1/sessions/{session_id}/events/stream` | StreamEvents | Stream event qua SSE. Tham số tùy chọn `event_deltas[]=agent.message` / `agent.thinking` cho phép nhận trước các event `event_start`/`event_delta` dạng live-preview — xem `shared/managed-agents-events.md` § Live previews. |

## Session Threads

Luồng event riêng cho từng subagent trong các session multiagent. Xem `shared/managed-agents-multiagent.md`.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/threads` | ListThreads | Liệt kê các thread (có phân trang) |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}` | GetThread | Lấy chi tiết một thread (bao gồm snapshot `agent`, `status`, `parent_thread_id`, `stats`, `usage`) |
| `POST` | `/v1/sessions/{session_id}/threads/{thread_id}/archive` | ArchiveThread | Archive một thread |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}/events` | ListThreadEvents | Liệt kê các event trong quá khứ của một thread (có phân trang) |
| `GET` | `/v1/sessions/{session_id}/threads/{thread_id}/stream` | StreamThreadEvents | Stream một thread qua SSE (SDK: `threads.events.stream`) |

## Session Resources

| Method   | Path                                                    | Operation        | Description                              |
| -------- | ------------------------------------------------------- | ---------------- | ---------------------------------------- |
| `GET` | `/v1/sessions/{session_id}/resources` | ListResources | Liệt kê các resource được đính kèm vào session |
| `POST` | `/v1/sessions/{session_id}/resources` | AddResource | Đính kèm resource `file` hoặc `github_repository` (phương thức SDK: `add`, không phải `create`). Resource `memory_store` chỉ được đính kèm tại thời điểm tạo session (session-create time). |
| `GET` | `/v1/sessions/{session_id}/resources/{resource_id}` | GetResource | Lấy thông tin một resource |
| `POST` | `/v1/sessions/{session_id}/resources/{resource_id}` | UpdateResource | Cập nhật resource |
| `DELETE` | `/v1/sessions/{session_id}/resources/{resource_id}` | DeleteResource | Gỡ bỏ resource khỏi session |

## Environments

| Method   | Path                                                             | Operation            | Description                         |
| -------- | ---------------------------------------------------------------- | -------------------- | ----------------------------------- |
| `POST`   | `/v1/environments`                                     | CreateEnvironment    | Tạo environment                  |
| `GET`    | `/v1/environments`                                     | ListEnvironments     | Liệt kê các environment                   |
| `GET`    | `/v1/environments/{environment_id}`                    | GetEnvironment       | Lấy chi tiết environment             |
| `POST`   | `/v1/environments/{environment_id}`                    | UpdateEnvironment    | Cập nhật environment                  |
| `DELETE` | `/v1/environments/{environment_id}`                    | DeleteEnvironment    | Xóa environment. Trả về mã 204. |
| `POST`   | `/v1/environments/{environment_id}/archive`            | ArchiveEnvironment   | Archive environment. Khiến nó trở thành **read-only**; các session hiện có vẫn tiếp tục, session mới không thể tham chiếu tới nó. Không có unarchive — đây là trạng thái cuối cùng. |
| `GET`    | `/v1/environments/{environment_id}/work/stats`         | WorkQueueStats       | Độ sâu/số lượng pending/số worker của hàng đợi công việc self-hosted. Xác thực bằng `x-api-key`. Xem `shared/managed-agents-self-hosted-sandboxes.md`. |
| `POST`   | `/v1/environments/{environment_id}/work/{work_id}/stop` | StopWork            | Self-hosted: dừng một work item đã được claim. Xác thực bằng `x-api-key`. |

Đối với `type: "self_hosted"`, `config` chỉ đơn giản là `{"type": "self_hosted"}` — `networking` và `packages` không áp dụng.

## Deployments

Các deployment theo lịch (ID dạng `depl_`) chạy một agent theo lịch cron định kỳ — mỗi lần kích hoạt sẽ tạo ra một session. Xem `shared/managed-agents-scheduled-deployments.md` để có hướng dẫn khái niệm (ngữ nghĩa cron/DST, hành vi khi thất bại, vòng đời).

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/deployments`                                | CreateDeployment | Tạo một deployment theo lịch            |
| `POST`   | `/v1/deployments/{deployment_id}/pause`          | PauseDeployment  | Tạm ngưng các trigger theo lịch (có thể hoàn tác; vẫn cho phép chạy thủ công) |
| `POST`   | `/v1/deployments/{deployment_id}/unpause`        | UnpauseDeployment | Tiếp tục từ lần xảy ra kế tiếp (không backfill) |
| `POST`   | `/v1/deployments/{deployment_id}/archive`        | ArchiveDeployment | **Trạng thái cuối cùng** — lịch dừng lại, deployment trở thành bất biến (immutable) |
| `POST`   | `/v1/deployments/{deployment_id}/run`            | RunDeployment    | Kích hoạt một lần chạy thủ công ngay lập tức (`trigger_context.type: "manual"`); vẫn hoạt động khi đang tạm ngưng |

## Deployment Runs

Mỗi lần thử trigger (theo lịch hoặc thủ công) đều ghi lại một bản ghi `deployment_run` (ID dạng `drun_`) chứa hoặc `session_id` đã được tạo, hoặc một `error.type` (`environment_archived`, `agent_archived`, `vault_not_found`, `session_rate_limited`, `service_unavailable`).

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `GET`    | `/v1/deployment_runs?deployment_id=...`          | ListDeploymentRuns | Liệt kê các lần chạy của một deployment (có phân trang; lọc các lần thất bại bằng `has_error=true`) |
| `GET`    | `/v1/deployment_runs/{deployment_run_id}`        | GetDeploymentRun   | Lấy một lần chạy cụ thể theo ID (một webhook event `deployment_run.*` mang giá trị này trong `data.id`) |

## Vaults

Vaults lưu trữ các credential mà Anthropic quản lý thay cho bạn — credential MCP (OAuth tự động refresh, hoặc bearer token tĩnh) và credential `environment_variable` được thay thế vào các request đi ra (outbound) tại điểm egress. Đính kèm vào session qua `vault_ids`. Xem `managed-agents-tools.md` §Vaults để có hướng dẫn khái niệm và các dạng credential.

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/vaults`                                     | CreateVault      | Tạo một vault                           |
| `GET`    | `/v1/vaults`                                     | ListVaults       | Liệt kê các vault                              |
| `GET`    | `/v1/vaults/{vault_id}`                          | GetVault         | Lấy chi tiết vault                        |
| `POST`   | `/v1/vaults/{vault_id}`                          | UpdateVault      | Cập nhật vault                             |
| `DELETE` | `/v1/vaults/{vault_id}`                          | DeleteVault      | Xóa vault                             |
| `POST`   | `/v1/vaults/{vault_id}/archive`                  | ArchiveVault     | Archive vault                            |

## Credentials

Credentials là các secret riêng lẻ được lưu trữ bên trong một vault.

| Method   | Path                                                              | Operation          | Description                  |
| -------- | ----------------------------------------------------------------- | ------------------ | ---------------------------- |
| `POST`   | `/v1/vaults/{vault_id}/credentials`                               | CreateCredential   | Tạo một credential          |
| `GET`    | `/v1/vaults/{vault_id}/credentials`                               | ListCredentials    | Liệt kê các credential trong vault    |
| `GET`    | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | GetCredential      | Lấy metadata của credential      |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | UpdateCredential   | Cập nhật credential            |
| `DELETE` | `/v1/vaults/{vault_id}/credentials/{credential_id}`               | DeleteCredential   | Xóa credential            |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}/archive`       | ArchiveCredential  | Archive credential           |
| `POST`   | `/v1/vaults/{vault_id}/credentials/{credential_id}/mcp_oauth_validate` | McpOauthValidate | Xác thực (validate) một credential MCP OAuth |

## Memory Stores

Bộ nhớ (memory) lâu dài trong phạm vi workspace, tồn tại qua nhiều session. Đính kèm vào một session thông qua một entry `{"type": "memory_store", "memory_store_id": ...}` trong `resources[]` (chỉ tại thời điểm tạo session). Xem `shared/managed-agents-memory.md` để có hướng dẫn khái niệm, giao diện agent dạng FUSE-mount, các điều kiện tiên quyết, và cơ chế versioning.

| Method   | Path                                             | Operation          | Description                              |
| -------- | ------------------------------------------------ | ------------------ | ---------------------------------------- |
| `POST`   | `/v1/memory_stores`                              | CreateMemoryStore  | Tạo một store (`name`, `description`, `metadata`) |
| `GET`    | `/v1/memory_stores`                              | ListMemoryStores   | Liệt kê các store (`include_archived`, `created_at_{gte,lte}`) |
| `GET`    | `/v1/memory_stores/{memory_store_id}`            | GetMemoryStore     | Lấy chi tiết store                        |
| `POST`   | `/v1/memory_stores/{memory_store_id}`            | UpdateMemoryStore  | Cập nhật store                             |
| `DELETE` | `/v1/memory_stores/{memory_store_id}`            | DeleteMemoryStore  | Xóa store                             |
| `POST`   | `/v1/memory_stores/{memory_store_id}/archive`    | ArchiveMemoryStore | Archive store. Khiến nó trở thành **read-only**; các session hiện có vẫn tiếp tục, session mới không thể tham chiếu tới nó. Không có unarchive. |

## Memories

Các tài liệu văn bản riêng lẻ bên trong một store (mỗi tài liệu ≤ 100KB). `create` tạo tại một `path` và trả về `409` (`memory_path_conflict_error`, kèm `conflicting_memory_id`) nếu path đã bị chiếm dụng; `update` thay đổi theo ID `mem_...` (đổi tên và/hoặc nội dung). Chỉ có `update` chấp nhận `precondition` (`{"type": "content_sha256", "content_sha256": ...}`) — nếu không khớp sẽ trả về `409` (`memory_precondition_failed_error`). Các endpoint list chấp nhận `view: "basic"|"full"` (kiểm soát việc `content` có được điền hay không; `retrieve` mặc định là `full`).

| Method   | Path                                                              | Operation      | Description                              |
| -------- | ----------------------------------------------------------------- | -------------- | ---------------------------------------- |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memories`                    | ListMemories   | Trả về `Memory \| MemoryPrefix`; lọc theo `path_prefix`, `depth`, `order_by`/`order` |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memories`                    | CreateMemory   | Tạo tại `path` (SDK: `memories.create`); trả về `409 memory_path_conflict_error` nếu đã bị chiếm dụng |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | GetMemory      | Đọc một memory (mặc định `view="full"`) |
| `PATCH`  | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | UpdateMemory   | Thay đổi `content`, `path`, hoặc cả hai theo ID; `precondition` tùy chọn |
| `DELETE` | `/v1/memory_stores/{memory_store_id}/memories/{memory_id}`        | DeleteMemory   | Xóa (tùy chọn `expected_content_sha256`) |

## Memory Versions

Các snapshot bất biến (immutable) cho mỗi lần thay đổi (`memver_...`) — bề mặt phục vụ audit và rollback. `operation` ∈ `created` / `modified` / `deleted`.

| Method   | Path                                                                          | Operation             | Description                              |
| -------- | ----------------------------------------------------------------------------- | --------------------- | ---------------------------------------- |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memory_versions`                         | ListMemoryVersions    | Mới nhất trước; lọc theo `memory_id`, `operation`, `session_id`, `api_key_id`, `created_at_{gte,lte}` |
| `GET`    | `/v1/memory_stores/{memory_store_id}/memory_versions/{version_id}`            | GetMemoryVersion      | Các trường của list + toàn bộ `content`             |
| `POST`   | `/v1/memory_stores/{memory_store_id}/memory_versions/{version_id}/redact`     | RedactMemoryVersion   | Xóa `content`/`content_sha256`/`content_size_bytes`/`path`; giữ lại actor + timestamp |

## Files

| Method   | Path                                             | Operation        | Description                              |
| -------- | ------------------------------------------------ | ---------------- | ---------------------------------------- |
| `POST`   | `/v1/files`                            | UploadFile       | Tải lên một file                            |
| `GET`    | `/v1/files`                            | ListFiles        | Liệt kê các file                               |
| `GET`    | `/v1/files/{file_id}`                  | GetFile          | Lấy metadata của file (phương thức SDK: `retrieve_metadata`) |
| `GET`    | `/v1/files/{file_id}/content`          | DownloadFile     | Tải xuống nội dung file                    |
| `DELETE` | `/v1/files/{file_id}`                  | DeleteFile       | Xóa một file                            |

## Skills

| Method   | Path                                                            | Operation          | Description                  |
| -------- | --------------------------------------------------------------- | ------------------ | ----------------------------- |
| `POST`   | `/v1/skills`                                          | CreateSkill        | Tạo một skill               |
| `GET`    | `/v1/skills`                                          | ListSkills         | Liệt kê các skill                  |
| `GET`    | `/v1/skills/{skill_id}`                               | GetSkill           | Lấy chi tiết skill            |
| `DELETE` | `/v1/skills/{skill_id}`                               | DeleteSkill        | Xóa một skill               |
| `POST`   | `/v1/skills/{skill_id}/versions`                      | CreateVersion      | Tạo phiên bản skill         |
| `GET`    | `/v1/skills/{skill_id}/versions`                      | ListVersions       | Liệt kê các phiên bản skill          |
| `GET`    | `/v1/skills/{skill_id}/versions/{version}`            | GetVersion         | Lấy phiên bản skill            |
| `DELETE` | `/v1/skills/{skill_id}/versions/{version}`            | DeleteVersion      | Xóa phiên bản skill         |

---

## Request/Response Schema Quick Reference (Tham chiếu nhanh về Schema Request/Response)

### CreateAgent Request Body

**Luôn bắt đầu từ đây.** `model`, `system`, `tools`, `mcp_servers`, `skills` là các trường ở cấp cao nhất (top-level) trên object này — chúng KHÔNG nằm trên session.

```json
{
  "name": "string (required, 1-256 chars)",
  "model": "claude-opus-4-8 (required — bare string, or {id, speed} object)",
  "description": "string (optional, up to 2048 chars)",
  "system": "string (optional, up to 100,000 chars)",
  "tools": [
    { "type": "agent_toolset_20260401" }
  ],
  "skills": [
    { "type": "anthropic", "skill_id": "xlsx" },
    { "type": "custom", "skill_id": "skill_abc123", "version": "1" }
  ],
  "mcp_servers": [
    {
      "type": "url",
      "name": "github",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  ],
  "multiagent": {
    "type": "coordinator",
    "agents": [
      "agent_abc123",
      { "type": "agent", "id": "agent_def456", "version": 4 },
      { "type": "self" }
    ]
  },
  "metadata": {
    "key": "value (max 16 pairs, keys ≤64 chars, values ≤512 chars)"
  }
}
```

> Giới hạn: `tools` tối đa 128, `skills` tối đa 20, `mcp_servers` tối đa 20 (tên phải duy nhất). `multiagent.agents` từ 1–20 entry (string ID | `{type:"agent",id,version?}` | `{type:"self"}`) — xem `shared/managed-agents-multiagent.md`.

### CreateSession Request Body

```json
{
  "agent": "agent_abc123 (required — string shorthand for latest version, or {type: \"agent\", id, version} object)",
  "environment_id": "env_abc123 (required)",
  "title": "string (optional)",
  "resources": [
    {
      "type": "github_repository",
      "url": "https://github.com/owner/repo (required)",
      "authorization_token": "ghp_... (required)",
      "mount_path": "/workspace/repo (optional — defaults to /workspace/<repo-name>)",
      "checkout": { "type": "branch", "name": "main" }
    }
  ],
  "vault_ids": ["vlt_abc123 (optional — vault credentials: MCP auth + environment variables)"],
  "metadata": {
    "key": "value"
  }
}
```

> Trường `agent` chấp nhận một string ID, `{type: "agent", id, version}`, hoặc `{type: "agent_with_overrides", id, version?, ...}` để ghi đè cục bộ trong session cho `model`/`system`/`tools`/`mcp_servers`/`skills`. Ngoài dạng overrides, các trường đó nằm trên agent, không phải ở đây.
>
> **`checkout`** chấp nhận `{type: "branch", name: "..."}` hoặc `{type: "commit", sha: "..."}`. Bỏ qua để dùng nhánh mặc định của repo.

### CreateEnvironment Request Body

```json
{
  "name": "string (required)",
  "description": "string (optional)",
  "config": {
    "type": "cloud | self_hosted",
    "networking": {
      "type": "unrestricted | limited (union — see SDK types)"
    },
    "packages": { }
  },
  "metadata": { "key": "value" }
}
```

### CreateDeployment Request Body

```json
{
  "name": "Weekly compliance scan",
  "agent": "agent_abc123 (required — same shapes as CreateSession)",
  "environment_id": "env_abc123 (required)",
  "initial_events": [
    { "type": "user.message", "content": [{ "type": "text", "text": "Run the weekly compliance scan." }] }
  ],
  "schedule": {
    "type": "cron",
    "expression": "0 20 * * 5",
    "timezone": "America/New_York"
  }
}
```

> Cấu hình session tùy chọn (`resources`, `vault_ids`, v.v.) được hỗ trợ theo cùng cách như trên CreateSession. Response bao gồm `status`, `paused_reason`, và `schedule.upcoming_runs_at` (các thời điểm chạy tiếp theo). Xem `shared/managed-agents-scheduled-deployments.md`.

### SendEvents Request Body

```json
{
  "events": [
    {
      "type": "user.message",
      "content": [
        {
          "type": "text",
          "text": "Hello"
        }
      ]
    }
  ]
}
```

> Các event `system.message` (cập nhật system prompt giữa các lượt) dùng cùng envelope với `type: "system.message"` — chỉ dành cho Claude Opus 4.8; xem `shared/managed-agents-events.md` § Updating the system prompt mid-session.

### Define Outcome Event

```json
{
  "type": "user.define_outcome",
  "description": "Build a DCF model for Costco in .xlsx",
  "rubric": { "type": "file", "file_id": "file_01..." },
  "max_iterations": 5
}
```

> `rubric` là bắt buộc: `{type: "text", content}` hoặc `{type: "file", file_id}`. `max_iterations` mặc định là 3, tối đa 20. Được trả lại kèm `outcome_id` + `processed_at`. Xem `shared/managed-agents-outcomes.md`.

### Tool Result Event

```json
{
  "type": "user.custom_tool_result",
  "custom_tool_use_id": "sevt_abc123",
  "content": [{ "type": "text", "text": "Result data" }],
  "is_error": false
}
```

---

## Error Handling (Xử lý lỗi)

Các endpoint của Managed Agents sử dụng định dạng lỗi chuẩn của Anthropic API. Lỗi được trả về kèm một mã trạng thái HTTP và một JSON body chứa `type`, `error`, và `request_id`:

```json
{
  "type": "error",
  "error": {
    "type": "invalid_request_error",
    "message": "Description of what went wrong"
  },
  "request_id": "req_011CRv1W3XQ8XpFikNYG7RnE"
}
```

Hãy đính kèm `request_id` khi báo cáo sự cố cho Anthropic — nó cho phép chúng tôi truy vết request từ đầu đến cuối. Trường `error.type` bên trong sẽ là một trong các giá trị sau:

| Status | Error type | Description |
|---|---|---|
| 400 | `invalid_request_error` | Request bị sai định dạng hoặc thiếu tham số bắt buộc |
| 401 | `authentication_error` | API key không hợp lệ hoặc bị thiếu |
| 403 | `permission_error` | API key không có quyền thực hiện thao tác này |
| 404 | `not_found_error` | Resource được yêu cầu không tồn tại |
| 409 | `invalid_request_error` | Request xung đột với trạng thái hiện tại của resource (ví dụ: gửi tới một session đã bị archive) |
| 413 | `request_too_large` | Request body vượt quá kích thước tối đa cho phép |
| 429 | `rate_limit_error` | Quá nhiều request — kiểm tra các header rate limit để biết thời gian thử lại |
| 500 | `api_error` | Đã xảy ra lỗi server nội bộ |
| 529 | `overloaded_error` | Dịch vụ tạm thời quá tải — hãy thử lại với backoff |

Lưu ý rằng `409 Conflict` mang `error.type: "invalid_request_error"` (không có một loại `conflict_error` riêng biệt); hãy kiểm tra cả mã HTTP status lẫn `message` để phân biệt xung đột với các request không hợp lệ khác.

---

## Pagination (Phân trang)

Hầu hết các endpoint list của Managed Agents sử dụng cơ chế con trỏ (cursor) `page` / `next_page`:

| Field | Where | Notes |
|---|---|---|
| `limit` | query | Số lượng item tối đa mỗi trang |
| `page` | query | Con trỏ (cursor) không minh bạch (opaque) từ response trước đó — truyền giá trị `next_page` hoặc `prev_page` vào đây |
| `order` | query | `asc` / `desc` trên các endpoint hỗ trợ sắp xếp. Một cursor mã hóa `order` của request đã tạo ra nó — tái sử dụng cursor đó với một `order` khác sẽ trả về lỗi 400. Các tham số khác (bộ lọc, `limit`) có thể thay đổi giữa các request phân trang. |
| `next_page` | response | Cursor cho trang tiếp theo; là `null` khi không còn kết quả nào |
| `prev_page` | response | Cursor cho trang trước đó, trên các endpoint hỗ trợ phân trang lùi — hiện tại **chỉ có `GET /v1/sessions`**. Là `null` ở trang đầu tiên. Ở các endpoint không hỗ trợ, trường này sẽ **vắng mặt** (không phải `null`). |

Mọi SDK đều cung cấp một iterator tự động phân trang theo `next_page`. Trong Python và TypeScript, hãy lặp (iterate) trực tiếp trên kết quả list; các SDK khác cung cấp iterator qua một phương thức riêng biệt (việc lặp trên kết quả list thuần chỉ trả về một trang). Cơ chế tự động phân trang của SDK chỉ **đi tới (forward-only)** — để lùi lại một trang, hãy tự đọc `prev_page` từ response và truyền nó lại làm tham số `page`.

> ⚠️ Một số endpoint sử dụng cơ chế cursor **khác**: Message Batches, Files, Models, và một số endpoint Admin API dùng `after_id`/`before_id` và trả về `has_more`/`first_id`/`last_id` thay vì `page`/`next_page`. Một số endpoint dùng cơ chế `page` (ví dụ `GET /v1/skills`) cũng trả về thêm một boolean `has_more` cùng với `next_page`. Hãy kiểm tra trang tài liệu tham chiếu của từng endpoint để biết chính xác các trường phân trang.

---

## Rate Limits (Giới hạn tốc độ)

Các endpoint của Managed Agents có giới hạn request-per-minute (RPM) theo từng tổ chức (organization), tách biệt với [giới hạn token của Messages API](https://platform.claude.com/docs/en/api/rate-limits). Việc suy luận model (model inference) bên trong một session vẫn sử dụng giới hạn ITPM/OTPM tiêu chuẩn của tổ chức bạn.

| Endpoint group | Scope | RPM | Max concurrent |
|---|---|---|---|
| Các thao tác Create (Agents, Sessions, Vaults) | organization | 300 | — |
| Tất cả các thao tác khác (Agents, Sessions, Vaults) | organization | 600 | — |
| Tất cả các thao tác (Environments) | organization | 60 | 5 |

Các endpoint Files và Skills sử dụng [giới hạn tốc độ](https://platform.claude.com/docs/en/api/rate-limits) theo tier tiêu chuẩn.

Khi vượt quá giới hạn, API sẽ trả về `429` kèm `rate_limit_error` (xem [Error Handling](#error-handling) để biết định dạng response) và một header `retry-after` cho biết cần đợi bao nhiêu giây trước khi thử lại. Anthropic SDK đọc header này và tự động thử lại.
