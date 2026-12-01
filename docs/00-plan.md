# 0. Setup Plan

**In short:** 14 phases, about **2.5 days** in total. Phases 12 (finance) and 13 (3D printing) are independent of each other. Phases 0–4 alone give you secure remote access. Each phase links to the design doc that explains the *why*.

```mermaid
flowchart LR
    P0["0 · Prepare<br/>accounts & keys"] --> P1["1 · Home<br/>network"] --> P2["2 · Host<br/>base"] --> P3["3 · Tailscale"] --> P4["4 · Backup<br/>paths"]
    P4 --> P5["5 · Memory &<br/>resilience"] --> P6["6 · Egress<br/>lock"] --> P7["7 · Worker<br/>sandbox"] --> P8["8 · Local<br/>models"]
    P8 --> P9["9 · Control<br/>plane"] --> P10["10 · Backups"] --> P11["11 · Verify"]
    P11 --> P12["12 · Finance<br/>vault"]
    P11 --> P13["13 · 3D<br/>printing"]
    P12 -.-> L["Later: ops agent ·<br/>Mac GPU tools"]

    classDef core fill:#e3f2fd,stroke:#1565c0
    class P0,P1,P2,P3,P4 core
```

> [!TIP]
> Blue phases (0–4) = secure remote access. Stop there if you're short on time; nothing is exposed while you finish the rest.

---

## Phase 0 · Prepare accounts and keys (~1 h)
*Design: [Identity & secrets](06-identity-and-secrets.md)*

