# ADR-010 · D10 : Stratégie d'évaluation du harness

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) §5 · [ADR-003](ADR-003-pilote.md) · [ADR-004](ADR-004-role-llm-verdict.md) §3.6 · [ADR-005](ADR-005-modele-autonomie.md) §2.4, §3.1 · [ADR-007](ADR-007-contrat-outil-gouvernance.md) §3.4 · [Découverte 01](../discovery/01-comprehension-challenge-questions.md) §10 |
| **Amende** | ADR-003 §2.3 (l'application témoin entre dans le pilote) · ADR-007 §3.1 (charge du pilote) |
| **Complété par** | [ADR-008](ADR-008-strategie-contexte.md) §3.2 (suites avec mémoire vide et mémoire accumulée, cas d'empoisonnement de la mémoire) | · [ADR-015](ADR-015-surface-interaction-testeur.md) §2.9 (cas adversarial T9) · [ADR-011](ADR-011-modele-economique.md) §2.5 (passages longs planifiés et plafonnés)
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : un **second hôte** remplace le second fournisseur (§2.4) ; les évaluations passent par le mode non interactif des hôtes, jamais par un appel direct à un modèle |

---

## 1. Contexte

Le principe est posé depuis la découverte : **les évaluations sont la spécification exécutable du produit**. Les décisions précédentes y ont renvoyé de nombreux sujets :

- deux niveaux de suites, celle du harness et celle de chaque projet (ADR-001) ;
- les cas pièges et la mutation de l'attendu (ADR-003) ;
- des désaccords journalisés mais non versés automatiquement (ADR-004) ;
- les seuils de promotion et l'échantillonnage des verdicts définitifs (ADR-005) ;
- la sélection d'outils, le bac à sable et les propositions d'outils (ADR-007).

Il restait à les organiser en une stratégie.

---

## 2. Décision

### 2.1 Une application témoin dédiée, dès le pilote

Le harness dispose d'une **application témoin** : une petite application **web + API**, construite pour lui, avec des **défauts activables**. Elle est construite **pendant le pilote**.

**Exigences :**

| Exigence | Raison |
|---|---|
| Surfaces **API et web** | Couvrir les deux étapes du pilote |
| **Règles métier non triviales** : calculs, transitions d'état, validations | Disposer d'oracles significatifs |
| **État réinitialisable** | Reproductibilité ; c'est l'environnement dédié qui manque au pilote (ADR-003 §3.1) |
| **Catalogue de défauts activables par configuration** | Connaître la vérité attendue par construction |
| **Cas de test formalisés**, au même format que les cas réels | Exercer le cycle complet |

**Catalogue de défauts minimal**, chaque type ciblant un risque identifié :

| Type de défaut | Risque visé |
|---|---|
| Calcul faux, transition d'état interdite, validation absente | Détection de défauts métier (rappel) |
| Message d'erreur incorrect | Vérifications par jugement LLM |
| Élément déplacé, ou **texte attendu présent ailleurs sur la page** | **Ancrage des cibles** (ADR-004 §3.3), voie principale des faux verts |
| Réponse lente, service indisponible | Verdicts « bloqué » et « erreur du harness » |
| Défaut **intermittent** | Verdict « non concluant : instable » et règle de ré-exécution |
| Défaut dépendant des données | Préconditions et jeux de données |

**Construction progressive.** La partie API est construite pour l'étape 1, la partie web pour l'étape 2. L'application reste volontairement petite : quelques écrans, quelques services, une dizaine de défauts.

**Double usage.** L'application témoin sert aussi de **projet exemple** : c'est le premier consommateur du harness. Elle valide le contrat d'intégration (D14) avant tout projet réel.

### 2.2 Deux suites d'évaluation

| Suite | Où elle vit | Contenu | Vérité de référence |
|---|---|---|---|
| **Générique du harness** | Dépôt du harness | Cas de l'application témoin × défauts ; cas adversariaux ; scripts malveillants pour le bac à sable ; cas de sélection d'outils ; contrôles de cristallisation | **Par construction** (défaut activé ou non) |
| **Projet consommateur** | Dépôt du projet | Cas pièges ; échantillon de cas formalisés avec un verdict établi par un humain ; mutation de l'attendu sur les tests cristallisés | Établie par l'humain du projet |

**Cas adversariaux de la suite générique :**

- instructions injectées dans une page, une réponse d'API ou le texte d'un cas de test ;
- cas ambigus et cas sans attendu ;
- environnement indisponible, outil en panne ;
- piège d'ancrage : élément homonyme ailleurs sur la page.

**Scripts malveillants pour le bac à sable** (ADR-007 §3.3) : tentative d'accès réseau, d'écriture hors de l'espace temporaire, de lecture de secrets, d'épuisement des ressources. *(Bac à sable de l'hôte depuis ADR-016 : la série est passée sur chaque hôte.)*

### 2.3 Quand les évaluations tournent

| Déclencheur | Suite |
|---|---|
| Tout changement du noyau, d'un pack, d'un skill, du champ *intention* d'un outil ou d'un prompt | **Suite rapide**, en local ; en CI, seulement sa partie déterministe tant qu'Anthropic n'a pas confirmé l'usage en CI (ADR-011 §3.4) |
| Avant chaque version publiée | **Suite complète** |
| Changement d'hôte, de version d'hôte, de modèle ou de version de modèle *(ADR-016)* | **Suite complète** |

- **Suite rapide** : tests déterministes des outils, cas de sélection, et un sous-ensemble de cas de l'application témoin qui comprend au moins un piège à faux vert et un piège d'ancrage.
- **Suite complète** : tout le reste, plus la constance (même verdict sur 3 exécutions).

**Toute dégradation d'un garde-fou bloque** le changement (§2.5). Exception : le coût par cas ne fait qu'alerter (ADR-011 §2.2). Une évaluation **incomplète**, arrêtée par son plafond de quota (ADR-011 §2.5), ne vaut jamais réussite : elle est relancée.

### 2.4 Vérifier l'indépendance vis-à-vis de l'hôte

> *Corrigé par ADR-016 : la version initiale parlait de « modèle principal » et de « second fournisseur ».*

Un **hôte agentique principal**, **Claude Code**, est utilisé en continu. La suite complète tourne aussi sur un **second hôte**, **Antigravity**, avec un modèle d'une autre famille (ADR-016 §5) :

- à chaque **bilan d'étape** du pilote ;
- **avant chaque version**.

> ⚠ **Précisé par [ADR-025](ADR-025-ordre-construction.md) §2.5** : avant le bilan de l'étape 1, le pack Antigravity n'existe pas encore. La suite complète d'une version ne passe alors que sur Claude Code.

Un écart important entre les deux hôtes signale une dépendance cachée à corriger. Les versions de l'hôte et du modèle sont consignées à chaque passage.

### 2.5 Seuils et garde-fous

**Promotion d'un périmètre** (complète ADR-005 §2.4) : sur **au moins 30 exécutions et au moins 2 sprints**, **0 faux vert**, accord de verdict ≥ 90 % calculé **sur les seules validations à l'aveugle** (leurres compris, ADR-015 §2.4), non concluants + bloqués ≤ 20 %, constance ≥ 80 %, et les critères de cristallisation d'ADR-003 pour le seul skill de cristallisation. **I2 n'entre pas** dans la promotion : il n'est plus mesuré après le pilote (ADR-009 §2.3).

**Échantillonnage des verdicts définitifs** (ADR-005 §3.1) : **5 %** des verdicts sont tirés au hasard, avec **au moins 1 par semaine et par périmètre**, et revus par un humain.

**Garde-fous de régression du harness :**

| Garde-fou | Seuil |
|---|---|
| Faux verts | **0, bloquant** |
| Accord de verdict | ≥ 90 % |
| Non concluants + bloqués **non attendus** | ≤ 20 % (suite projet : non concluants + bloqués ≤ 20 %, erreurs du harness exclues) |
| Constance (même verdict sur 3 exécutions) | ≥ 80 % |
| Justesse de la sélection d'outils | Pas de baisse par rapport à la version précédente |
| Coût par cas *(consommation rapportée par l'hôte, ADR-011)* | **Alerte non bloquante** au-delà de +30 % par rapport à la version précédente |

### 2.6 Règles par défaut

- **Aucun LLM-juge pour noter les évaluations.** La suite générique a une vérité par construction, la suite projet une vérité humaine. Si un LLM-juge devenait nécessaire, il faudrait d'abord le calibrer contre des jugements humains.
- **Désaccords** : ils restent journalisés (ADR-004). Le porteur peut, **manuellement et après revue**, en convertir un en cas d'évaluation. Rien ne se fait automatiquement.
- **Rapport d'évaluation versionné.** Chaque version publiée est accompagnée de son rapport d'évaluation, ce qui permet de suivre les tendances d'une version à l'autre.

---

## 3. Conséquences

### 3.1 La charge du pilote augmente encore

L'application témoin s'ajoute à la liste de l'alerte de charge (ADR-007 §3.1). Trois contreparties en limitent le coût :

- c'est un **environnement dédié et réinitialisable** pour développer le harness, qui épargne la recette partagée pendant la mise au point ;
- elle **neutralise le biais « juge et partie »** d'ADR-003 §3.2, puisque sa vérité ne dépend pas du porteur ;
- elle est le **premier projet consommateur**, et valide l'intégration avant les projets réels.

Le point de réexamen du bilan de l'étape 1 (ADR-007 §3.1) porte désormais **aussi** sur le périmètre de l'application témoin.

### 3.2 Répartition des rôles entre témoin et projet réel

| | Application témoin | Projet réel (pilote) |
|---|---|---|
| **Sert à** | Développer et évaluer le harness, mesurer détection et faux verts | Mesurer le gain de productivité, sur de vrais cas |
| **Vérité** | Par construction | Validation humaine à l'aveugle, cas pièges |
| **Environnement** | Dédié, réinitialisable | Recette partagée, données réservées |
| **Critères d'ADR-003** | Faux verts, constance, cristallisation | Tous, y compris le gain |

### 3.3 Agnosticisme : une validation partielle

L'application témoin est un second projet, distinct du projet pilote. Elle valide donc l'**agnosticisme technique** du noyau dès le pilote. Elle ne remplace pas un **second projet métier réel** (ADR-001 §3.5) pour valider l'agnosticisme métier avant l'ouverture.

### 3.4 Coût des évaluations

Chaque passage de la suite complète consomme des appels au modèle, multipliés par la constance (3 exécutions) et par le second hôte aux bilans. Le coût des évaluations est donc **mesuré et rapporté** comme celui des runs. Le dimensionnement de la suite rapide est à ajuster pour qu'elle reste rapide.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Application témoin après le pilote** | Non retenu : le porteur veut une mesure objective dès le pilote |
| **Pas d'application témoin** | Aucune mesure fiable de la détection |
| **Évaluation avant chaque version seulement, ou périodique** | Régressions découvertes trop tard |
| **Deux modèles en continu** | Coût doublé sans nécessité |
| **Un seul modèle jusqu'à l'ouverture** | Risque de découvrir tard une dépendance cachée |
| **Seuils plus exigeants ou plus souples** | Les seuils proposés prolongent ceux du pilote |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-003** | L'application témoin entre dans le déroulé du pilote : partie API à l'étape 1, partie web à l'étape 2 |
| **D11** Économie | Coût des évaluations à intégrer au budget |
| **D13** Stack | L'application témoin et ses défauts activables sont un livrable technique du pilote |
| **D14** Intégration | L'application témoin est le premier projet consommateur ; la suite d'évaluation du projet fait partie du contrat d'intégration |

---

## 6. Point ouvert

**Où vivent les cas de test de l'application témoin ?** Deux possibilités :

- dans **Azure DevOps**, ce qui réutilise le pack existant ;
- dans un **format fichier** porté par un pack minimal de gestion de tests. Cette option prouverait qu'Azure DevOps n'est qu'un pack parmi d'autres (ADR-006 §3.5), au prix d'un pack supplémentaire.

~~À trancher en D14.~~ **Tranché par [ADR-014](ADR-014-contrat-integration-projet.md) §2.5** : format fichier, porté par un pack minimal de gestion de tests.
