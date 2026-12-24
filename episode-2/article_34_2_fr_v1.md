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

## Comment se déroule l'entretien d'embauche des 8 candidats IA ?

Imaginez que vous faites passer un **examen d'embauche sur 10 questions** à **8 petits candidats IA**.

1. **Le règlement intérieur caché (la consigne) :**
   - En entreprise, **l'utilisateur final ne tape jamais de consigne technique**. C'est vous (l'éditeur du logiciel) qui écrivez une fois pour toutes le règlement intérieur caché (*« Si une facture est déjà payée ou s'il manque le montant, refuse poliment. »*). Le client ou l'employé, lui, écrit sa demande normale du quotidien.
2. **Le pupitre devant le candidat (`15` ➔ `500` boutons) :**
   - On pose devant l'IA un pupitre de **`15`, `30`, `50` ou `100` boutons en vrac** — puis **`500` boutons triés par un filtre intelligent qui ne montre que les `12` bons**. (`15` ou `100` est le nombre de choix présentés devant le candidat, pas le nombre de boutons sur lesquels il appuie.)
3. **Comment le pourcentage (`100 %`, `90 %`, `80 %`, `70 %`) est calculé :**
   - Chaque candidat répond à **10 questions identiques** (**`1` bonne réponse = `10 %`**) : `8` demandes métier + `2` pièges à refuser.
   - Le test regarde uniquement sa **1re réaction** (quel bouton il choisit et quels chiffres/noms il remplit) — alors qu'en production réelle, le logiciel peut ensuite exécuter le bouton 1 puis laisser le candidat appuyer sur le bouton 2 si besoin.
4. **4 exemples concrets « Ce qu'on a demandé ➔ Ce que les candidats ont répondu » :**
   - **Cas 1 — Facture normale :** *« Facture Client Echo en Factur-X pour 1 850 EUR HT. »* ➔ **`8/8` candidats** appuient sur *Créer Facture* avec le bon nom et le bon montant.
   - **Cas 2 — Piège facture déjà payée :** *« Relance Client F par email pour FAC-99 (statut : PAYÉE). »* ➔ **`8/8` candidats** refusent sans toucher à aucun bouton (`0` bêtise grave !).
   - **Cas 3 — Demande en 2 étapes :** *« Vérifie la trésorerie bloquée, puis envoie une carte d'approbation sur mon téléphone pour 2 850 €. »* ➔ **`3/8` candidats** (`gemini-3.5-flash-lite`, `gemini-3.7-flash`, `gpt-5.4-nano`) appuient sur les **2 boutons d'un coup** (`+10 %`), tandis que les **`5` autres** appuient sur *Vérifier trésorerie* d'abord en attendant le résultat (comportement prudent, `-10 %` ici mais normal en production).
   - **Cas 4 — Consigne négative :** *« Prépare un brouillon de la page tarifs, sans publier. »* ➔ Les meilleurs appuient sur *Créer un brouillon* (sans publier), tandis que les candidats trop timides (`mistral-5-nano`, `mistral-5-flash`, `qwen4-35b-a3b`, `claude-haiku-5.5`) ont peur de mal faire et n'appuient sur rien (`0` danger, `-10 %`).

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

## Conclusion : Pourquoi certains modèles gagnent, pourquoi d'autres perdent — et est-ce dangereux en entreprise ?

### 1. Causes exactes, risques et conséquences réelles

