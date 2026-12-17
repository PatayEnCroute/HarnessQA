# ADR-002 · D2 : Ambition, problème prioritaire et mesure de base

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) · [Découverte 01](../discovery/01-comprehension-challenge-questions.md), §3 |

---

## 1. Contexte

D1 a fixé la forme du produit : une dépendance agnostique, deux modes (exécution fonctionnelle par agent, production d'automatisation), reliés par la cristallisation. Il restait à dire **pour quel gain** et **contre quel problème**, et comment prouver ce gain.

La discussion a établi quatre constats sur la situation actuelle :

| # | Constat | Portée |
|---|---|---|
| C1 | Les cas de test manuels sont **formalisés** : étapes et résultats attendus écrits | L'oracle de la cristallisation existe |
| C2 | Les temps d'exécution manuelle **ne sont pas enregistrés** | Aucune mesure de base disponible |
| C3 | Les tests automatisés existants **ne partent pas de cas formalisés** | Pas de lien entre automatisé et manuel |
| C4 | Le **recouvrement** entre tests automatisés et cas manuels est **inconnu** | On ignore quels cas manuels sont déjà couverts |

---

## 2. Décision

### 2.1 Ambition : productivité

> Le QA Harness vise d'abord la **productivité** : faire la même QA avec moins d'effort humain.

Le gain se mesure en **temps humain net économisé**. On ne mesure ni le nombre de tests produits, ni le taux d'automatisation brut.

### 2.2 Problème prioritaire

> **La régression repose sur l'exécution manuelle répétitive de cas formalisés. L'automatisation, déconnectée de ces cas, ne permet ni de les remplacer, ni même de savoir lesquels le sont déjà.**

Deux facettes, traitées par les deux étapes du cycle défini en D1 :

| Facette | Problème | Réponse du harness |
|---|---|---|
| **P10 · Exécution manuelle répétitive** | Les testeurs rejouent à la main les mêmes cas formalisés, campagne après campagne | L'agent exécute le cas et propose un verdict prouvé ; le testeur valide |
| **P11 · Dette d'automatisation invisible** | Les cas manuels ne sont pas automatisés, et faute de lien, cette dette n'est pas mesurable | La cristallisation produit un test automatisé **relié à son cas d'origine** |

### 2.3 Traçabilité cas ↔ test automatisé : objectif explicite

Tout test produit par cristallisation est **relié à son cas de test d'origine**. C'est un **livrable du pilote** et un critère de succès, pas un effet secondaire. Ce lien rend la dette d'automatisation mesurable et prépare la sélection de régression.

### 2.4 Indicateurs

| # | Indicateur | Définition | Source |
|---|---|---|---|
| **I1** | Temps humain d'exécution manuelle | Temps d'un testeur pour exécuter le cas à la main | **Estimation d'experts** (§2.5) |
| **I2** | Temps humain avec le harness | Lancer l'exécution, relire les preuves, valider ou corriger le verdict | Mesuré par le harness |
| **I3** | Temps humain de cristallisation | Relire et corriger le test généré jusqu'à son acceptation | Mesuré par le harness |
| **I4** | Taux de traçabilité | Part des cas pilotes reliés à un test automatisé accepté | Mesuré |
| **F** | Fréquence d'exécution | Nombre d'exécutions du cas par période (sprint, version) | Estimation d'experts |

> **Amendé par [ADR-009](ADR-009-donnees-securite-conformite.md) §2.3** : I2 et I3 ne sont mesurés automatiquement que pendant le pilote, où le porteur mesure son propre temps. Après le pilote, il n'y a plus de mesure automatique du temps des personnes.

**Gain net par cas sur une période :**

```
gain = (I1 × F)  −  (Σ I2  +  I3  +  temps d'analyse des échecs des tests cristallisés)
```

**Garde-fous.** Ces indicateurs ne mesurent pas la productivité, mais ils doivent tenir pour que le gain compte. Les seuils seront fixés en D10. *(Fixés par ADR-010 §2.5 ; coût mesuré sans seuil, ADR-011 §2.2.)*

- Taux de faux verts (métrique n°1 du produit).
- Taux de verdicts « non concluant ».
- Coût LLM et durée machine par cas. *(ADR-011 : consommation rapportée par l'hôte, jamais valorisée en euros.)*

### 2.5 Mesure de base : estimation d'experts, encadrée par un protocole

> **Amendé par [ADR-003](ADR-003-pilote.md) §3.2** : le porteur étant seul sur le pilote, il est l'unique estimateur. Une relecture des estimations par un testeur et/ou une calibration par chronométrage sont recommandées.

Les temps n'étant pas enregistrés (C2), la base sera **estimée par des experts**. Pour limiter la fragilité de cette méthode, l'estimation suit un protocole :

1. **Avant le démarrage du pilote**, pour éviter que les résultats du harness ne biaisent les estimations.
2. **Au moins deux testeurs** qui connaissent le cas l'estiment **indépendamment**.
3. **Trois points** par cas : optimiste (O), probable (P), pessimiste (Pe). On retient la moyenne pondérée **(O + 4P + Pe) / 6**, et l'écart O–Pe donne la fourchette.
4. On estime aussi la **fréquence d'exécution F** de chaque cas.
5. Les estimations sont **consignées et versionnées** avec le pilote ; elles ne sont plus modifiées ensuite.

---

## 3. Conséquences

### 3.1 Le gain annoncé restera discutable : risque accepté

La base est estimée alors que le côté « avec harness » est mesuré. Cette asymétrie est assumée. Pour la contenir :

- le gain est présenté **en fourchette**, à partir des estimations O et Pe, jamais en chiffre unique ;
- **calibration optionnelle, recommandée** : chronométrer 2 ou 3 exécutions manuelles réelles pour vérifier l'ordre de grandeur des estimations. Peu coûteux, et cela rend le gain bien plus défendable.

### 3.2 Le harness doit mesurer lui-même le temps humain

I2 et I3 exigent que le harness enregistre les moments d'interaction humaine : début et fin de revue, validation, correction. C'est une exigence sur le format de trace (D7, D14) et sur la surface d'interaction du testeur (D15). *(Précisé par ADR-015 §3.3 : I2 mesuré par le serveur MCP et la vue de revue ; I3 consigné par le porteur dans la vue à l'acceptation du test. Au pilote seulement, ADR-009 §2.3.)*

**Point de vigilance.** Mesurer le temps passé par une personne peut être perçu comme de la surveillance, et relève du droit du travail et du RGPD. Recommandation : des mesures **agrégées et non nominatives**, et une information claire des testeurs concernés. À instruire en **D9**.

### 3.3 Recouvrement inconnu : risque de doublons

Puisqu'on ignore quels cas sont déjà automatisés (C4), cristalliser un cas peut produire un test qui **double** un test existant.
→ **Critère pour D3** : choisir des cas pilotes **sans équivalent automatisé connu**, après vérification humaine. La cristallisation apporte alors un gain réel et non un doublon.
→ **Piste hors pilote** : un skill de **rapprochement rétroactif**, qui relie les tests automatisés existants aux cas manuels qu'ils couvrent. Il étendrait la traçabilité à l'existant et rendrait C4 mesurable.

### 3.4 Où vit le lien de traçabilité ?

Le lien peut être porté par la gestion de tests (association cas ↔ test automatisé), par le code de test (référence au cas), ou par les deux. Comme le harness est agnostique du framework, le mécanisme relève des **packs d'automatisation** et des **packs d'écosystème**. Décision à prendre en **D6 / D14**.

### 3.5 Des cas formalisés, mais de qualité variable

C1 confirme que le cycle est faisable : l'oracle existe. Mais un cas formalisé n'est pas forcément exécutable sans ambiguïté.
→ Avant d'exécuter ou de cristalliser, le harness **contrôle l'exécutabilité du cas**. Si un attendu est ambigu, il répond « non exécutable : attendu ambigu » au lieu de deviner. La revue de testabilité, identifiée en découverte, devient ainsi un **contrôle préalable intégré** au cycle, et non un produit à part.

### 3.6 Le piège de la productivité

Un gain de productivité peut masquer une baisse de qualité : des revues trop rapides, des verdicts validés sans lecture. C'est pourquoi les garde-fous (§2.4) conditionnent la prise en compte du gain. Un gain obtenu au prix de faux verts ne compte pas.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Ambition : efficacité** | Exige de mesurer la détection de défauts ; difficile à démontrer sur un pilote court. Reste un bénéfice secondaire possible |
| **Ambition : capacité** | Valeur réelle mais non chiffrable sans base de comparaison |
| **Problème : exécution manuelle seule** | Laisserait de côté la cristallisation, pourtant retenue en D1 |
| **Problème : dette d'automatisation seule** | Idem, pour le mode exécution fonctionnelle |
| **Problème : maintenance des tests** | Pertinent, mais second : il concerne surtout des tests qui n'existent pas encore sous forme reliée |
| **Mesure intégrée au pilote (chronométrage)** | Non retenue comme méthode principale ; reste disponible comme calibration (§3.1) |
| **Relevé d'équipe sur plusieurs sprints** | Coûteux et retarde le démarrage |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D3** Pilote | Critères de sélection des cas : formalisés, exécutés souvent à la main, **sans équivalent automatisé connu**, attendus stables. Estimations faites **avant** le démarrage |
| **D4** Verdict | Le verdict « non exécutable : attendu ambigu » rejoint le modèle de verdict |
| **D6 / D14** | Emplacement et mécanisme du lien de traçabilité |
| **D9** Données | La mesure du temps humain est une donnée potentiellement personnelle : agrégation, information des personnes |
| **D10** Évaluation | Seuils des garde-fous (faux verts, non concluants, coût) |
| **D15** Surface du testeur | La surface enregistre les moments d'interaction nécessaires à I2 et I3 |
