# 4. Worker Sandbox

**In short:** The worker is Claude Code in a **rootless Podman container** with the **whole GPU**, plenty of RAM and CPU, and **one folder** (`/workspace`). Its only route to the internet is a proxy that allows a short list of sites, and the kernel enforces that. Inside this box it can work on its own, 24/7.

---

## 4.1 Two walls

```mermaid
flowchart TB
    subgraph Host["DGX Spark host"]
        subgraph Wall1["🧱 Wall 1 — Linux user 'agent' (no sudo, no docker group)"]
            subgraph Wall2["🧱 Wall 2 — rootless Podman container 'worker'"]
                CC["Claude Code<br/>(non-root inside too)"]
                Tools["git · Python · CUDA · PyTorch"]
                WS[("/workspace")]
            end
        end
        Other["Everything else:<br/>SSH keys · other users · system files ·<br/>Tailscale · Cockpit · backups"]
    end
    GPU[("🟩 GPU")]
    Wall2 --- GPU
    Wall2 -. "❌ can't see or reach" .-> Other
```

- **Wall 1:** a rootless container runs as the `agent` user. Even "root" inside the container is just `agent` on the host, with no admin rights.
- **Wall 2:** the container mounts only `/workspace`, its own home folder, and a read-only policy folder. All extra capabilities are dropped (`DropCapability=ALL`, `NoNewPrivileges=true`)[^quadlet].

---

## 4.2 Resources

| Resource | Worker gets | Kept for the host | Setting |
|---|---|---|---|
| **GPU** | **All of it** | — | `AddDevice=nvidia.com/gpu=all` (CDI)[^cdi] |
| **Memory cap** | **112 GB** (Full profile) / **80 GB** (Shared profile) | ~8 GB | `--memory`[^podrun] |
| **CPU** | **18 of 20 cores** | 2 cores | `--cpus=18`[^podrun] |
| **Shared memory** (`/dev/shm`) | **16 GB** | — | `ShmSize=16g` (the default is only 64 MB, too small for PyTorch DataLoader workers)[^podrun] |
| **Processes** | 16,384 | — | `PidsLimit=16384`[^quadlet] |
| **Locked memory** | unlimited | — | `Ulimit=memlock=-1:-1`. Rootless containers can't exceed the user's host limit, so raise that too (§4.3)[^podrun] |

### Memory profiles

| Profile | vLLM (local models) | Worker cap | Use it for |
|---|---|---|---|
| **Full** (default) | stopped | 112 GB | Training, big experiments |
| **Shared** | running, `--gpu-memory-utilization 0.30`[^vllm-pb] | 80 GB | Coding while local models serve requests |

