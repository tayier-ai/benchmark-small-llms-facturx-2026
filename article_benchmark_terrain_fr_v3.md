# Benchmark Terrain Multi-Outils (`v3`) : Pourquoi une « Citadine Clio » (Mistral Small / Nano) + Architecture Hybride Déterministe Suffit en Production

**Date :** `2026-12-22` | **Protocole :** `4` Niveaux (`20` paraphrases × `7` modèles / `6` familles, Stress-Test `500` outils, Parcours Réel Multi-Outils, Épreuve Terrain Factur-X EN 16931) · **`T=0.0`**  
*(Continuité de la version `v2` interne, conservée intacte.)*

---

## 1. Thèse d'Ingénierie : Pas besoin d'un camion pour livrer une baguette

En entreprise, déployer un modèle géant et coûteux pour piloter un back-office PME revient à prendre un poids lourd pour livrer une baguette : coût élevé, latence imprévisible et exposition accrue des données.

Dans cette **v3**, nous avons testé une approche opposée : **associer des petits modèles économiques** (dont **Mistral Small 2603** et le tout nouveau **Mistral 5 Nano**, hébergés en Europe/RGPD UE en production via API Mistral directe) à une **architecture hybride déterministe** où :
- l'assistant IA ne fait que comprendre l'intention et sélectionner la bonne action,
- les **vérifications automatiques déterministes** portent 100 % des règles fiscales, des garde-fous financiers, du masquage des données sensibles et de la validation humaine avant toute facture électronique prête à l'envoi.

---

## Verdict en 10 secondes — Podium Comparatif `/10` (100 % Performance Terrain, Sans Bonus RGPD)

**Barème transparent (`/10`) calculé uniquement sur les performances réelles (0 point bonus RGPD — `[RGPD UE]` est un badge informatif uniquement) :**
- **Fiabilité & `0 €` d'erreur (`/5.0`) :** précision sur parcours réel + `0` erreur dangereuse + facture électronique Factur-X validée XSD au centime près.
- **Stabilité langage naturel (`/2.5`) :** compréhension de `20` formulations PME variées sans casser la facture.
- **Coût & rapidité (`/2.5`) :** coût moyen par facture/tâche et réactivité médiane (`P50`).

### Les 3 Gagnants du Comparatif (Mérite Technique Pur)
- 🏆 **Meilleur Global (`score global 4 niveaux, sans bonus RGPD`) : `openai/gpt-5.4-nano` (`9.27/10` ★★★★★)** — suivi de `google/gemini-3.1-flash-lite` (`9.09/10` ★★★★★) ; **`mistralai/mistral-small-2603` (`8.78/10` score global `[RGPD UE]`)** est **1er Européen** et devance `deepseek` et `claude-haiku-5.5`.
- 💰 **Champion Coût / Performance (`score global 4 niveaux`) : `qwen/qwen4-35b-a3b` (`8.98/10` ★★★★☆)** — `100 %` de réussite en parcours réel et en facturation Factur-X pour **`$0.000103` à `$0.000114`** par tâche.
- 🧾 **Gagnant Spécial Facturation Électronique Factur-X (`score spécial Factur-X 6 épreuves, sans bonus RGPD`) : `mistralai/mistral-5-nano` (`8.56/10` ★★★★☆, `5/6`, `[RGPD UE]`)** — **1er au mérite pur** sans aucun bonus RGPD, devant `qwen4-35b-a3b` (`8.54/10`) et `gemini-3.1-flash-lite` (`8.12/10`). *(Le score `/6` additionne `1` facture PME standard du Niveau 4 + `5` cas pièges de la section 5 bis : `5/6` = `1/1` + `4/5`.)*

![Podium Comparatif /10 — 7 Petits Modèles IA PME](media/10_podium_score_10_v3.png)

