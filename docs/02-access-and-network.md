# 2. Access & Network

**In short:** Tailscale is the everyday way in. Cloudflare Tunnel and the home LAN are backups. Your router has **no port forwards**, and the Spark sits on its own VLAN.

---

## 2.1 The four paths

```mermaid
flowchart TB
    subgraph Away["Away from home"]
        P["📱 iPhone"]
        M["💻 Mac"]
    end
    subgraph AtHome["At home"]
        ML["💻 Mac on home Wi-Fi"]
    end

    P -->|"Claude app"| RC["① Remote Control<br/>(Anthropic)"]
    M -->|"claude.ai/code"| RC
    P -->|"Tailscale app"| TS["② Tailscale tailnet"]
    M -->|"Tailscale"| TS
    M -->|"cloudflared"| CF["③ Cloudflare Tunnel<br/>+ Access login"]
    ML -->|"plain SSH"| LAN["④ Home LAN<br/>(Mac's fixed IP only)"]

    RC --> Spark[("DGX Spark")]
    TS --> Spark
    CF --> Spark
    LAN --> Spark
```

| If this breaks… | …use this instead |
|---|---|
| Tailscale | Remote Control (phone), Cloudflare (Mac), LAN (home) |
| Cloudflare | Tailscale, Remote Control |
| Anthropic | Tailscale or LAN for SSH and dashboards |
| Home internet | LAN, when you're at home |

---

## 2.2 Tailscale: the daily path

### Why Tailscale
- Traffic is **end-to-end encrypted with WireGuard**. Tailscale's relay servers (DERP) **cannot decrypt** it[^derp].
- **Nothing is opened to the internet.** Devices connect peer-to-peer, using UDP 41641 by default[^ports].
- NVIDIA documents Tailscale as the remote-access option for DGX Spark[^nv-ts].

### Plan facts
| | Personal plan |
|---|---|
| Price | $0, **non-commercial use only**[^pricing] |
| Users / devices | Up to 6 users, unlimited user devices, 50 tagged devices included[^pricing] |
| Tailnet Lock | ✅ available on Personal[^lock] |
| Network flow logs | ❌ Premium and Enterprise only[^flow] (not needed here) |

### What Tailscale can and can't see
| | Can Tailscale see it? |
|---|---|
| Contents of your SSH sessions, web pages, files | **No**, WireGuard is end-to-end[^derp] |
| Device names, IPs, who is online, which devices connect | **Yes**, this metadata is needed to coordinate |
| Client diagnostic logs | **Yes by default.** You can opt out (below)[^logs] |

### Policy: deny by default
A new tailnet starts with an **allow-all** rule. **Replace it**[^acls].

```jsonc
{
  "tagOwners": { "tag:spark": ["autogroup:admin"] },

  // Only you can reach the Spark, and only on these ports.
  "grants": [
    { "src": ["<you@example.com>"], "dst": ["tag:spark"], "ip": ["tcp:22", "tcp:443", "tcp:8443"] }
  ],

  // Tailscale refuses to save a policy that breaks these tests.
  "tests": [
    { "src": "<you@example.com>", "accept": ["tag:spark:22"] }
  ]
}
```

- `"ip": ["tcp:22"]` is valid grant syntax[^grants].
- If a test fails, **Tailscale rejects the policy change**, so you can't lock yourself out by mistake[^syntax].
- There's no rule that lets the Spark *start* connections to your other devices. A compromised Spark can't reach your laptop or phone.
- **Tagged devices** (the Spark) have **no key expiry by default** and **no user identity**[^tags].

### Tailnet Lock
Even if Tailscale's coordination server were compromised, it couldn't add a device to your tailnet.
- Needs **at least 2 signing devices** (up to 20). Use your **Mac + iPhone**. iOS can sign; Android can't[^lock].
- `tailscale lock init` creates **10 disablement secrets**. Any one of them turns the lock off. **If you lose all of them, the tailnet may be unrecoverable**[^lock]. Store them in Apple Passwords **and** on paper.

