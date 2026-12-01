# 1. Architecture

**In short:** One DGX Spark runs a sandboxed Claude Code worker around the clock. Each job on the box runs as its own Linux user, so a problem in one part can't spread to the others. You reach it through three independent paths.

---

## 1.1 The hardware

| Part | DGX Spark spec |
|---|---|
| Chip | NVIDIA GB10 Grace Blackwell[^hw] |
| CPU | 20 Arm cores (10 × Cortex-X925 + 10 × Cortex-A725), **aarch64**[^hw] |
| Memory | **128 GB unified** LPDDR5x, **shared by CPU and GPU**, 273 GB/s[^hw] |
| Storage | 1 TB or 4 TB NVMe, self-encrypting[^hw] |
| Network | 10 GbE, 2 × ConnectX-7 (QSFP), Wi-Fi 7[^hw] |
| OS | DGX OS, based on Ubuntu 24.04, with CUDA and the NVIDIA Container Toolkit preinstalled[^sw][^ctk] |

> [!NOTE]
> Partners also sell a **64 GB** GB10 model[^64gb]. All memory numbers in these docs assume **128 GB**. On a 64 GB unit, roughly halve them.

**Why unified memory matters:** CPU RAM and GPU memory come from **one pool**. "Giving the agent RAM" and "giving the GPU memory for training" use the same budget, so the two are planned together (see [Host](03-host.md#33-memory-safety)).

---

## 1.2 The parts

```mermaid
flowchart TB
    subgraph Spark["DGX Spark — DGX OS (Ubuntu 24.04)"]
        direction TB

        subgraph U1["👤 youradmin — the only user with sudo"]
            SSHD["sshd<br/>(key-only)"]
            Cockpit["Cockpit + cockpit-podman<br/>127.0.0.1:9090"]
        end

        subgraph U2["👤 agent — no sudo"]
            Worker["🧰 worker container<br/>(rootless Podman)<br/>Claude Code + CUDA/PyTorch<br/>sees only /workspace"]
        end

        subgraph U3["👤 inference — no sudo"]
            VLLM["🟩 vLLM container<br/>(rootless Podman)<br/>127.0.0.1:8000"]
        end

        subgraph U4["👤 ops — limited sudo (optional)"]
            OpsAgent["🛠️ ops Claude Code<br/>+ spark-ops tools"]
        end

        subgraph Sys["⚙️ system services"]
            Proxy["Egress proxies<br/>tinyproxy :3128 (worker)<br/>tinyproxy :3129 (ops)"]
            NFT["nftables egress lock<br/>(per-user rules)"]
            TSd["tailscaled"]
            CFd["cloudflared"]
            Backup["restic backups<br/>(root only)"]
        end

        GPU[("🟩 GB10 GPU<br/>+ 128 GB unified memory")]
    end

    Worker -- "HTTPS via proxy" --> Proxy
    Worker -- "local models" --> VLLM
    OpsAgent -- "Anthropic only" --> Proxy
    Worker --- GPU
    VLLM --- GPU
    NFT -. "blocks everything else<br/>for agent / inference / ops" .- Worker
```

| Part | Runs as | Job | Can reach the internet? |
|---|---|---|---|
| **Worker** | `agent` (rootless container) | Write and test code, train and run on the GPU | Only allowlisted sites, through the proxy |
| **vLLM** | `inference` (rootless container) | Serve local models on `127.0.0.1:8000` | **No** (only replies to requests it receives) |
| **Ops agent** (optional) | `ops` | Read system status, restart services after your approval | Only Anthropic, through its own proxy |
| **Finance vault** | `finance` | Pull bank data from Plaid, keep it encrypted, sanitize it | Only Plaid, through its own proxy |
| **Finance reports** (MCP) | `finreport` | Serve **cleaned** finance data to Claude, read-only | **No** (only answers requests) |
| **Redaction service** | `redactor` | AI-led redaction for any vault, one profile per feature | **No.** Reached only through a Unix socket the worker can't open |
| **Cockpit** | system | Web console for you | Not exposed; reached via Tailscale |
| **Proxies + nftables** | system | Enforce each user's network allowlist | n/a |
| **tailscaled, cloudflared** | system | Remote access | Outbound only |
| **Backups** | root | Hourly local + nightly offsite | To your backup bucket only |

The finance parts are covered in [Finance vault](09-finance-vault.md) and [Redaction service](10-redaction-service.md).

---

## 1.3 How you reach it

```mermaid
flowchart LR
    Phone["📱 iPhone"]
    Mac["💻 Mac"]

    Phone -- "① Claude app<br/>(Remote Control)" --> A["Anthropic"]
    Mac -- "① claude.ai/code<br/>(Remote Control)" --> A
    A -- "outbound connection<br/>from the Spark" --> W["Worker / Ops agent"]

    Phone -- "② Tailscale" --> S["Spark: SSH · Cockpit"]
    Mac -- "② Tailscale" --> S
    Mac -- "③ Cloudflare Tunnel" --> S
    Mac -- "④ Home LAN" --> S
```

| # | Path | Used for | Depends on |
|---|---|---|---|
| ① | **Remote Control** | Talking to Claude, approving actions | Anthropic |
| ② | **Tailscale** | SSH, Cockpit, daily direct access | Tailscale + your login account A |
| ③ | **Cloudflare Tunnel + Access** | Backup SSH from the Mac | Cloudflare + your login account B |
| ④ | **Home LAN** | SSH when the internet is down | Being at home |

None of these paths share a single point of failure, so losing one never locks you out. Details in [Access & network](02-access-and-network.md).

---

## 1.4 Design principles

1. **No inbound ports.** Everything connects outward, or goes through Tailscale's encrypted peer-to-peer tunnel.
2. **Each job gets its own user.** The agent, local models, ops and admin are separate Linux users. Only `youradmin` has full sudo.
3. **The agent is sandboxed twice.** A rootless container, run by a user with no admin rights. It sees only its workspace.
4. **Deny by default on the network.** The agent can reach only an allowlist of sites. Kernel firewall rules enforce this, not the agent's good behavior.
5. **Anything the agent can break can be restored.** Hourly snapshots of its workspace, nightly offsite copies.
6. **Never a single way in.** Four independent paths, plus a written recovery plan.

---

[^hw]: NVIDIA, *DGX Spark hardware overview* — https://docs.nvidia.com/dgx/dgx-spark/hardware.html
[^sw]: NVIDIA, *DGX Spark porting guide: software requirements* — https://docs.nvidia.com/dgx/dgx-spark-porting-guide/latest/porting/software-requirements.html
[^ctk]: NVIDIA, *NVIDIA Container Runtime for Docker on DGX Spark* — https://docs.nvidia.com/dgx/dgx-spark/nvidia-container-runtime-for-docker.html
[^64gb]: NVIDIA blog, *DGX Spark 64 GB* — https://blogs.nvidia.com/blog/local-ai-dgx-spark-64GB-sync
