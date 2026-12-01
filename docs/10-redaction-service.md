# 10. Redaction Service (AI-led, reusable)

**In short:** One local service on the Spark turns sensitive raw data into **cleaned, allowlisted output**. **Local AI does most of the work:** it finds names, cleans up messy text and classifies records. A **fixed, non-AI validator** has the final say. It runs with **no network**, and only approved vaults can call it. Each new feature adds a **profile**; finance is the first.

---

## 10.1 The two rules

1. **Local only.** Raw data never goes to a cloud model, including Claude. The models run on the Spark's GPU.
2. **AI can only make output *more* private.** If any detector flags something, it's hidden. **AI can never overrule the final validator**, and the validator never uses AI.

**Why rule 2 matters**
- **AI makes mistakes.** Presidio's own docs say it can't guarantee finding all sensitive information[^presidio], and name detection is weak on ALL-CAPS text[^caps].
- **Raw text can contain attacks.** Anyone who sends you money controls the memo text. Prompt injection through untrusted input is #1 (LLM01) in OWASP's 2025 LLM Top 10[^owasp-llm01].
- **Rejecting anything outside the rules is the safe default.** OWASP recommends allowlists and rejecting whatever fails validation[^owasp-iv][^owasp-scp].

---

## 10.2 How it works

```mermaid
flowchart TB
    In["Raw records from a vault<br/>(e.g. finance)"] --> F["① Field allowlist<br/>(from the profile)"]

    F --> D1["② Rules<br/>regex · deny list"]
    F --> D2["② Presidio<br/>+ transformer NER"]
    F --> D3["② Local LLM<br/>finds sensitive spans<br/>(JSON schema only)"]

    D1 --> U{"③ Merge<br/>any detector flags → hide"}
    D2 --> U
    D3 --> U

    U --> N["④ AI cleanup<br/>canonical names · classify<br/>(answers from fixed lists only)"]
    N --> V{"⑤ Final validator<br/>fixed code, no AI"}
    V -- "pass" --> Out[("clean output")]
    V -- "fail" --> W["withheld<br/>+ local log"]

    style V fill:#fff3cd,stroke:#b8860b
    style U fill:#e3f2fd,stroke:#1565c0
```

| Step | Who decides | What happens | Source |
|---|---|---|---|
| ① Field allowlist | Fixed code | Copies only the fields the profile allows. Everything else is dropped unseen | [^owasp-iv] |
| ② Detectors | **AI + rules** | Three independent detectors look for sensitive text: rules and deny list, Presidio with a transformer NER model, and the local LLM | [^p-nlp][^p-rec][^vllm-so] |
| ③ Merge | Fixed code | Takes **every** span any detector flagged and hides it. More detectors means fewer misses | — |
| ④ AI cleanup | **AI** | Proposes a clean name (`SQ *BLUE BOTTLE 4521` → `Blue Bottle Coffee`) and classifies the record (person or business? which category?). **Answers come only from fixed lists or a short name field** | [^vllm-so] |
| ⑤ Final validator | Fixed code | Checks every field against the profile's allowlist and patterns. **If anything fails, the record is withheld** | [^owasp-iv][^owasp-scp] |

### What AI decides, and what it never decides
| AI decides | Fixed code decides |
|---|---|
| Which spans look like names, numbers or addresses | Which fields exist in the output |
| A clean display name | Whether that name is allowed out (step ⑤) |
| Person vs business, and the category, from fixed lists | The list of allowed values |
| — | **Whether anything is released** |

---

## 10.3 Guarding the AI

| Guard | How | Why | Source |
|---|---|---|---|
| **Answers in a fixed format** | vLLM structured outputs (`response_format` with a JSON schema). Note: the older `guided_json` was removed in vLLM 0.12 | The model can't produce free-form text | [^vllm-so] |
| **Spans must exist** | When the model flags text, it returns the exact substring. Code checks that it really appears in the input before hiding it | A made-up span can't cause anything odd | — |
| **Raw text treated as data** | Raw strings go in a JSON field, labelled as untrusted data. The system prompt never includes record content | Limits prompt injection | [^owasp-llm01] |
| **Format ≠ truth** | Structured output fixes the *shape* of an answer, not whether it's right. Step ⑤ re-checks everything | — | [^vllm-so] |
| **No leftover flagged text** | A proposed clean name may not contain any word that any detector flagged in step ② | The cleanup step can't put a name back | — |
| **Repeatable** | Temperature 0; model and prompt **pinned by version**; each output batch records the versions used | Changes are traceable and testable | — |
| **Fail closed if a part is down** | If the model or Presidio isn't available, nothing new is published. Old clean data stays as it was | No silent fallback to "rules only" | [^owasp-scp] |

---

## 10.4 Where it runs

```mermaid
flowchart LR
    subgraph Callers["Approved vaults (group: redact-clients)"]
        FV["🔒 finance-vault"]
        FX["🔒 future vault<br/>(e.g. documents)"]
    end
    subgraph RS["🧹 redactor · user: redactor · no network"]
        API["Unix socket<br/>/run/redactor/redactor.sock"]
        PR["Presidio + NER"]
        LLM["small LLM<br/>(own vLLM process)"]
    end
    FV --> API
    FX --> API
    API --- PR
    API --- LLM
    Worker["🧰 worker (Claude)"] -. "❌ no permission on the socket" .-> API
```