- [ ] Apple Account: turn on **Advanced Data Protection**, and print the **recovery key** onto paper.
- [ ] iPhone: turn on **Stolen Device Protection**; set a long passcode.
- [ ] Pick **account A** (Tailscale login) and **account B** (Cloudflare Access login): two *different* providers, each secured with a **passkey**.
- [ ] Mac: create the main SSH key in the **Secure Enclave** (macOS built-in or Secretive), with Touch ID required.
- [ ] Mac: create the **backup ed25519 key**. Store it plus its passphrase in Apple Passwords, then delete the files.
- [ ] iPhone: install **Tailscale**, **Blink** and **Claude**. In Blink, **Generate SE Key**. Set **Require Face ID** on all three apps.
- [ ] Domain: make sure it uses **Cloudflare nameservers** (full setup).
- [ ] Claude: a **Pro or higher** plan (Remote Control doesn't work with API keys).

## Phase 1 · Home network (~30 min)
*Design: [Access §2.5](02-access-and-network.md#25-firewall-summary-spark)*

- [ ] Put the Spark on its **own VLAN** (or the guest network), with a fixed address.
- [ ] Router: **UPnP off**, **no port forwards**. Allow main network → Spark only.
- [ ] Optional: allow **UDP 41641** main network → Spark, so Tailscale can connect directly at home.
- [ ] UEFI: confirm **After Power Loss = Auto Boot**.

## Phase 2 · Host base (~1–1.5 h)
*Design: [Host](03-host.md)*

- [ ] Update: `sudo apt update && sudo apt dist-upgrade`, or use the DGX Dashboard.
- [ ] Confirm `unattended-upgrades` is on (security updates only, no auto-reboot).
- [ ] Create users `agent`, `inference` and `ops` (no sudo).
- [ ] Add SSH keys: Mac + backup → `youradmin`; Mac + iPhone → `agent`.
- [ ] Add `/etc/ssh/sshd_config.d/10-hardening.conf`. **Test from a second terminal before closing the first.**
- [ ] Remove any SSH keys you don't recognize, e.g. NVIDIA Sync's if you don't use Sync.
- [ ] UFW: deny inbound; allow 22/443/8443 on `tailscale0`; allow 22 from `<mac-lan-ip>`.
- [ ] Check what's listening: `sudo ss -tulpn`. Only SSH and `127.0.0.1` services should show. Confirm the Dashboard (port 11000) is on loopback.

## Phase 3 · Tailscale (~45 min)
*Design: [Access §2.2](02-access-and-network.md#22-tailscale-the-daily-path)*

- [ ] Sign up with **account A**. Install on the Spark, Mac and iPhone.
- [ ] Replace the default allow-all policy with the **deny-by-default** policy, including **tests**.
- [ ] `sudo tailscale up --advertise-tags=tag:spark`
- [ ] `sudo tailscale set --auto-update`
- [ ] Add `TS_NO_LOGS_NO_SUPPORT=true` to `/etc/default/tailscaled`, then restart `tailscaled`.
- [ ] **Tailnet Lock:** `tailscale lock init` with Mac + iPhone as signers. Save the 10 disablement secrets (Apple Passwords + paper).
- [ ] Test: `ssh spark` from the Mac; Blink → `agent@spark` from the iPhone.

## Phase 4 · Backup paths (~45 min)
*Design: [Access §2.3–2.4](02-access-and-network.md#23-cloudflare-tunnel--access-the-backup-ssh-path)*

- [ ] Cloudflare Zero Trust Free: sign up (it asks for a card; you're not charged). Add **account B** as the login method.
- [ ] Create the **Access application first**: `ssh-<random>.<your-domain>`, with an Allow policy for your email.
- [ ] Install `cloudflared` from `pkg.cloudflare.com`. Create the tunnel and route the hostname → `ssh://localhost:22`.
- [ ] Mac: add `spark-cf` and `spark-lan` to `~/.ssh/config`.
- [ ] Root cron job: the `tailscaled` watchdog line ([Recovery §7.2](07-recovery.md#72-what-recovers-by-itself)).
- [ ] **Test with Tailscale off:** `ssh spark-cf` works.

## Phase 5 · Memory & resilience (~30 min)
*Design: [Host §3.3–3.4](03-host.md#33-memory-safety)*

- [ ] `kernel.panic = 10` in `/etc/sysctl.d/99-autoreboot.conf`
- [ ] Check `ls /dev/watchdog*` and `lsmod | grep sbsa_gwdt`. **Only if present**, set `RuntimeWatchdogSec=60`.
- [ ] `systemctl status systemd-oomd`, and turn it on if it's available.
- [ ] Disk quota for `agent` (`quota` package, `setquota`).

## Phase 6 · Egress lock (~45 min)
*Design: [Worker §4.5](04-worker-sandbox.md#45-network-allowlist)*

- [ ] Install tinyproxy. Create the two instances: `worker` on :3128 (allowlist) and `ops` on :3129 (Anthropic only). Anchor every pattern.
- [ ] Create `/etc/spark/egress.nft` plus a systemd unit to load it. **No `flush ruleset`.**
- [ ] Test as `agent`: `curl` to the proxy works; a direct connection to anything else fails; the drop counters rise.

## Phase 7 · Worker sandbox (~1.5–2 h)
*Design: [Worker sandbox](04-worker-sandbox.md)*

- [ ] `podman --version`. Install Podman and passt if missing.
- [ ] GPU devices: confirm `nvidia-cdi-refresh` is present (toolkit 1.18+), or generate `/var/run/cdi/nvidia.yaml` yourself.
- [ ] `sudo loginctl enable-linger agent`. Add the memlock limit in `/etc/security/limits.d/agent.conf`.
- [ ] Build the worker image as `youradmin` (NGC PyTorch base, **pinned digest**). `podman save | sudo -iu agent podman load`.
- [ ] Write the worker's managed settings and hook script in `/etc/spark/worker-policy/` (root-owned, **readable** by `agent`). It's mounted into the container as `/etc/claude-code/`.
- [ ] Add the Quadlet `worker.container`. Run `systemctl --user daemon-reload` and `systemctl --user start worker`.
- [ ] One time: `podman exec -it worker claude`, then **`/login`** and **trust `/workspace`**.
- [ ] Create a GitHub **fine-grained token** (only the repos it needs, no admin permission). Turn on **branch protection**.
- [ ] Run the checks: `nvidia-smi`, `torch.cuda`, `nproc`, `memory.max`, `/dev/shm`.
- [ ] Run the **memory test** and record whether GPU allocations count against the container's limit.
- [ ] Open the worker from the **Claude app** on your phone.

## Phase 8 · Local models (~45 min)
*Design: [Worker §4.7](04-worker-sandbox.md#47-vllm-local-models)*

- [ ] `sudo loginctl enable-linger inference`
- [ ] Pull the vLLM image (`nvcr.io`, **pinned digest**) as `youradmin`, then transfer it to `inference`.
- [ ] Download models into `/srv/models` as `youradmin`.
- [ ] Add the Quadlet `vllm.container` (port 8000 on loopback only, `--gpu-memory-utilization 0.30`).
- [ ] Test from the worker: `curl $LOCAL_LLM_URL/models`.

## Phase 9 · Control plane (~45 min)
*Design: [Control plane](05-control-plane.md)*

- [ ] `sudo apt install -t noble-backports cockpit cockpit-podman` (cockpit-podman must be **104+**).
- [ ] Bind Cockpit to localhost (`listen.conf`), then set `Origins` / `ProtocolHeader`.
- [ ] `sudo tailscale serve --bg --https=443 https+insecure://127.0.0.1:9090`
- [ ] Bookmark Cockpit in Safari on the iPhone and the Mac.
- [ ] Check that Podman → owner `agent` shows the worker and its restart button works.

## Phase 10 · Backups (~45 min)
*Design: [Worker §4.8](04-worker-sandbox.md#48-workspace-safety-net), [Recovery](07-recovery.md)*

- [ ] Create an R2 bucket and an API token. Set up a **billing alert**.
- [ ] Hourly: root restic job, `/home/agent/workspace` → local root-only repository.
- [ ] Nightly: restic → R2 (workspace, `/etc/ssh`, `/etc/claude-code`, `/etc/spark`, `/etc/tinyproxy`, Quadlet files, and later the encrypted `vault.db`).
- [ ] **Restore one folder** to prove it works.

## Phase 11 · Verify (~30 min)
*Design: [Threat model](08-threat-model.md)*

- [ ] From outside (phone on cellular), scan your home IP: **no open ports**.
- [ ] From the Spark, try to reach your Mac's tailnet IP: **fails**.
- [ ] As `agent`: `curl 127.0.0.1:9090` (Cockpit) is **blocked**.
- [ ] In the worker: try to read `/home/youradmin`: **not visible**.
- [ ] Run the quarterly drill from [Recovery §7.7](07-recovery.md#77-quarterly-drill-30-min) once.

## Phase 12 · Finance vault (~1 day, mostly building and reviewing code)
*Design: [Finance vault](09-finance-vault.md)*

**Accounts and keys**
- [ ] Create a Plaid Dashboard account with 2FA, and sign up for the **Trial** plan. Plan your **10 lifetime connections** before using them.
- [ ] Create users `finance` and `finreport` (no sudo, no login). Add their nftables rules. Add proxy **:3130** allowing only `production.plaid.com`.
- [ ] Store the Plaid keys and the `vault.db` key with `systemd-creds encrypt`. **Also save the `vault.db` key in Apple Passwords.**

**Build (Claude helps, without real data)**
- [ ] The worker writes the **redaction service** ([design](10-redaction-service.md)), the Plaid sync and the reports MCP, using **Plaid's sample JSON** (or Sandbox) and made-up strings.
- [ ] Create user `redactor` (no network, Unix socket, group `redact-clients` with `finance` in it). Give its small vLLM ~10 GB, and lower the worker's memory cap to match.
- [ ] Write the **finance profile** and your **deny list** (your name, family, address, employer) in `/etc/redactor/profiles/` **on the Spark only**, never in a repo.
- [ ] **You review** the code, especially the final validator. Then deploy it to `/opt/` (root-owned).

**Release gate**
- [ ] Label a **golden set** of a few hundred of your own transactions **on the Spark**.
- [ ] Run it: release only when **no sensitive span leaks**. Record the model and prompt versions.

**Go live**
- [ ] Install Presidio and spaCy models from local files, then **test the whole pipeline with networking off**.
- [ ] Link one bank through **Hosted Link** in your Mac browser.
- [ ] Run the first sync. **Check the withheld-rows log and spot-check `clean.db` yourself** before connecting Claude.
- [ ] Start `finance-reports` on `127.0.0.1:8100` and add it to the worker with `claude mcp add`.
- [ ] Test the boundary: ask Claude for "the account number" or "who I sent money to" and confirm it **can't** answer.

## Phase 13 · 3D printing (~half a day)
*Design: [3D printing](11-3d-printing.md)*

**Printer and network**
- [ ] Update the P1S firmware to **01.10.00.00 or later**. Keep it in its normal mode (**no Developer Mode**).
- [ ] Put the printer on the Spark's isolated network. Allow **Mac → printer**, and check that Bambu Studio on the Mac finds it.
- [ ] Update Bambu Studio on the Mac (anything newer than 2.1.1.52).
- [ ] Turn off location for the iPhone Camera, or remember **Share → Options → Location off**.

**In the worker image**
- [ ] Add `build123d`, `trimesh`, `manifold3d`, `pyrender`, `pillow-heif` and `exiftool` (pin the versions).
- [ ] Add the OrcaSlicer aarch64 AppImage, extracted (rootless containers usually have no FUSE).
- [ ] Add `^conda\.anaconda\.org$` to the worker allowlist if you use conda-forge.
- [ ] Add `build123d-mcp` to the worker with `claude mcp add`.

**Profiles and checks (you review)**
- [ ] Export your P1S printer, process and filament profiles. Put them in `/etc/spark/print-profiles/` (root-owned) and mount it **read-only**.
- [ ] Claude writes the inbox script (strip metadata, convert HEIC), the model checks and the **G-code checker**. **You review the G-code checker.**
- [ ] Test it: a G-code file with a 320 °C line or an `M500` must be **refused**.

**First print**
- [ ] A small calibration part: photo + one caliper measurement → model → previews → sliced file.
- [ ] `scp` it to the Mac, open it in Bambu Studio, print, **watch the first layer**.

**Later (optional)**
- [ ] Try **TRELLIS.2** for photo-to-mesh (needs custom CUDA builds for this GPU).
- [ ] Evaluate **SolidCraft**'s MCP server once it matures.

---

## Later (optional)

| Item | What | Design |
|---|---|---|
| **Ops agent** | Second Claude (user `ops`), Anthropic-only network, `spark-ops` MCP tools, approval for every change | [Control plane §5.4](05-control-plane.md#54-the-ops-agent-optional) |
| **Mac GPU tools** | `spark-gpu` MCP (`run_job`, `job_status`, `job_logs`) on the tailnet, with an identity-header check | [Control plane §5.5](05-control-plane.md#55-using-the-spark-from-claude-code-on-your-mac-later) |

---

## Maintenance

| How often | What |
|---|---|
| Weekly (5 min) | Skim Cockpit, the proxy's blocked-host log and the nftables drop counters |
| Monthly | Check updates ran; reboot during a quiet time if needed; `claude auth status` |
| Twice a year | NVIDIA major release (around Feb/Aug), applied through the DGX Dashboard in a maintenance window |
| Quarterly | Recovery drill; rotate the GitHub token and the tunnel token |
| Monthly (finance) | Review the sanitizer's withheld-rows log and `[OTHER MERCHANT]` list; check my.plaid.com for connections you don't expect |
