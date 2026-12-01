# 3. Host

**In short:** Lock the Spark down: key-only SSH, separate users, automatic security updates, and a deny-by-default firewall. Then guard against the one thing most likely to take it offline: **running out of unified memory**.

---

## 3.1 Users

| User | sudo? | Logs in by | Purpose |
|---|---|---|---|
| `youradmin` | ✅ full (password required) | SSH key from your **Mac only** | You. Setup, updates, recovery |
| `agent` | ❌ | SSH key from Mac or **iPhone** | Owns the worker container |
| `inference` | ❌ | never (no login) | Owns the vLLM container |
| `ops` *(optional)* | ⚠️ a short list of exact commands | never (no login) | Runs the ops agent |

**Never add `agent` to the `docker` group.** Docker-group access is effectively root, and Docker-published ports bypass UFW[^docker-fw].

---

## 3.2 SSH

`/etc/ssh/sshd_config.d/10-hardening.conf`:

```ini
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
AuthenticationMethods publickey
AllowUsers youradmin agent
```

All of these are standard `sshd_config` options[^sshd].

**Don't restrict `PubkeyAcceptedAlgorithms`.** The key types your devices create differ:
| Where the key lives | SSH key type | Source |
|---|---|---|
| macOS Tahoe built-in Secure Enclave key | `sk-ecdsa-sha2-nistp256@openssh.com` | [^tahoe] |
| Secretive app (macOS) | `ecdsa-sha2-nistp256` | [^secretive] |
| Backup key in Apple Passwords | `ssh-ed25519` | — |

The OpenSSH defaults already accept all of these[^sshd].

> [!WARNING]
> **NVIDIA Sync** signs in once with your password, then installs its own SSH key[^sync]. Check `~/.ssh/authorized_keys` and remove anything you don't recognize.

---

## 3.3 Memory safety

This is the **most important host topic**, because of how the Spark's memory works.

### What the sources say
| Finding | Source |
|---|---|
| `nvidia-smi` shows **"Memory-Usage: Not Supported"** on GB10. Use `free -h`, `htop` or the DGX Dashboard instead | [^known][^faq] |
| Users report CUDA allocations **bypassing** Docker `--memory` and systemd `MemoryMax` limits | [^runaway] |
| Users report the Spark **freezing instead of raising a CUDA out-of-memory error** | [^zombie] |
| Some apps aren't unified-memory-aware. NVIDIA's fix for "fails within capacity" is to drop the page cache: `sync; echo 3 > /proc/sys/vm/drop_caches` | [^vllm-ts] |

> [!IMPORTANT]
> **Container memory limits alone may not protect the Spark.** NVIDIA hasn't stated officially whether CUDA memory counts against cgroup limits. ⚠️ **Verify on your box** (test in [Worker §4.4](04-worker-sandbox.md#check-that-it-gets-everything)).

### Our layered defense

```mermaid
flowchart TB
    A["1️⃣ App-level caps<br/>e.g. vLLM --gpu-memory-utilization"] --> B
    B["2️⃣ Container memory cap<br/>(catches CPU-side runaway)"] --> C
    C["3️⃣ Headroom rule<br/>agent checks free -h before big jobs"] --> D
    D["4️⃣ If the box freezes anyway:<br/>hardware watchdog reboots it"] --> E
    E["5️⃣ After reboot: everything restarts itself<br/>(linger + Quadlet + Restart=always)"]
```

### Make freezes recover on their own
| Setting | What it does | Source |
|---|---|---|
| UEFI → Advanced → Power On Behavior → **After Power Loss = Auto Boot** (the default) | Powers back on after an outage | [^uefi] |
| `kernel.panic = 10` (in `/etc/sysctl.d/99-autoreboot.conf`) | Reboots 10 s after a kernel panic. `0` would hang forever | [^sysctl] |
| `RuntimeWatchdogSec=60` in `/etc/systemd/system.conf` | If the system stops responding for 60 s, the hardware watchdog reboots it. Uses `/dev/watchdog0`; **off by default** | [^watchdog] |

> [!WARNING]
> ⚠️ **Verify on your box:** the UEFI has a **Watchdog Timer** setting[^uefi]. Users report the Linux watchdog device comes from the `sbsa_gwdt` driver, and that if this driver is missing, the firmware watchdog **reboots the box every ~10–20 minutes**[^gwdt]. Check `ls /dev/watchdog*` and `lsmod | grep sbsa_gwdt` before setting `RuntimeWatchdogSec`.

### systemd-oomd
It's on by default on Ubuntu **Desktop**, but not installed on Server[^oomd]. DGX OS ships desktop packages[^sw], so check `systemctl status systemd-oomd`. It helps with ordinary memory pressure. **It won't fix a GPU-side freeze**, which is why the watchdog matters.

---

## 3.4 Disk

| Protection | How | Source |
|---|---|---|
| Root keeps working space | ext4 reserves **5%** of blocks for root by default | [^mke2fs] |
| Agent can't fill the disk | User quota on `agent`, e.g. 60% of the SSD, with `setquota` (`quota` package) | [^setquota] |

---

## 3.5 Updates