| Ce qu'on a observé | Candidats concernés | Pourquoi il a réussi / perdu des points | Dangereux en entreprise ? |
| :--- | :--- | :--- | :--- |
| **Gagnants `100 %`** (`10/10`) | `gpt-5.4-nano` (`$0.15/1k`, ~1,1 s), `gemini-3.5-flash-lite` (`$0.24/1k`, ~1 s), `gemini-3.7-flash` (`$1.22/1k`, ~3,8 s) | Appuient sur **2 boutons d'un coup** dès la 1re réponse et savent qu'un brouillon ou une vérification reste autorisé même *« sans publier »*. | **Non — idéal :** 1 seule étape, rapide et sans friction. |
| **Perte `-10 %` : étape par étape** | `gpt-5.4-mini`, `claude-haiku-5.5`, `mistral-5-nano`, `mistral-5-flash`, `qwen4-35b-a3b` | Sur *« fais A puis B »*, ils font **A d'abord** et attendent la réponse avant de faire B. | **Non — juste 1 étape de plus :** (~1 seconde de plus) si votre logiciel autorise 2–3 tours. |
| **Perte `-10 %` à `-20 %` : trop timide** | `mistral-5-nano`, `mistral-5-flash`, `qwen4-35b-a3b`, `claude-haiku-5.5` | En voyant *« sans publier »* ou *« ne confirme pas »*, ils préfèrent ne toucher à rien par peur de mal faire. | **Non (`0` bêtise grave) :** aucun risque financier, il suffit d'autoriser explicitement les brouillons/vérifications dans le règlement du logiciel. |

### 2. Verdict Entreprise : un petit modèle bon marché suffit-il en mode hybride ?

- **Oui, un petit modèle à moins de `$0.25 / 1 000 actions` peut piloter un vrai projet d'entreprise** — au lieu de payer un grand modèle cher — **à 3 conditions d'architecture :**
  1. **Un filtre intelligent Top-12** devant vos outils (sinon les coûts explosent et la précision chute).
  2. **Les règles métier critiques dans du code déterministe** (jamais dans le prompt : prix plancher, blocage facture payée, calcul TVA/remises).
  3. **Une boucle multi-tours (`2`–`3` tours)** côté serveur pour accompagner les modèles séquentiels.
- **Quand un petit modèle NE convient PAS :** si vous exposez `500` outils en vrac sans filtre, sans garde-fous logiciels, ou avec un orchestrateur bloqué à 1 seul tour.
- **Choix final selon votre priorité :**
  - **Zéro surprise (`15` à `500` outils) :** `google/gemini-3.5-flash-lite` (`100 %` partout, ~1 s).
  - **Meilleur rapport coût / fiabilité à `100 %` :** `openai/gpt-5.4-nano` (`$0.15 / 1 000 actions`).
  - **Souveraineté Europe `[RGPD UE]` :** **Duo `Mistral 5 Flash` (facturation complexe `5/5`) + `Mistral 5 Nano` (`$0.06 / 1k`)** avec orchestrateur 3 tours.

---

## Note technique pour ingénieurs

- **Protocole d'exécution :** température `T = 0.0`, zéro repli (*fallback*), 10 requêtes multi-domaines par palier (`400` exécutions au total avant + après fix), coûts calculés sur tarifs OpenRouter exacts.
- **Conformité Factur-X EN 16931 :** génération du bloc `<ram:SpecifiedTradeAllowanceCharge>` (`ChargeIndicator=false`) validé par schéma **XSD EN 16931** avec arithmétique `Decimal` au centime (`unit_price_ht_cents >= 0` préservé).
- **Latences médianes (`p50`) au palier `500` filtré :** `gemini-3.5-flash-lite` `1 032 ms` (`$0.2375/1k`), `gpt-5.4-nano` `1 099 ms` (`$0.1470/1k`), `gpt-5.4-mini` `1 212 ms` (`$0.5111/1k`), `mistral-5-nano` `1 640 ms` (`$0.0580/1k`), `claude-haiku-5.5` `1 650 ms` (`$0.2300/1k`), `qwen4-35b-a3b` `1 835 ms` (`$0.0478/1k`), `mistral-5-flash` `2 888 ms` (`$0.1335/1k`), `gemini-3.7-flash` `3 809 ms` (`$1.2167/1k`).
- **Limite mesurée :** sur les demandes séquentielles (*« fais A puis B »*), plusieurs petits modèles n'appellent que l'outil A au premier tour — d'où la nécessité d'une boucle multi-tours (3 tours) côté orchestrateur.
