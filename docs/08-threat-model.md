# 8. Threat Model

**In short:** The biggest realistic risks are (1) **someone else using one of your accounts**, (2) **the agent being tricked** by content it reads (prompt injection), and (3) **the box freezing** from memory exhaustion. Each one is covered by at least two independent layers.

---

## 8.1 Layers of defense

```mermaid
flowchart LR
    subgraph L1["1 · Internet edge"]
        a1["No open ports"]
        a2["UPnP off"]
    end
    subgraph L2["2 · Private network"]
        b1["Tailscale deny-by-default"]
        b2["Tailnet Lock"]
        b3["Cloudflare Access + passkey"]
    end
    subgraph L3["3 · Host"]
        c1["Key-only SSH<br/>(Secure Enclave)"]
        c2["Separate users"]
        c3["Own VLAN"]
    end
    subgraph L4["4 · Agent sandbox"]
        d1["Rootless container"]
        d2["Only /workspace"]
        d3["Kernel egress lock<br/>+ proxy allowlist"]
    end
    subgraph L5["5 · Recovery"]
        e1["Hourly + offsite backups"]
        e2["Watchdog · auto-restart"]
        e3["4 access paths"]
    end
    L1 --> L2 --> L3 --> L4 --> L5
```

---

## 8.2 Threats and what stops them