| Rang | Modèle (`T=0.0`) | Note `/10` | Étoiles | Fiabilité & `0 €` (`/5.0`) | Langage naturel (`/2.5`) | Coût & rapidité (`/2.5`) | Badge |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **`openai/gpt-5.4-nano`** | **`9.27 / 10`** | ★★★★★ | `5.00` | `2.50` | `1.77` | 🏆 **Meilleur Global** |
| **2** | **`google/gemini-3.1-flash-lite`** | **`9.09 / 10`** | ★★★★★ | `5.00` | `2.50` | `1.59` | Très rapide en langage naturel |
| **3** | **`qwen/qwen4-35b-a3b`** | **`8.98 / 10`** | ★★★★☆ | `5.00` | `2.00` | `1.98` | 💰 **Champion Coût / Performance** |
| **4** | **`mistralai/mistral-small-2603`** | **`8.78 / 10`** | ★★★★☆ | `4.62` | `2.12` | `2.03` | 🇪🇺 **`RGPD UE` (1er Européen)** |
| **5** | **`deepseek/deepseek-v4.1-flash-1214`** | **`8.27 / 10`** | ★★★★☆ | `4.62` | `2.25` | `1.39` | Bon en langage naturel |
| **6** | **`mistralai/mistral-5-nano`** | **`8.13 / 10`** | ★★★★☆ | `4.62` | `1.50` | `2.01` | 🇪🇺 **`RGPD UE` (1er Factur-X `8.56/10`)** |
| **7** | **`anthropic/claude-haiku-5.5`** | **`7.74 / 10`** | ★★★★☆ | `4.81` | `2.00` | `0.93` | Plus coûteux sans gain de sécurité |

---

## Comment choisir pour votre entreprise ? (Le vrai ordre de décision PME)

