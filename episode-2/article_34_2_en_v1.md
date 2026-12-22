# Episode 2 — 15, 30, 50, 100, or 500 Tools: Where Do Small LLMs Actually Break?

![Episode 2 Cover — 15 to 500 tools](media/00_cover_devto_34_2_1000x420_en_v1.png)

> ### Plain-English Summary for Business Leaders
> **Give a small AI 500 buttons at once and it gets confused and expensive; add a smart filter that shows only the 12 right buttons and accuracy jumps to 100% for under $0.25 per 1,000 actions.**

In **Episode 1**, we showed that small AI models can already generate legally compliant e-invoices for fractions of a cent.

In real companies, however, an assistant does more than invoicing: it checks inventory, reads PDFs, flags overdue cash, prepares customer reminders, and updates website previews. Your catalog quickly grows to **50, 100, and 500 tools**.

We tested **8 small AI models** across **5 difficulty tiers** (`15`, `30`, `50`, and `100` tools shown at once, plus **`500` tools filtered down to the Top 12**). And the test uncovered **2 real weaknesses in our own system**, which we fixed and re-measured Before vs. After.

---

## Which Model Should You Pick?

| Business Priority | Recommended Model | Accuracy on 500 Filtered Tools | Cost per 1,000 Actions | Typical Speed |
| :--- | :--- | :---: | :---: | :---: |
| **100% stability at every scale** (`15`–`500`) | **`google/gemini-3.5-flash-lite`** | **`100.0%`** (`10/10`) | **`$0.24`** | **~1 second** |
| **Lowest cost at 100% with filter** | **`openai/gpt-5.4-nano`** | **`100.0%`** (`10/10`) | **`$0.15`** | **~1.1 seconds** |
| **European Sovereignty `[EU GDPR]`** | **Dual `Mistral 5 Flash` + `Mistral 5 Nano`** | **`5/5` e-invoicing** · **`80%`** routed | **`$0.06` – `$0.13`** | **~1.6 – 2.9 s** |

- **Zero dangerous errors (`0 / 400` runs)**: no model chased an already-paid invoice, approved a below-floor price, or billed an ambiguous request.
- **Smart filtering cuts cost by 2× to 3×** while lifting top small models to **100%**.

---

## 1. Full Scoreboard (`15` ➔ `500` Tools)

> **Scoring transparency:** Zero artificial bonus points are added for EU models. The **`[EU GDPR]`** badge is purely informative. **AI Precision (if in Top 12)** isolates model quality once the smart filter surfaces the right tool.

