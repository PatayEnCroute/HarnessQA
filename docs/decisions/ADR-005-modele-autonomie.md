# ADR-005 · D5 : Modèle d'autonomie

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-003](ADR-003-pilote.md) §2.6 · [ADR-004](ADR-004-role-llm-verdict.md) §2.2 · [Découverte 01](../discovery/01-comprehension-challenge-questions.md) §5 |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : la politique s'applique **aux outils du harness** ; les outils natifs de l'hôte sont bornés par la **configuration de l'hôte** livrée par le pack d'hôte ; le plafond n°8 s'étend aux fichiers de configuration de l'hôte |

---

## 1. Contexte

La découverte avait posé trois idées :

- l'autonomie se décide **action par action**, et non globalement ;
- elle **se gagne par la preuve** ;
- certaines actions **restent humaines**.

ADR-003 en a donné une première instance concrète pour le pilote. ADR-004 a ajouté une règle : seul un verdict déterministe peut devenir définitif. D5 devait fixer le modèle général, qui le règle, et comment l'autonomie évolue.

---

## 2. Décision

### 2.1 Modèle : une matrice, et des profils N0 à N4

L'autonomie s'exprime par une **matrice** à deux entrées : classe d'action × environnement.

**Classes d'action**, déclarées par le contrat de chaque outil (D7) :

| Classe | Définition | Exemples |
|---|---|---|
| **C0 · Lecture** | Lire sans rien modifier | Cas de test, code, logs, résultats |
| **C1 · Action sur l'application testée** | Agir sur le système sous test dans un environnement de test | Saisir un formulaire, appeler une API, créer une donnée de test |
| **C2 · Écriture réversible** | Écrire dans un référentiel, de façon annulable | Branche, brouillon, commentaire |
| **C3 · Écriture irréversible ou externe** | Écrire de façon définitive, ou avec un effet hors du harness | Clôture, suppression, fusion, notification |

La classe **C1** est une leçon d'ADR-003 : exécuter un cas fonctionnel n'est jamais de la lecture seule, car cela modifie les données de l'application testée.

**Environnements** : test dédié · recette partagée · préproduction · production.

**Décisions possibles dans chaque case** :

| Décision | Effet |
|---|---|
| **Interdit** | L'action est refusée |
| **Approbation préalable** | L'action attend l'accord explicite d'un humain, action par action |
| **Revue a posteriori** | L'action s'exécute et un humain la revoit ensuite |
| **Autorisé** | L'action s'exécute |

**Profils.** Les niveaux N0 à N4 sont des **matrices prédéfinies**, prêtes à l'emploi. Le niveau N5 (autonomie complète) est exclu.

| Profil | Intention | C0 | C1 | C2 | C3 |
|---|---|---|---|---|---|
| **N0 · Déterministe** | L'agent n'intervient pas ; seuls les tests cristallisés tournent | Interdit | Interdit | Interdit | Interdit |
| **N1 · Suggestion** | L'agent lit et propose | Autorisé | Approbation | Approbation | Interdit |
| **N2 · Action en environnement de test** | L'agent exécute, n'écrit que sur approbation | Autorisé | Autorisé | Approbation | Interdit |
| **N3 · Écriture réversible supervisée** | L'agent écrit, revu ensuite | Autorisé | Autorisé | Revue a posteriori | Approbation |
| **N4 · Autonomie bornée** | L'agent agit seul dans le périmètre | Autorisé | Autorisé | Autorisé | Selon délégations (§2.3) |

Les plafonds du noyau dur (§2.2) s'appliquent quel que soit le profil. Les valeurs de C1 s'entendent hors production. En production, C1 à C3 sont interdits par le plafond n°7. La lecture en production relève de D9. Le pilote (ADR-003 §2.6) correspond au profil **N2**, avec C2 limité à la proposition de branche.

### 2.2 Réglage : par le projet, sous un noyau dur intangible

Chaque **projet consommateur règle son autonomie** : il choisit un profil ou ajuste la matrice. Une seule limite : un **noyau dur** de plafonds imposés par le harness, qu'aucune configuration ne peut lever.

**Noyau dur intangible** : il protège l'oracle, le verdict et le harness lui-même.

