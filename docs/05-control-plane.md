# 5. Control Plane

**In short:** Your **iPhone talks to the Spark directly**; the Mac is optional. You chat with Claude through **Remote Control**, watch and restart things in **Cockpit**, and drop to **SSH** when needed.

---

## 5.1 Which tool for which job

| You want to… | Use | On iPhone | On Mac | Path |
|---|---|---|---|---|
| Give the worker a task, chat, check progress | **Remote Control** | Claude app | claude.ai/code in a browser | Anthropic |
| Approve or deny an action | **Remote Control** | Claude app | claude.ai/code | Anthropic |
| See health; restart the worker or vLLM | **Cockpit** + cockpit-podman | Safari | Browser | Tailscale |
| Look at GPU and memory charts, run updates | **DGX Dashboard** | — | Browser through an SSH tunnel | Tailscale |
| Open a shell | **SSH** | Blink | Terminal | Tailscale / Cloudflare / LAN |
| Ask Claude about the system itself | **Ops agent** *(optional)* | Claude app | claude.ai/code | Anthropic |

```mermaid
flowchart TB
    subgraph Phone["📱 iPhone (Face ID on each app)"]
        CA["Claude app"]
        SF["Safari"]
        BL["Blink"]
    end
    CA -- "Remote Control" --> W["🧰 Worker sessions"]
    CA -- "Remote Control" --> O["🛠️ Ops session (optional)"]
    SF -- "Tailscale · https" --> CK["Cockpit<br/>(+ cockpit-podman)"]
    BL -- "Tailscale · ssh agent@spark" --> SH["Shell as 'agent'<br/>(no sudo)"]
```

---

## 5.2 Remote Control

| Fact | Source |
|---|---|
| Start with `claude remote-control` (server mode), `claude --remote-control`, or `/remote-control` inside a session | [^rc] |
| Works from **claude.ai/code** and the **Claude iOS/Android apps** | [^rc] |
| Needs a **Pro, Max, Team or Enterprise** plan with a claude.ai login. **API keys don't work** | [^rc] |
| **Outbound HTTPS only.** The Spark opens no inbound port | [^rc] |
| One server hosts several sessions (default up to 32) | [^rc] |
| Permission prompts you haven't answered stay open until you answer them | [^rc] |
| Your Claude usage limits are shared between Claude and Claude Code | [^limits] |

> [!NOTE]
> ⚠️ **Verify on your box:** whether the Mac **desktop app** can open a session started on another machine isn't documented[^rc]. **claude.ai/code** in a browser definitely works.

### A typical flow

```mermaid
sequenceDiagram
    autonumber
    actor You as 📱 You
    participant App as Claude app
    participant A as Anthropic
    participant W as 🧰 Worker (Spark)

    You->>App: "Fine-tune model X overnight,<br/>open a PR with the results"
    App->>A: message
    A->>W: (worker keeps an outbound connection)
    W->>W: code · train on GPU · test
    W-->>A: progress + "PR opened"
    A-->>App: notification
    App-->>You: ✅ Done — review the PR
```