When the [redaction service](10-redaction-service.md#104-where-it-runs) runs, it needs **~10 GB** of its own. Take that out of the worker's cap: **102 GB** (Full) or **70 GB** (Shared).

```mermaid
pie showData
    title "Shared profile — 128 GB unified memory"
    "Host reserve" : 8
    "vLLM (~30%)" : 38
    "Worker" : 82
```

> [!IMPORTANT]
> The container memory cap reliably limits **CPU-side** memory. Whether it also limits **GPU (CUDA)** allocations on unified memory is **not officially documented**, and users report it doesn't[^runaway]. Use app-level caps and the watchdog too (see [Host §3.3](03-host.md#33-memory-safety)).

---

## 4.3 One-time host preparation

| Step | Command / file | Why | Source |
|---|---|---|---|
| Check the Podman version | `podman --version` | Stock Ubuntu 24.04 ships **4.9.3**. These docs work on 4.9 (no 5.x-only keys) | [^pkg] |
| GPU device spec | NVIDIA Container Toolkit **1.18+** regenerates `/var/run/cdi/nvidia.yaml` automatically through `nvidia-cdi-refresh` on driver updates and reboots. On older versions, run `sudo nvidia-ctk cdi generate --output=/var/run/cdi/nvidia.yaml` after every driver update | Otherwise the container loses its GPU after a driver update | [^cdi] |
| Old GPU hook | If `oci-nvidia-hook.json` exists, remove it | It conflicts with CDI | [^cdi] |
| Keep services running with no one logged in | `sudo loginctl enable-linger agent` | Rootless services otherwise stop when you log out | [^linger] |
| CPU limits | Already work: Ubuntu 24.04's systemd delegates `pids memory cpu` to users. Add a drop-in only if you need `cpuset`/`io` | `--cpus` needs the `cpu` controller | [^delegate] |
| Locked memory | `/etc/security/limits.d/agent.conf`: `agent - memlock unlimited` (applied through `pam_limits` in `systemd-user`) | Rootless `--ulimit` can't exceed this | [^podrun][^pam] |
| Disk quota | `setquota` on `agent` | It can't fill the disk | [^setquota] |

---

## 4.4 The service file (Quadlet)

Save as `/home/agent/.config/containers/systemd/worker.container`[^quadlet]:

```ini
[Unit]
Description=Claude Code worker (sandboxed)

[Container]
Image=localhost/claude-worker:latest
ContainerName=worker

# GPU
AddDevice=nvidia.com/gpu=all
SecurityLabelDisable=true

# Identity: same unprivileged UID as 'agent', never root
UserNS=keep-id
DropCapability=ALL
NoNewPrivileges=true

# Network: pasta, with the gateway address mapped to the host's loopback
Network=pasta:--map-gw

# Files: only these
Volume=%h/workspace:/workspace
Volume=%h/worker-home:/home/worker
Volume=%h/models:/models
Volume=/etc/spark/worker-policy:/etc/claude-code:ro
Volume=/etc/spark/print-profiles:/profiles:ro
Environment=HOME=/home/worker
Environment=HF_HOME=/models/hf

# Resources
ShmSize=16g
PidsLimit=16384
Ulimit=memlock=-1:-1
Ulimit=stack=67108864:67108864
PodmanArgs=--memory=112g --memory-swap=112g --cpus=18

Exec=/usr/local/bin/worker-entrypoint

[Service]
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

**Notes**
- On Podman 4.9 the `Memory=` key doesn't exist, so the memory cap goes in `PodmanArgs`. On Podman 5+ you can use `Memory=112g`[^quadlet][^quadlet49].
- Setting `--memory-swap` equal to `--memory` means **no swap**. Podman's docs say the value "must be larger", but the runtime (crun) accepts equal values and sets swap to 0[^podrun][^crun]. ⚠️ **Verify on your box.**
- **Quadlet units can't be `systemctl enable`d.** The `[Install]` section makes them start at boot. Load and start with `systemctl --user daemon-reload` and `systemctl --user start worker`[^quadlet].
- On Podman 4.9 the default rootless network is **slirp4netns**, not pasta, so `Network=pasta…` is set explicitly[^quadlet49][^podrun].

### Entry point (inside the image)
```sh
#!/bin/sh
# /usr/local/bin/worker-entrypoint
# The default gateway is mapped to the host's 127.0.0.1 (pasta --map-gw).
GW=$(ip route | awk '/^default/ {print $3; exit}')
export HTTPS_PROXY="http://$GW:3128" HTTP_PROXY="http://$GW:3128" NO_PROXY="$GW"
export LOCAL_LLM_URL="http://$GW:8000/v1"   # vLLM, when running
cd /workspace
exec claude remote-control --permission-mode bypassPermissions
```
- `--map-gw` makes the container's gateway address point at the host's loopback[^passt][^podrun]. ⚠️ **Verify on your box** with your Podman/passt version.
- Claude Code supports `HTTPS_PROXY`/`HTTP_PROXY`/`NO_PROXY`. **SOCKS isn't supported**[^cc-net].

### The image
| Part | Choice | Source |
|---|---|---|
| Base | `nvcr.io/nvidia/pytorch:25.11-py3`, NVIDIA's Spark PyTorch image. **Pin it by digest** | [^pt-pb] |
| Claude Code | Native installer (supports Linux ARM64) | [^cc-setup] |
| Extras | `git`, `iproute2` (entry point), `jq` (hook script), `uv` | — |
| User | Runs as the `agent` UID through `keep-id`. **Bypass mode is refused when running as root** | [^cc-dev] |

**Build as `youradmin`, then hand the image to `agent`.** `agent`'s network is locked down, so it can't pull images itself:
```bash
podman build -t claude-worker:latest .
podman save claude-worker:latest | sudo -iu agent podman load
```

### Check that it gets everything
```bash
# run as agent:  sudo -iu agent   (or: machinectl shell agent@)
podman exec worker nvidia-smi                       # GPU visible
podman exec worker python -c "import torch;print(torch.cuda.is_available(),torch.cuda.get_device_name(0))"
podman exec worker nproc                            # 18
podman exec worker cat /sys/fs/cgroup/memory.max    # 120259084288 (= 112 GiB)
podman exec worker df -h /dev/shm                   # 16G
```
**Memory test:** have the worker allocate ~90 GB on the GPU while you watch `free -h` on the host. If `memory.current` inside the container doesn't rise with GPU allocations, the container cap doesn't cover the GPU, and you rely on §3.3's other layers.

---

## 4.5 Network allowlist

```mermaid
flowchart LR
    subgraph C["worker container"]
        App["Claude Code · pip · git · curl"]
    end
    App -- "HTTPS_PROXY" --> Pasta["pasta<br/>(runs as UID agent)"]
    Pasta -- "127.0.0.1:3128 ✅" --> TP["tinyproxy (worker)<br/>allowlist only"]
    Pasta -- "127.0.0.1:8000 ✅" --> V["vLLM"]
    Pasta -- "127.0.0.1:8100 ✅" --> FR["finance-reports MCP<br/>(cleaned data only)"]
    Pasta -- "anything else ❌" --> NFT["nftables:<br/>DROP for UID agent"]
    TP -- "allowed hosts" --> Net(("Internet"))
    TP -- "other hosts → 403" --> X["blocked + logged"]
```

**Why the kernel enforces it:** pasta turns container traffic into normal sockets on the host, owned by the `agent` user[^passt]. A firewall rule that matches on the socket's user then applies to the **whole container**.
⚠️ **Verify on your box:** no official doc says this outright. Test it (below).

### Why nftables, not UFW rules
UFW's stock rules **accept loopback and established traffic before any custom rule**[^ufw]. Owner rules in UFW therefore can't stop `agent` from reaching *other* local services (Cockpit, DNS on `127.0.0.53`…). So we add a separate nftables table that runs **earlier** (priority −10). In nftables, a **drop is final** across all chains; an accept is not[^nft-chains][^nft-bug].

`/etc/spark/egress.nft`:
```
table inet spark_egress
delete table inet spark_egress
table inet spark_egress {
  chain output {
    type filter hook output priority -10; policy accept;

    # worker: only its proxy, vLLM, and the finance-reports MCP
    meta skuid "agent" ct state established,related accept
    meta skuid "agent" ip daddr 127.0.0.1 tcp dport { 3128, 8000, 8100 } accept
    meta skuid "agent" counter drop

    # vLLM: may answer requests, never start connections
    meta skuid "inference" ct state established,related accept
    meta skuid "inference" counter drop

    # ops agent: only its Anthropic-only proxy
    meta skuid "ops" ct state established,related accept
    meta skuid "ops" ip daddr 127.0.0.1 tcp dport 3129 accept
    meta skuid "ops" counter drop

    # finance vault and reports: see 09-finance-vault.md §9.6

    # redaction service: no network at all (Unix socket only)
    meta skuid "redactor" counter drop
  }
}
```
Load it with a small systemd unit (`nft -f /etc/spark/egress.nft`) that starts after the network.

> [!WARNING]
> **Don't put these rules in a file that starts with `flush ruleset`.** That wipes UFW's rules too. The `table … / delete table … / table {…}` pattern above replaces only this one table.

These rules apply to **every process run by that user**, including your own interactive shell when you SSH in as `agent`.

**DNS is blocked for `agent` on purpose.** DNS lookups can be used to sneak data out. Proxied tools don't need local DNS, because the proxy looks up names itself.

### The proxy
`/etc/tinyproxy/worker.conf` (second instance `ops.conf` on port 3129):
```
Port 3128
Listen 127.0.0.1
Allow 127.0.0.1
ConnectPort 443
FilterDefaultDeny Yes
FilterType ere
Filter "/etc/tinyproxy/worker-allow.txt"
LogFile "/var/log/tinyproxy/worker.log"
```
- Filters apply to HTTPS `CONNECT` hostnames. `FilterDefaultDeny Yes` turns the list into an **allowlist**[^tinyproxy][^reqs].
- **Anchor every pattern.** Unanchored, `github.com` would also match `github.com.evil.net`[^reqs].

`/etc/tinyproxy/worker-allow.txt`:
```
^api\.anthropic\.com$
^claude\.ai$
^claude\.com$
^platform\.claude\.com$
^downloads\.claude\.ai$
^github\.com$
^api\.github\.com$
^codeload\.github\.com$
^(.*\.)?githubusercontent\.com$
^pypi\.org$
^files\.pythonhosted\.org$
^registry\.npmjs\.org$
^huggingface\.co$
^conda\.anaconda\.org$
```
- The first five are Claude Code's **required** domains[^cc-net].
- ⚠️ **Verify on your box:** Remote Control "travels through the Anthropic API"[^cc-rc]. No separate host is documented. Hugging Face downloads may also use CDN hosts. **Watch the proxy log for blocked hosts** and add only what you need.

### Test it
```bash
podman exec worker curl -sI https://api.anthropic.com | head -1          # allowed
podman exec worker curl -sI https://example.com | head -1                # 403 from proxy
podman exec worker curl -s --noproxy '*' -m 5 https://1.1.1.1 || echo "blocked ✅"
sudo nft list table inet spark_egress                                     # counters rising on drops
```

### What's left
Allowed sites could still carry data out (for example, pushing to GitHub). So:
- **Give the worker no secrets** beyond its Claude login and a **fine-grained GitHub token** limited to the repos it needs[^gh-pat].
- Turn on **branch protection** for `main` (block force-push and deletion), and give the token **no admin permission**[^gh-branch].
- Anthropic's own docs warn that bypass mode doesn't stop a malicious project from taking whatever is inside the container, **including the Claude credentials**[^cc-dev].

---

## 4.6 Claude Code inside the container

| Topic | What to do | Source |
|---|---|---|
| **Login** | One time: `podman exec -it worker claude`, then `/login`. **Remote Control needs this login.** A `claude setup-token` token can't establish Remote Control | [^cc-auth][^cc-rc] |
| **Login expiry** | Check with `claude auth status --text`. Renew with `/login`. When the login expires, Remote Control disconnects | [^cc-auth] |
| **Trust the folder** | Run `claude` interactively in `/workspace` once to trust it. Otherwise `claude remote-control` exits with "Workspace not trusted" | [^cc-rc] |
| **Remote Control server** | `claude remote-control` hosts several sessions (default up to 32) that you open from the Claude app or claude.ai/code | [^cc-rc] |
| **Network outages** | Server mode exits after ~10 min offline. `Restart=always` brings it back. `--continue` resumes the last session | [^cc-rc] |
| **Permission mode** | `bypassPermissions` **inside this container only**. Anthropic documents it as fine for unattended use in an isolated container | [^cc-dev] |
| **Don't set** | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`: it **turns Remote Control off** | [^cc-rc] |
| **Policy file** | `/etc/claude-code/managed-settings.json` inside the container, mounted **read-only** from the host's `/etc/spark/worker-policy/`. It must be **readable** by the container user; if it can't be read, Claude starts *without* it | [^cc-managed] |
| **Privacy** | While Remote Control is connected, session transcripts are stored on Anthropic's servers | [^cc-rc] |

### Policy for the worker
On the host it lives in `/etc/spark/worker-policy/` (root-owned, readable by `agent`). Inside the container it's mounted read-only at `/etc/claude-code/`, the path Claude Code reads[^cc-managed]. It's kept separate from the host's own `/etc/claude-code/`, which holds the stricter **ops** policy ([Control plane §5.4](05-control-plane.md#54-the-ops-agent-optional)).

`managed-settings.json`:
```json
{
  "allowManagedHooksOnly": true,
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash",
        "hooks": [{ "type": "command", "command": "/etc/claude-code/hooks/block-destructive.sh" }] }
    ]
  }
}
```
- `allowManagedHooksOnly` blocks hooks from users, projects and plugins. A malicious repo can't add its own[^cc-hooks].
- A PreToolUse hook that **exits with code 2** blocks the command, and its error text is shown to Claude[^cc-hooks].

`hooks/block-destructive.sh` catches honest mistakes. **It's not a security boundary**; the sandbox is:
```sh
#!/bin/sh
cmd=$(jq -r '.tool_input.command // ""')
if echo "$cmd" | grep -Eq 'rm -rf (/|~|\$HOME)( |$)|mkfs|dd if=|git push (-f|--force)|:\(\)\{'; then
  echo "Blocked a destructive command. Ask the user first." >&2
  exit 2
fi
```

---

## 4.7 vLLM (local models)

Runs as user `inference` in its own rootless container:

```ini
# /home/inference/.config/containers/systemd/vllm.container
[Container]
Image=nvcr.io/nvidia/vllm@sha256:<digest>
ContainerName=vllm
AddDevice=nvidia.com/gpu=all
SecurityLabelDisable=true
Network=pasta
PublishPort=127.0.0.1:8000:8000
Volume=/srv/models:/models:ro
ShmSize=16g
Exec=vllm serve /models/<model> --gpu-memory-utilization 0.30 --port 8000

[Service]
Restart=always
```
- Image: NVIDIA's Spark vLLM playbook uses `nvcr.io/nvidia/vllm:26.10.pre1-py3` for 128 GB units. Some of its other examples use community images. **Use `nvcr.io` and pin the digest**[^vllm-pb].
- **No outbound internet** (nftables). `youradmin` downloads models into `/srv/models`, which the container sees read-only.
- Rootless Podman publishes ports in userspace and **writes no host firewall rules**, unlike Docker[^docker-fw][^ufw].

---

## 4.8 Workspace safety net

| Layer | What | Source |
|---|---|---|
| Hourly | restic snapshot of `/home/agent/workspace` to a **root-only** local repository | [^restic] |
| Nightly | restic copy to Cloudflare R2 | [^restic][^r2] |
| Per edit | Claude's `/rewind` checkpoints. They cover Claude's file edits, **not** files changed only by shell commands | [^cc-ckpt] |
| Git | Push often; branch protection on the remote | [^gh-branch] |

---

[^quadlet]: Podman, *podman-systemd.unit(5)* — https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html
[^quadlet49]: Podman v4.9.3, *podman-systemd.unit(5)* — https://docs.podman.io/en/v4.9.3/markdown/podman-systemd.unit.5.html
[^podrun]: Podman, *podman-run(1)* — https://docs.podman.io/en/latest/markdown/podman-run.1.html
[^crun]: crun source, *cgroup-resources.c* — https://github.com/containers/crun/blob/main/src/libcrun/cgroup-resources.c
[^cdi]: NVIDIA Container Toolkit, *CDI support* — https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html
[^pkg]: Ubuntu packages, *podman (noble)* — https://packages.ubuntu.com/noble/podman
[^linger]: systemd, *loginctl(1)* — https://www.freedesktop.org/software/systemd/man/latest/loginctl.html ; Podman troubleshooting — https://github.com/containers/podman/blob/main/troubleshooting.md
[^delegate]: Ubuntu noble systemd, *user@.service.in* — https://git.launchpad.net/ubuntu/+source/systemd/plain/units/user@.service.in?h=ubuntu/noble-updates
[^pam]: Ubuntu noble systemd, *pam.d/systemd-user* — https://git.launchpad.net/ubuntu/+source/systemd/plain/debian/extra/pam.d/systemd-user?h=ubuntu/noble-updates
[^setquota]: Ubuntu manpages, *setquota(8)* — https://manpages.ubuntu.com/manpages/noble/man8/setquota.8.html
[^passt]: passt/pasta manual — https://passt.top/builds/latest/web/passt.1.html
[^ufw]: Ubuntu manpages, *ufw-framework(8)* — https://manpages.ubuntu.com/manpages/noble/man8/ufw-framework.8.html ; stock rules — https://git.launchpad.net/ufw/plain/conf/before.rules
[^nft-chains]: nftables wiki, *Configuring chains* — https://wiki.nftables.org/wiki-nftables/index.php/Configuring_chains
[^nft-bug]: netfilter bugzilla #1758 (accept is not final across base chains; drop is) — https://lists.netfilter.org/pipermail/netfilter-buglog/2024-July/005854.html
[^tinyproxy]: Ubuntu manpages, *tinyproxy.conf(5)* — https://manpages.ubuntu.com/manpages/noble/man5/tinyproxy.conf.5.html
[^reqs]: tinyproxy source, *reqs.c* (filter applied to CONNECT host) — https://github.com/tinyproxy/tinyproxy/blob/master/src/reqs.c
[^cc-net]: Claude Code, *Network configuration* — https://code.claude.com/docs/en/network-config
[^cc-setup]: Claude Code, *Setup* — https://code.claude.com/docs/en/setup
[^cc-dev]: Claude Code, *Development containers* — https://code.claude.com/docs/en/devcontainer
[^cc-auth]: Claude Code, *Authentication* — https://code.claude.com/docs/en/authentication
[^cc-rc]: Claude Code, *Remote Control* — https://code.claude.com/docs/en/remote-control
[^cc-managed]: Claude Code, *Managed settings* — https://code.claude.com/docs/en/managed-settings
[^cc-hooks]: Claude Code, *Hooks* — https://code.claude.com/docs/en/hooks
[^cc-ckpt]: Claude Code, *Checkpointing* — https://code.claude.com/docs/en/checkpointing
[^pt-pb]: NVIDIA, *DGX Spark PyTorch playbook* — https://github.com/NVIDIA/dgx-spark-playbooks/tree/main/nvidia/playbook-pytorch-fine-tune
[^vllm-pb]: NVIDIA, *DGX Spark vLLM playbook* — https://github.com/NVIDIA/dgx-spark-playbooks/tree/main/nvidia/playbook-vllm
[^runaway]: NVIDIA Developer Forums, *UMA container memory runaway* — https://forums.developer.nvidia.com/t/urgent-dgx-spark-gb10-uma-nim-container-memory-runaway-all-limitation-parameters-invalid-memory-occupies-120gb/371180/1
[^docker-fw]: Docker, *Packet filtering and firewalls* — https://docs.docker.com/engine/network/packet-filtering-firewalls/
[^gh-pat]: GitHub, *Managing personal access tokens* — https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens
[^gh-branch]: GitHub, *About protected branches* — https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches
[^restic]: restic, *Preparing a new repository* — https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html
[^r2]: Cloudflare, *R2 pricing* — https://developers.cloudflare.com/r2/pricing/
