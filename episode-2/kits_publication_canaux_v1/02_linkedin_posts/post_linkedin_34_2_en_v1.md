# LinkedIn Post EN — Episode 2 (Ready to publish)

**Recommended visuals to attach:**
1. `media/16_avant_apres_correctifs_faiblesses_34_2.png`
2. `media/14_courbe_survie_15_500_outils_v3.png`

---

**Post text:**

Yesterday we shared our e-invoicing benchmark on small AI models.
Today: **when does a small AI break when your business connects 15, 30, 50, 100, or 500 tools?**

In plain English: **give a small AI 500 buttons at once and it gets confused and expensive; add a smart filter that shows only the 12 right buttons and accuracy jumps to 100% for under $0.25 per 1,000 actions.**

And the best part of testing **8 small models** was **the 2 weaknesses in our own system** it forced us to fix:

1️⃣ **Official e-invoices with commercial discounts: `0/7` ➔ `5/5` (`100%`)**
Our engine originally blocked negative lines. After adding official discount support, **`Mistral 5 Flash` `[EU GDPR]`** scored **`5/5`** with **`€0` error** (~$0.0011 for 5 invoices).

2️⃣ **Smart filter over `500` tools: `87.5%` ➔ `100.0%`**
Everyday business terms like *"trésorerie"* missed the finance tool among 500 choices. After adding business synonyms:
✅ **Filter recall: `100.0%` (`8/8`)**
✅ **`GPT-5.4 Nano`: `100.0%`** (`$0.15 / 1,000 actions`, ~`1.1s`)
✅ **`Gemini 3.5 Flash-Lite`: `100.0%`** (`$0.24 / 1,000 actions`, ~`1.0s`)
✅ **`Mistral 5 Nano` `[EU GDPR]`: `80.0%`** (`$0.06 / 1,000 actions`)
✅ **`0` dangerous errors** across `400` runs.

👉 Full Episode 2 report & Before/After charts in the **first comment**.

#AI #LLM #EnterpriseAI #EInvoicing #SoftwareArchitecture #Benchmark

---

**First comment:**
Full Episode 2 report (plain-English SMB guide + "Which model should you pick?" + Before/After charts): https://github.com/tayier-ai/benchmark-small-llms-facturx-2026/tree/main/episode-2
