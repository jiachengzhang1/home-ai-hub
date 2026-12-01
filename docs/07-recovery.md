# 7. Recovery

**In short:** Keep several independent ways in, make the Spark recover by itself whenever it can, keep backups you've actually restored, and practice every quarter.

---

## 7.1 "I can't reach the Spark": start here

```mermaid
flowchart TD
    Start(["Can't reach the Spark"]) --> Q1{"Does Remote Control<br/>work in the Claude app?"}
    Q1 -- Yes --> T1["Spark is up and online.<br/>Problem is Tailscale or SSH.<br/>→ try Cloudflare: ssh spark-cf"]
    Q1 -- No --> Q2{"Does ssh spark-cf<br/>(Cloudflare) work?"}
    Q2 -- Yes --> T2["Spark is up.<br/>Problem is Anthropic or the worker.<br/>→ check Anthropic's status page,<br/>restart worker"]
    Q2 -- No --> Q3{"Are you at home?"}
    Q3 -- Yes --> Q4{"Does ssh spark-lan work?"}
    Q4 -- Yes --> T3["Home internet or router problem.<br/>→ fix the router / ISP"]
    Q4 -- No --> T4["Spark frozen or off.<br/>→ wait ~2 min for the watchdog,<br/>then press the power button"]
    Q3 -- No --> T5["Probably a home power or internet outage,<br/>or the Spark is frozen.<br/>→ wait: it reboots and reconnects by itself.<br/>If not, someone at home must check it"]
```

---

## 7.2 What recovers by itself

| Failure | Automatic recovery | Source |
|---|---|---|
| Power outage | UEFI **After Power Loss = Auto Boot** (the default) | [^uefi] |
| Kernel panic | `kernel.panic = 10`: reboots 10 s later | [^sysctl] |
| Total freeze (e.g. unified memory exhausted) | Hardware watchdog through `RuntimeWatchdogSec` ⚠️ *verify that `/dev/watchdog0` exists* | [^wd][^gwdt] |
| Worker or vLLM crash | Quadlet `Restart=always` | [^quadlet] |
| Remote Control server exits after ~10 min offline | `Restart=always` restarts it | [^rc] |
| Services after a reboot | Linger + Quadlet `WantedBy=default.target` | [^linger][^quadlet] |
| `tailscaled` stuck | Root cron job: `*/10 * * * * tailscale status >/dev/null 2>&1 \|\| systemctl restart tailscaled` | — |
| Bad Tailscale policy edit | Policy **tests** make Tailscale refuse the change | [^ts-tests] |

---

## 7.3 Lost or stolen devices

| Device | Do this (from any browser or device) |
|---|---|
| **iPhone** | 1. Find My → mark as lost or erase. 2. Tailscale admin console → remove the device. 3. claude.ai → sign out of all sessions. 4. From the Mac: delete the phone's key from `agent`'s `authorized_keys`. |
| **Mac** | 1. Find My → erase (its Secure Enclave key dies with it). 2. Tailscale admin console → remove the device. 3. On another computer: use the **backup SSH key** from Apple Passwords to log in as `youradmin`. 4. Remove the old Mac's key, create new keys, and **replace the backup key**. |

**Tailnet Lock:** if you lose too many signing devices, use one of the **disablement secrets** (Apple Passwords or paper)[^lock].

---

## 7.4 Account problems

| Situation | Response |
|---|---|
| **Account A** (Tailscale login) hacked or lost | Use Cloudflare or Remote Control meanwhile. Recover the account, then review ACLs and devices. Tailnet Lock stops rogue devices from joining, and SSH still needs your device key[^lock]. |
| **Account B** (Cloudflare login) hacked or lost | Use Tailscale meanwhile. Delete the tunnel or create a new token (rotating means reinstalling the `cloudflared` service)[^tokens]. Recover the account. |
| **Apple Account** hacked or locked out | Recover with the **paper recovery key**. Your Mac's Secure Enclave key still works while you have the Mac. Afterwards, **change everything stored in Apple Passwords**. |
| **Claude login expired** | Remote Control disconnects. SSH in and run `/login` inside the worker[^auth]. |
| GitHub token, R2 keys or tunnel token leaked | Revoke at the provider, create new ones, and update the Spark as `youradmin`. |
| **Plaid secret or vault data leaked**, or the Spark is compromised | Rotate the Plaid secret in the Dashboard. Invalidate or remove each bank connection. Check **my.plaid.com** for connections you don't expect. Details in [Finance vault §9.9](09-finance-vault.md#99-if-something-goes-wrong). |

