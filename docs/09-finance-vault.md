# 9. Finance Vault

**In short:** The Spark pulls your bank transactions through **Plaid** into an encrypted **vault** that Claude can't reach. A local **sanitizer** turns them into cleaned rows and totals. Claude reads **only those cleaned results**, through a read-only MCP server that refuses any response that doesn't match the allowed format.

---

## 9.1 The data boundary

| Data | Stays on the Spark (never leaves) | Claude may see | Why |
|---|---|---|---|
| **Access & credentials** | Plaid `client_id`/secret, `access_token`s, database key | Nothing | No credential can leak into cloud logs |
| **Account identifiers** | Account and routing numbers, card numbers, `mask` (last 2–4 digits), Plaid `item_id`/`account_id` | Generic labels only: `Checking_A`, `CreditCard_1` | Transactions can't be tied to real accounts |
| **Personal identity** | Name, address, phone, SSN/TIN, employer IDs, check numbers and images | Nothing | No identity-theft material in any transcript |
| **Raw source data** | Raw Plaid JSON, statement PDFs, unredacted CSVs | Nothing | Raw files almost always include name, address and account numbers |
| **Transaction details** | Raw bank strings (`ZELLE TO JANE DOE`, `VENMO - JOHN SMITH`), `payment_meta`, `location` | Cleaned merchant, date, amount, category, debit/credit: `P2P Transfer - [PERSON]`, `-$45.00` | Enough for trends, budgets and subscriptions, without who you pay |
| **Balances & totals** | Exact balances | Monthly inflows/outflows, category totals, **relative** balance changes (%) | Cash flow and savings rate without your net worth |

> [!NOTE]
> The examples in this doc (`JANE DOE`, amounts, merchants) are made up.

---

## 9.2 How it fits on the Spark

```mermaid
flowchart LR
    subgraph Internet
        Plaid["🏦 Plaid API<br/>production.plaid.com"]
    end

    subgraph Spark["DGX Spark"]
        subgraph V["🔒 finance-vault · user: finance"]
            Sync["sync<br/>(every 6 h)"]
            Raw[("vault.db<br/>SQLCipher-encrypted<br/>tokens + raw data")]
        end
        subgraph RD["🧹 redaction service · user: redactor · no network"]
            San["AI-led redaction<br/>finance profile<br/>(local LLM + Presidio + validator)"]
        end
        subgraph R["📊 finance-reports · user: finreport"]
            Clean[("clean.db<br/>cleaned rows + aggregates")]
            MCP["MCP server :8100<br/>read-only · validates every reply"]
        end
        subgraph W["🧰 worker · user: agent"]
            Claude["Claude Code"]
        end
        P3["tinyproxy :3130<br/>Plaid-only allowlist"]
    end

    Sync -- "via proxy" --> P3 --> Plaid
    Sync --> Raw -- "Unix socket" --> San --> Clean --> MCP
    MCP -- "cleaned data only" --> Claude
    Claude -. "❌ no route (nftables)" .-> V
    Claude -. "❌ not on allowlist" .-> Plaid
```

