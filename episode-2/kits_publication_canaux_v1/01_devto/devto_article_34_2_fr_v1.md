---
title: "15 à 500 outils : à quel moment une petite IA décroche-t-elle vraiment ?"
published: false
description: "Épisode 2 : Si on donne 500 boutons à une petite IA, elle se trompe ; avec un filtre intelligent à 12 choix, elle monte à 100 % pour moins de 25 centimes les 1 000 actions."
tags: ai, llm, pme, architecture
cover_image: https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/00_cover_devto_34_2_1000x420_fr_v1.png
---

> ### En clair pour un dirigeant PME (sans jargon)
> **Si on donne 500 boutons à une petite IA, elle se trompe et coûte cher ; si un filtre intelligent ne lui montre que les 12 bons boutons, elle monte à 100 % de réussite pour moins de 25 centimes les 1 000 actions.**

Dans l'**Épisode 1**, nous avons vérifié que les petits modèles d'IA produisent des factures électroniques conformes pour une fraction de centime. Dans cet **Épisode 2**, nous testons la montée en charge de **15 à 500 outils** sur **8 petits modèles d'IA**, et les **2 faiblesses réelles** que ce test nous a forcés à corriger.

## Quel modèle installer dans votre entreprise ?

| Profil d'entreprise | Modèle recommandé | Fiabilité sur 500 outils filtrés | Coût pour 1 000 actions | Vitesse moyenne |
| :--- | :--- | :---: | :---: | :---: |
| **Stabilité 100 % partout** (`15` à `500` outils) | **`google/gemini-3.5-flash-lite`** | **`100,0 %`** (`10/10`) | **`$0.24`** (`< 0,25 €`) | **~1 seconde** |
| **Le moins cher à 100 % avec filtre** | **`openai/gpt-5.4-nano`** | **`100,0 %`** (`10/10`) | **`$0.15`** (`< 0,15 €`) | **~1,1 seconde** |
| **Souveraineté Europe `[RGPD UE]`** | **Duo `Mistral 5 Flash` + `Mistral 5 Nano`** | **`5/5` Factur-X** · **`80 %`** routé | **`$0.06` – `$0.13`** | **~1,6 à 2,9 s** |

## Comment se déroule exactement le test ? (`Injection 1` & Calcul du %)

- **Un seul aller-retour (`Injection 1` ➔ `Réponse 1`) :** aux paliers `15`–`100`, l'IA reçoit les `15`–`100` choix en une fois et doit choisir le bon outil + ses arguments immédiatement (`15` ou `100` est le nombre de choix présentés, pas le nombre d'outils appelés). Au palier `500`, le filtre intelligent côté serveur (`0` coût IA) réduit d'abord les `500` choix aux **12 plus pertinents** avant l'`Injection 1`.
- **Calcul du score (`10 %` par scénario) :** `10` scénarios identiques (`8` demandes légitimes + `2` pièges à refuser). **`0` erreur dangereuse** sur `400` tests.
- **Pourquoi `100 %` vs `70–90 %` ?** Les modèles à `100 %` (`gemini-3.5-flash-lite`, `gemini-3.7-flash`, `gpt-5.4-nano`) appellent 2 outils d'un coup dès l'`Injection 1`, alors que d'autres procèdent étape par étape (1er outil d'abord) ou refusent par prudence sur les consignes négatives (*« sans publier »*).

![Courbe de Survie 15 à 500 outils](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/14_courbe_survie_15_500_outils_v3.png)

![Avant / Après correction des 2 faiblesses](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/16_avant_apres_correctifs_faiblesses_34_2.png)

## Conclusion : Pourquoi ils gagnent, pourquoi ils perdent & Verdict Entreprise

- **Pourquoi le Top 3 atteint `100 %` :** `gemini-3.5-flash-lite`, `gemini-3.7-flash` et `gpt-5.4-nano` parallélisent les demandes en 2 étapes dès l'`Injection 1` et distinguent lecture/prévisualisation (autorisées) de confirmation/publication (interdites).
- **Pourquoi d'autres font `70–90 %` :** (1) comportement séquentiel (appel de l'outil A d'abord en attendant son retour — **résolu en production avec une boucle 2–3 tours**), et (2) excès de prudence sur les consignes négatives (`0` erreur dangereuse, **résolu en autorisant explicitement lecture/preview**).
- **Un petit modèle à `< $0.25 / 1 000 actions` suffit-il en mode hybride ?** **Oui**, à 3 conditions : filtre intelligent Top-12, règles métier déterministes en code, et boucle orchestrateur 3 tours.

Retrouvez le tableau complet à 9 colonnes et la note technique ingénieurs dans [article_34_2_fr_v1.md](../../article_34_2_fr_v1.md).