| What | How | Source |
|---|---|---|
| Security patches, automatically | `unattended-upgrades`. By default it installs **security updates only** and **doesn't reboot** on its own | [^unattended] |
| Everything else (OS, driver, firmware) | NVIDIA **strongly recommends the DGX Dashboard** for updates. Manual route: `apt update && apt dist-upgrade`, then `fwupdmgr refresh && fwupdmgr upgrade`, then reboot | [^updates] |
| When | Major releases come about twice a year (around Feb and Aug), with security patches in between. Pick a time you can deal with problems | [^updates] |

The **DGX Dashboard** is at `http://localhost:11000` and opens a **JupyterLab**, which means it can run code[^dash]. Reach it only through an SSH tunnel:
```bash
ssh -L 11000:localhost:11000 spark
```
⚠️ **Verify on your box:** the docs don't state which address it listens on[^dash]. Run `sudo ss -ltnp | grep 11000` and expect `127.0.0.1`.

---

## 3.6 Firmware security (optional)

- **Secure Boot is on by default**[^uefi-sec].
- The NVMe drive supports a TCG lock password. **If you lose it, the only fix is a PSID revert, which wipes the drive**[^uefi-sec][^recovery]. Skip this unless you need protection against physical theft.

---

[^docker-fw]: Docker, *Packet filtering and firewalls* — https://docs.docker.com/engine/network/packet-filtering-firewalls/
[^sshd]: OpenBSD, *sshd_config(5)* — https://man.openbsd.org/sshd_config
[^tahoe]: Community guide to macOS `sc_auth` + `ssh-keychain.dylib` — https://gist.github.com/arianvp/5f59f1783e3eaf1a2d4cd8e952bb4acf
[^secretive]: Secretive README & FAQ — https://github.com/maxgoedjen/secretive ; https://github.com/maxgoedjen/secretive/blob/main/FAQ.md
[^sync]: NVIDIA, *NVIDIA Sync connections* — https://docs.nvidia.com/sync/latest/connections.html
[^known]: NVIDIA, *DGX Spark known issues* — https://docs.nvidia.com/dgx/dgx-spark/known-issues.html
[^faq]: NVIDIA Developer Forums, *DGX Spark GB10 FAQ* — https://forums.developer.nvidia.com/t/dgx-spark-gb10-faq/347344
[^runaway]: NVIDIA Developer Forums, *UMA container memory runaway* — https://forums.developer.nvidia.com/t/urgent-dgx-spark-gb10-uma-nim-container-memory-runaway-all-limitation-parameters-invalid-memory-occupies-120gb/371180/1
[^zombie]: NVIDIA Developer Forums, *Spark becomes unresponsive instead of CUDA OOM* — https://forums.developer.nvidia.com/t/dgx-spark-becomes-unresponsive-zombie-instead-of-throwing-cuda-oom/353752
[^vllm-ts]: NVIDIA, *vLLM on Spark — troubleshooting* — https://build.nvidia.com/spark/vllm/troubleshooting
[^uefi]: NVIDIA, *DGX Spark UEFI: Advanced tab* — https://docs.nvidia.com/dgx/dgx-spark-uefi/advanced-tab.html
[^sysctl]: Linux kernel docs, *sysctl: kernel.panic* — https://docs.kernel.org/admin-guide/sysctl/kernel.html
[^watchdog]: systemd, *systemd-system.conf(5)* — https://www.freedesktop.org/software/systemd/man/latest/systemd-system.conf.html
[^gwdt]: Proxmox forum, *GB10 hard reset every 20 minutes; fix is loading sbsa_gwdt* — https://forum.proxmox.com/threads/pve-arm64-on-asus-gx10-gb10-hard-reset-every-20-minutes-fix-is-loading-sbsa_gwdt.186164/
[^oomd]: Ubuntu foundations bug list (systemd-oomd on Server vs Desktop) — https://lists.snapcraft.io/archives/foundations-bugs/2026-January/545245.html
[^sw]: NVIDIA, *DGX Spark software requirements* — https://docs.nvidia.com/dgx/dgx-spark-porting-guide/latest/porting/software-requirements.html
[^mke2fs]: Ubuntu manpages, *mke2fs(8)* — https://manpages.ubuntu.com/manpages/noble/man8/mke2fs.8.html
[^setquota]: Ubuntu manpages, *setquota(8)* — https://manpages.ubuntu.com/manpages/noble/man8/setquota.8.html
[^unattended]: Ubuntu Server docs, *Automatic updates* — https://ubuntu.com/server/docs/how-to/software/automatic-updates/
[^updates]: NVIDIA, *DGX Spark OS and component update* — https://docs.nvidia.com/dgx/dgx-spark/os-and-component-update.html
[^dash]: NVIDIA, *DGX Dashboard* — https://docs.nvidia.com/dgx/dgx-spark/dgx-dashboard.html
[^uefi-sec]: NVIDIA, *DGX Spark UEFI: Security tab* — https://docs.nvidia.com/dgx/dgx-spark-uefi/security-tab.html
[^recovery]: NVIDIA, *DGX Spark system recovery* — https://docs.nvidia.com/dgx/dgx-spark/system-recovery.html