| # | Action | Plafond |
|---|---|---|
| 1 | Modifier un résultat attendu ou une assertion pour faire passer un test | **Décision humaine requise** : l'agent peut proposer, au mieux sur approbation préalable |
| 3 | Valider un verdict mixte (contenant un jugement LLM) | **Décision humaine requise** : la validation est humaine par définition (ADR-004) |
| 4 | Valider ou modifier une formalisation figée | **Décision humaine requise** |
| 7 | Agir sur la production | **Hors de portée de l'agent**, même sur approbation |
| 8 | Élargir ses propres droits, modifier la politique, enregistrer un outil | **Hors de portée de l'agent**, même sur approbation |

**Actions surchargeables** : humaines par défaut, délégables par le projet.

| # | Action | Défaut | Délégation |
|---|---|---|---|
| 2 | Clôturer, supprimer ou déclasser un cas de test ou une anomalie | Approbation préalable | Possible, explicite et tracée |
| 5 | Décider d'un go/no-go de livraison | Approbation préalable | Possible, par exemple pour qu'un verdict définitif conditionne un pipeline |
| 6 | Fusionner du code dans la branche principale | Approbation préalable | Possible, explicite et tracée |

### 2.3 Délégation d'une action surchargeable

Une délégation est :

- **explicite** : déclarée dans la configuration du projet, jamais implicite ;
- **tracée** : qui l'a décidée, quand, pour quel périmètre ;
- **visible** : chaque action exécutée par délégation l'indique dans les rapports du run.

### 2.4 Gagner de l'autonomie : seuils et décision humaine

L'autonomie s'attribue par **périmètre** : projet × skill × classe d'action × environnement. Une promotion exige **les deux conditions** suivantes :

1. **Les seuils d'évaluation sont tenus sur une période stable.** Valeurs par défaut proposées, à calibrer en D10 :
   - seuils : les critères de succès du pilote (ADR-003 §2.4), **hors I2**, qui n'est plus mesuré après le pilote ; sous-ensemble précisé par ADR-010 §2.5 ;
   - volume minimal : au moins 30 exécutions sur le périmètre ;
   - durée minimale : au moins 2 sprints.
2. **Un humain décide explicitement**, et sa décision est tracée avec l'état des métriques qui la justifie.

La promotion se fait **un niveau à la fois**. **L'agent ne se promeut jamais lui-même** (plafond n°8).

### 2.5 Perdre de l'autonomie : décision humaine, y compris après un faux vert

La **rétrogradation est manuelle**. Une dérive des métriques ou un faux vert avéré déclenche une **alerte**. L'agent conserve son autonomie jusqu'à ce qu'un humain décide.

### 2.6 Règles par défaut du moteur de politique

Ces règles découlent des principes déjà validés. Elles sont adoptées sans arbitrage particulier :

- **Refus par défaut.** Ce que la matrice n'autorise pas est interdit.
- **Pas d'exécution par expiration.** Une action en attente d'approbation n'est jamais exécutée faute de réponse. En mode CI (trajectoire B), elle devient une **proposition en attente**.
- **La politique est hors de portée du LLM.** L'agent ne voit que les outils autorisés pour la tâche en cours (pré-filtrage), il ne lit ni ne modifie sa politique. *(ADR-016 : le pré-filtrage porte sur le catalogue MCP exposé ; le périmètre par skill passe par le pack d'hôte.)*
- **Budgets par run** (durée, coût, nombre d'actions), avec **coupe-circuit**. *(ADR-011 : sous abonnement, « coût » s'entend comme part de quota ; budgets calibrés à 2 × le 95e centile ; un run arrêté est « non concluant (budget atteint) ».)* Le noyau fournit des valeurs par défaut, et le projet les règle.
- **Traçabilité de chaque décision de politique** : autorisée, refusée, approbation demandée, accordée ou refusée, et par qui.

---

## 3. Conséquences

### 3.1 Risque accepté : un faux vert ne coupe pas l'autonomie

Avec une rétrogradation manuelle, un faux vert découvert pendant que l'agent rend des verdicts définitifs en CI **n'arrête rien automatiquement**. Des verdicts erronés peuvent continuer d'être émis entre la découverte et la réaction humaine.

Ce risque est **borné** par ADR-004 : seuls les verdicts entièrement déterministes, sur formalisation figée et validée, peuvent être définitifs. Un faux vert y vient le plus souvent d'une **cible de vérification mal ancrée**. Son effet est systématique et localisé : il touche une formalisation précise, pas le comportement général de l'agent.

