# 6. Identity & Secrets

**In short:** No hardware keys to buy. SSH keys live in your devices' **Secure Enclave**, and everything else lives in **Apple Passwords**, synced end-to-end encrypted through iCloud. Two **different login accounts** protect the two access paths. Your **Apple Account** becomes the most important account, so it gets the strongest protection.

---

## 6.1 Where every secret lives

| Secret | Where | Synced to iCloud? | Source |
|---|---|---|---|
| **Main SSH key (Mac)** | Mac **Secure Enclave**: macOS built-in, or the Secretive app | **No.** It can't be exported, by design | [^tahoe][^secretive] |
| **Phone SSH key** (user `agent` only) | iPhone **Secure Enclave**, generated in Blink ("Generate SE Key") | **No.** It can't be extracted | [^blink] |
| **Backup SSH key** + passphrase | **Apple Passwords**, in an entry's Notes field | ✅ | [^pw][^pw-notes] |
| Login **account A** (Tailscale) | **Passkey** in Apple Passwords | ✅ | [^pw] |
| Login **account B** (Cloudflare Access) | **Passkey** in Apple Passwords | ✅ | [^pw] |
| `youradmin` password (sudo, Cockpit) | Apple Passwords | ✅ | [^pw] |
| Tailnet Lock disablement secrets | Apple Passwords **+ paper** | ✅ | [^lock] |
| restic password, R2 keys, tunnel token | Apple Passwords | ✅ | — |
| Plaid keys, `vault.db` key (on the Spark) | `systemd-creds` (encrypted with the Spark's host key), loaded only into the `finance` service | — | [^creds] |
| **Backup of the `vault.db` key** | Apple Passwords. Without it, backups of the vault can't be opened if the SSD dies | ✅ | [^creds] |
| Redaction deny lists and golden sets (your name, family, address, employer, labelled samples) | **On the Spark only** (`/etc/redactor/profiles/`, the vault), never in a repo | — | — |
| Apple Account recovery key | **Paper only** | — | [^adp] |

**Apple Passwords and Keychain are end-to-end encrypted** even without Advanced Data Protection[^e2ee].

---

## 6.2 What unlocks what

```mermaid
flowchart TB
    Apple["🍎 Apple Account<br/>(ADP · Stolen Device Protection)"]
    Apple --> PW["🔐 Apple Passwords"]
    PW --> A["Account A passkey"] --> TS["Tailscale → SSH · Cockpit"]
    PW --> B["Account B passkey"] --> CF["Cloudflare Access → backup SSH"]
    PW --> BK["Backup SSH key"] --> SSH["SSH as youradmin"]

    Mac["💻 Mac Secure Enclave<br/>(Touch ID)"] --> SSH
    Phone["📱 iPhone Secure Enclave<br/>(Face ID)"] --> SSHa["SSH as agent"]
    Claude["Claude account"] --> RC["Remote Control"]

    style Apple fill:#ffe0e0,stroke:#c00
```

> [!IMPORTANT]
> **Your Apple Account now holds the keys to almost everything.** If it's taken over, both login passkeys and the backup SSH key go with it. Protect it as described in §6.4.
> Even then, the attacker still needs **one of your physical devices** for the main SSH keys, because Secure Enclave keys never leave the device.

---

## 6.3 SSH keys

### Mac: two options

**Option 1, built into macOS Tahoe 26+.** Community-documented; Apple's references are the local `man sc_auth` and `man ssh-keychain`[^tahoe].
```bash
sc_auth create-ctk-identity -l ssh -k p-256-ne -t bio   # Secure Enclave key, Touch ID required
sc_auth list-ctk-identities -t ssh
ssh-keygen -w /usr/lib/ssh-keychain.dylib -K -N ""      # writes key stub + .pub
```
- Its SSH key type is `sk-ecdsa-sha2-nistp256@openssh.com`[^tahoe].
- Use `p-256-ne`. OpenSSH doesn't support `p-384-ne`, and the `ssh-exportable` variant is less secure[^tahoe].

**Option 2, Secretive (free app).** Keys are created in the Secure Enclave and **can't be exported**. You choose per key whether to require Touch ID or Apple Watch, so **turn it on**. The SSH key type is `ecdsa-sha2-nistp256`[^secretive].

### iPhone
- In Blink: `config` → Keys → **+** → **Generate SE Key**. It can't be extracted[^blink].
- Add this key **only to `agent`**, never `youradmin`. A lost phone must never mean admin access.

### Backup key
```bash
ssh-keygen -t ed25519 -a 100 -f ~/spark_backup   # strong passphrase
```
Add `spark_backup.pub` to `youradmin`'s `authorized_keys`. Paste the private key and its passphrase into an Apple Passwords entry's **Notes**, then **delete the files**.

---

## 6.4 Protect the Apple Account and devices

| Setting | What it gives you | Source |
|---|---|---|
| **Advanced Data Protection** | Extends end-to-end encryption to iCloud Backup, Drive, Photos, Notes and more. Needs a recovery contact or recovery key | [^adp][^e2ee] |
| **Stolen Device Protection** (iPhone) | Away from familiar places: passwords and passkeys need **Face ID with no passcode fallback**. Changing your Apple Account password needs Face ID, **a 1-hour delay**, then Face ID again | [^sdp] |
| **Require Face ID** on the Claude, Tailscale and Blink apps | Long-press the app icon → *Require Face ID* (iOS 18+) | [^faceid] |
| Long device passcode | Stolen Device Protection protects you best when your passcode is hard to watch over your shoulder | [^sdp] |

---

## 6.5 Passkeys for the login accounts

| Account | Passkey? | Note | Source |
|---|---|---|---|
| **Tailscale** | Through account A (GitHub, Google or Apple) using a passkey | Tailscale's own passkey sign-in is **beta**, and **you can't create a new tailnet with it** | [^ts-pk] |
| **Cloudflare Access** | Through account B, using a passkey | Access hands login off to your identity provider | [^cf-pol] |
| GitHub, Google, Cloudflare dashboard | ✅ | Remove SMS fallback where you can | — |
| **Cockpit** | ❌ | Uses your Linux password (PAM) | [^ck-ws] |
| **SSH** | ❌ (passkeys are for websites) | Use Secure Enclave keys instead | [^tahoe] |

**Use two different accounts:** for example GitHub for Tailscale and Google for Cloudflare. One lost or hacked account can then never close both access paths.

---

## 6.6 Rules for this public repository

- Use placeholders only: `<your-domain>`, `<tailnet>`, `<you@example.com>`, `<mac-lan-ip>`.
- Never commit keys, tokens, `.env` files, or `auth*.json`. The [`.gitignore`](../.gitignore) blocks the common ones.
- **Real config files** with real values live in a **private** place: a private repo or your encrypted R2 backups.

---

[^tahoe]: Community guide, macOS `sc_auth` + `ssh-keychain.dylib` — https://gist.github.com/arianvp/5f59f1783e3eaf1a2d4cd8e952bb4acf ; background: Apple CryptoTokenKit — https://developer.apple.com/tutorials/data/documentation/cryptotokenkit.md
[^secretive]: Secretive README & FAQ — https://github.com/maxgoedjen/secretive ; https://github.com/maxgoedjen/secretive/blob/main/FAQ.md
[^blink]: Blink Shell docs, *SSH keys* — https://docs.blink.sh/basics/ssh-keys
[^pw]: Apple, *Passwords app* — https://support.apple.com/en-us/120758
[^pw-notes]: Apple, *Passwords User Guide: add notes* — https://support.apple.com/guide/passwords/mchl37e45d7c/mac
[^e2ee]: Apple, *iCloud data security overview* — https://support.apple.com/en-us/102651
[^adp]: Apple, *Advanced Data Protection* — https://support.apple.com/en-us/108756
[^sdp]: Apple, *Stolen Device Protection* — https://support.apple.com/en-us/120340
[^faceid]: Apple, *Lock or hide an app* — https://support.apple.com/guide/personal-safety/ipsd0be4c185/web
[^lock]: Tailscale, *Tailnet Lock* — https://tailscale.com/kb/1226/tailnet-lock
[^ts-pk]: Tailscale, *Passkeys* — https://tailscale.com/kb/1269/passkeys
[^cf-pol]: Cloudflare, *Access policies* — https://developers.cloudflare.com/cloudflare-one/access-controls/policies/
[^ck-ws]: Ubuntu manpages, *cockpit-ws(8)* — https://manpages.ubuntu.com/manpages/noble/man8/cockpit-ws.8.html
[^creds]: systemd, *systemd-creds(1)* — https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html
