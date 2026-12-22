# Episode 2 — 15 to 500 Tools: Where Do Small LLMs Actually Break?

![Episode 2 Cover](../../media/00_cover_devto_34_2_1000x420_en_v1.png)

> ### Plain-English Summary for Business Leaders
> **Give a small AI 500 buttons at once and it gets confused and expensive; add a smart filter that shows only the 12 right buttons and accuracy jumps to 100% for under $0.25 per 1,000 actions.**

## Which Model Should You Pick?

| Business Priority | Recommended Model | Accuracy on 500 Filtered Tools | Cost per 1,000 Actions | Typical Speed |
| :--- | :--- | :---: | :---: | :---: |
| **100% stability at every scale** | **`google/gemini-3.5-flash-lite`** | **`100.0%`** (`10/10`) | **`$0.24`** | **~1 second** |
| **Lowest cost at 100% with filter** | **`openai/gpt-5.4-nano`** | **`100.0%`** (`10/10`) | **`$0.15`** | **~1.1 seconds** |
| **European Sovereignty `[EU GDPR]`** | **Dual `Mistral 5 Flash` + `Mistral 5 Nano`** | **`5/5` e-invoicing** · **`80%`** routed | **`$0.06` – `$0.13`** | **~1.6 – 2.9 s** |

- **`0` dangerous errors across `400` runs**: no model triggered a forbidden action.

![Survival Curve 15 to 500 tools](../../media/14_courbe_survie_15_500_outils_v3.png)

![Before / After Fixing 2 Weaknesses](../../media/16_avant_apres_correctifs_faiblesses_34_2.png)

## The 2 Weaknesses Fixed & Re-Measured

1. **Official e-invoices with commercial discounts (`0/7` ➔ `5/5`)**: added official discount handling while keeping our negative-invoice guard (`Mistral 5 Flash` `[EU GDPR]` at **`5/5`**, `€0` error).
2. **Smart filter over `500` tools (`87.5%` ➔ `100.0%`)**: added bilingual business synonyms (*"trésorerie"* ➔ finance) and stopword filtering.
