# Persistent Agent Memory with agentmemory (Claude Code + Azure Foundry + Obsidian)

## Problem

Coding agents forget everything between sessions. Built-in memory (for Claude Code:
`CLAUDE.md` and per-project memory files) works like sticky notes: small, manually
curated, and only as good as what the agent remembered to write down.

[agentmemory](https://github.com/rohitg00/agentmemory) is a local server that sits
behind the agent and records what happens during sessions (prompts, tool calls),
summarizes each session, and makes it searchable and re-injectable later. This guide
covers what it is, whether it is worth running, how to wire it up, and the failure modes
that are easy to hit because it is split across several cooperating processes.

## Is it useful?

It depends on what you already have. Honest assessment after setting it up:

| Situation | Verdict |
|---|---|
| You only use one agent and are happy with `CLAUDE.md` + built-in memory | Marginal. You would be duplicating what already exists. |
| You want automatic capture (no "remember this" step) and per-session summaries | Useful. This is the main value. |
| You use several agents/tools and want one searchable store | Useful. It is agent-agnostic (MCP + REST + hooks). |
| You want a browsable knowledge base (Obsidian vault) of past work | Useful, via the Markdown export. |
| You want long-term "memories" or lessons from day one | Not immediately. Consolidation needs several session summaries first. |

Two things to know up front:

- **MCP alone captures nothing.** Installing only the MCP server gives you tools the
  agent can call (`memory_save`, `memory_recall`, ...). Nothing is recorded unless the
  agent chooses to call them. Automatic capture comes from the **plugin hooks**.
- **It is only useful if it is running.** The MCP shim is launched by the agent per
  session, but the server it talks to is a separate long-lived daemon you must keep alive.

## Architecture

```mermaid
flowchart LR
    subgraph Agent["Claude Code session"]
        A["Agent"]
        H["Plugin hooks<br/>(SessionStart, UserPromptSubmit,<br/>PostToolUse, Stop, ...)"]
        M["MCP shim<br/>@agentmemory/mcp"]
    end

    subgraph Daemon["agentmemory daemon (must stay running)"]
        W["Worker<br/>REST :3111, viewer :3113"]
        E["iii engine<br/>ws :49134"]
        S[("State store<br/>file-based")]
    end

    L["LLM provider<br/>(compress + summarize)"]
    V["Obsidian vault<br/>(Markdown export)"]

    H -- "observations" --> W
    A -- "tool calls" --> M --> W
    W <--> E <--> S
    W -- "summaries" --> L
    W -- "auto-export" --> V
```

Key point: the **worker** (REST API and logic) and the **engine** (storage and function
runtime) are separate processes. The engine can be alive while the worker is dead, which
produces a confusing half-working state (see Troubleshooting).

## Capture lifecycle

```mermaid
sequenceDiagram
    participant U as You
    participant C as Claude Code
    participant H as Hooks
    participant W as Worker
    participant L as LLM provider
    participant O as Obsidian vault

    U->>C: prompt
    C->>H: UserPromptSubmit
    H->>W: observation (synthetic compression, no LLM call)
    loop each tool call
        C->>H: PostToolUse
        H->>W: observation
    end
    U->>C: close session
    C->>H: Stop / SessionEnd
    W->>L: summarize session
    L-->>W: title, concepts, decisions, narrative
    Note over W: after enough summaries,<br/>consolidation promotes them<br/>to long-term memories
    W->>O: auto-export on consolidation
```

## Setup

### 1. Run the daemon

Install it globally so paths are stable (the `npx` cache can be cleared at any time):

```bash
npm install -g @agentmemory/agentmemory
agentmemory          # starts worker + engine; first run writes ~/.agentmemory/.env
curl http://localhost:3111/agentmemory/livez   # expect {"status":"ok",...}
```

### 2. Install the Claude Code plugin (hooks + skills)

Inside Claude Code:

```
/plugin marketplace add rohitg00/agentmemory
/plugin install agentmemory@agentmemory
/reload-plugins
```

The plugin registers the capture hooks, the skills (`recall`, `remember`, `handoff`,
`forget`, ...), and its own MCP server entry. If you had wired the MCP server by hand in
`~/.claude.json`, that entry becomes a duplicate and can be removed.

### 3. Configure `~/.agentmemory/.env`

Restrict the file first, since it will hold an API key:

```bash
chmod 600 ~/.agentmemory/.env
```

Recommended settings:

```bash
# LLM used for summaries. Since v0.9.x you must CHOOSE a provider explicitly: keys found
# in the environment alone are not enough (status shows `llm: noop` until you do).
# Option A - Anthropic-compatible endpoint (Azure AI Foundry)
AGENTMEMORY_LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=<your key>
ANTHROPIC_BASE_URL=https://<resource>.services.ai.azure.com/anthropic
ANTHROPIC_MODEL=<deployment name, e.g. claude-haiku-4-5>

# Option B - Azure OpenAI (v1 endpoint). The "model" is the DEPLOYMENT name.
# AGENTMEMORY_LLM_PROVIDER=openai
# OPENAI_API_KEY=<your key>
# OPENAI_BASE_URL=https://<resource>.services.ai.azure.com/openai/v1
# OPENAI_MODEL=<deployment name>

# Local embeddings: free, on-device, no key (do not let a stray shell variable pick this)
EMBEDDING_PROVIDER=local
AGENTMEMORY_VECTOR_BACKFILL=all   # embed existing observations (opt-in, see Lessons learned)
AGENTMEMORY_VECTOR_BACKFILL_MAX=10000

# Features worth enabling
CONSOLIDATION_ENABLED=true        # summaries -> long-term memories
SNAPSHOT_ENABLED=true             # hourly backups
GRAPH_EXTRACTION_ENABLED=true     # concept graph (extra LLM calls)
AGENTMEMORY_REFLECT=true          # periodic lesson synthesis
OBSIDIAN_AUTO_EXPORT=true         # Markdown vault after consolidation
```

### 4. Verify the Foundry endpoint before trusting it

Test the endpoint directly so a failure is attributable to the endpoint, not agentmemory:

```bash
curl -s "https://<resource>.services.ai.azure.com/anthropic/v1/messages" \
  -H "content-type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -H "x-api-key: $KEY" \
  -d '{"model":"<deployment>","max_tokens":16,"messages":[{"role":"user","content":"say ok"}]}'
```

A 200 with a normal reply means `ANTHROPIC_BASE_URL` + `x-api-key` will work, because
agentmemory's Anthropic provider uses exactly that header. The `model` value is the
**deployment name** on your resource.

For the Azure OpenAI (v1) option the check is the same idea with a Bearer token:

```bash
curl -s "https://<resource>.services.ai.azure.com/openai/v1/chat/completions" \
  -H "content-type: application/json" \
  -H "Authorization: Bearer $KEY" \
  -d '{"model":"<deployment>","messages":[{"role":"user","content":"say ok"}],"max_completion_tokens":16}'
```

Some newer models reject `max_tokens`; use `max_completion_tokens` for them.

After the first restart, confirm the daemon agrees with you:

```bash
curl -s http://localhost:3113/agentmemory/status | jq '{llm: .provider.route, breaker: .provider.circuitBreaker.state, problems: [.problems[].code]}'
```

`llm` should name your provider and model (not `noop`) and the breaker should be `closed`.

### 5. Run it at login (macOS LaunchAgent)

`~/Library/LaunchAgents/com.example.agentmemory.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>com.example.agentmemory</string>
  <key>ProgramArguments</key>
  <array>
    <string>/opt/homebrew/bin/node</string>
    <string>/opt/homebrew/bin/agentmemory</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key><string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
  </dict>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>ThrottleInterval</key><integer>30</integer>
  <key>StandardOutPath</key><string>/Users/YOU/Library/Logs/agentmemory/agentmemory.log</string>
  <key>StandardErrorPath</key><string>/Users/YOU/Library/Logs/agentmemory/agentmemory.err.log</string>
</dict>
</plist>
```

```bash
mkdir -p ~/Library/Logs/agentmemory
agentmemory stop                       # stop any manually started engine first
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.agentmemory.plist
launchctl print gui/$(id -u)/com.example.agentmemory | grep -E "state|pid"
```

Test the supervision by killing the worker PID: it should return within the throttle
interval. To remove: `launchctl bootout gui/$(id -u)/com.example.agentmemory` and delete
the plist.

#### Behind a corporate proxy or with a custom CA

The `agentmemory` CLI starts its engine with a **scrubbed environment**: only `HOME`,
`PATH`, locale and a few `AGENTMEMORY_*`/`III_*` variables are passed on. Proxy variables
(`HTTPS_PROXY`, ...) and CA bundle variables (`SSL_CERT_FILE`, `NODE_EXTRA_CA_CERTS`) are
dropped, so the engine cannot download its workers from the registry
(`REGISTRY_UNREACHABLE` / `PACKAGE_DOWNLOAD_FAILED` in
`~/.agentmemory/compose-3111.log`), and the worker cannot reach your LLM endpoint
(`Connection error`, or `fetch failed` while downloading the local embedding model).

Workaround: have launchd run the engine's compose command directly, with the environment
set in the plist, via a small wrapper. The wrapper also solves a second problem: the
worker reads a **generated** copy of `.env` (`<data dir>/compose/.agentmemory-filtered.env`)
that only the CLI regenerates. Rebuilding it in the wrapper keeps `~/.agentmemory/.env`
the single file you edit.

```bash
#!/bin/bash
# ~/.agentmemory/start-daemon.sh  (chmod 700)
# 1. regenerate the worker env from ~/.agentmemory/.env: drop the reserved III_* keys,
#    strip inline comments, skip shell-only lines, resolve ${NAME} refs from a secrets file
# 2. exec the compose daemon
APP="$HOME/Library/Application Support/agentmemory/compose"
# ... (python/sed step writing "$APP/.agentmemory-filtered.env" with mode 600) ...
exec "$HOME/.agentmemory/bin/iii" compose --up --namespace agentmemory-3111 \
     -f "$APP/worker-compose.yaml"
```

In the plist, point `ProgramArguments` at the wrapper and add to `EnvironmentVariables`:
`HTTPS_PROXY`/`HTTP_PROXY` (both cases), `NO_PROXY=localhost,127.0.0.1`, and
`SSL_CERT_FILE`. Put the same proxy settings in `~/.agentmemory/.env` as well so they
reach the worker, plus `NODE_USE_ENV_PROXY=1` (Node's built-in `fetch` ignores proxy
variables without it) and `NODE_EXTRA_CA_CERTS`.

Notes:

- First fetch the worker packages once with the same environment:
  `iii compose build -f "$APP/worker-compose.yaml"`.
- A CA bundle that contains the same certificate twice breaks TLS in curl and in the
  engine (`cert already in hash table`). Deduplicate it into a private copy and point
  `SSL_CERT_FILE` at that.
- Keep secrets in one file and reference them from `.env` as `${NAME}`; have the wrapper
  parse that file instead of `source`-ing it, so unrelated tokens are not exported into
  the daemon.
- **Only one supervisor may own the daemon.** Two LaunchAgents (or a LaunchAgent plus a
  hand-started `agentmemory`) fight over the engine port 49134 and both crash-loop with
  `Address already in use`. Check `launchctl list | grep -i agentmemory` first.
- Apply `.env` changes with `launchctl kickstart -k gui/$(id -u)/<label>`.

### 6. Obsidian vault

```bash
brew install --cask obsidian
```

The export writes to `<AGENTMEMORY_EXPORT_ROOT>/vault`; the root defaults to
`~/.agentmemory`. agentmemory resolves symlinks and refuses any export path whose real
location is outside the root. In v0.9.40 a symlink from `~/.agentmemory/vault` to a
folder elsewhere is therefore **rejected**, and the consolidation auto-export still logs
`success: true`, so the vault silently stops updating. Move the root instead:

```bash
# in ~/.agentmemory/.env
AGENTMEMORY_EXPORT_ROOT=/path/to/parent-of-vault

# the default vault dir is <root>/vault, so link it to the real vault folder inside the root
ln -s AgentMemory /path/to/parent-of-vault/vault
```

Then open the target folder as a vault in Obsidian. Notes are written on consolidation
(or on demand via `POST /agentmemory/obsidian/export` with an explicit `vaultDir`, which
must resolve inside the root; REST calls need `Authorization: Bearer <secret>` when a
secret exists in `~/.agentmemory/secret`).

What the export contains (v0.9.40): memories, lessons and crystals as full notes, but
sessions only as metadata (id, project, status) for the **50 most recent** sessions, with
no summary text. Session summaries, graph data and insights live in agentmemory's own
index and are reached through search and the MCP tools. If you want session summaries as
notes, render them yourself from the REST API.

## Configuration cheat sheet

| Setting | Worth it? | Cost / trade-off |
|---|---|---|
| `AGENTMEMORY_LLM_PROVIDER` | Required | Without it no LLM is used, even if API keys exist. Summaries, consolidation and graph extraction stay off. |
| `AGENTMEMORY_VECTOR_BACKFILL` / `_MAX` | Yes | Opt-in. Embeds observations captured before embeddings worked. Capped per start (default 500), so raise `_MAX` or restart repeatedly. Free with local embeddings. |
| `AGENTMEMORY_EXPORT_ROOT` | If the vault is outside `~/.agentmemory` | Exports are confined to this root (symlinks resolved). |
| `CONSOLIDATION_ENABLED` | Yes | Occasional LLM calls. Needed for long-term memories (starts after about 5 summaries). |
| `SNAPSHOT_ENABLED` | Yes | Small disk use. Cheap insurance. |
| `GRAPH_EXTRACTION_ENABLED` | Optional | One LLM call per memory. Least proven benefit. |
| `AGENTMEMORY_REFLECT` | Optional | Only useful after consolidation has produced data. |
| `OBSIDIAN_AUTO_EXPORT` | If you use Obsidian | None beyond disk. |
| `AGENTMEMORY_AUTO_COMPRESS` | Usually no | LLM call on every observation; largest cost. Default synthetic compression is fine. |
| `AGENTMEMORY_SECRET` | Only if shared/exposed | REST is open on loopback by default. If set, hooks and MCP need it too. |
| `AGENTMEMORY_TOOLS=core` | No | Drops delete, audit, and export tools, which breaks the `forget` skill. |
| `CLAUDE_MEMORY_BRIDGE` | No | Mirrors into CLAUDE.md and overlaps with built-in memory. |
| `AGENTMEMORY_ALLOW_AGENT_SDK` | No | Can cause hook recursion. |

## Lessons learned

1. **MCP is not capture.** Without the plugin hooks, sessions and audit logs stay empty
   no matter how many tools are exposed. Check `memory_sessions` after a real session.
2. **A listening port does not mean a working server.** The engine kept port 3111 open
   after the worker died. Every REST path returned 404 and hooks failed silently.
   `agentmemory status` showing `Uptime: 0s` and `Health: unknown` was the tell.
3. **Shell environment variables leak into provider detection.** On an earlier version a
   stale `OPENAI_API_KEY` exported in a shell rc file was auto-selected as the LLM and
   embedding provider, so every embed and summary returned 401. `agentmemory doctor` said
   "no key set" because it only reads `.env`, which made the diagnosis misleading. Pin the
   providers explicitly (`AGENTMEMORY_LLM_PROVIDER`, `EMBEDDING_PROVIDER=local`) and run
   the daemon under launchd, which does not inherit your shell environment. Newer versions
   go the other way: keys alone select nothing, and the LLM stays `noop` until you set
   `AGENTMEMORY_LLM_PROVIDER`.
4. **Check the logs for `embed failed` and `Summarize failed`.** Raw capture keeps
   working while embeddings and summaries fail, so the failure is easy to miss.
5. **Install globally before collecting data.** The first run via `npx` stored data in a
   path relative to the engine's working directory. Switching to the global install
   moved the store to a different location, and the earlier data could not be found or
   migrated. Choose the final install method first, then start accumulating memory.
6. **Secrets file permissions.** The generated `.env` was world-readable. Run
   `chmod 600` before adding a key.
7. **Do not trade tools for tidiness.** `core` mode hides 46 tools, including the ones
   that implement deletion and auditing.
8. **Summaries are LLM output, not records.** They can misname config keys or variables.
   Treat them as pointers and keep the underlying observations as the source of truth.
9. **Privacy.** Hooks record tool inputs and outputs, so file contents and commands from
   every project land in the store, and in a synced Obsidian vault if you export to one.
   Use the `forget` skill or the governance delete tool to remove sensitive material.
10. **"Working" does not mean "summarizing".** With no LLM provider the daemon was
    healthy and search worked, yet `mem::summarize` had 1211 calls, 0 successes, and
    memories stayed at 0. Look at `functions[]` in the status JSON (`successCount` vs
    `failureCount`), not just the health line.
11. **Vector backfill is opt-in.** After fixing embeddings, only the newly captured
    observations were embedded; thousands of older ones stayed keyword-only until
    `AGENTMEMORY_VECTOR_BACKFILL=all` was set (and the per-start cap raised).
12. **Obsidian export fails quietly.** Export paths are confined to
    `AGENTMEMORY_EXPORT_ROOT`; the auto-export reported success while writing nothing
    because the vault symlink resolved outside it. Verify by checking the `MOC.md`
    timestamp, not the log line.
13. **Run exactly one supervisor.** A leftover LaunchAgent from an earlier attempt kept
    respawning the plain CLI and stole the engine port from the working one (about 400
    crash-loop runs). List jobs with `launchctl list | grep -i agentmemory` before adding one.
14. **Updates are manual.** `npm install -g @agentmemory/agentmemory@latest` and
    `claude plugin update agentmemory@agentmemory`, then restart the daemon. The compose
    file pins worker versions and is regenerated only by the CLI, and a release can pin a
    different engine binary (`iii`) that you must install yourself if the CLI cannot
    download it. Re-check `/agentmemory/status` after every update.
15. **Graph index migration.** After upgrading across the graph-index change the status
    shows `graphIndex.state: needs-migration`. Run
    `agentmemory graph-index migrate --allow-legacy-scan` once (it reads the full legacy
    graph, so do it when idle). A leftover `graph-index-partial` warning ("N graph
    records exceed index limits") is fixable, see the next item.
16. **Compact oversized graph provenance.** `graph-index-partial` appears when graph
    nodes carry more source-observation ids than the index keeps (128). Older versions
    let that list grow without a bound, so after an upgrade hundreds of nodes (typically
    `file` nodes) can be over the limit: one store had 497 of 665 file nodes flagged and
    about 175,000 surplus ids. Graph retrieval then reports `coverage: partial` until the
    list is trimmed. The repair is `POST /agentmemory/graph/compact`, which keeps the
    **newest 32 ids per node** (nodes, edges and observations are untouched, but the
    older provenance links are gone). Because that is lossy:
    - take a snapshot first (`POST /agentmemory/snapshot/create`) and note an older
      hourly snapshot as the restore point;
    - **do not trust `{"dryRun": true}` on v0.9.40 or earlier.** The REST handler drops
      that option, so the "preview" runs the real compaction. A fix is proposed in
      [rohitg00/agentmemory#2078](https://github.com/rohitg00/agentmemory/pull/2078);
      until a release includes it, treat every call as real;
    - on large stores run it in slices (`scope` = `nodes`, `edges`, `history`, with
      `offset` and `limit`, then one `{"scope":"snapshot"}` call), and re-check
      `/agentmemory/status` afterwards: `graphIndex.incompleteRecords` should be 0 and
      `graph.coverage` `complete`.

    ```bash
    SECRET=$(cat ~/.agentmemory/secret)
    curl -s -X POST http://localhost:3111/agentmemory/snapshot/create \
      -H "Authorization: Bearer $SECRET" -H "Content-Type: application/json" \
      -d '{"message":"before graph compact"}'
    curl -s -X POST http://localhost:3111/agentmemory/graph/compact \
      -H "Authorization: Bearer $SECRET" -H "Content-Type: application/json" -d '{"scope":"nodes"}'
    curl -s -X POST http://localhost:3111/agentmemory/graph/compact \
      -H "Authorization: Bearer $SECRET" -H "Content-Type: application/json" -d '{"scope":"snapshot"}'
    ```
17. **Synced vault caveat.** A vault inside a cloud-sync folder breaks the export if the
    sync client is not mounted, and Obsidian's `.obsidian` settings can conflict across
    machines.

## Troubleshooting

```mermaid
flowchart TD
    Start["No sessions captured"] --> Q1{"/agentmemory/livez returns 200?"}
    Q1 -- "404 or no response" --> F1["Worker not running.<br/>Start it (launchd or `agentmemory`)."]
    Q1 -- "200" --> Q2{"Plugin hooks installed<br/>and Claude Code restarted?"}
    Q2 -- "No" --> F2["/plugin install agentmemory<br/>then /reload-plugins"]
    Q2 -- "Yes" --> Q3{"Log shows 401 / embed failed?"}
    Q3 -- "Yes" --> F3["Wrong provider picked up.<br/>Pin provider in .env,<br/>check shell env vars."]
    Q3 -- "No" --> Q4{"Sessions present but no summary?"}
    Q4 -- "Yes" --> F4["Session not closed yet,<br/>or LLM endpoint failing.<br/>Test endpoint with curl."]
    Q4 -- "No" --> F5["Check `agentmemory status`<br/>and the viewer on :3113"]
```

Read the status endpoint first; it explains most of the above in one call:

```bash
curl -s http://localhost:3113/agentmemory/status | jq '.problems[] | {code, message, fix}'
```

| Problem code / symptom | Meaning | Fix |
|---|---|---|
| `no-llm-provider` | Keys exist but no provider chosen | Set `AGENTMEMORY_LLM_PROVIDER`, restart |
| `index-vector-backfill-pending` | Old observations lack embeddings | `AGENTMEMORY_VECTOR_BACKFILL=all`, raise `_MAX`, restart |
| `graph-index-not-ready` | Graph index needs migration | `agentmemory graph-index migrate --allow-legacy-scan` |
| `graph-index-partial` | Graph nodes hold more source ids than the index keeps | Snapshot, then `POST /agentmemory/graph/compact` (lossy, `dryRun` is not honored on v0.9.40; see Lessons learned 16) |
| `REGISTRY_UNREACHABLE` in compose log | Engine cannot reach worker registry | Proxy/CA env missing for the daemon (see the proxy section) |
| `MANAGED_ENGINE_LISTENER_UNAVAILABLE` / `Address already in use` | Two supervisors or a stale engine | Keep one LaunchAgent; stop stray `iii` processes |
| 401 `invalid subscription key or wrong API endpoint` in worker log | Endpoint reached, key or endpoint wrong | Re-test with curl (step 4) |

Useful commands:

```bash
agentmemory status            # health, counts, uptime
agentmemory stop              # stop the engine started by the CLI
tail -f ~/Library/Logs/agentmemory/agentmemory.log
```

## References

- [agentmemory repository](https://github.com/rohitg00/agentmemory)
- [Model Context Protocol](model-context-protocol.md) - how MCP tool servers fit into agents
- [Obsidian](https://obsidian.md/)