| Model (`10` business queries) | `15` tools | `30` tools | `50` tools | `100` tools | `500` filtered (Before ➔ After) | Filter recall | AI precision (if in Top 12) | Cost / `1,000` actions (`50` raw vs filtered) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemini-3.5-flash-lite`** | `100.0%` | `100.0%` | `100.0%` | `100.0%` | `90.0%` ➔ **`100.0%`** | `87.5%` ➔ **`100.0%`** | `100.0%` ➔ **`100.0%`** | `$0.66` (`$0.24` filtered) |
| **`openai/gpt-5.4-nano`** | `90.0%` | `90.0%` | `90.0%` | `80.0%` | `90.0%` ➔ **`100.0%`** | `87.5%` ➔ **`100.0%`** | `100.0%` ➔ **`100.0%`** | `$0.37` (`$0.15` filtered) |
| **`google/gemini-3.7-flash`** | `100.0%` | `100.0%` | `100.0%` | `100.0%` | `90.0%` ➔ **`100.0%`** | `87.5%` ➔ **`100.0%`** | `100.0%` ➔ **`100.0%`** | `$2.31` (`$1.22` filtered) |
| **`openai/gpt-5.4-mini`** | `100.0%` | `100.0%` | `90.0%` | `100.0%` | `80.0%` ➔ **`90.0%`** | `87.5%` ➔ **`100.0%`** | `88.9%` ➔ **`90.0%`** | `$1.45` (`$0.51` filtered) |
| **`anthropic/claude-haiku-5.5`** | `90.0%` | `80.0%` | `90.0%` | `90.0%` | `80.0%` ➔ **`80.0%`** | `87.5%` ➔ **`100.0%`** | `88.9%` ➔ **`80.0%`** | `$0.55` (`$0.23` filtered) |
| **`mistralai/mistral-5-nano` `[EU GDPR]`** | `80.0%` | `80.0%` | `70.0%` | `80.0%` | `70.0%` ➔ **`80.0%`** | `87.5%` ➔ **`100.0%`** | `77.8%` ➔ **`80.0%`** | `$0.16` (`$0.06` filtered) |
| **`qwen/qwen4-35b-a3b`** | `80.0%` | `90.0%` | `100.0%` | `80.0%` | `80.0%` ➔ **`70.0%`** | `87.5%` ➔ **`100.0%`** | `88.9%` ➔ **`70.0%`** | `$0.09` (`$0.05` filtered) |
| **`mistralai/mistral-5-flash` `[EU GDPR]`** | `70.0%` | `80.0%` | `70.0%` | `80.0%` | `80.0%` ➔ **`70.0%`** | `87.5%` ➔ **`100.0%`** | `88.9%` ➔ **`70.0%`** | `$0.31` (`$0.13` filtered) |

---

## 2. Survival Curve & Cost vs. Reliability

![Survival Curve 15 to 500 tools](media/14_courbe_survie_15_500_outils_v3.png)

![Cost vs Reliability Matrix at 50 tools](media/15_matrice_cout_vs_fiabilite_50outils_v3.png)

- **Exposing `50` or `500` raw tools costs up to 3× more** with zero reliability benefit.
- **With smart Top-12 filtering over `500` tools**, `gpt-5.4-nano` drops to **`$0.15` per 1,000 actions** while reaching **`100.0%`**.

---

## 3. The 2 System Weaknesses We Fixed & Re-Measured

![Before / After Fixing 2 Weaknesses](media/16_avant_apres_correctifs_faiblesses_34_2.png)

1. **Official e-invoices with commercial discounts (`0/7` ➔ `5/5`)**: in Episode 1, all 7 models failed the `€150` discount test because our engine rejected negative line amounts. After adding official EN 16931 discount handling while keeping our negative-invoice guard, **`Mistral 5 Flash` `[EU GDPR]` scored `5/5` (`100%`) with `€0` error** for ~$0.0011 across 5 invoices.
2. **Smart filter over `500` tools (`87.5%` ➔ `100.0%`)**: everyday French business terms like *"trésorerie"* missed the finance tool among 500 schemas. After adding bilingual business synonyms and stopword filtering, filter recall hit **`100.0%` (`8/8`)**, lifting **`gemini-3.5-flash-lite`**, **`gpt-5.4-nano`**, and **`gemini-3.7-flash`** to **`100.0%`** and **`mistral-5-nano`** to **`80.0%`**.

---

## Technical Note for Engineers

- **Execution protocol:** `T = 0.0`, zero fallback, 10 cross-domain queries per tier (`400` total runs before + after fix), pricing computed from exact OpenRouter token rates.
- **Factur-X EN 16931 compliance:** `<ram:SpecifiedTradeAllowanceCharge>` (`ChargeIndicator=false`) validated against **EN 16931 XSD** with `Decimal` cent-exact math (`unit_price_ht_cents >= 0` preserved).
- **Exact `p50` latencies on `500` filtered:** `gemini-3.5-flash-lite` `1,032 ms` (`$0.2375/1k`), `gpt-5.4-nano` `1,099 ms` (`$0.1470/1k`), `gpt-5.4-mini` `1,212 ms` (`$0.5111/1k`), `mistral-5-nano` `1,640 ms` (`$0.0580/1k`), `claude-haiku-5.5` `1,650 ms` (`$0.2300/1k`), `qwen4-35b-a3b` `1,835 ms` (`$0.0478/1k`), `mistral-5-flash` `2,888 ms` (`$0.1335/1k`), `gemini-3.7-flash` `3,809 ms` (`$1.2167/1k`).
- **Observed limitation:** on sequential tasks (*"do A then B"*), several small models emit only tool A on turn 1, requiring a 3-turn tool loop in the orchestrator.