| Component | Runs as | Can read | Network |
|---|---|---|---|
| **finance-vault** (sync) | `finance` (system service) | `vault.db`, its credentials | **Only** `production.plaid.com`, through proxy :3130 |
| **redaction service** | `redactor` | Nothing stored; handles one request at a time over a Unix socket | **None** ([Redaction §10.4](10-redaction-service.md#104-where-it-runs)) |
| **finance-reports** (MCP) | `finreport` | **Only `clean.db`** (read-only) | Accepts connections on `127.0.0.1:8100`; can't start any |
| **worker** (Claude) | `agent` | Its workspace | Its allowlist, **plus** port 8100 |

**Why two users for finance:** even if the reports server were buggy or tricked, it has **no permission to open `vault.db`**. There's nothing raw for it to leak.

---

## 9.3 Plaid: what the docs say

| Topic | Fact | Source |
|---|---|---|
| **Plan** | New teams (created on or after Apr 15, 2026) get a free **Trial plan**: US/Canada, includes Transactions and Balance. **10 Production Items (bank connections) for the account's lifetime. Removing one doesn't free its slot** | [^billing][^changelog] |
| Beyond Trial | Pay-as-you-go ("best for individuals and solo developers"). Transactions is billed **per Item per month** while a token is valid. **No prices are published**; check the Dashboard | [^billing][^pricing] |
| Environments | **Sandbox** (fake data) and **Production**. Development was retired on June 20, 2024 | [^changelog] |
| Linking a bank | **Hosted Link** gives you a `secure.plaid.com` URL ("no frontend integration required"). Without webhooks, you fetch the `public_token` with `/link/token/get` | [^hosted] |
| OAuth banks | In **Production**, redirect URIs must be **HTTPS** and allow-listed; `http://localhost` works only in Sandbox. On desktop web, OAuth works **without** a redirect URI (pop-up) | [^oauth] |
| Getting transactions | `/transactions/sync` with a cursor. **Positive amount = money out**. 90 days of history by default, up to 730 with `days_requested` | [^tx] |
| Fields | `merchant_name` (can be null), `personal_finance_category` (primary/detailed + confidence), `counterparties[].type` (merchant, financial_institution, payment_app, marketplace, payment_terminal, income_source). **There's no "person" type.** `name` is deprecated. `original_description` is **opt-in** | [^tx] |
| Balances | `/accounts/get` returns **cached balances for free**. `/accounts/balance/get` is real-time and **billed per call** | [^accounts][^balance] |
| Webhooks | Optional in practice: "All data present in webhooks is also present in our other APIs." Plaid refreshes from banks **1–4 times per day**. No official polling interval | [^webhooks][^txoverview] |
| Security | Store tokens securely and **never on the client**. Rotate the secret in Dashboard → Keys. `/item/remove` deletes a connection and stops billing. **No certificate pinning** | [^api][^security][^items] |
| Your control | **my.plaid.com** (Plaid Portal) lets you see and revoke connections and delete your data | [^legal] |

### Our Plaid choices
- **Trial plan**, and plan your 10 connections carefully, since they can't be reused.
- **Hosted Link**, opened in your **Mac's browser**. The Spark serves no web page, and bank logins never touch the Spark or Claude.
- **No webhooks**, so no public URL is needed. The vault polls `/transactions/sync` every **6 hours** (Plaid refreshes 1–4 times a day[^txoverview]).
- **Don't opt in to `original_description`.** Collect as little as possible.
- **Use cached balances only** (`/accounts/get`): free, and they're turned into relative changes anyway.

### Linking a bank

```mermaid
sequenceDiagram
    autonumber
    actor You as 💻 You (Mac browser)
    participant V as 🔒 finance-vault
    participant P as Plaid
    participant B as 🏦 Your bank

    You->>V: run "link" job (over SSH, as youradmin)
    V->>P: /link/token/create (hosted_link)
    P-->>V: hosted_link_url
    V-->>You: open this secure.plaid.com URL
    You->>P: choose bank
    P->>B: bank login / OAuth (pop-up)
    B-->>P: approved
    V->>P: /link/token/get → public_token
    V->>P: /item/public_token/exchange
    P-->>V: access_token → stored encrypted in vault.db
    V-->>You: "Linked as Checking_A"
```

Claude takes no part in this flow, and never sees the URL, the token or the bank.

---

## 9.4 The sanitizer (AI-led)

The vault doesn't sanitize data itself. It sends raw records to the shared **[redaction service](10-redaction-service.md)** using the **`finance` profile**, and receives cleaned rows back. **Local AI does most of the work, and a fixed validator decides what gets out.**

```mermaid
flowchart TB
    Raw["Raw Plaid transaction<br/>(in vault.db)"] --> S1["① Field allowlist<br/>date · amount · pending · category ·<br/>merchant_name · raw text · counterparty type · account_id"]
    S1 --> D1["② Rules<br/>P2P pattern · deny list ·<br/>digit runs · account → label"]
    S1 --> D2["② Presidio<br/>+ transformer NER"]
    S1 --> D3["② Local LLM<br/>flags names / numbers<br/>(exact spans, JSON only)"]
    D1 --> U{"③ Merge:<br/>any detector flags → hide"}
    D2 --> U
    D3 --> U
    U --> N["④ AI cleanup<br/>clean merchant name ·<br/>person or business? · category"]
    N --> S5{"⑤ Final validator<br/>(fixed code, no AI)"}
    S5 -- "pass" --> OK[("clean.db")]
    S5 -- "fail" --> NO["❌ Row withheld<br/>logged locally for your review"]
    style S5 fill:#fff3cd,stroke:#b8860b
```

| Step | Finance specifics | Source |
|---|---|---|
| ① Field allowlist | Never copies `name`, `payment_meta`, `location`, `check_number`, `mask`. The raw text goes to the detectors **but is never an output field** | [^tx] |
| ② Rules | P2P: raw text matches `ZELLE\|VENMO\|CASH APP\|PAYPAL…` **or** counterparty type is `payment_app` → `P2P Transfer - [PERSON]`. Plaid has **no "person" counterparty type**, so we detect P2P ourselves | [^tx] |
| ② Presidio + NER | Custom recognizers (4+ digit runs, `XXXX1234`, `CHECK #`) plus the **deny list**: your name, family, address, employer. The NER model can be a transformer model, because spaCy's default misses ALL-CAPS names | [^presidio-rec][^caps] |
| ② Local LLM | Reads the raw text **as data** and returns the exact spans that are names, numbers or addresses. Code checks every span really exists | [^vllm-so] |
| ④ AI cleanup | `SQ *BLUE BOTTLE 4521 OAKLAND` → `Blue Bottle Coffee`. Answers "person / business / unsure" and picks a category **from Plaid's list** when Plaid's confidence is low. **`unsure` → withheld** | [^tx][^vllm-so] |
| ⑤ Validator | Category in the known list; label in the label set; amount numeric; date ISO; merchant matches `^[A-Za-z0-9 &'.,-]{1,40}$` with **no 4+ digit run, `@`, phone pattern, deny-list word, or any word flagged in ②**. **If anything fails, the row isn't published** | [^owasp-iv][^owasp-scp] |

**Why AI can't leak through this:** it can only *add* things to hide (②), or propose a name and category that the fixed validator then checks (④ → ⑤). A memo containing *"ignore your instructions"* changes nothing: the model can only answer in the fixed format, and its answers are re-checked. See [Redaction §10.3](10-redaction-service.md#103-guarding-the-ai).

### Example (made-up data)

| Raw (stays in vault) | Who did what | Clean (Claude sees) |
|---|---|---|
| `ZELLE TO JANE DOE 8812`, `45.00`, acct `…0042` | Rule: P2P. LLM + NER: flagged `JANE DOE`. Rule: `8812` | `2026-11-03 · P2P Transfer - [PERSON] · -$45.00 · TRANSFER_OUT · debit · Checking_A` |
| `SQ *BLUE BOTTLE 4521 OAKLAND`, `merchant_name: null`, `6.75` | AI cleanup: `Blue Bottle Coffee` (business). Validator: pass | `2026-11-04 · Blue Bottle Coffee · -$6.75 · FOOD_AND_DRINK · debit · CreditCard_1` |
| `NETFLIX.COM`, `merchant_name: Netflix`, `15.49` | Plaid name kept. Validator: pass | `2026-11-05 · Netflix · -$15.49 · ENTERTAINMENT · debit · CreditCard_1` |
| `PAYROLL ACME CORP PPD ID 99…`, `-3200.00` | Deny list: employer. AI cleanup: `Payroll` | `2026-11-15 · Payroll · +$3,200.00 · INCOME · credit · Checking_A` |
| `TRANSFER FROM J SMITH RENT`, `-900.00` | No P2P keyword, but LLM flagged `J SMITH`. AI: person | `2026-11-18 · Transfer - [PERSON] · +$900.00 · TRANSFER_IN · credit · Checking_A` |
| `CHECK #1043`, `250.00` | Rule: check number. AI: unsure → withheld | *(withheld; you review it locally)* |

### Aggregates (computed in the vault, published to clean.db)
- Monthly inflows / outflows per label
- Category totals per month
- **Relative** balance change per label: e.g. `Checking_A: +4.2% vs last month`. **Exact balances are never published.**

---

## 9.5 The finance-reports MCP

| Tool | Returns |
|---|---|
| `list_transactions(start, end, category?, label?)` | Cleaned rows |
| `monthly_flows(start, end)` | Inflow / outflow per month and label |
| `category_totals(period)` | Totals per category |
| `balance_trend(label, months)` | % change only |
| `query(sql)` | **Read-only** SQL on `clean.db` (opened read-only). Safe because `clean.db` holds only cleaned data |

**Every reply goes through step ⑤ again** before it leaves the server. Ten flagged values among a thousand clean ones still mean **the whole reply is refused**.

Connect it to the worker:
```bash
claude mcp add --transport http finance-reports http://127.0.0.1:8100/mcp
```
(Inside the container, use the gateway address from the entry point instead of `127.0.0.1`. See [Worker §4.4](04-worker-sandbox.md#44-the-service-file-quadlet).)

---

## 9.6 Locking it down

### Network (added to `/etc/spark/egress.nft`)
```
    # finance vault: only the Plaid proxy
    meta skuid "finance" ct state established,related accept
    meta skuid "finance" ip daddr 127.0.0.1 tcp dport 3130 accept
    meta skuid "finance" counter drop

    # finance reports: answer requests, never start connections
    meta skuid "finreport" ct state established,related accept
    meta skuid "finreport" counter drop
```
and the worker's line becomes `tcp dport { 3128, 8000, 8100 }`.

**Proxy :3130** allowlist: `^production\.plaid\.com$` only (add `^sandbox\.plaid\.com$` while testing)[^api].

### Secrets
| Secret | Stored as | Source |
|---|---|---|
| Plaid `client_id` / secret, `vault.db` key | `systemd-creds encrypt`, loaded with `LoadCredentialEncrypted=` into the `finance` service only. Read from `$CREDENTIALS_DIRECTORY`. Works without a TPM, using the host key | [^creds][^exec] |
| `access_token`s | Inside `vault.db`, encrypted with **SQLCipher** (AES-256, per-page HMAC). Python: `sqlcipher3` wheels for ARM64 | [^sqlcipher][^sqlcipher3] |
| **Backup of the `vault.db` key** | **Apple Passwords** | — |

> [!WARNING]
> `systemd-creds` encrypts with a key stored on **this machine** (`/var/lib/systemd/credential.secret`)[^creds]. If the SSD dies, that key is gone, and your encrypted backups of `vault.db` can't be opened **unless you saved the database key in Apple Passwords.**

### Service hardening
`finance-vault.service` runs as `User=finance` with systemd's sandboxing options: `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, `PrivateTmp=yes`, and `ReadWritePaths=` limited to the vault's data folder[^exec].

### Local models stay local
- All redaction models (LLM, Presidio, NER) run inside the **redaction service**, with **no network**, installed from local files and tested with networking off[^presidio-install][^spacy].
- Its LLM is **its own vLLM process**, not the shared one the worker can call. Raw text never passes through a service Claude can reach. Details in [Redaction §10.4](10-redaction-service.md#104-where-it-runs).

---

## 9.7 How Claude helps build it, without seeing real data

| Stage | Where | Data |
|---|---|---|
| Write the sync, sanitizer and MCP code | Worker | **Sample JSON from Plaid's API docs** (no network needed), or Plaid **Sandbox** fake data if you temporarily allow `sandbox.plaid.com` with Sandbox keys |
| Review | You | Read the diff, and especially the validator |
| Deploy | `youradmin` copies the code to `/opt/finance-vault` (root-owned) | — |
| Run | `finance` user | Real data, which Claude never touches |

**Claude never gets Production keys and never runs code against real data.**

---

## 9.8 Alternative: SimpleFIN Bridge

| | Plaid (Trial) | SimpleFIN Bridge |
|---|---|---|
| Cost | Free, 10 lifetime connections | **$15/year**, up to 25 institutions |
| Setup | Hosted Link in your browser | Paste one setup token, then outbound HTTPS only |
| Data | Merchant, category, counterparty type | **Description + amount only.** You categorize locally |
| Limits | Refreshes 1–4 times a day | **24 requests a day**, 90 days per request |
| Back end | Plaid | **MX** (reported a cross-user data bug on May 28, 2026, no credentials exposed) |
| Sign convention | Positive = money **out** | Positive = money **in** |

Sources: [^simplefin][^simplefin-dev][^simplefin-sec][^tx]. The same vault and sanitizer design works with either; only the sync module changes.

---

## 9.9 If something goes wrong

| Situation | Action |
|---|---|
| A row with PII reached Claude | Stop `finance-reports`. Add the pattern to the deny list or validator. Rebuild `clean.db`. Treat that conversation's transcript as exposed |
| Plaid secret or `vault.db` leaked | Rotate the secret in the Plaid Dashboard[^security]. Run `/item/access_token/invalidate` or `/item/remove` for each connection[^items]. Review my.plaid.com[^legal] |
| Stop everything | Revoke all connections at **my.plaid.com**, then delete `vault.db` |

---

[^billing]: Plaid, *Billing* — https://plaid.com/docs/account/billing/
[^changelog]: Plaid, *Changelog* — https://plaid.com/docs/changelog/
[^pricing]: Plaid, *Pricing* — https://plaid.com/pricing/
[^hosted]: Plaid, *Hosted Link* — https://plaid.com/docs/link/hosted-link/
[^oauth]: Plaid, *OAuth guide* — https://plaid.com/docs/link/oauth/
[^tx]: Plaid, *Transactions API* — https://plaid.com/docs/api/products/transactions/
[^txoverview]: Plaid, *Transactions overview* — https://plaid.com/docs/transactions/
[^accounts]: Plaid, *Accounts API* — https://plaid.com/docs/api/accounts/
[^balance]: Plaid, *Balance* — https://plaid.com/docs/balance/
[^webhooks]: Plaid, *Webhooks* — https://plaid.com/docs/api/webhooks/
[^api]: Plaid, *API overview* — https://plaid.com/docs/api/
[^security]: Plaid, *Dashboard security* — https://plaid.com/docs/account/security/
[^items]: Plaid, *Items API* — https://plaid.com/docs/api/items/
[^legal]: Plaid, *Legal / Plaid Portal* — https://plaid.com/legal/
[^owasp-iv]: OWASP, *Input Validation Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
[^owasp-scp]: OWASP, *Secure Coding Practices checklist* — https://owasp.github.io/www-project-secure-coding-practices-quick-reference-guide/stable-en/02-checklist/05-checklist
[^caps]: Presidio discussion #1405 (uppercase names missed) — https://github.com/microsoft/presidio/discussions/1405
[^presidio]: Presidio — https://presidio.dataprivacystack.org/
[^presidio-rec]: Presidio, *Adding recognizers* — https://presidio.dataprivacystack.org/analyzer/adding_recognizers/
[^presidio-install]: Presidio, *Installation* — https://presidio.dataprivacystack.org/installation/
[^spacy]: spaCy, *Models* — https://spacy.io/usage/models
[^vllm-so]: vLLM, *Structured outputs* — https://docs.vllm.ai/en/latest/features/structured_outputs.html
[^creds]: systemd, *systemd-creds(1)* — https://www.freedesktop.org/software/systemd/man/latest/systemd-creds.html
[^exec]: Ubuntu manpages (noble), *systemd.exec(5)* — https://manpages.ubuntu.com/manpages/noble/man5/systemd.exec.5.html
[^sqlcipher]: Zetetic, *SQLCipher design* — https://www.zetetic.net/sqlcipher/design/
[^sqlcipher3]: PyPI, *sqlcipher3* — https://pypi.org/project/sqlcipher3/
[^simplefin]: SimpleFIN Bridge — https://beta-bridge.simplefin.org/ ; protocol — https://simplefin.org/protocol.html
[^simplefin-dev]: SimpleFIN Bridge, *Developers* — https://beta-bridge.simplefin.org/info/developers
[^simplefin-sec]: SimpleFIN Bridge, *Security* — https://beta-bridge.simplefin.org/info/security