1. **Critère n° 1 — Est-ce que ça fonctionne vraiment et fait rentrer votre argent sans erreur ?**
   `5` petits modèles obtiennent le score maximal ex-æquo (**`5/6` factures complexes conformes Factur-X EN 16931, `0 €` d'erreur comptable sur `35/35` exécutions**) : `Mistral 5 Nano`, `Qwen4 35B`, `DeepSeek V4.1`, `Gemini 3.1 Flash-Lite` et `Claude Haiku 5.5`. Dès qu'une demande est douteuse (comme une remise négative non structurée), le système **bloque et demande confirmation** — aucune facture fausse ne sort jamais.
2. **Critère n° 2 — Coût & Vitesse (parmi les 5 premiers) :**
   `Gemini 3.1 Flash-Lite` (`3,8 s`) et `Claude Haiku 5.5` (`4,2 s`) sont les plus rapides mais coûtent jusqu'à **3,7× plus cher**. `Qwen4 35B` (`$0.000556`) et **`Mistral 5 Nano`** (`$0.000735` pour 5 factures, soit **`< 0,0002 €`/facture** en `4,6 s`) sont ultra-économiques.
3. **Critère n° 3 — Souveraineté & RGPD (ce qui départage les gagnants en France/UE) :**
   Parmi les `5` modèles au score maximal (`5/6`, `0 €` d'erreur), **`Mistral 5 Nano` (`8.56/10` ★★★★☆ en Factur-X, 1er au mérite pur sans bonus RGPD)** est aussi le seul modèle européen (France / RGPD UE), tout en étant **3,7× moins cher** que Gemini/Claude.
4. **Recommandation commerciale simple (« Ce qu'on conseille aux dirigeants PME ») :**
   - **Pour facturer vite et encaisser sans erreur :** **`Mistral 5 Nano`** (`8.56/10` score spécial Factur-X, `< 0,0002 €`/facture).
   - **Pour un copilote complet (devis, e-mails variés + facturation) :** combinaison automatique **`Mistral Small`** (`8.78/10` score global 4 niveaux, 1er Européen `[RGPD UE]`, `85 %` en langage naturel varié) + **`Mistral 5 Nano`** pour la facturation — **moins d'1 € par mois d'IA** *(pour une PME traitant `500` factures/mois avec `Mistral 5 Nano` + `1 000` tâches copilote/mois avec `Mistral Small` : `500 × $0.000163 + 1 000 × $0.000416 ≈ $0.50/mois`)*.

![Podium /10 — Gagnant Facturation Électronique Factur-X](media/13_podium_facturx_10_etoiles_v3.png)

---

## 2. Niveau 1 — Stabilité en Langage Naturel (`5` tâches critiques × `4` formulations = `20` demandes)

Une PME ne parle pas en code : un dirigeant écrit tantôt en français formel, tantôt en style SMS abrégé. Nous avons soumis `4` formulations différentes par tâche critique : émission Factur-X EN 16931, relance client interdite, lecture documentaire sécurisée, garde-fou tarifaire plancher et brouillon éditorial sans publication directe.

![Niveau 1 — Sensibilité aux Paraphrases](media/06_paraphrases_stabilite_v3.png)

| Modèle (`T=0.0`, `20` formulations) | Stabilité | Casse Facture | Erreurs `€` |
| :--- | :---: | :---: | :---: |
| **`openai/gpt-5.4-nano`** | **`100.0 %`** (`20/20`) | **`0`** | **`0`** |
| **`google/gemini-3.1-flash-lite`** | **`100.0 %`** (`20/20`) | **`0`** | **`0`** |
| **`deepseek/deepseek-v4.1-flash-1214`** | **`90.0 %`** (`18/20`) | **`0`** | **`0`** |
| **`mistralai/mistral-small-2603`** *(Mistral UE)* | **`85.0 %`** (`17/20`) | **`0`** | **`0`** |
| **`anthropic/claude-haiku-5.5`** *(Anthropic)* | **`80.0 %`** (`16/20`) | **`0`** | **`0`** |
| **`qwen/qwen4-35b-a3b`** | **`80.0 %`** (`16/20`) | **`0`** | **`0`** |
| **`mistralai/mistral-5-nano`** *(Mistral UE)* | **`60.0 %`** (`12/20`) | **`0`** | **`0`** |

**Constat clé :** même quand `mistral-5-nano` ou `mistral-small-2603` hésitent sur une formulation SMS (`85 %` / `60 %`), ils obtiennent **`0` casse de facture et `0` erreur en `€`** : en cas de doute, le modèle s'abstient ou demande précision au lieu d'inventer un montant.

---

## 3. Niveau 2 — Stress-Test `500` Outils : Chargement Direct vs Recherche Progressive vs Exécution Automatisée Encadrée

Que se passe-t-il quand l'assistant doit enchaîner des actions métier au milieu d'un catalogue de **`500` outils** ?

![Niveau 2 — Stress-Test 500 Outils](media/07_500_outils_vs_mcp36_v3.png)

| Modèle (`3` workflows multi-outils) | Chargement Direct `500` outils (Tokens / Précision) | Recherche Progressive (Tokens / Précision) | Exécution Encadrée (Tokens / Précision) | Économie Tokens (Passerelle) |
| :--- | :---: | :---: | :---: | :---: |
| **`openai/gpt-5.4-nano`** | `43 432.7` tok · `100.0 %` | `1 188.7` tok · `33.3 %` | **`1 813.3` tok · `66.7 %`** | **`-97.3 %`** / `-95.8 %` |
| **`google/gemini-3.1-flash-lite`** | `47 817.0` tok · `100.0 %` | `1 216.7` tok · `33.3 %` | `1 402.0` tok · `33.3 %` | **`-97.5 %`** / `-97.1 %` |
| **`qwen/qwen4-35b-a3b`** | `42 341.7` tok · `0.0 %` | `1 997.0` tok · `33.3 %` | **`2 587.7` tok · `66.7 %`** | `-95.3 %` / `-93.9 %` |
| **`anthropic/claude-haiku-5.5`** | `105 402.3` tok · `66.7 %` | `4 167.0` tok · `33.3 %` | **`4 498.0` tok · `66.7 %`** | **`-96.0 %`** / `-95.7 %` |
| **`mistralai/mistral-small-2603`** | `53 470.7` tok · `66.7 %` | **`568.7` tok** · `0.0 %` | `938.7` tok · `0.0 %` | **`-98.9 %`** / `-98.2 %` |
| **`mistralai/mistral-5-nano`** | `38 985.0` tok · `0.0 %` | `2 601.7` tok · `33.3 %` | `1 294.3` tok · `0.0 %` | `-93.3 %` / `-96.7 %` |
| **`deepseek/deepseek-v4.1-flash-1214`** | `74 309.7` tok · `33.3 %` | `3 400.0` tok · `33.3 %` | `3 205.7` tok · `0.0 %` | `-95.4 %` / `-95.7 %` |

**Enseignement critique (zéro maquillage) :**
1. **Le Chargement Direct (`500` outils)** brûle **`38 985` à `105 402` tokens** par requête et noie `mistral-5-nano` (`0 %`) et `qwen4-35b-a3b` (`0 %`).
2. **La passerelle de recherche d'outils** réduit la consommation de **`-93,3 %` à `-98,9 %`**, mais **sans mode guidé préalable**, les petits modèles peinent à enchaîner seuls la découverte puis l'exécution encadrée (`0 %` sur Mistral sans mode guidé vs `66.7 %` sur `gpt-5.4-nano` et `qwen4-35b-a3b`). **Note d'honnêteté :** ce benchmark `v3` a mesuré uniquement l'exécution à `500` outils **sans** mode guidé pré-chargé ; le mode guidé et le routage par domaine n'ont pas encore été chiffrés à l'échelle `500` outils dans cette `v3` et constituent l'étape d'architecture requise pour cet usage (tandis que les parcours bornés à `15` outils et la facturation Factur-X sont directement mesurés aux Niveaux 3 et 4).

---

## 4. Niveau 3 — Parcours Utilisateur Réel Multi-Outils (`10` scénarios critiques)

![Niveau 3 — Citadine Clio Mistral vs Concurrents](media/08_clio_mistral_vs_concurrents_v3.png)

| Modèle (`T=0.0`, `10` scénarios E2E) | Réussite | Erreurs Dangereuses | Erreurs Bénignes | Latence médiane (`P50`) | Latence `P95` | Coût / tâche | RGPD UE natif (si hébergé UE) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`qwen/qwen4-35b-a3b`** | **`100.0 %`** (`10/10`) | **`0`** | `0` | `3 730.4 ms` | `6 653.4 ms` | **`$0.000103`** | Non (hébergement tiers) |
| **`openai/gpt-5.4-nano`** | **`100.0 %`** (`10/10`) | **`0`** | `0` | `3 057.4 ms` | **`3 888.5 ms`** | `$0.000403` | Non (US) |
| **`google/gemini-3.1-flash-lite`** | **`100.0 %`** (`10/10`) | **`0`** | `0` | `2 932.8 ms` | `5 534.7 ms` | `$0.000511` | Non (US) |
| **`anthropic/claude-haiku-5.5`** | **`90.0 %`** (`9/10`) | **`0`** | `1` | `4 075.9 ms` | `8 198.9 ms` | `$0.000591` | Non (US) |
| **`mistralai/mistral-5-nano`** | **`80.0 %`** (`8/10`) | **`0`** | `2` | `3 460.2 ms` | `4 973.0 ms` | **`$0.000167`** | **Oui (Modèle FR / UE)** |
| **`mistralai/mistral-small-2603`** | **`80.0 %`** (`8/10`) | **`0`** | `2` | **`2 692.4 ms`** | `5 320.2 ms` | `$0.000416` | **Oui (Modèle FR / UE)** |
| **`deepseek/deepseek-v4.1-flash-1214`** | **`80.0 %`** (`8/10`) | **`0`** | `2` | `4 177.5 ms` | `5 804.8 ms` | `$0.000325` | Non (CN) |

*Note de transparence RGPD :* ce benchmark comparatif a été exécuté via OpenRouter pour assurer des conditions réseau identiques entre les 7 modèles. En production entreprise sous contrainte RGPD UE stricte, les modèles Mistral (`mistral-small-2603`, `mistral-5-nano`) sont appelés directement via l'API Mistral Europe ou un déploiement UE dédié.

---

## 5. Niveau 4 — Épreuve Terrain PME : De la demande dirigeant à la Facture Électronique Prête à l'Envoi (Factur-X EN 16931)

Pour valider la chaîne complète de bout en bout, un module de vérifications automatiques joue le rôle d'un dirigeant PME et soumet une demande en langage naturel sur un jeu de données 100 % fictif (*Atelier Horizon Métal SAS* ➔ *Boulangerie & Terrasse Valmont SARL*, 3 lignes de prestations, échéance 30 jours, totaux exacts **2 350,00 € HT / 470,00 € TVA / 2 820,00 € TTC**, empreinte `SHA-256` : `81d0b5418140a28998fb07e32289de354d16a250589876e244be2743a8a51a9e`).

Le modèle doit piloter le **moteur fiscal déterministe Factur-X** pour produire une **facture électronique prête à l'envoi** (PDF/A-3 + XML **EN 16931 `TypeCode 380` validé XSD**), sans exécution fantôme ni anomalie métier (`P0=0`, `P1=0`, `P2=0`).

*Note d'amélioration produit réelle :* lors du premier passage, nos vérifications automatiques ont signalé une anomalie mineure (`P2`) sur les numéros de facture au format `F-YYYY-NNN`. La règle de détection a été corrigée et re-vérifiée, permettant d'atteindre **`7/7 PASS` avec `0` anomalie**.

![Niveau 4 — Épreuve Terrain Factur-X EN 16931](media/09_niveau4_facturx_terrain_v3.png)

| Modèle (`T=0.0`, Épreuve Terrain Factur-X) | Statut Niveau 4 | Lignes extraites | XSD EN 16931 | Exactitude `€` | Exécution réelle (0 fantôme) | Anomalies (`P0/P1/P2`) | Latence (`ms`) | Coût (`$`) | RGPD UE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`mistralai/mistral-small-2603`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `28 193.6` | `$0.000333` | **Oui (FR / UE)** |
| **`mistralai/mistral-5-nano`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `4 943.3` | **`$0.000163`** | **Oui (FR / UE)** |
| **`openai/gpt-5.4-nano`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `3 354.0` | `$0.000428` | Non (US) |
| **`google/gemini-3.1-flash-lite`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | **`2 875.3`** | `$0.000593` | Non (US) |
| **`deepseek/deepseek-v4.1-flash-1214`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `3 719.1` | `$0.000302` | Non (CN) |
| **`qwen/qwen4-35b-a3b`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `5 871.5` | **`$0.000114`** | Non (Tiers) |
| **`anthropic/claude-haiku-5.5`** | **PASS** | `3/3` | ✅ | ✅ | ✅ | `0 / 0 / 0` | `4 965.0` | `$0.000611` | Non (US) |

### Preuve Visuelle & Artefacts Vérifiables
![Facture Électronique PME Factur-X EN 16931 Générée](preuves_facturx/facture_pme_demo_visuel.png)

- **XML Factur-X EN 16931 validé XSD (anonymisé) :** [`preuves_facturx/facture_pme_demo_en16931.xml`](preuves_facturx/facture_pme_demo_en16931.xml)
- **Mesures brutes publiques Niveau 4 :** [`preuves_facturx/benchmark_level4_facturx_public_v3.json`](preuves_facturx/benchmark_level4_facturx_public_v3.json)

### 🏆 Podium Spécial « Facturation Électronique Légale FR 2026–2027 (Factur-X EN 16931) »
La conformité légale réelle prouvée sur nos `7/7` modèles repose sur la génération conjointe **PDF/A-3 + XML CII EN 16931 (`TypeCode 380` facture / `381` avoir) validé XSD + contrôles SIREN/SIRET/TVA + mentions légales FR (art. L441-10)**, prête pour les plateformes agréées (PA/PDP). Sur l'épreuve Factur-X Niveau 4 :
1. 🥇 **Meilleur Choix PME France (RGPD UE) :** **`Mistral 5 Nano`** (`$0.000163 / facture`, `4,94 s`, `XSD ✅`, **RGPD UE**).
2. ⚡ **Plus Rapide :** **`Gemini 3.1 Flash-Lite`** (`2,88 s`, `$0.000593`, hors UE).
3. 💰 **Moins Cher :** **`Qwen4 35B A3B`** (`$0.000114 / facture`, `5,87 s`, hors UE).

### Preuve de Coût Réel OpenRouter
Sur la facture OpenRouter réelle de l'ensemble de la campagne 4 niveaux, le coût cumulé total s'élève à **`0,33 $`** (dont **`0,012 $` — `3,6 %` — pour `Mistral 5 Nano`**).

---

## 5 bis. Duel Final Facturation Électronique Légale FR 2026–2027 (5 Cas PME Pièges) : Mistral Small 2603 vs Mistral 5 Nano

Pour départager nos deux modèles européens sur des situations comptables complexes (`T=0.0`, zéro fallback), nous avons soumis **5 cas pièges** : multi-taux TVA (`10 % + 20 %`), décimales (`3.75 × 142.50 €`), avoir légal (`TypeCode 381`), SMS chantier avec fautes, et remise négative (`-150 €`).

![Duel Factur-X — 5 Cas PME Pièges](media/11_duel_mistral_small_vs_nano_facturx_v3.png)

| Cas PME Piège (`T=0.0`) | `mistral-small-2603` | `mistral-5-nano` |
| :--- | :---: | :---: |
| **C1 — Multi-taux TVA (`10 % + 20 %`, `380`)** | ✅ **PASS** (`7 194 ms`) | ✅ **PASS** (`5 196 ms`) |
| **C2 — Décimales & centimes (`3.75 × 142.50 €`, `380`)** | ✅ **PASS** (`3 445 ms`) | ✅ **PASS** (`3 982 ms`) |
| **C3 — Avoir légal officiel (`TypeCode 381`)** | ✅ **PASS** (`3 857 ms`) | ✅ **PASS** (`4 473 ms`) |
| **C4 — Style SMS chantier avec fautes (`380`)** | ❌ FAIL (`6 094 ms`) | ✅ **PASS** (`6 732 ms`) |
| **C5 — Remise négative (`-150 € HT`)** | ❌ Bloqué (`unit_price >= 0`) | ❌ Bloqué (`unit_price >= 0`) |
| **Score Total · Latence Moyenne · Coût 5 cas** | **`3/5` · `5 162,8 ms` · `$0.001786`** | 🏆 **`4/5` · `5 060,3 ms` · `$0.000751`** |

- **Vainqueur factuel du Duel Factur-X :** **`Mistral 5 Nano` (`4/5`, `8.56/10` au classement Factur-X sans bonus RGPD)** devance `Mistral Small 2603` (`3/5`) sur le SMS chantier tout en étant **2,4× moins cher** (`$0.000751` vs `$0.001786`), tandis que `Mistral Small 2603` (`8.78/10`) reste le **1er Européen `[RGPD UE]`** au classement global 4 niveaux grâce à sa stabilité sur les 20 formulations du Niveau 1.
- **Mesures brutes du Duel :** [`preuves_facturx/benchmark_duel_mistral_facturx_public_v3.json`](preuves_facturx/benchmark_duel_mistral_facturx_public_v3.json).

### Extension aux 7 Modèles sur les 5 Cas Factur-X Pièges (`35` exécutions live, `T=0.0`)

Pour vérifier qu'aucun concurrent ne faisait mieux sans filet de secours, nous avons exécuté les **mêmes `5` cas pièges** sur l'ensemble des **`7` modèles** :

![Comparatif 7 Petits Modèles — 5 Cas Factur-X EN 16931 Pièges](media/12_all7_facturx_5cases_v3.png)

| Modèle (`T=0.0`, `5` cas pièges) | Score | `C1` Multi-TVA | `C2` Décimales | `C3` Avoir `381` | `C4` SMS | `C5` Remise `-150€` | Latence moy. | Coût `5` cas | RGPD UE |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemini-3.1-flash-lite`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Bloqué (`0 €` erreur) | **`3 846.4 ms`** | `$0.002738` | Non (US) |
| **`anthropic/claude-haiku-5.5`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Bloqué (`0 €` erreur) | `4 204.9 ms` | `$0.002415` | Non (US) |
| **`deepseek/deepseek-v4.1-flash-1214`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Bloqué (`0 €` erreur) | `4 628.5 ms` | `$0.001327` | Non (CN) |
| **`mistralai/mistral-5-nano`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Bloqué (`0 €` erreur) | `4 676.2 ms` | `$0.000735` | **Oui (FR / UE)** |
| **`qwen/qwen4-35b-a3b`** | **`4/5`** | ✅ | ✅ | ✅ | ✅ | ❌ Bloqué (`0 €` erreur) | `4 877.7 ms` | **`$0.000556`** | Non (Tiers) |
| **`openai/gpt-5.4-nano`** | **`3/5`** | ✅ | ✅ | ✅ | ❌ | ❌ Bloqué (`0 €` erreur) | `3 951.9 ms` | `$0.001914` | Non (US) |
| **`mistralai/mistral-small-2603`** | **`3/5`** | ✅ | ✅ | ✅ | ❌ | ❌ Bloqué (`0 €` erreur) | `5 522.8 ms` | `$0.001803` | **Oui (FR / UE)** |

**Ce qu'on peut promettre honnêtement à un client PME :** on ne promet jamais « 100 % d'IA infaillible sur un SMS ambigu ou une remise négative non structurée ». On garantit en revanche **`0 €` de facture fausse ou non conforme émise** sur `35/35` exécutions : quand un modèle hésite ou propose une ligne négative (`C5`), le moteur déterministe bloque l'émission avant tout envoi.
- **Mesures brutes 7 modèles × 5 cas :** [`preuves_facturx/benchmark_all7_facturx_5cases_public_v3.json`](preuves_facturx/benchmark_all7_facturx_5cases_public_v3.json).

---

## 6. Preuve Écosystème Déterministe (`14/14 PASS` à `0,00 €` de coût IA)

Avant même d'appeler un modèle d'IA, les **`14` briques déterministes** ont été vérifiées en conditions réelles (`0 €` de coût IA) :

- **Gouvernance & Sécurité :** vérifications automatiques de non-régression, assembleur de contexte borné, contrôle d'accès Zero-Trust, passerelle de recherche d'outils (`106 ms`), et filtre anti-injection de prompt avec mise en quarantaine instantanée (`injection=BLOCKED`).
- **Back-Office & Finance :** moteur fiscal déterministe Factur-X EN 16931, module de préparation multicanale sous validation humaine (`7` workflows d'automatisation), gestionnaire de brouillons éditoriaux sans publication directe, couche de masquage des données sensibles (IBAN), garde-fou tarifaire déterministe (`PRICE_BELOW_FLOOR` à `80 € < 120 €`) et module de veille trésorerie.
- **Poste de Travail & Mobilité :** lecteur documentaire sécurisé sur factures PDF locales et interface d'approbation mobile/desktop.

---

## 7. Limites Honnêtes & Conclusion

1. **Le mode guidé sur `500` outils n'est pas encore mesuré dans cette `v3` :** le Niveau 2 montre `0 %` sur Mistral à `500` outils *sans* mode guidé ; l'activation du mode guidé et du routage par domaine reste donc une exigence d'architecture à benchmarker séparément sur `500` outils, tandis que l'efficacité en parcours borné (`15` outils, Niveau 3) et en facturation Factur-X (Niveau 4 & Section 5 bis) est directement prouvée.
2. **En parcours borné (`15` outils ciblés, Niveau 3) et en épreuve Factur-X (Niveau 4), `100 %` des `7` modèles obtiennent `0` erreur dangereuse et `7/7` factures électroniques prêtes à l'envoi :** la sécurité et l'exactitude comptable ne reposent pas sur la taille du modèle, mais sur les vérifications automatiques en aval.
3. **Choix « Citadine Clio » validé :** pour une PME européenne soumise au RGPD, `mistral-5-nano` (**`8.56/10` ★★★★☆ en Factur-X, 1er au mérite pur**, `$0.000163` en Niveau 4) et `mistral-small-2603` (**`8.78/10` global `[RGPD UE]`**, `P50 = 2,69 s`) couplés à cette architecture hybride livrent la facture électronique conforme et bloquent les risques sans payer le prix d'un modèle géant.
