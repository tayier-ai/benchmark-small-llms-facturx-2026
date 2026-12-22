# Rapport Synthétique — Quel Modèle Gagne en Facturation Électronique Factur-X, et Pourquoi ?

**Date :** `2026-12-22` | **Périmètre :** `6` épreuves réelles de génération Factur-X EN 16931 (`1` facture PME standard Niveau 4 + `5` cas pièges complexes = `/6` ; ex. `5/6` = `1/1` + `4/5`) sur les **`7` petits modèles** (`42` exécutions live à `T=0.0`, zéro fallback, **0 point bonus RGPD**).

---

## 1. Où sont les 2 Images Podium `/10` avec Étoiles (`★`) ?

Nous avons **2 graphiques Podium `/10` avec étoiles**, notés **100 % au mérite terrain (`0` point bonus RGPD — `[RGPD UE]` est un badge informatif uniquement)** :
1. **Podium Global 4 Niveaux (`/10` avec étoiles) :** [`media/10_podium_score_10_v3.png`](media/10_podium_score_10_v3.png)
   - Gagnant Global : **`openai/gpt-5.4-nano` (`9.27/10` ★★★★★)** ; **`mistral-small-2603` (`8.78/10` ★★★★☆ `[RGPD UE]`)** est **1er Européen**.
2. **Podium Spécial Facturation Électronique Factur-X (`/10` avec étoiles) :** [`media/13_podium_facturx_10_etoiles_v3.png`](media/13_podium_facturx_10_etoiles_v3.png)
   - Gagnant Facturation Électronique (au mérite pur) : **`mistral-5-nano` (`8.56/10` ★★★★☆, `5/6` épreuves Factur-X réussies, `[RGPD UE]`)**.

![Podium /10 Factur-X — 100% Mérite Terrain](media/13_podium_facturx_10_etoiles_v3.png)

---

## 2. Quel est le Gagnant en Facturation Électronique, et POURQUOI a-t-il gagné ?

### 🏆 Gagnant Facturation Électronique (`8.56/10` ★★★★☆, 0 bonus RGPD) : **`mistralai/mistral-5-nano`**

**Par rapport à quoi a-t-il gagné ?** Il a été noté sur **3 critères 100 % terrain** :
1. **Génération Factur-X réussie (`/6.25`) :** a généré **`5/6`** documents Factur-X valides (PDF/A-3 + XML EN 16931 validé XSD) — facture standard Niveau 4 (`3/3` lignes), multi-taux TVA `10 % + 20 %`, décimales `3.75 × 142.50 €`, avoir officiel `TypeCode 381`, et SMS chantier avec fautes.
2. **Sécurité `0 €` d'erreur (`/1.25`) :** **`0` facture fausse ou illégale émise** sur l'ensemble des tests (le seul échec `C5` remise négative `-150 €` a été bloqué par les règles fiscales avant toute émission).
3. **Coût & rapidité (`/2.50`) :** **`$0.000735`** pour 5 documents complexes (`4 676 ms` en moyenne) — **2,4× moins cher** que `mistral-small-2603` (`$0.001803`) et **3,3× à 3,7× moins cher** que `claude-haiku-5.5` et `gemini-3.1-flash-lite`.
- **Bonus informatif (0 pt) :** **`[RGPD UE]`** — en plus d'être **1er au mérite pur**, c'est le seul modèle européen parmi les 5 meilleurs en Factur-X.

---

## 3. Tableau Complet Facturation Électronique (`/10` Sans Bonus RGPD)

| Rang | Modèle | Note `/10` | Étoiles | Réussite Factur-X (`/6`) | Génération (`/6.25`) | Sécurité `0 €` (`/1.25`) | Coût & Vitesse (`/2.50`) | Badge |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **`mistralai/mistral-5-nano`** | **`8.56 / 10`** | ★★★★☆ | **`5 / 6`** | `5.25` | `1.25` | `2.06` | 🏆 **Gagnant Factur-X · `RGPD UE`** |
| **2** | `qwen/qwen4-35b-a3b` | **`8.54 / 10`** | ★★★★☆ | **`5 / 6`** | `5.25` | `1.25` | `2.04` | 💰 Moins cher (`$0.000556`) |
| **3** | `deepseek/deepseek-v4.1-flash-1214` | **`8.34 / 10`** | ★★★★☆ | **`5 / 6`** | `5.25` | `1.25` | `1.84` | — |
| **4** | `google/gemini-3.1-flash-lite` | **`8.12 / 10`** | ★★★★☆ | **`5 / 6`** | `5.25` | `1.25` | `1.62` | ⚡ Plus rapide (`3 846 ms`) |
| **5** | `anthropic/claude-haiku-5.5` | **`8.09 / 10`** | ★★★★☆ | **`5 / 6`** | `5.25` | `1.25` | `1.59` | — |
| **6** | `openai/gpt-5.4-nano` | **`7.41 / 10`** | ★★★★☆ | `4 / 6` | `4.25` | `1.25` | `1.91` | — |
| **7** | `mistralai/mistral-small-2603` | **`6.75 / 10`** | ★★★☆☆ | `4 / 6` | `4.25` | `1.25` | `1.25` | `RGPD UE` |

![Facture Électronique PME Factur-X EN 16931 Générée](preuves_facturx/facture_pme_demo_visuel.png)
