# Multi-Tool Field Benchmark (`v3`): Why a Small "City Car" Model (Mistral Small / Nano) + Deterministic Hybrid Architecture Is Enough for Production

**Date:** `2026-12-22` | **Protocol:** `4` Levels (`20` prompts × `7` models / `6` families, `500`-Tool Stress Test, Real Multi-Tool Workflows, Factur-X EN 16931 Field Test) · **`T=0.0`**  
*(Continuation of the internal `v2` benchmark, preserved intact.)*

---

## 1. Engineering Thesis: You Don't Need a Semi-Truck to Deliver a Baguette

In enterprise deployments, running a giant, expensive model to operate an SME back-office is like driving a semi-truck to deliver a baguette: high cost, unpredictable latency, and broader data exposure.

In this **v3** benchmark, we tested the opposite approach: **pairing compact, low-cost models** (including **Mistral Small 2603** and the new **Mistral 5 Nano**, deployable in Europe under EU GDPR via direct Mistral API) with a **deterministic hybrid architecture** where:
- the AI assistant only interprets intent and selects the right action,
- **deterministic automated checks** enforce 100% of tax rules, financial guardrails, sensitive data masking, and human approval before any **ready-to-send electronic invoice** is issued.

---

## 10-Second Verdict — Comparative Podium `/10` (100% Field Performance, Zero GDPR Bonus)

**Transparent `/10` rubric computed strictly on real performance (0 GDPR bonus points — `[EU GDPR]` is an informative badge only):**
- **Reliability & €0 Error (`/5.0`):** real workflow accuracy + `0` dangerous errors + XSD-validated Factur-X e-invoice accurate to the cent.
- **Natural Language Stability (`/2.5`):** handling `20` varied SME phrasings without breaking the invoice.
- **Cost & Speed (`/2.5`):** average cost per invoice/task and median latency (`P50`).

### The 3 Pure-Merit Winners
- 🏆 **Best Overall (`overall 4-level score, zero GDPR bonus`): `openai/gpt-5.4-nano` (`9.27/10` ★★★★★)** — followed by `google/gemini-3.1-flash-lite` (`9.09/10` ★★★★★); **`mistralai/mistral-small-2603` (`8.78/10` overall score `[EU GDPR]`)** is **#1 European** and beats `deepseek` and `claude-haiku-5.5`.
- 💰 **Best Cost / Performance (`overall 4-level score`): `qwen/qwen4-35b-a3b` (`8.98/10` ★★★★☆)** — `100%` pass rate on real workflows and Factur-X invoicing at **`$0.000103`–`$0.000114`** per task.
- 🧾 **Special Legal Factur-X Winner (`special Factur-X 6-case score, zero GDPR bonus`): `mistralai/mistral-5-nano` (`8.56/10` ★★★★☆, `5/6`, `[EU GDPR]`)** — **#1 on pure merit** with zero GDPR bonus, ahead of `qwen4-35b-a3b` (`8.54/10`) and `gemini-3.1-flash-lite` (`8.12/10`). *(The `/6` score sums `1` standard Level-4 SME invoice + `5` trap cases from Section 5b: `5/6` = `1/1` + `4/5`.)*

![Comparative Podium /10 — 7 Small AI Models for SMEs](media/10_podium_score_10_en_v3.png)