### Settings on the Spark
| Setting | How | Source |
|---|---|---|
| Join with tag | `sudo tailscale up --advertise-tags=tag:spark` (the tag must exist in `tagOwners`) | [^tags] |
| Auto-update | `sudo tailscale set --auto-update` | [^update] |
| Opt out of log upload | Add `TS_NO_LOGS_NO_SUPPORT=true` to `/etc/default/tailscaled`, then restart `tailscaled` | [^logs] |

> [!NOTE]
> Opting out of logs means Tailscale support can't use them to help you troubleshoot[^logs].

---

## 2.3 Cloudflare Tunnel + Access: the backup SSH path

```mermaid
sequenceDiagram
    autonumber
    participant Mac as 💻 Mac (ssh + cloudflared)
    participant CF as ☁️ Cloudflare Access
    participant IdP as 🔑 Login account B<br/>(passkey)
    participant T as cloudflared on Spark<br/>(outbound tunnel)
    participant S as sshd on Spark

    Mac->>CF: ssh spark-cf (ProxyCommand: cloudflared access ssh)
    CF->>IdP: Who is this?
    IdP-->>CF: You, with passkey ✅
    CF->>T: Allowed: forward the TCP stream
    T->>S: localhost:22
    S-->>Mac: SSH key check (Touch ID) 🔐
    Note over Mac,S: The SSH session stays encrypted end-to-end between Mac and Spark
```