**Mesures compatibles avec la décision**, recommandées :

- **Une alerte qui ne se perd pas** : visible dans les rapports de chaque run du périmètre tant qu'elle n'est pas traitée, avec la formalisation en cause identifiée.
- **Un échantillonnage de revue humaine des verdicts définitifs.** Sans lui, un faux vert n'est découvert qu'après coup, par un défaut échappé. À dimensionner en D10.
- **Point de réexamen** : cette décision est revue au bilan du pilote, puis au premier faux vert survenu hors pilote.

La règle propre au pilote reste inchangée : **tout faux vert suspend le pilote** (ADR-003 §2.5).

### 3.2 La souveraineté du projet a une contrepartie

Le réglage par le projet est cohérent avec un harness distribué comme dépendance : chaque projet porte son propre risque. En contrepartie :

- le harness doit rendre la **configuration lisible** : quel profil, quels écarts au profil, quelles délégations ;
- un projet qui délègue le go/no-go (n°5) à des verdicts définitifs **engage sa responsabilité**. Le harness garantit seulement que ces verdicts sont déterministes et tracés.

### 3.3 Le contrat d'outil porte la classe d'action

La matrice ne fonctionne que si chaque outil déclare **sa classe d'action** (C0 à C3), et pour les actions de type C1 ou C3, **son environnement cible**. Un outil sans classe déclarée est traité comme C3. C'est une exigence directe sur le contrat d'outil (D7).

### 3.4 Les plafonds intangibles font partie de l'API publique

Le noyau dur est une promesse faite à tous les projets consommateurs. Le modifier est un **changement majeur**, au sens du versionnement de l'API publique (ADR-001 §3.3), documenté par un ADR. *(Sans ouverture prévue, ADR-012 : modification documentée par un ADR et notée au journal des changements.)*

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Niveaux globaux par skill** | Trop grossier : la même autonomie pour lire et pour supprimer |
| **Liste blanche d'actions** | Ne passe pas à l'échelle, aucune progression |
| **Réglage entièrement par le noyau** | Rigide ; contraire à la souveraineté des projets consommateurs |
| **Les 8 actions toutes intangibles** | Fige des choix d'organisation (clôture, go/no-go, fusion) qui relèvent du projet |
| **Les 8 actions comme simples défauts** | Un projet pourrait lever la protection de l'oracle et du verdict : la promesse du harness ne tiendrait plus |
| **Rétrogradation automatique** | Non retenue ; risque accepté et mesures compatibles (§3.1) |
| **Exception automatique pour le faux vert** | Non retenue ; à réexaminer au bilan du pilote |
| **Promotion automatique** | Contraire au plafond n°8 |
| **Promotion sur décision humaine seule** | Subjective, sans preuve |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D7** Contrat d'outil | Chaque outil déclare sa classe d'action (C0–C3) et son environnement cible ; sans déclaration, il est traité comme C3 |
| **D9** Sécurité | Lecture en production (C0), comptes et secrets par environnement |
| **D10** Évaluation | Calibrage des seuils, du volume et de la durée de promotion ; échantillonnage de revue des verdicts définitifs |
| **D14** Intégration | Format de la configuration d'autonomie du projet : profil, écarts, délégations, budgets |
| **D15** Surface | Lecture de la configuration effective, file des approbations, alertes persistantes |

---

## 6. Points ouverts

Relevés à la revue du 17/12/2026. Ils ne concernent que l'après-pilote : ils sont **à trancher avant d'activer** la fonction correspondante, pas avant.

1. **À partir de quel profil un verdict déterministe devient-il définitif ?** ADR-004 §2.2 le permet « si le niveau d'autonomie le permet », mais la matrice (§2.1) ne porte que sur les classes d'action C0 à C3. L'échantillon de revue des verdicts définitifs (ADR-010 §2.5) est revu à l'aveugle (ADR-015 §2.4).
2. **Classe d'action et délégation de la publication des résultats dans Azure DevOps** (ADR-006 §3.1). Une écriture externe relève de C3 ; or, en N4, C3 ne s'ouvre que par délégation, et les actions délégables (§2.2) ne comprennent pas la publication. En l'état, la publication automatique des verdicts définitifs n'est donc jamais possible.
