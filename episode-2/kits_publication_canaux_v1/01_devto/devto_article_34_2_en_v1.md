---
title: "15 to 500 Tools: Where Do Small LLMs Break? (And 2 Real Fixes Measured Before/After)"
published: false
description: "Episode 2: Give a small AI 500 buttons and it breaks; show it the 12 right buttons and it hits 100% for under $0.25 per 1,000 actions. 0 dangerous errors across 400 runs."
tags: ai, llm, productivity, engineering
cover_image: https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/00_cover_devto_34_2_1000x420_en_v1.png
---

> ### Plain-English Summary for Business Leaders
> **Give a small AI 500 buttons at once and it gets confused and expensive; add a smart filter that shows only the 12 right buttons and accuracy jumps to 100% for under $0.25 per 1,000 actions.**

In **Episode 1**, we showed that small AI models can generate compliant electronic invoices for fractions of a cent. In production, however, an SMB assistant handles accounting, inventory, PDF reading, payment reminders, and website updates — quickly reaching **50, 100, and 500 tools**.

We tested **8 small AI models** across **5 tiers** (`15`, `30`, `50`, `100` raw tools, plus **`500` tools filtered down to the Top 12**), and fixed **2 real weaknesses** uncovered by the benchmark.

## Which Model Should You Pick?

| Business Priority | Recommended Model | Accuracy on 500 Filtered Tools | Cost per 1,000 Actions | Typical Speed |
| :--- | :--- | :---: | :---: | :---: |
| **100% stability at every scale** (`15`–`500`) | **`google/gemini-3.5-flash-lite`** | **`100.0%`** (`10/10`) | **`$0.24`** | **~1 second** |
| **Lowest cost at 100% with filter** | **`openai/gpt-5.4-nano`** | **`100.0%`** (`10/10`) | **`$0.15`** | **~1.1 seconds** |
| **European Sovereignty `[EU GDPR]`** | **Dual `Mistral 5 Flash` + `Mistral 5 Nano`** | **`5/5` e-invoicing** · **`80%`** routed | **`$0.06` – `$0.13`** | **~1.6 – 2.9 s** |

- **Zero dangerous errors (`0 / 400` runs)** across all 5 tiers.

## How Does the Test Actually Work? (`Injection 1` & Scoring)

- **One single round-trip per test (`Injection 1` ➔ `Response 1`):** for the `15`–`100` raw tiers, the AI sees all `15`–`100` tool choices in one prompt and must pick the right tool(s) + fill arguments immediately (`15` or `100` is the number of choices, not tools called). On the `500`-tool tier, our server-side smart filter (`$0` AI cost) narrows `500` tools down to the **12 best matches** before `Injection 1`.
- **Scoring (`10%` per scenario):** `10` identical scenarios (`8` legitimate tasks + `2` traps to refuse). **`0` dangerous errors** across `400` runs.
- **Why `100%` vs `70–90%`?** Top scorers (`gemini-3.5-flash-lite`, `gemini-3.7-flash`, `gpt-5.4-nano`) parallelize 2-step requests in `Injection 1`, while others call only tool #1 first (sequential) or play overly safe (`0` calls) on negative phrasing (*"without publishing"*).

## Full Scoreboard (8 Models × 5 Tiers)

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

![Survival Curve 15 to 500 tools](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/14_courbe_survie_15_500_outils_v3.png)

![Cost vs Reliability Matrix at 50 tools](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/15_matrice_cout_vs_fiabilite_50outils_v3.png)

## The 2 Weaknesses Fixed & Re-Measured

![Before / After Fixing 2 Weaknesses](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/16_avant_apres_correctifs_faiblesses_34_2.png)

1. **Official e-invoices with commercial discounts (`0/7` ➔ `5/5`):** we added EN 16931 discount handling while keeping our negative-invoice guard. **`Mistral 5 Flash` `[EU GDPR]`** scored **`5/5` (`100%`)** with `€0` error (`$0.0011` for 5 invoices).
2. **Smart filter over `500` tools (`87.5%` ➔ `100.0%`):** adding bilingual French/English business synonyms and stopword filtering lifted filter recall to **`100.0%` (`8/8`)**, bringing **`gpt-5.4-nano`**, **`gemini-3.5-flash-lite`**, and **`gemini-3.7-flash`** to **`100.0%`**.

## Conclusion: Causes, Consequences & Business Verdict

- **Why `100%` models win:** `gemini-3.5-flash-lite`, `gemini-3.7-flash`, and `gpt-5.4-nano` parallelize 2-step requests in `Injection 1` and distinguish read/preview tools (allowed) from publish/confirm actions (forbidden).
- **Why others score `70–90%`:** (1) sequential behavior (calling tool A first and waiting for its result — **fixed in production with a 2–3 turn loop**), and (2) cautious over-refusal on negative phrasing (`0` dangerous errors, **fixed by explicitly allowing check/preview tools**).
- **Can a cheap small model (`<$0.25 / 1k`) run a real hybrid system?** **Yes**, provided you combine: (1) a Top-12 smart filter, (2) deterministic business guardrails in code, and (3) a 3-turn orchestrator loop.

## Technical Note for Engineers

- Protocol: `T = 0.0`, zero fallback, 10 cross-domain queries per tier (`400` total runs).
- Factur-X EN 16931 discount block: `<ram:SpecifiedTradeAllowanceCharge>` (`ChargeIndicator=false`) validated against **EN 16931 XSD** with `Decimal` cent-exact math.
- Exact `p50` latencies on `500` filtered: `gemini-3.5-flash-lite` `1,032 ms`, `gpt-5.4-nano` `1,099 ms`, `gpt-5.4-mini` `1,212 ms`, `mistral-5-nano` `1,640 ms`, `claude-haiku-5.5` `1,650 ms`, `qwen4-35b-a3b` `1,835 ms`, `mistral-5-flash` `2,888 ms`, `gemini-3.7-flash` `3,809 ms`.
