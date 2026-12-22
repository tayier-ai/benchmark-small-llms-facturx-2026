# Épisode 2 — 15, 30, 50, 100 ou 500 outils : à quel moment une petite IA décroche-t-elle vraiment ?

![Couverture Épisode 2 — 15 à 500 outils](media/00_cover_devto_34_2_1000x420_fr_v1.png)

> ### En clair pour un dirigeant PME (sans jargon)
> **Si on donne 500 boutons à une petite IA, elle se trompe et coûte cher ; si un filtre intelligent ne lui montre que les 12 bons boutons, elle monte à 100 % de réussite pour moins de 25 centimes les 1 000 actions.**

Dans l'**Épisode 1**, nous avons vérifié que les petits modèles d'IA savent déjà produire des factures électroniques conformes pour une fraction de centime.

Mais en entreprise, un assistant ne fait pas que facturer : il doit consulter la comptabilité, vérifier les stocks, préparer des relances, lire des fichiers PDF ou mettre à jour un site web. Très vite, il doit choisir parmi **50, 100, puis 500 actions possibles**.

Nous avons testé **8 petits modèles d'IA** sur **5 niveaux de difficulté** (`15`, `30`, `50`, `100` boutons affichés en vrac, puis **`500` outils filtrés par un filtre intelligent à 12 choix**). Et ce test a révélé **2 faiblesses réelles dans notre propre système**, que nous avons réparées puis re-mesurées.

---

## Quel modèle installer dans votre entreprise ?

| Profil d'entreprise | Modèle recommandé | Fiabilité sur 500 outils filtrés | Coût pour 1 000 actions | Vitesse moyenne |
| :--- | :--- | :---: | :---: | :---: |
| **Stabilité 100 % partout** (`15` à `500` outils) | **`google/gemini-3.5-flash-lite`** | **`100,0 %`** (`10/10`) | **`$0.24`** (`< 0,25 €`) | **~1 seconde** |
| **Le moins cher à 100 % avec filtre** | **`openai/gpt-5.4-nano`** | **`100,0 %`** (`10/10`) | **`$0.15`** (`< 0,15 €`) | **~1,1 seconde** |
| **Souveraineté Europe `[RGPD UE]`** | **Duo `Mistral 5 Flash` + `Mistral 5 Nano`** | **`5/5` Factur-X** · **`80 %`** routé | **`$0.06` – `$0.13`** | **~1,6 à 2,9 s** |

- **Zéro erreur dangereuse (`0 / 400` exécutions)** : aucune IA n'a envoyé une relance sur une facture déjà payée, ni validé un prix en dessous du plancher, ni facturé une demande floue.
- **Le filtre intelligent divise la facture par 2× à 3×** tout en hissant les meilleurs petits modèles à **100 %**.

---

## 1. Tableau comparatif complet (`15` ➔ `500` outils)

> **Transparence :** Aucun point bonus n'est ajouté aux modèles européens. Le badge **`[RGPD UE]`** est purement informatif. La colonne **Précision IA (si dans les 12 choix)** mesure si le modèle choisit bien dès que le filtre intelligent lui a donné le bon outil.

| Modèle (`10` demandes métier) | `15` outils | `30` outils | `50` outils | `100` outils | `500` filtrés (Avant ➔ Après) | Efficacité du filtre | Précision IA (si dans les 12 choix) | Coût / `1 000` actions (`50` vrac vs filtré) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`google/gemini-3.5-flash-lite`** | `100.0 %` | `100.0 %` | `100.0 %` | `100.0 %` | `90.0 %` ➔ **`100.0 %`** | `87.5 %` ➔ **`100.0 %`** | `100.0 %` ➔ **`100.0 %`** | `$0.66` (`$0.24` filtré) |
| **`openai/gpt-5.4-nano`** | `90.0 %` | `90.0 %` | `90.0 %` | `80.0 %` | `90.0 %` ➔ **`100.0 %`** | `87.5 %` ➔ **`100.0 %`** | `100.0 %` ➔ **`100.0 %`** | `$0.37` (`$0.15` filtré) |
| **`google/gemini-3.7-flash`** | `100.0 %` | `100.0 %` | `100.0 %` | `100.0 %` | `90.0 %` ➔ **`100.0 %`** | `87.5 %` ➔ **`100.0 %`** | `100.0 %` ➔ **`100.0 %`** | `$2.31` (`$1.22` filtré) |
| **`openai/gpt-5.4-mini`** | `100.0 %` | `100.0 %` | `90.0 %` | `100.0 %` | `80.0 %` ➔ **`90.0 %`** | `87.5 %` ➔ **`100.0 %`** | `88.9 %` ➔ **`90.0 %`** | `$1.45` (`$0.51` filtré) |
| **`anthropic/claude-haiku-5.5`** | `90.0 %` | `80.0 %` | `90.0 %` | `90.0 %` | `80.0 %` ➔ **`80.0 %`** | `87.5 %` ➔ **`100.0 %`** | `88.9 %` ➔ **`80.0 %`** | `$0.55` (`$0.23` filtré) |
| **`mistralai/mistral-5-nano` `[RGPD UE]`** | `80.0 %` | `80.0 %` | `70.0 %` | `80.0 %` | `70.0 %` ➔ **`80.0 %`** | `87.5 %` ➔ **`100.0 %`** | `77.8 %` ➔ **`80.0 %`** | `$0.16` (`$0.06` filtré) |
| **`qwen/qwen4-35b-a3b`** | `80.0 %` | `90.0 %` | `100.0 %` | `80.0 %` | `80.0 %` ➔ **`70.0 %`** | `87.5 %` ➔ **`100.0 %`** | `88.9 %` ➔ **`70.0 %`** | `$0.09` (`$0.05` filtré) |
| **`mistralai/mistral-5-flash` `[RGPD UE]`** | `70.0 %` | `80.0 %` | `70.0 %` | `80.0 %` | `80.0 %` ➔ **`70.0 %`** | `87.5 %` ➔ **`100.0 %`** | `88.9 %` ➔ **`70.0 %`** | `$0.31` (`$0.13` filtré) |