| # | Threat | Stopped by | Still possible? |
|---|---|---|---|
| 1 | **Internet scans and attacks** | No inbound ports. Rootless Podman writes no firewall rules[^docker-fw] | Effectively none |
| 2 | **Stolen password** | No passwords for SSH or login accounts. Secure Enclave keys + passkeys | — |
| 3 | **Tailscale login account hacked** | Tailnet Lock blocks new devices[^lock]. SSH still needs your device key | The attacker could change your ACLs; Tailnet Lock and SSH keys still hold |
| 4 | **Tailscale's own servers compromised** | Tailnet Lock[^lock]. WireGuard end-to-end encryption[^derp] | Metadata exposure |
| 5 | **Cloudflare login hacked** | SSH key still required. Rotate the tunnel token[^tokens] | — |
| 6 | **Apple Account hacked** | Advanced Data Protection, Stolen Device Protection[^sdp]. Main SSH keys never leave your devices | ⚠️ the biggest single account; protect it hard |
| 7 | **Lost iPhone** | Face ID on apps[^faceid], Stolen Device Protection. The phone's key reaches only `agent` | — |
| 8 | **Prompt injection makes the agent misbehave** | Sandbox: it sees only `/workspace`, reaches only allowlisted sites, and holds no admin rights or secrets beyond its own | It can damage `/workspace` (restore from snapshot) or misuse allowed sites (fine-grained token, branch protection) |
| 9 | **Agent steals data** | Kernel egress lock + proxy allowlist. DNS blocked | Through an allowed site; limited by keeping secrets out of the container[^cc-dev] |
| 10 | **Malicious repo adds its own Claude hooks or settings** | `allowManagedHooksOnly`[^hooks]. Managed settings mounted read-only[^managed] | — |
| 11 | **Agent breaks out of the container** | It lands as unprivileged `agent`: no sudo, egress still locked | A further Linux privilege-escalation bug would be needed |
| 12 | **Agent reaches admin tools** (Cockpit, ops) | nftables drops `agent` → any local port except the proxy and vLLM. Tailscale identity header check[^serve-id] | — |
| 13 | **vLLM compromised by a malicious request** | Separate `inference` user, can't start outbound connections, models mounted read-only | — |
| 14 | **Box freezes (memory)** | App-level caps, headroom, watchdog reboot, auto-restart[^zombie] | Work in progress at the moment of the freeze |
| 15 | **Disk fills up** | User quota[^setquota]; ext4 root reserve[^mke2fs] | — |
| 16 | **Bad update** | Automatic installs are security updates only, no auto-reboot[^unattended] | Needs you at the box (System Repair)[^recovery] |
| 17 | **Leaked secret in this public repo** | `.gitignore`, placeholders only, review before every push | Human error, so always review the diff |
| 18 | **Untrusted container images** | Use `nvcr.io` images and **pin digests**. NVIDIA's own playbook also uses community images[^vllm-pb] | — |
| 19 | **Claude sees raw bank data** | The vault is a separate user with no route from the worker. The reports server can read **only** `clean.db`. AI-led redaction behind a fixed validator that fails closed ([Finance §9.4](09-finance-vault.md#94-the-sanitizer-ai-led)) | A pattern every detector misses; the golden-set release gate and the monthly review of withheld rows catch drift ([Redaction §10.6](10-redaction-service.md#106-measuring-it)) |
| 20 | **Claude reaches Plaid or the banks** | `plaid.com` isn't on the worker's allowlist. No Plaid keys are ever in the container | — |
| 21 | **Raw bank text passes through a shared model** | Redaction runs in its **own** service (user `redactor`, no network, Unix socket the worker can't open) with its own vLLM process, not the shared one | — |
| 22 | **Plaid tokens stolen from disk** | SQLCipher-encrypted `vault.db`. Key delivered by `systemd-creds` to the `finance` service only[^creds] | An attacker with root on the running box; respond with §9.9 |
| 23 | **Lost vault key, so backups can't be opened** | The `vault.db` key is also stored in Apple Passwords | — |
| 24 | **Prompt injection in raw data** (e.g. a payment memo saying "ignore instructions") | The redaction LLM answers only in a fixed JSON format; its spans are checked against the input; its output is re-checked by the fixed validator; AI can only hide more, never release[^owasp-llm01] | — |
| 25 | **Redaction model misses a name** | Three detectors merged (any flag hides). Deny list of known names. Zero misses on the golden set required before release. Withheld log reviewed monthly | A brand-new name in an unusual format; spot checks catch it |
| 26 | **Redaction model is down** | Fails closed: nothing new is published, old clean data stays as it was | Reports go stale until it's fixed |
| 27 | **Agent starts a print, or sends raw G-code** | The Spark has no printer access code. The worker can't reach the printer (nftables). The printer stays in authorized mode, no Developer Mode[^bambu-3p] | — |
| 28 | **Dangerous G-code** (extreme temperatures, out-of-bounds moves, saving settings, firmware update) | Fixed G-code checker; nothing goes to `prints/` unless it passes. Locked slicer profiles | A subtle mistake within limits; you review the previews and watch the first layer |
| 29 | **Malicious 3MF** (post-processing script) | Only Claude's own models are sliced; incoming 3MFs with their own settings or scripts are refused[^cve-prusa] | — |
| 30 | **GPS location in photos** | Camera location off or Share → Options; `exiftool -all=` on everything in the inbox | — |
| 31 | **Printer as a way into the network** | Isolated network; UFW blocks inbound on the Spark; firmware ≥ 01.10.00.00 | — |

---

## 8.3 Trust you accept

| You trust… | With… | Why it's acceptable |
|---|---|---|
| **Anthropic** | Your prompts, code and transcripts (stored while Remote Control is connected)[^rc] | It's the model provider; this is inherent to using Claude |
| **Tailscale** | Metadata: devices, IPs, connection times | Content is end-to-end encrypted[^derp]. Logs opt-out available[^logs] |
| **Cloudflare** | Metadata of backup SSH connections | Session stays end-to-end encrypted with plain `cloudflared access ssh` |
| **Apple** | Your secrets vault | End-to-end encrypted[^e2ee] |
| **NVIDIA** | Drivers, firmware, base images | Comes with the hardware |

---

[^docker-fw]: Docker, *Packet filtering and firewalls* — https://docs.docker.com/engine/network/packet-filtering-firewalls/
[^lock]: Tailscale, *Tailnet Lock* — https://tailscale.com/kb/1226/tailnet-lock
[^derp]: Tailscale, *DERP servers* — https://tailscale.com/kb/1232/derp-servers
[^tokens]: Cloudflare, *Tunnel tokens* — https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/
[^sdp]: Apple, *Stolen Device Protection* — https://support.apple.com/en-us/120340
[^faceid]: Apple, *Lock or hide an app* — https://support.apple.com/guide/personal-safety/ipsd0be4c185/web
[^cc-dev]: Claude Code, *Development containers* — https://code.claude.com/docs/en/devcontainer
[^hooks]: Claude Code, *Hooks* — https://code.claude.com/docs/en/hooks
[^managed]: Claude Code, *Managed settings* — https://code.claude.com/docs/en/managed-settings
[^serve-id]: Tailscale, *Serve (identity headers)* — https://tailscale.com/kb/1312/serve
[^zombie]: NVIDIA Developer Forums, *Spark unresponsive instead of CUDA OOM* — https://forums.developer.nvidia.com/t/dgx-spark-becomes-unresponsive-zombie-instead-of-throwing-cuda-oom/353752
[^setquota]: Ubuntu manpages, *setquota(8)* — https://manpages.ubuntu.com/manpages/noble/man8/setquota.8.html
[^mke2fs]: Ubuntu manpages, *mke2fs(8)* — https://manpages.ubuntu.com/manpages/noble/man8/mke2fs.8.html
[^unattended]: Ubuntu Server docs, *Automatic updates* — https://ubuntu.com/server/docs/how-to/software/automatic-updates/
[^recovery]: NVIDIA, *DGX Spark system recovery* — https://docs.nvidia.com/dgx/dgx-spark/system-recovery.html
[^vllm-pb]: NVIDIA, *DGX Spark vLLM playbook* — https://github.com/NVIDIA/dgx-spark-playbooks/tree/main/nvidia/playbook-vllm
[^rc]: Claude Code, *Remote Control* — https://code.claude.com/docs/en/remote-control
[^logs]: Tailscale, *Logging* — https://tailscale.com/kb/1011/log-mesh-traffic
[^e2ee]: Apple, *iCloud data security overview* — https://support.apple.com/en-us/102651
[^creds]: systemd, *systemd-creds(1)* — https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html
[^owasp-llm01]: OWASP GenAI, *LLM01:2025 Prompt Injection* — https://genai.owasp.org/llmrisk/llm01-prompt-injection/
[^bambu-3p]: Bambu Lab wiki, *Third-party integration* — https://wiki.bambulab.com/en/software/third-party-integration
[^cve-prusa]: NVD, *CVE-2023-47268* — https://nvd.nist.gov/vuln/detail/CVE-2023-47268