### Facts that shape the setup
| Fact | Source |
|---|---|
| Zero Trust **Free** covers up to **50 users** at $0. Onboarding **still asks for a payment method** (you're not charged) | [^cf-setup] |
| Your domain must use **Cloudflare nameservers** (full setup). Partial/CNAME setup is Business and Enterprise only | [^partial] |
| Install the tunnel with `sudo cloudflared service install <TUNNEL_TOKEN>`. **The token is a secret**: anyone with it can run your tunnel | [^tunnel][^tokens] |
| `cloudflared` 2025.6.1+ accepts `--token-file`, which keeps the token off the command line | [^tokens] |
| ARM64 `.deb` packages and the apt repo `pkg.cloudflare.com` exist | [^downloads] |
| Client side: `ProxyCommand cloudflared access ssh --hostname %h` | [^cf-ssh] |
| Access **denies by default**. You add one **Allow** policy for your own email | [^cf-policies] |

### Our choices (and why)
1. **Create the Access application *before* the public hostname.** Cloudflare's guide does it the other way round and notes the hostname is public in between[^tunnel]. Doing Access first closes that gap.
2. **Keep the "browser-rendered SSH" feature off.** In that mode, Cloudflare itself takes part in the SSH session[^cf-browser], so treat it as able to see the session. With plain `cloudflared access ssh`, your SSH encryption runs end-to-end.
3. **Log in with a different account from Tailscale.** If one account is lost or hacked, the other path still works.
4. **Use a hard-to-guess subdomain**, e.g. `ssh-<random>.<your-domain>`.

### Mac SSH config (template)
```sshconfig
Host spark-cf
  HostName ssh-<random>.<your-domain>
  ProxyCommand /opt/homebrew/bin/cloudflared access ssh --hostname %h
  User youradmin
```

---

## 2.4 Home LAN: the "internet is down" path

- When you're home, Tailscale usually connects **directly over the LAN**. Check with `tailscale ping spark`[^conn].
  ⚠️ **Verify on your box:** Tailscale's docs describe NAT traversal but don't promise a direct LAN path[^conn].
- If the Spark is on its own VLAN, the router may block the direct path and Tailscale falls back to a relay. To allow it, let **UDP 41641** through from your main network to the Spark, in that direction only.
- **Plain LAN SSH** (no Tailscale) is allowed **only from your Mac's fixed IP**:

```bash
sudo ufw allow from <mac-lan-ip> to any port 22 proto tcp
```

---

## 2.5 Firewall summary (Spark)

| Direction | Rule | Why |
|---|---|---|
| Inbound | Deny all by default | No exposed services |
| Inbound | Allow TCP 22, 443, 8443 on `tailscale0` | SSH, Cockpit and tools through Tailscale |
| Inbound | Allow TCP 22 from `<mac-lan-ip>` | LAN backup path |
| Outbound | Allowed for system services | Updates, Tailscale, Cloudflare |
| Outbound | **Per-user lock** for `agent`, `inference`, `ops`, `finance` and `finreport` (nftables) | See [Worker sandbox §4.5](04-worker-sandbox.md#45-network-allowlist) and [Finance vault §9.6](09-finance-vault.md#96-locking-it-down) |

**Router:** turn **UPnP off**, add **no port forwards**, put the Spark on its **own VLAN**, and allow only main network → Spark (never the reverse).

**3D printer:** the Bambu P1S joins the **Spark's isolated network**. Allow **Mac → printer** so Bambu Studio can send jobs. The worker can't reach the printer, and the printer can't reach the Spark's services. See [3D printing §11.8](11-3d-printing.md#118-network).

---

[^derp]: Tailscale, *DERP servers* — https://tailscale.com/kb/1232/derp-servers
[^ports]: Tailscale, *Firewall ports* — https://tailscale.com/kb/1082/firewall-ports
[^nv-ts]: NVIDIA, *DGX Spark Tailscale playbook* — https://github.com/NVIDIA/dgx-spark-playbooks/tree/main/nvidia/playbook-tailscale
[^pricing]: Tailscale, *Pricing* — https://tailscale.com/pricing ; *Pricing v4* — https://tailscale.com/blog/pricing-v4
[^lock]: Tailscale, *Tailnet Lock* — https://tailscale.com/kb/1226/tailnet-lock
[^flow]: Tailscale, *Network flow logs* — https://tailscale.com/kb/1219/network-flow-logs
[^logs]: Tailscale, *Logging* — https://tailscale.com/kb/1011/log-mesh-traffic
[^acls]: Tailscale, *Access control* — https://tailscale.com/kb/1018/acls
[^grants]: Tailscale, *Grants syntax* — https://tailscale.com/kb/1538/grants-syntax
[^syntax]: Tailscale, *Policy file syntax (tests)* — https://tailscale.com/kb/1337/policy-syntax
[^tags]: Tailscale, *Tags* — https://tailscale.com/kb/1068/tags
[^update]: Tailscale, *Update Tailscale* — https://tailscale.com/kb/1067/update
[^conn]: Tailscale, *Connection types* — https://tailscale.com/kb/1257/connection-types
[^cf-setup]: Cloudflare, *Zero Trust setup* — https://developers.cloudflare.com/cloudflare-one/setup/
[^partial]: Cloudflare, *Partial (CNAME) setup* — https://developers.cloudflare.com/dns/zone-setups/partial-setup/
[^tunnel]: Cloudflare, *Create a remotely-managed tunnel* — https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/get-started/create-remote-tunnel/
[^tokens]: Cloudflare, *Tunnel tokens* — https://developers.cloudflare.com/tunnel/reference/tunnel-tokens/
[^downloads]: Cloudflare, *cloudflared downloads* — https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/
[^cf-ssh]: Cloudflare, *SSH with cloudflared* — https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/use-cases/ssh/ssh-cloudflared-authentication/
[^cf-policies]: Cloudflare, *Access policies* — https://developers.cloudflare.com/cloudflare-one/access-controls/policies/
[^cf-browser]: Cloudflare, *Browser-rendered terminal* — https://developers.cloudflare.com/cloudflare-one/access-controls/applications/non-http/browser-rendering/ ; https://blog.cloudflare.com/browser-ssh-terminal-with-auditing