---

## 7.5 The Spark itself

| Situation | What to do | Source |
|---|---|---|
| The agent damaged its workspace | Restore from the hourly restic snapshot | [^restic] |
| A bad update broke the driver or boot | **Needs you at the box.** Try NVIDIA's non-destructive **System Repair** first | [^recovery] |
| Disk failure or OS beyond repair | **Recovery USB** (16 GB+), Founders Edition only; partner units use their maker's image. **This erases the internal SSD.** Then re-run setup and restore data | [^recovery] |
| **Suspected break-in** | 1. **Cut it off:** remove it in the Tailscale console, delete the Cloudflare tunnel, revoke its Claude, GitHub and R2 credentials. 2. Unplug its network cable. 3. Wipe and rebuild. Restore **data only** (no programs) from a backup made **before** the suspected date. 4. Change every secret that was ever on the box. | [^recovery] |

---

## 7.6 Recovery kit (prepare once)

| Where | What |
|---|---|
| **Apple Passwords** | Backup SSH key + passphrase, `youradmin` password, Tailnet Lock disablement secrets, restic password, R2 keys, tunnel token, **`vault.db` key** |
| **Paper at home** | Apple Account recovery key, GitHub/Google recovery codes, one Tailnet Lock disablement secret, restic password |
| **This repo** (public) | Designs and templates with placeholders |
| **Private store** (private repo or encrypted R2) | Real config files with real values |

---

## 7.7 Quarterly drill (~30 min)

- [ ] Turn Tailscale off on the Mac and confirm `ssh spark-cf` works.
- [ ] Use Remote Control from your phone with Wi-Fi **off** (cellular).
- [ ] At home, confirm `ssh spark-lan` works.
- [ ] Restore one folder from a restic snapshot.
- [ ] Log in with the backup SSH key from Apple Passwords.
- [ ] Check `claude auth status --text` in the worker.
- [ ] Read the proxy log and nftables drop counters for surprises.

A backup you've never restored and a path you've never tested are hopes, not plans.

---

[^uefi]: NVIDIA, *DGX Spark UEFI: Advanced tab* — https://docs.nvidia.com/dgx/dgx-spark-uefi/advanced-tab.html
[^sysctl]: Linux kernel docs, *sysctl: kernel.panic* — https://docs.kernel.org/admin-guide/sysctl/kernel.html
[^wd]: systemd, *systemd-system.conf(5)* — https://www.freedesktop.org/software/systemd/man/latest/systemd-system.conf.html
[^gwdt]: Proxmox forum, *GB10 sbsa_gwdt watchdog* — https://forum.proxmox.com/threads/pve-arm64-on-asus-gx10-gb10-hard-reset-every-20-minutes-fix-is-loading-sbsa_gwdt.186164/
[^quadlet]: Podman, *podman-systemd.unit(5)* — https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html
[^rc]: Claude Code, *Remote Control* — https://code.claude.com/docs/en/remote-control
[^linger]: systemd, *loginctl(1)* — https://www.freedesktop.org/software/systemd/man/latest/loginctl.html
[^ts-tests]: Tailscale, *Policy file syntax (tests)* — https://tailscale.com/kb/1337/policy-syntax
[^lock]: Tailscale, *Tailnet Lock* — https://tailscale.com/kb/1226/tailnet-lock
[^tokens]: Cloudflare, *Tunnel tokens* — https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/
[^auth]: Claude Code, *Authentication* — https://code.claude.com/docs/en/authentication
[^restic]: restic documentation — https://restic.readthedocs.io/en/stable/030_preparing_a_new_repo.html
[^recovery]: NVIDIA, *DGX Spark system recovery* — https://docs.nvidia.com/dgx/dgx-spark/system-recovery.html