The worker runs in bypass mode **inside its sandbox** ([Worker §4.6](04-worker-sandbox.md#46-claude-code-inside-the-container)), so it doesn't stop for approvals. The sandbox, not prompts, keeps it safe.

---

## 5.3 Cockpit: the web console

| Fact | Source |
|---|---|
| Install from **backports**: `sudo apt install -t noble-backports cockpit cockpit-podman` (enable `noble-backports` if needed) | [^ck-run][^ck-pkg] |
| **cockpit-podman 104+** can manage **another user's** rootless containers ("Connect to other accounts"). Noble's main archive has 86 (too old); **backports has 124** | [^ck-pr][^ck-104][^ck-pkg] |
| That view lists only users with **running** containers, and it needs **linger** | [^ck-pr] |
| Log in with your **`youradmin` Linux password** (PAM), then turn on **Administrative access** | [^ck-ws] |

### Bind to localhost, publish only on your tailnet

`/etc/systemd/system/cockpit.socket.d/listen.conf`[^ck-listen]:
```ini
[Socket]
ListenStream=
ListenStream=127.0.0.1:9090
```

`/etc/cockpit/cockpit.conf`[^ck-conf][^ck-proxy]:
```ini
[WebService]
Origins = https://spark.<tailnet>.ts.net wss://spark.<tailnet>.ts.net
ProtocolHeader = X-Forwarded-Proto
```

Publish on the tailnet[^serve]:
```bash
sudo tailscale serve --bg --https=443 https+insecure://127.0.0.1:9090
```

- **Never** use `tailscale funnel`, which would put it on the public internet[^funnel].
- The `agent`, `inference` and `ops` users can't reach `127.0.0.1:9090`, because the nftables egress lock drops it ([Worker §4.5](04-worker-sandbox.md#45-network-allowlist)).

**If the worker is stopped,** Cockpit's Podman page won't list it. Restart it over SSH instead[^ck-pr]:
```bash
sudo -u agent XDG_RUNTIME_DIR=/run/user/$(id -u agent) systemctl --user restart worker
```

---

## 5.4 The ops agent (optional)

A **second, separate** Claude that can look after the system **but never touch the worker's work**, and the worker can't reach it.

```mermaid
flowchart LR
    You["📱 You"] -- "Remote Control" --> Ops["🛠️ ops Claude<br/>(user 'ops')"]
    Ops -- "read tools: auto" --> R["status · GPU · logs ·<br/>proxy log · disk"]
    Ops -- "manage tools: ⚠️ ask you" --> M["restart worker / vLLM ·<br/>switch memory profile ·<br/>security updates"]
    M -- "exact sudo commands only" --> Sys["systemd"]
    Worker["🧰 worker"] -. "❌ blocked" .-> Ops
```

| Rule | How it's enforced | Source |
|---|---|---|
| Can only reach Anthropic | nftables: UID `ops` → only proxy 3129, which allows only Anthropic domains | [^nft] |
| No general shell | Managed settings **deny** `Bash`, `Edit`, `Write`, `WebFetch`. It works only through `spark-ops` MCP tools | [^perm] |
| Read tools run freely, manage tools ask | `allow` read tools; `ask` manage tools. Checked deny → ask → allow, first match wins | [^perm] |
| Manage tools are narrow | Each runs **one exact command** through a sudoers entry for user `ops` | — |
| Can't be prompt-injected through the web | It has no browser and no web fetch. It does read logs, which may contain text the worker saw on websites, so **manage actions always ask** | — |

Host-side policy for the ops user, in the host's `/etc/claude-code/managed-settings.json`. The worker never sees this file; it has its own policy, mounted from `/etc/spark/worker-policy/`:
```json
{
  "permissions": {
    "deny":  ["Bash", "Edit", "Write", "WebFetch"],
    "allow": ["mcp__spark_ops__system_status", "mcp__spark_ops__logs", "mcp__spark_ops__gpu_status"],
    "ask":   ["mcp__spark_ops__restart_service", "mcp__spark_ops__set_memory_profile", "mcp__spark_ops__apply_security_updates"],
    "disableBypassPermissionsMode": "disable"
  },
  "allowManagedHooksOnly": true
}
```
`disableBypassPermissionsMode` and the `mcp__server__tool` rule format are documented settings[^perm].

> [!NOTE]
> `spark-ops` is a small MCP server you build later (Phase 9 of the [plan](00-plan.md)). Until then, Cockpit covers the same jobs by hand.

---

## 5.5 Using the Spark from Claude Code on your Mac (later)

Your Mac's Claude Code can **use the Spark's GPU without getting a shell on it**, through a `spark-gpu` MCP server published only on your tailnet.

```mermaid
sequenceDiagram
    autonumber
    participant M as 💻 Mac Claude Code
    participant G as GitHub
    participant S as spark-gpu MCP<br/>(tailnet only)
    participant W as 🧰 worker sandbox

    M->>G: git push branch
    M->>S: run_job(repo, branch, "python train.py")
    S->>W: clone branch into /workspace/jobs/JOB_ID, run
    W-->>S: logs · metrics
    M->>S: job_status / job_logs
    S-->>M: results
```

| Piece | Fact | Source |
|---|---|---|
| Add it on the Mac | `claude mcp add --transport http spark-gpu https://spark.<tailnet>.ts.net:8443/mcp` | [^mcp] |
| Publish only on the tailnet | `tailscale serve --bg --https=8443 http://127.0.0.1:<port>` | [^serve] |
| Only you can call it | The server checks the `Tailscale-User-Login` header that `serve` adds. Tailscale **doesn't add it for tagged devices**, so the Spark itself can't call it | [^serve-id] |

> [!NOTE]
> ⚠️ **Verify on your box:** Tailscale documents no port limits for `serve` (Funnel is limited to 443/8443/10000)[^serve-id][^funnel]. 8443 is used here because it's valid for both.

---

[^rc]: Claude Code, *Remote Control* — https://code.claude.com/docs/en/remote-control
[^limits]: Claude Help Center, *Usage limits* — https://support.claude.com/en/articles/11145838
[^ck-run]: Cockpit, *Running Cockpit* — https://cockpit-project.org/running.html
[^ck-pkg]: Ubuntu packages, *cockpit-podman* — https://packages.ubuntu.com/search?keywords=cockpit-podman&searchon=names&suite=all&section=all
[^ck-pr]: cockpit-podman PR #2024, *Support connecting to other users* — https://github.com/cockpit-project/cockpit-podman/pull/2024
[^ck-104]: cockpit-podman release 104 — https://github.com/cockpit-project/cockpit-podman/releases/tag/104
[^ck-ws]: Ubuntu manpages, *cockpit-ws(8)* — https://manpages.ubuntu.com/manpages/noble/man8/cockpit-ws.8.html
[^ck-listen]: Cockpit guide, *Listening port* — https://docs.cockpit-project.org/cockpit-guide/363/guide/listen.html
[^ck-conf]: Ubuntu manpages, *cockpit.conf(5)* — https://manpages.ubuntu.com/manpages/noble/man5/cockpit.conf.5.html
[^ck-proxy]: Cockpit wiki, *Proxying Cockpit over NGINX* — https://github.com/cockpit-project/cockpit/wiki/Proxying-Cockpit-over-NGINX
[^serve]: Tailscale, *tailscale serve* — https://tailscale.com/kb/1242/tailscale-serve
[^serve-id]: Tailscale, *Serve (identity headers)* — https://tailscale.com/kb/1312/serve
[^funnel]: Tailscale, *Funnel* — https://tailscale.com/kb/1223/funnel
[^nft]: nftables wiki, *Configuring chains* — https://wiki.nftables.org/wiki-nftables/index.php/Configuring_chains
[^perm]: Claude Code, *Permissions* — https://code.claude.com/docs/en/permissions
[^mcp]: Claude Code, *MCP* — https://code.claude.com/docs/en/mcp
