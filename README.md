# Home AI Hub

A secure, always-on AI coding box at home, built on an **NVIDIA DGX Spark**.

A Claude Code agent lives on the Spark 24/7. It writes and tests code and uses the Spark's GPU. You control it from your **iPhone** or **Mac**, from anywhere, with **no ports open to the internet**.

> [!IMPORTANT]
> This repository is **public**. It contains designs and templates only.
> Real values (domain, tailnet name, IPs, keys, tokens) use placeholders like `<your-domain>` and `<tailnet>`, and never get committed.

---

## The idea in one picture

```mermaid
flowchart LR
    subgraph You["📱 💻 You (anywhere)"]
        Phone["iPhone<br/>Claude app · Tailscale · Blink"]
        Mac["Mac<br/>Browser · Terminal · Claude Code"]
    end

    subgraph Cloud["☁️ Services in the middle"]
        Anthropic["Anthropic<br/>(Claude models +<br/>Remote Control)"]
        TS["Tailscale<br/>(private network)"]
        CF["Cloudflare<br/>(backup SSH path)"]
    end

    subgraph Home["🏠 Home — DGX Spark (own VLAN, no open ports)"]
        Worker["🧰 Worker agent<br/>Claude Code in a sandbox<br/>+ full GPU"]
        Ops["🛠️ Ops agent<br/>(optional)"]
        Console["Cockpit<br/>web console"]
        GPU["🟩 Local models<br/>(vLLM)"]
    end

    Phone -- "chat & approve" --> Anthropic
    Mac -- "chat & approve" --> Anthropic
    Anthropic <-- "outbound only" --> Worker
    Anthropic <-- "outbound only" --> Ops
    Phone -- "SSH · dashboards" --> TS --> Console
    Mac -- "SSH · dashboards" --> TS
    Mac -- "backup SSH" --> CF --> Home
    Worker --> GPU
```

**Two simple rules:**
- **Talking to Claude** goes through **Anthropic** (Remote Control). The Spark only makes outbound connections.
- **Direct access** (SSH, dashboards) goes through **Tailscale**, with **Cloudflare** as a backup.

---

## What makes it safe

| Layer | What protects you |
|---|---|
| **Network** | No open ports. Private network (Tailscale) with deny-by-default rules and Tailnet Lock. |
| **Host** | Key-only SSH, firewall, automatic security updates, separate VLAN. |
| **Agent** | Runs in a rootless container as a user with no admin rights. Sees only its workspace. Can only reach an allowlist of websites. |
| **Secrets** | SSH keys locked in your devices' Secure Enclave. Everything else in Apple Passwords. |
| **Finance data** | Bank data from Plaid stays in an encrypted vault Claude can't reach. Claude sees only cleaned rows and totals (`P2P Transfer - [PERSON]`, `-$45.00`). |
| **Recovery** | Several independent ways in, hourly snapshots, offsite backups, a tested runbook. |

---

## Documents

Read in this order:

| # | Document | What it covers |
|---|---|---|
| 0 | [**Setup plan**](docs/00-plan.md) | Step-by-step checklist to build everything |
| 1 | [Architecture](docs/01-architecture.md) | The big picture: parts, users, and how they connect |
| 2 | [Access & network](docs/02-access-and-network.md) | Tailscale, Cloudflare Tunnel, home LAN, firewall |
| 3 | [Host](docs/03-host.md) | Hardening the Spark, memory safety, updates |
| 4 | [Worker sandbox](docs/04-worker-sandbox.md) | The agent's container: GPU, RAM, CPU, network allowlist |
| 5 | [Control plane](docs/05-control-plane.md) | Using it from iPhone and Mac; the optional ops agent |
| 6 | [Identity & secrets](docs/06-identity-and-secrets.md) | Passkeys, Secure Enclave SSH keys, Apple Passwords |
| 7 | [Recovery](docs/07-recovery.md) | What to do when something breaks |
| 8 | [Threat model](docs/08-threat-model.md) | What can go wrong and what stops it |
| 9 | [Finance vault](docs/09-finance-vault.md) | Bank data through Plaid, local sanitizer, cleaned-only reports for Claude |
| 10 | [Redaction service](docs/10-redaction-service.md) | Reusable, AI-led local redaction behind a fixed validator, with one profile per feature |
| 11 | [3D printing](docs/11-3d-printing.md) | From photos to a checked, sliced file for the Bambu P1S. You start every print |

Every factual claim links to its source. Points that could not be confirmed from official docs are marked **⚠️ Verify on your box**.

---

## Cost

| Item | Cost |
|---|---|
| Tailscale Personal, Cloudflare Zero Trust Free, Cloudflare R2 (first 10 GB) | $0 / month |
| Your existing domain | already owned |
| Claude | your subscription (Pro or higher is needed for Remote Control) |
