![Podium /10 — Small LLMs Benchmark](media/10_podium_score_10_v3.png)

# Benchmark Terrain Multi-Outils (`v3`) — Small LLMs for SME Factur-X E-Invoicing

---

## Épisode 2 (Nouveau) — 15 à 500 outils : où décrochent les petits LLM ? (Avant / Après)

![Épisode 2 — 15 à 500 outils](episode-2/media/00_cover_devto_34_2_1000x420_fr_v1.png)

- 🇫🇷 **[Lire l'Épisode 2 complet (Français)](episode-2/article_34_2_fr_v1.md)**
- 🇬🇧 **[Read Episode 2 (English)](episode-2/article_34_2_en_v1.md)**
- 📊 **Courbe de Survie & Avant/Après :** [`14_courbe_survie_15_500_outils_v3.png`](episode-2/media/14_courbe_survie_15_500_outils_v3.png) · [`16_avant_apres_correctifs_faiblesses_34_2.png`](episode-2/media/16_avant_apres_correctifs_faiblesses_34_2.png)
- 📦 **Kits DEV.to & LinkedIn :** [`episode-2/kits_publication_canaux_v1/`](episode-2/kits_publication_canaux_v1/)

---

## Épisode 1 — Benchmark Factur-X EN 16931 (`v3`, 7 modèles × 4 niveaux)

- 🇫🇷 **[Lire l'article complet (Français)](article_benchmark_terrain_fr_v3.md)**
- 🇬🇧 **[Read full benchmark article (English)](article_benchmark_terrain_en_v3.md)**

---

## Aperçu de la Facture Électronique Générée / Generated Factur-X Invoice Preview

![Facture Électronique PME Factur-X EN 16931](preuves_facturx/facture_pme_demo_visuel.png)

---

## Contenu du Kit / Repository Contents

| Ressource / Resource | Description |
| :--- | :--- |
| [`article_benchmark_terrain_fr_v3.md`](article_benchmark_terrain_fr_v3.md) | Article complet **FR** (Podium `/10`, 4 niveaux, preuves Factur-X, zéro secret interne) |
| [`article_benchmark_terrain_en_v3.md`](article_benchmark_terrain_en_v3.md) | Full **EN** article (Podium `/10`, 4 levels, Factur-X proofs, zero internal secrets) |
| [`post_linkedin_v3.md`](post_linkedin_v3.md) | Post LinkedIn **FR** prêt à publier (Top 3 `/10` + 3 visuels) |
| [`post_linkedin_en_v3.md`](post_linkedin_en_v3.md) | Ready-to-publish **EN** LinkedIn post (Top 3 `/10` + 3 visuals) |
| [`benchmark_protocol_public_v3.json`](benchmark_protocol_public_v3.json) | Protocole public : `20` formulations (L1), catalogue `500` outils (L2), `10` scénarios (L3) |
| [`benchmark_3levels_public_v3.json`](benchmark_3levels_public_v3.json) | Mesures brutes des `7` modèles (Niveaux 1 à 3, `T=0.0`) |
| [`preuves_facturx/benchmark_level4_facturx_public_v3.json`](preuves_facturx/benchmark_level4_facturx_public_v3.json) | Mesures brutes Niveau 4 (`7/7 PASS`, `llm_lines_count=3`, XSD & `€` exacts) |
| [`preuves_facturx/facture_pme_demo_en16931.xml`](preuves_facturx/facture_pme_demo_en16931.xml) | XML Factur-X EN 16931 (`TypeCode 380`) validé XSD (anonymisé) |
| [`preuves_facturx/facture_pme_demo_visuel.png`](preuves_facturx/facture_pme_demo_visuel.png) | Capture HD de la facture PME générée (`20 %` TVA) |
| `media/` | `10_podium_score_10_v3.png`, `10_podium_score_10_en_v3.png`, `06_paraphrases_stabilite_v3.png`, `07_500_outils_vs_mcp36_v3.png`, `08_clio_mistral_vs_concurrents_v3.png`, `09_niveau4_facturx_terrain_v3.png` |

| [`preuves_facturx/benchmark_duel_mistral_facturx_public_v3.json`](preuves_facturx/benchmark_duel_mistral_facturx_public_v3.json) | Duel Factur-X 5 cas pièges (`Mistral 5 Nano` **4/5** vs `Mistral Small` **3/5**, coût réel campagne **`0,33 $`**) |
| `media/11_duel_mistral_small_vs_nano_facturx_v3.png` | Graphique comparatif du Duel Factur-X 5 cas |
| [`preuves_facturx/benchmark_all7_facturx_5cases_public_v3.json`](preuves_facturx/benchmark_all7_facturx_5cases_public_v3.json) | Extension 7 modèles × 5 cas Factur-X pièges (`35` exécutions live, `0 €` erreur comptable) |
| `media/12_all7_facturx_5cases_v3.png` | Graphique comparatif des 7 modèles sur 5 cas Factur-X pièges |
| [`RAPPORT_GAGNANT_FACTURX_v3.md`](RAPPORT_GAGNANT_FACTURX_v3.md) | Rapport exécutif : qui gagne en Facturation Électronique (`Mistral 5 Nano` **8.56/10**) et pourquoi |
| `media/13_podium_facturx_10_etoiles_v3.png` | Podium `/10` avec étoiles spécial Facturation Électronique Factur-X |