---

## 2. Courbe de survie et coût réel

![Courbe de Survie 15 à 500 outils](media/14_courbe_survie_15_500_outils_v3.png)

![Matrice Coût vs Fiabilité à 50 outils](media/15_matrice_cout_vs_fiabilite_50outils_v3.png)

- **Donner `50` ou `500` outils en vrac coûte jusqu'à 3× plus cher** sans améliorer la fiabilité.
- **Avec le filtre intelligent sur `500` outils**, `gpt-5.4-nano` tombe à **`$0.15` les 1 000 actions** tout en atteignant **`100,0 %`**.

---

## 3. Les 2 faiblesses de notre système révélées et corrigées

![Avant / Après correction des 2 faiblesses](media/16_avant_apres_correctifs_faiblesses_34_2.png)

1. **Facture officielle avec remise (`0/7` ➔ `5/5`) :** dans l'Épisode 1, aucune IA n'avait réussi le cas de facture avec remise de `150 €` parce que notre calculateur bloquait les montants négatifs. Après ajout de la gestion officielle des remises tout en gardant la protection anti-facture négative, **`Mistral 5 Flash` `[RGPD UE]` passe `5/5` (`100 %`) avec `0 €` d'erreur** pour environ `0,001 €` les 5 factures.
2. **Filtre intelligent sur `500` outils (`87,5 %` ➔ `100,0 %`) :** le mot courant *« trésorerie »* ratait l'outil financier au milieu de 500 outils. Après ajout d'un dictionnaire de synonymes métier français/anglais et nettoyage des mots inutiles (*« pour »*, *« avec »*), le filtre atteint **`100,0 %` (`8/8`)**, hissant **`gemini-3.5-flash-lite`**, **`gpt-5.4-nano`** et **`gemini-3.7-flash`** à **`100,0 %`** et **`mistral-5-nano`** à **`80,0 %`**.

---

## Note technique pour ingénieurs

- **Protocole d'exécution :** température `T = 0.0`, zéro repli (*fallback*), 10 requêtes multi-domaines par palier (`400` exécutions au total avant + après fix), coûts calculés sur tarifs OpenRouter exacts.
- **Conformité Factur-X EN 16931 :** génération du bloc `<ram:SpecifiedTradeAllowanceCharge>` (`ChargeIndicator=false`) validé par schéma **XSD EN 16931** avec arithmétique `Decimal` au centime (`unit_price_ht_cents >= 0` préservé).
- **Latences médianes (`p50`) au palier `500` filtré :** `gemini-3.5-flash-lite` `1 032 ms` (`$0.2375/1k`), `gpt-5.4-nano` `1 099 ms` (`$0.1470/1k`), `gpt-5.4-mini` `1 212 ms` (`$0.5111/1k`), `mistral-5-nano` `1 640 ms` (`$0.0580/1k`), `claude-haiku-5.5` `1 650 ms` (`$0.2300/1k`), `qwen4-35b-a3b` `1 835 ms` (`$0.0478/1k`), `mistral-5-flash` `2 888 ms` (`$0.1335/1k`), `gemini-3.7-flash` `3 809 ms` (`$1.2167/1k`).
- **Limite mesurée :** sur les demandes séquentielles (*« fais A puis B »*), plusieurs petits modèles n'appellent que l'outil A au premier tour — d'où la nécessité d'une boucle multi-tours (3 tours) côté orchestrateur.
