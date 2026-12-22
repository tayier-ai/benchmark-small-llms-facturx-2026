# Post LinkedIn FR — Épisode 2 (Prêt à publier)

**Visuels recommandés à joindre (dans cet ordre) :**
1. `media/16_avant_apres_correctifs_faiblesses_34_2.png`
2. `media/14_courbe_survie_15_500_outils_v3.png`

---

**Texte du post :**

Hier, on a publié notre benchmark sur la facturation électronique avec de petits modèles d'IA.
Aujourd'hui, la question que tous les dirigeants posent : **à quel moment une petite IA décroche-t-elle quand votre entreprise connecte 15, 30, 50, 100 ou 500 outils ?**

En clair : **si on donne 500 boutons à une petite IA, elle se trompe et coûte cher ; si un filtre intelligent ne lui montre que les 12 bons boutons, elle monte à 100 % de réussite pour moins de 25 centimes les 1 000 actions.**

Et le plus utile de ce test sur **8 petits modèles**, ce sont **les 2 faiblesses de notre propre système** qu'il nous a forcés à corriger :

1️⃣ **Facture officielle avec remise : `0/7` ➔ `5/5` (`100 %`)**
Notre calculateur bloquait les montants négatifs. Après ajout de la gestion officielle des remises, **`Mistral 5 Flash` `[RGPD UE]`** passe `5/5` avec **`0 €` d'erreur** (~`0,001 €` les 5 factures).

2️⃣ **Filtre intelligent sur `500` outils : `87,5 %` ➔ `100,0 %`**
Le mot courant *« trésorerie »* ratait l'outil financier au milieu de 500 choix. Après ajout de synonymes métier :
✅ **Filtre intelligent : `100,0 %` (`8/8`)**
✅ **`GPT-5.4 Nano` : `100,0 %`** (`$0.15 / 1 000 actions`, ~`1,1 s`)
✅ **`Gemini 3.5 Flash-Lite` : `100,0 %`** (`$0.24 / 1 000 actions`, ~`1 s`)
✅ **`Mistral 5 Nano` `[RGPD UE]` : `80,0 %`** (`$0.06 / 1 000 actions`)
✅ **`0` erreur dangereuse** sur `400` exécutions.

👉 L'Épisode 2 complet et les courbes Avant/Après sont en **1er commentaire**.

#IA #PME #FacturationElectronique #FacturX #ArchitectureIA #MistralAI

---

**1er commentaire (à poster juste après publication) :**
L'épisode 2 complet (sans jargon + tableau « Quel modèle installer ? » + courbes Avant/Après) est disponible sur GitHub : https://github.com/tayier-ai/benchmark-small-llms-facturx-2026/tree/main/episode-2