| Setting | Value | Source |
|---|---|---|
| User | `redactor`: no sudo, no login | — |
| Interface | **Unix socket**, mode `0660`, group `redact-clients` (the finance user is a member; `agent` isn't) | — |
| Network | **None.** The nftables rule for UID `redactor` drops all new outbound connections | [^nft] |
| Models | Presidio + spaCy/transformer models **installed from local files**; lazily loaded models pre-loaded; tested **with networking off** | [^p-install][^spacy] |
| LLM | Its **own** small vLLM instance, never the shared one the worker can call. Plan **~10 GB** of unified memory (`--gpu-memory-utilization 0.08`) and take it out of the worker's budget | [^vllm-so] |
| Logs | **Never log raw text.** Log counts, reasons, versions, and a **keyed hash** of withheld items. Raw stays in the calling vault for your review | — |

**Why a shared service instead of a library in each vault:** the models load once, the GPU memory is set aside once, and every feature gets the same tested safety rules. Each caller still keeps its own raw data. The redactor holds nothing between requests.

---

## 10.5 Profiles: reusing it for other features

Each feature adds one profile file. **Profiles live on the Spark** (`/etc/redactor/profiles/`), because deny lists contain personal names. Only **examples with made-up values** belong in this repo.

```yaml
# /etc/redactor/profiles/finance.yaml  (example: made-up values)
profile: finance
version: 3

input_fields: [date, amount, pending, merchant_name, raw_text,
               counterparty_type, category_primary, account_ref]

output_schema:
  date:       { type: date }
  amount:     { type: decimal }
  direction:  { enum: [debit, credit] }
  merchant:   { type: name, max_len: 40, pattern: "^[A-Za-z0-9 &'.,-]+$" }
  category:   { enum_file: categories.txt }
  account:    { enum_file: account_labels.txt }   # Checking_A, CreditCard_1 …

rules:
  - match: "(?i)\\b(zelle|venmo|cash app|paypal)\\b"
    set: { merchant: "P2P Transfer - [PERSON]" }

deny_list_file: deny_finance.txt        # your name, family, address, employer
reject_if: [digit_run_4plus, email, phone, deny_list_hit]

ai:
  span_detection: true
  canonical_names: true
  classify: { person_or_business: [person, business, unsure] }
  unsure_action: withhold
```

### Future profiles (examples)
| Feature | Raw data stays in its vault | Clean output |
|---|---|---|
| Finance | Plaid transactions | Merchant, date, amount, category, label |
| Documents / statements | PDFs (OCR'd locally) | Summary fields with names and numbers removed |
| Email digests | Email bodies | Sender **type**, topic, action items, with no addresses or names |
| Health or fitness exports | Raw exports | Daily totals and trends |

---

## 10.6 Measuring it

| What | How |
|---|---|
| **Golden set** | Per profile, a few hundred **of your own** records, labelled **on the Spark** (never in a repo) with every name, number and address marked |
| **Release gate** | A new model, prompt or profile version is used **only if it misses nothing** (zero leaked sensitive spans) on the golden set |
| **Usefulness** | Also track how many records end up withheld or `[OTHER]`; lower is better, but never at the cost of the release gate |
| **Drift** | Monthly: review the withheld log, and add new real examples to the golden set |

```mermaid
flowchart LR
    C["Change model /<br/>prompt / profile"] --> T["Run golden set"]
    T --> Q{"Any sensitive<br/>span leaked?"}
    Q -- "yes" --> X["❌ Rejected<br/>fix & retry"]
    Q -- "no" --> R["✅ Release<br/>(versions recorded)"]
```

---

[^presidio]: Presidio — https://presidio.dataprivacystack.org/
[^caps]: Presidio discussion #1405 (uppercase names missed) — https://github.com/microsoft/presidio/discussions/1405
[^p-nlp]: Presidio, *Customizing the NLP model* — https://presidio.dataprivacystack.org/analyzer/customizing_nlp_models/
[^p-rec]: Presidio, *Adding recognizers* — https://presidio.dataprivacystack.org/analyzer/adding_recognizers/
[^p-install]: Presidio, *Installation* — https://presidio.dataprivacystack.org/installation/
[^spacy]: spaCy, *Models* — https://spacy.io/usage/models
[^vllm-so]: vLLM, *Structured outputs* — https://docs.vllm.ai/en/latest/features/structured_outputs.html
[^owasp-iv]: OWASP, *Input Validation Cheat Sheet* — https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
[^owasp-scp]: OWASP, *Secure Coding Practices checklist* — https://owasp.github.io/www-project-secure-coding-practices-quick-reference-guide/stable-en/02-checklist/05-checklist
[^owasp-llm01]: OWASP GenAI, *LLM01:2025 Prompt Injection* — https://genai.owasp.org/llmrisk/llm01-prompt-injection/
[^nft]: nftables wiki, *Configuring chains* — https://wiki.nftables.org/wiki-nftables/index.php/Configuring_chains
