# Épisode 2 — 15 à 500 outils : à quel moment une petite IA décroche-t-elle vraiment ?

![Couverture Épisode 2](../../media/00_cover_devto_34_2_1000x420_fr_v1.png)

> ### En clair pour un dirigeant PME (sans jargon)
> **Si on donne 500 boutons à une petite IA, elle se trompe et coûte cher ; si un filtre intelligent ne lui montre que les 12 bons boutons, elle monte à 100 % de réussite pour moins de 25 centimes les 1 000 actions.**

## Quel modèle installer dans votre entreprise ?

| Profil d'entreprise | Modèle recommandé | Fiabilité sur 500 outils filtrés | Coût pour 1 000 actions | Vitesse moyenne |
| :--- | :--- | :---: | :---: | :---: |
| **Stabilité 100 % partout** | **`google/gemini-3.5-flash-lite`** | **`100,0 %`** (`10/10`) | **`$0.24`** | **~1 seconde** |
| **Le moins cher à 100 % avec filtre** | **`openai/gpt-5.4-nano`** | **`100,0 %`** (`10/10`) | **`$0.15`** | **~1,1 seconde** |
| **Souveraineté Europe `[RGPD UE]`** | **Duo `Mistral 5 Flash` + `Mistral 5 Nano`** | **`5/5` Factur-X** · **`80 %`** routé | **`$0.06` – `$0.13`** | **~1,6 à 2,9 s** |

- **`0` erreur dangereuse sur `400` exécutions** : aucune IA n'a validé d'action interdite.

![Courbe de Survie 15 à 500 outils](../../media/14_courbe_survie_15_500_outils_v3.png)

![Avant / Après correction des 2 faiblesses](../../media/16_avant_apres_correctifs_faiblesses_34_2.png)

## Les 2 faiblesses corrigées grâce au benchmark

1. **Facture officielle avec remise (`0/7` ➔ `5/5`)** : ajout de la gestion officielle des remises tout en gardant la protection anti-facture négative (`Mistral 5 Flash` `[RGPD UE]` à **`5/5`**, `0 €` d'erreur).
2. **Filtre intelligent sur `500` outils (`87,5 %` ➔ `100,0 %`)** : ajout de synonymes métier français/anglais (*« trésorerie »* ➔ finance) et nettoyage des mots inutiles.
