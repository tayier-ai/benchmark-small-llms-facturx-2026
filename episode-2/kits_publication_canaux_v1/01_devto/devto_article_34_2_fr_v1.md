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

## Comment se déroule l'entretien d'embauche des 8 candidats IA ?

- **10 questions = `10 %` chacune (`8` demandes métier + `2` pièges à refuser) :** l'utilisateur ne tape jamais de consigne technique (le règlement intérieur est caché dans le logiciel). Le candidat a devant lui `15`–`100` boutons en vrac, ou `500` boutons réduits aux `12` bons par un filtre intelligent.
- **4 exemples concrets :** `8/8` réussissent la facture normale et refusent la facture déjà payée (`0` bêtise grave). Sur une demande en 2 étapes (*« vérifie la trésorerie puis envoie une carte téléphone »*), `gemini-3.5-flash-lite`, `gemini-3.7-flash` et `gpt-5.4-nano` appuient sur **les 2 boutons d'un coup** (`100 %`), tandis que les `5` autres appuient sur le 1er d'abord (étape par étape). Sur *« brouillon sans publier »*, les plus timides n'appuient sur rien (`0` danger, `-10 %`).

![Courbe de Survie 15 à 500 outils](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/14_courbe_survie_15_500_outils_v3.png)

![Avant / Après correction des 2 faiblesses](https://raw.githubusercontent.com/tayier-ai/benchmark-small-llms-facturx-2026/main/episode-2/media/16_avant_apres_correctifs_faiblesses_34_2.png)

## Conclusion : Pourquoi ils gagnent, pourquoi ils perdent — et est-ce dangereux ?

- **Pourquoi le Top 3 atteint `100 %` :** `gpt-5.4-nano` (`$0.15/1k`, ~1,1 s), `gemini-3.5-flash-lite` (`$0.24/1k`, ~1 s) et `gemini-3.7-flash` (`$1.22/1k`, ~3,8 s) appuient sur 2 boutons d'un coup et savent qu'un brouillon reste autorisé même *« sans publier »*.
- **Pourquoi d'autres font `70–90 %` — est-ce dangereux en entreprise ?** **Non :** soit ils avancent étape par étape (**juste 1 étape de plus**, ~1 s si le logiciel gère 2–3 tours), soit ils sont trop timides sur *« sans publier »* (**`0` bêtise grave**, facile à autoriser dans le règlement du logiciel).
- **Un petit modèle à `< $0.25 / 1 000 actions` suffit-il ?** **Oui**, avec un filtre intelligent Top-12, des règles métier codées en dur et une boucle 3 tours.

Retrouvez le tableau complet à 9 colonnes et la note technique ingénieurs dans [article_34_2_fr_v1.md](../../article_34_2_fr_v1.md).