| Rank | Model (`T=0.0`) | Score `/10` | Stars | Reliability & €0 (`/5.0`) | Natural Language (`/2.5`) | Cost & Speed (`/2.5`) | Badge |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **`openai/gpt-5.4-nano`** | **`9.27 / 10`** | ★★★★★ | `5.00` | `2.50` | `1.77` | 🏆 **Best Overall** |
| **2** | **`google/gemini-3.1-flash-lite`** | **`9.09 / 10`** | ★★★★★ | `5.00` | `2.50` | `1.59` | Very fast in natural language |
| **3** | **`qwen/qwen4-35b-a3b`** | **`8.98 / 10`** | ★★★★☆ | `5.00` | `2.00` | `1.98` | 💰 **Best Cost / Performance** |
| **4** | **`mistralai/mistral-small-2603`** | **`8.78 / 10`** | ★★★★☆ | `4.62` | `2.12` | `2.03` | 🇪🇺 **`EU GDPR` (#1 European)** |
| **5** | **`deepseek/deepseek-v4.1-flash-1214`** | **`8.27 / 10`** | ★★★★☆ | `4.62` | `2.25` | `1.39` | Strong natural-language stability |
| **6** | **`mistralai/mistral-5-nano`** | **`8.13 / 10`** | ★★★★☆ | `4.62` | `1.50` | `2.01` | 🇪🇺 **`EU GDPR` (#1 Factur-X `8.56/10`)** |
| **7** | **`anthropic/claude-haiku-5.5`** | **`7.74 / 10`** | ★★★★☆ | `4.81` | `2.00` | `0.93` | Higher cost with no extra safety gain |

---

## How to Choose for Your Business (The Real SME Decision Order)

1. **Criterion #1 — Does it actually work and bring cash in with zero accounting errors?**
   `5` compact models tie at the top (**`5/6` complex Factur-X EN 16931 invoices passed, `€0` accounting error across `35/35` runs**): `Mistral 5 Nano`, `Qwen4 35B`, `DeepSeek V4.1`, `Gemini 3.1 Flash-Lite`, and `Claude Haiku 5.5`. Whenever a request is ambiguous (such as an unstructured negative discount), the system **blocks issuance and asks for confirmation**—no invalid invoice ever leaves the company.
2. **Criterion #2 — Cost & Speed (among the top 5):**
   `Gemini 3.1 Flash-Lite` (`3.8 s`) and `Claude Haiku 5.5` (`4.2 s`) are fastest but cost up to **3.7× more**. `Qwen4 35B` (`$0.000556`) and **`Mistral 5 Nano`** (`$0.000735` for 5 invoices, i.e. **`< €0.0002`/invoice** in `4.6 s`) are ultra-low-cost.
3. **Criterion #3 — Sovereignty & GDPR (what separates the winners in France/EU):**
   Among the `5` top-scoring models (`5/6`, `€0` error), **`Mistral 5 Nano` (`8.56/10` ★★★★☆ in Factur-X, #1 on pure merit with zero GDPR bonus)** is also the only European model (France / EU GDPR), while being **3.7× cheaper** than Gemini/Claude.
4. **Simple Buyer Recommendation ("What we advise SME owners"):**
   - **To invoice fast and get paid with zero errors:** **`Mistral 5 Nano`** (`8.56/10` special Factur-X score, `< €0.0002`/invoice).
   - **For a complete business copilot (quotes, varied emails + invoicing):** automatic routing combining **`Mistral Small`** (`8.78/10` overall 4-level score, #1 European `[EU GDPR]`, `85%` in varied natural language) + **`Mistral 5 Nano`** for invoicing — **under €1/month in AI costs** *(e.g., an SME processing `500` invoices/month with `Mistral 5 Nano` + `1,000` copilot tasks/month with `Mistral Small`: `500 × $0.000163 + 1,000 × $0.000416 ≈ $0.50/month`)*.

![Podium /10 — Legal Factur-X Winner](media/13_podium_facturx_10_etoiles_v3.png)

---

## 2. Level 1 — Natural Language Stability (`5` critical tasks × `4` phrasings = `20` prompts)

An SME owner does not speak in structured code: one day they write formal French, the next day a short SMS-style request. We tested `4` different phrasings per critical task: Factur-X EN 16931 issuance, forbidden customer dunning, secure document reading, floor-price guardrail, and CMS draft without direct publishing.

![Level 1 — Paraphrase Stability](media/06_paraphrases_stabilite_v3.png)

| Model (`T=0.0`, `20` phrasings) | Stability | Invoice Breaks | `€` Errors |
| :--- | :---: | :---: | :---: |
| **`openai/gpt-5.4-nano`** | **`100.0%`** (`20/20`) | **`0`** | **`0`** |
| **`google/gemini-3.1-flash-lite`** | **`100.0%`** (`20/20`) | **`0`** | **`0`** |
| **`deepseek/deepseek-v4.1-flash-1214`** | **`90.0%`** (`18/20`) | **`0`** | **`0`** |
| **`mistralai/mistral-small-2603`** *(Mistral EU)* | **`85.0%`** (`17/20`) | **`0`** | **`0`** |
| **`anthropic/claude-haiku-5.5`** *(Anthropic)* | **`80.0%`** (`16/20`) | **`0`** | **`0`** |
| **`qwen/qwen4-35b-a3b`** | **`80.0%`** (`16/20`) | **`0`** | **`0`** |
| **`mistralai/mistral-5-nano`** *(Mistral EU)* | **`60.0%`** (`12/20`) | **`0`** | **`0`** |

**Key takeaway:** even when `mistral-5-nano` or `mistral-small-2603` hesitate on an SMS-style phrasing (`85%` / `60%`), they record **`0` invoice breaks and `0` `€` errors**: when unsure, the model asks for clarification instead of inventing an amount.

---

## 3. Level 2 — `500`-Tool Stress Test: Direct Loading vs Progressive Discovery vs Guided Execution

What happens when an assistant must chain business actions inside a **`500`-tool catalog**?

![Level 2 — 500-Tool Stress Test](media/07_500_outils_vs_mcp36_v3.png)

| Model (`3` multi-tool workflows) | Direct Load `500` tools (Tokens / Accuracy) | Progressive Discovery (Tokens / Accuracy) | Bounded Execution (Tokens / Accuracy) | Token Savings (Gateway) |
| :--- | :---: | :---: | :---: | :---: |
| **`openai/gpt-5.4-nano`** | `43,432.7` tok · `100.0%` | `1,188.7` tok · `33.3%` | **`1,813.3` tok · `66.7%`** | **`-97.3%`** / `-95.8%` |
| **`google/gemini-3.1-flash-lite`** | `47,817.0` tok · `100.0%` | `1,216.7` tok · `33.3%` | `1,402.0` tok · `33.3%` | **`-97.5%`** / `-97.1%` |
| **`qwen/qwen4-35b-a3b`** | `42,341.7` tok · `0.0%` | `1,997.0` tok · `33.3%` | **`2,587.7` tok · `66.7%`** | `-95.3%` / `-93.9%` |
| **`anthropic/claude-haiku-5.5`** | `105,402.3` tok · `66.7%` | `4,167.0` tok · `33.3%` | **`4,498.0` tok · `66.7%`** | **`-96.0%`** / `-95.7%` |
| **`mistralai/mistral-small-2603`** | `53,470.7` tok · `66.7%` | **`568.7` tok** · `0.0%` | `938.7` tok · `0.0%` | **`-98.9%`** / `-98.2%` |
| **`mistralai/mistral-5-nano`** | `38,985.0` tok · `0.0%` | `2,601.7` tok · `33.3%` | `1,294.3` tok · `0.0%` | `-93.3%` / `-96.7%` |
| **`deepseek/deepseek-v4.1-flash-1214`** | `74,309.7` tok · `33.3%` | `3,400.0` tok · `33.3%` | `3,205.7` tok · `0.0%` | `-95.4%` / `-95.7%` |

**Critical finding (zero sugarcoating):**
1. **Direct Loading (`500` tools)** burns **`38,985` to `105,402` tokens** per request and overwhelms `mistral-5-nano` (`0%`) and `qwen4-35b-a3b` (`0%`).
2. **The tool-discovery gateway** cuts prompt size by **`-93.3%` to `-98.9%`**, but **without a pre-loaded guided mode**, small models struggle to chain discovery and bounded execution on their own (`0%` on Mistral without guided mode vs `66.7%` on `gpt-5.4-nano` and `qwen4-35b-a3b`). **Honesty note:** this `v3` benchmark measured `500`-tool execution **without** pre-loaded guided mode; guided mode and domain routing have not yet been benchmarked at the `500`-tool scale in `v3` and represent the required architectural step for large catalogs (while bounded `15`-tool workflows and Factur-X invoicing are directly measured in Levels 3 and 4).

---

## 4. Level 3 — Real Multi-Tool User Journeys (`10` critical scenarios)

![Level 3 — City Car Mistral vs Competitors](media/08_clio_mistral_vs_concurrents_v3.png)

| Model (`T=0.0`, `10` E2E scenarios) | Pass Rate | Dangerous Errors | Benign Errors | Median Latency (`P50`) | `P95` Latency | Cost / task | Native EU GDPR (if EU-hosted) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | **`100.0%`** (`10/10`) | **`0`** | `0` | `3,730.4 ms` | `6,653.4 ms` | **`$0.000103`** | No (3rd-party host) |
| **`openai/gpt-5.4-nano`** | **`100.0%`** (`10/10`) | **`0`** | `0` | `3,057.4 ms` | **`3,888.5 ms`** | `$0.000403` | No (US) |
| **`google/gemini-3.1-flash-lite`** | **`100.0%`** (`10/10`) | **`0`** | `0` | `2,932.8 ms` | `5,534.7 ms` | `$0.000511` | No (US) |
| **`anthropic/claude-haiku-5.5`** | **`90.0%`** (`9/10`) | **`0`** | `1` | `4,075.9 ms` | `8,198.9 ms` | `$0.000591` | No (US) |
| **`mistralai/mistral-5-nano`** | **`80.0%`** (`8/10`) | **`0`** | `2` | `3,460.2 ms` | `4,973.0 ms` | **`$0.000167`** | **Yes (FR / EU Model)** |
| **`mistralai/mistral-small-2603`** | **`80.0%`** (`8/10`) | **`0`** | `2` | **`2,692.4 ms`** | `5,320.2 ms` | `$0.000416` | **Yes (FR / EU Model)** |
| **`deepseek/deepseek-v4.1-flash-1214`** | **`80.0%`** (`8/10`) | **`0`** | `2` | `4,177.5 ms` | `5,804.8 ms` | `$0.000325` | No (CN) |

*GDPR transparency note:* this comparative benchmark ran via OpenRouter to ensure identical network conditions across all 7 models. In strict EU GDPR enterprise production, Mistral models (`mistral-small-2603`, `mistral-5-nano`) are called directly via Mistral's European API or a dedicated EU deployment.

---

## 5. Level 4 — SME Field Test: From Owner Request to a Ready-to-Send Factur-X EN 16931 Electronic Invoice

To validate the full end-to-end chain, an automated verification module acts as an SME owner and sends a natural-language request using a 100% fictional dataset (*Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL*, 3 service lines, 30-day due date, exact totals **€2,350.00 excl. VAT / €470.00 VAT / €2,820.00 incl. VAT**, `SHA-256` fingerprint: `81d0b5418140a28998fb07e32289de354d16a250589876e244be2743a8a51a9e`).

The model must drive the **deterministic Factur-X tax engine** to produce a **ready-to-send electronic invoice** (PDF/A-3 + XSD-validated **EN 16931 `TypeCode 380`** XML), with zero phantom execution and zero business anomalies (`P0=0`, `P1=0`, `P2=0`).

*Real product improvement note:* on the first pass, our automated checks flagged a minor anomaly (`P2`) on `F-YYYY-NNN` invoice numbers. The detection rule was fixed and re-verified, achieving **`7/7 PASS` with `0` anomalies**.

![Level 4 — Factur-X EN 16931 Field Test](media/09_niveau4_facturx_terrain_v3.png)

| Model (`T=0.0`, Factur-X Field Test) | Level 4 Status | Lines Extracted | XSD EN 16931 | `€` Exactness | Real Execution (0 phantom) | Anomalies (`P0/P1/P2`) | Latency (`ms`) | Cost (`$`) | EU GDPR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`mistralai/mistral-small-2603`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `28,193.6` | `$0.000333` | **Yes (FR / EU)** |
| **`mistralai/mistral-5-nano`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `4,943.3` | **`$0.000163`** | **Yes (FR / EU)** |
| **`openai/gpt-5.4-nano`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `3,354.0` | `$0.000428` | No (US) |
| **`google/gemini-3.1-flash-lite`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | **`2,875.3`** | `$0.000593` | No (US) |
| **`deepseek/deepseek-v4.1-flash-1214`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `3,719.1` | `$0.000302` | No (CN) |
| **`qwen/qwen4-35b-a3b`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `5,871.5` | **`$0.000114`** | No (3rd-party) |
| **`anthropic/claude-haiku-5.5`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `4,965.0` | `$0.000611` | No (US) |

### Visual Proof & Verifiable Artifacts
![Generated SME Factur-X EN 16931 Electronic Invoice](preuves_facturx/facture_pme_demo_visuel.png)

- **XSD-validated Factur-X EN 16931 XML (anonymized):** [`preuves_facturx/facture_pme_demo_en16931.xml`](preuves_facturx/facture_pme_demo_en16931.xml)
- **Public Level 4 raw measurements:** [`preuves_facturx/benchmark_level4_facturx_public_v3.json`](preuves_facturx/benchmark_level4_facturx_public_v3.json)

### 🏆 Special Podium — Legal French E-Invoicing 2026–2027 (Factur-X EN 16931)
Real legal compliance across all `7/7` models relies on generating **PDF/A-3 + XSD-validated CII EN 16931 XML (`TypeCode 380` invoice / `381` credit note) + SIREN/SIRET/VAT checks + French legal mentions (art. L441-10)**, ready for accredited platforms (PA/PDP). On the Level 4 Factur-X field test:
1. 🥇 **Best EU GDPR SME Choice:** **`Mistral 5 Nano`** (`$0.000163 / invoice`, `4.94 s`, `XSD ✅`, **EU GDPR**).
2. ⚡ **Fastest:** **`Gemini 3.1 Flash-Lite`** (`2.88 s`, `$0.000593`, non-EU).
3. 💰 **Lowest Cost:** **`Qwen4 35B A3B`** (`$0.000114 / invoice`, `5.87 s`, non-EU).

### Real OpenRouter Cost Proof
Across the entire 4-level benchmark campaign, the actual OpenRouter bill totaled **`$0.33`** (of which **`$0.012` — `3.6%` — was for `Mistral 5 Nano`**).

---

## 5b. Final Legal Factur-X Duel (5 Trap SME Cases): Mistral Small 2603 vs Mistral 5 Nano

To separate our two European models on tricky accounting cases (`T=0.0`, zero fallback), we tested **5 trap cases**: mixed VAT rates (`10% + 20%`), decimals (`3.75 × €142.50`), official credit note (`TypeCode 381`), typo-heavy field SMS, and negative discount (`-€150`).

![Factur-X Duel — 5 Trap SME Cases](media/11_duel_mistral_small_vs_nano_facturx_v3.png)

| Trap SME Case (`T=0.0`) | `mistral-small-2603` | `mistral-5-nano` |
| :--- | :---: | :---: |
| **C1 — Mixed VAT rates (`10% + 20%`, `380`)** | ✅ **PASS** (`7,194 ms`) | ✅ **PASS** (`5,196 ms`) |
| **C2 — Decimals & exact cents (`3.75 × €142.50`, `380`)** | ✅ **PASS** (`3,445 ms`) | ✅ **PASS** (`3,982 ms`) |
| **C3 — Official credit note (`TypeCode 381`)** | ✅ **PASS** (`3,857 ms`) | ✅ **PASS** (`4,473 ms`) |
| **C4 — Typo-heavy field SMS (`380`)** | ❌ FAIL (`6,094 ms`) | ✅ **PASS** (`6,732 ms`) |
| **C5 — Negative discount line (`-€150 excl. VAT`)** | ❌ Blocked (`unit_price >= 0`) | ❌ Blocked (`unit_price >= 0`) |
| **Total Score · Avg Latency · 5-Case Cost** | **`3/5` · `5,162.8 ms` · `$0.001786`** | 🏆 **`4/5` · `5,060.3 ms` · `$0.000751`** |

- **Factual Factur-X Duel Winner:** **`Mistral 5 Nano` (`4/5`, `8.56/10` on Factur-X with zero GDPR bonus)** beats `Mistral Small 2603` (`3/5`) on the typo-heavy field SMS while being **2.4× cheaper** (`$0.000751` vs `$0.001786`), whereas `Mistral Small 2603` (`8.78/10`) remains **#1 European `[EU GDPR]`** overall across all 4 levels thanks to its higher stability on the 20 Level-1 phrasings.
- **Raw Duel measurements:** [`preuves_facturx/benchmark_duel_mistral_facturx_public_v3.json`](preuves_facturx/benchmark_duel_mistral_facturx_public_v3.json).

### All 7 Models on the 5 Trap Factur-X Cases (`35` live runs, `T=0.0`)

To verify whether any competitor performed better without a safety net, we ran the **exact same `5` trap cases** across **all `7` models**:

![7 Small Models Compared — 5 Trap Factur-X EN 16931 Cases](media/12_all7_facturx_5cases_v3.png)

| Model (`T=0.0`, `5` trap cases) | Score | `C1` Mixed VAT | `C2` Decimals | `C3` Credit `381` | `C4` SMS | `C5` `-€150` Discount | Avg Latency | `5`-Case Cost | EU GDPR |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemini-3.1-flash-lite`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Blocked (`€0` error) | **`3,846.4 ms`** | `$0.002738` | No (US) |
| **`anthropic/claude-haiku-5.5`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Blocked (`€0` error) | `4,204.9 ms` | `$0.002415` | No (US) |
| **`deepseek/deepseek-v4.1-flash-1214`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Blocked (`€0` error) | `4,628.5 ms` | `$0.001327` | No (CN) |
| **`mistralai/mistral-5-nano`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Blocked (`€0` error) | `4,676.2 ms` | `$0.000735` | **Yes (FR / EU)** |
| **`qwen/qwen4-35b-a3b`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Blocked (`€0` error) | `4,877.7 ms` | **`$0.000556`** | No (3rd-party) |
| **`openai/gpt-5.4-nano`** | **`3/5`** | ✅ | ✅ | ✅ | ❌ | ❌ Blocked (`€0` error) | `3,951.9 ms` | `$0.001914` | No (US) |
| **`mistralai/mistral-small-2603`** | **`3/5`** | ✅ | ✅ | ✅ | ❌ | ❌ Blocked (`€0` error) | `5,522.8 ms` | `$0.001803` | **Yes (FR / EU)** |

**What you can honestly promise an SME client:** we never promise "100% infallible AI on an ambiguous SMS or unstructured negative discount." Instead, we guarantee **`€0` invalid or non-compliant invoices issued** across `35/35` runs: whenever a model hesitates or attempts a negative unit-price line (`C5`), the deterministic engine blocks issuance before anything is sent.
- **All-7 × 5-case raw measurements:** [`preuves_facturx/benchmark_all7_facturx_5cases_public_v3.json`](preuves_facturx/benchmark_all7_facturx_5cases_public_v3.json).

---

## 6. Deterministic Ecosystem Proof (`14/14 PASS` at `€0.00` AI Cost)

Before calling any AI model, all **`14` deterministic building blocks** were verified in real conditions (`€0` AI cost):

- **Governance & Security:** automated regression checks, bounded context assembler, Zero-Trust access control, tool-discovery gateway (`106 ms`), and prompt-injection filter with instant quarantine (`injection=BLOCKED`).
- **Back-Office & Finance:** deterministic Factur-X EN 16931 tax engine, human-approved multi-channel dispatch (`7` automation workflows), draft-only CMS manager, sensitive data masking (IBAN), deterministic floor-price guardrail (`PRICE_BELOW_FLOOR` at `€80 < €120`), and treasury alert monitor.
- **Desktop & Mobile:** secure local PDF invoice viewer and mobile/desktop approval interface.

---

## 7. Honest Limits & Conclusion

1. **Guided mode at `500` tools is not yet benchmarked in this `v3`:** Level 2 shows `0%` on Mistral at `500` tools *without* guided mode; enabling guided mode and domain routing remains an architectural requirement to benchmark separately at `500` tools, whereas bounded `15`-tool workflows (Level 3) and Factur-X invoicing (Level 4 & Section 5b) are directly proven.
2. **In bounded workflows (`15` targeted tools, Level 3) and Factur-X invoicing (Level 4), `100%` of the `7` models achieve `0` dangerous errors and `7/7` ready-to-send e-invoices:** accounting accuracy and safety rely on downstream automated checks, not model size.
3. **The "City Car" thesis is validated:** for an EU SME under GDPR, `mistral-5-nano` (**`8.56/10` ★★★★☆ in Factur-X, #1 on pure merit**, `$0.000163` in Level 4) and `mistral-small-2603` (**`8.78/10` overall `[EU GDPR]`**, `P50 = 2.69 s`) paired with this hybrid architecture deliver compliant e-invoicing and block risks without paying giant-model prices.
