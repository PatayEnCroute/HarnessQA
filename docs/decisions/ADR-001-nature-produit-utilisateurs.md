# ADR-001 · D1 : Nature du produit, utilisateurs et porteur

| | |
|---|---|
| **Statut** | Acceptée (points confirmés le 17/12/2026, voir §6) |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Découverte 01](../discovery/01-comprehension-challenge-questions.md), §1.3 et §14 |

> ⚠ **Corrigé par [ADR-016](ADR-016-correction-hotes-agentiques.md).** Le harness **se branche sur des hôtes agentiques** (Claude Code, Codex, Antigravity…). Il n'a pas de boucle d'agent propre et n'appelle aucun modèle. Partout où cet ADR parle d'« orchestrer des LLM » ou de « fournisseur de LLM », lire : l'hôte orchestre et porte le modèle, et le harness est agnostique de l'hôte.

---

## 1. Contexte

Le mot « harness » recouvrait trois produits possibles :

- **A. Copilote QA** : déclenché par un humain.
- **B. Agent QA** : déclenché par la CI ou un événement.
- **C. Plateforme** : socle pour construire des agents QA.

Il fallait aussi fixer l'utilisateur principal, le périmètre organisationnel et le porteur. Tant que ces points n'étaient pas tranchés, aucune autre décision ne pouvait être prise.

## 2. Décision

### 2.1 Forme du produit

> Le **QA Harness** est une **dépendance agnostique du produit et de l'hôte**. Un projet l'intègre pour que des **hôtes agentiques** (Claude Code, Codex, Antigravity…) puissent **réaliser des tests fonctionnels** ou **produire et maintenir de l'automatisation de test**. *(Formulation corrigée par ADR-016 ; la version initiale disait « pour orchestrer des LLM ».)*

### 2.2 Trajectoire

**A puis B, avec un noyau conçu pour C.**

1. **Copilote (A)** : le testeur sollicite le harness sur un cas pilote. L'autonomie est limitée à N1–N2 et l'on commence en mode fantôme.
2. **Agent sur événement (B)** : une fois la fiabilité démontrée par les évaluations, le harness se déclenche sur événement (US résolue, run CI). *(Relu par ADR-016 §2.5 : A = session interactive de l'hôte ; B = hôte en mode non interactif.)*
3. **Socle extensible (C)** : puisque le harness est une dépendance, C ne désigne pas une plateforme hébergée. C désigne une **API publique stable et des points d'extension** que les projets consommateurs utilisent.

### 2.3 Utilisateur principal

**Testeurs et ingénieurs QA** : ceux qui conçoivent, maintiennent et exécutent les cas de test.

### 2.4 Périmètre

**Agnostique du produit.** Le noyau ne contient aucune logique propre à un produit. Tout ce qui est spécifique passe par la configuration, le contexte et les extensions du projet consommateur.

### 2.5 Porteur

**L'initiateur du projet, seul porteur à ce stade.** Il fixe les priorités, possède la feuille de route et assure la maintenance.

### 2.6 Périmètre confirmé (détail au §6)

| Dimension | Décision |
|---|---|
| **Types d'application visés** | Web, API / services, mobile. Le desktop n'est pas prioritaire |
| **Cible de l'automatisation** | Le framework et les conventions de chaque projet consommateur |
| **Fournisseur de LLM** | ~~Agnostique par conception~~ → **Agnostique de l'hôte agentique** ; le modèle se choisit dans l'hôte (ADR-016) |
| **Pilote** | Les deux modes, reliés par la cristallisation |
| **Consommateurs** | ~~Les projets du porteur d'abord, d'autres équipes après validation du pilote~~ → **Les projets du porteur ; ouverture à d'autres équipes non prévue** ([ADR-012](ADR-012-organisation-contribution-support.md)) |

---

## 3. Conséquences

### 3.1 Une séparation stricte entre générique et spécifique

```
┌──────────────────────────────────────────────────┐
│ Projet consommateur                              │
│   configuration (environnements, autonomie,      │
│   budgets) · connaissance du domaine · outils et │
│   adaptateurs spécifiques · cas d'évaluation     │
│   propres · données de test                      │
├──────────────────────────────────────────────────┤
│ Packs partagés (au choix du projet)              │
│   interaction : web · API · mobile               │
│   automatisation : un pack par framework         │
│   écosystème : gestion de tests, CI…             │
├──────────────────────────────────────────────────┤
│ Noyau QA Harness (la dépendance, agnostique)     │
│   orchestration · politique d'autonomie ·        │
│   assembleur de contexte · contrat et registre   │
│   d'outils · modèle de verdict et de preuve ·    │
│   traces · cadre d'évaluation · skills de base   │
│   des deux modes (surchargeables)                │
└──────────────────────────────────────────────────┘
```

> *Schéma relu par ADR-016 §2.4 : l'orchestration et l'assemblage du contexte appartiennent à l'hôte ; une couche de packs d'hôte s'intercale entre les hôtes et le projet.*

La règle : **une dépendance ne va que vers le bas.** Le noyau ne connaît ni les packs ni les projets. Un pack ne connaît pas les projets.

### 3.2 Deux modes, un seul noyau

La décision introduit deux modes de nature très différente :

| | Mode « exécution fonctionnelle » | Mode « automatisation » |
|---|---|---|
| **Ce que fait le LLM** | Lit un cas de test, pilote l'application, observe, conclut | Écrit ou maintient du code de test dans le framework du projet |
| **Origine du verdict** | Le LLM, à partir des preuves collectées | L'exécution déterministe du test produit |
| **Reproductibilité atteignable** | R1–R2 (trace, rejeu) | R3 (ré-exécution) |
| **Risque principal** | Faux verts, coût et durée par exécution, variabilité | Tests tautologiques, dette du code généré |
| **Adapté à** | Cas manuels existants, parcours peu stables, exploration guidée | Régression, tests rejoués souvent |

**Conséquence majeure.** Le mode « exécution fonctionnelle » place le LLM *dans* la boucle de verdict. Il entre donc en tension avec le principe « LLM à la conception, déterminisme à l'exécution » (Découverte 01, §9.1 et §13). Ce principe doit être reformulé en **D4**, qui devient une décision critique. *(Reformulé par [ADR-004](ADR-004-role-llm-verdict.md) : le LLM formalise, le harness vérifie sur preuve.)*

**La cristallisation, retenue pour le pilote (§6, point 4).** Un parcours exécuté par l'agent puis validé par un humain est transformé en test automatisé déterministe. Les deux modes deviennent deux étapes d'un même cycle :

```
exécuter par agent → valider (humain) → cristalliser en test automatisé → rejouer sans LLM
```

Ce cycle réconcilie la vision avec l'exigence de reproductibilité. Le LLM explore et exécute là où c'est utile. Ce qui conditionne une décision finit en déterministe.

**Règle à poser dès maintenant : on cristallise l'attendu, pas l'observé.** Les assertions du test cristallisé viennent des résultats attendus du cas de test et de la validation humaine. Elles ne viennent jamais du comportement que l'application a montré pendant l'exécution. Sinon, on cristallise un bug en test vert.

### 3.3 Les contrats deviennent une API publique

> ⚠ **Amendé par [ADR-012](ADR-012-organisation-contribution-support.md) §2.2** : sans ouverture prévue, cette API publique est une **exigence d'architecture** (contrats explicites, couches), pas un engagement envers des tiers. Pas de 1.0 planifiée ; versions 0.x épinglées exactement ; le cycle de dépréciation se réduit à un journal des changements et à une note de migration pour les projets du porteur.

Une dépendance est consommée par des projets que le porteur ne contrôle pas. Contrats d'outil, modèle de verdict, format de trace et points d'extension deviennent donc une **API publique**. Il faut :

- un versionnement sémantique et une politique de compatibilité explicite ;
- un cycle de dépréciation, un journal des changements et des guides de migration ;
- une surface publique **minimale** : tout ce qui est exposé devra être maintenu.

C'est ici que se joue la durabilité demandée : des points d'extension stables, un intérieur libre d'évoluer.

### 3.4 Distinguer l'intégrateur de l'utilisateur

« Dépendance d'un projet » et « utilisateur testeur » ne désignent pas la même personne :

| Rôle | Qui | Ce qu'il fait |
|---|---|---|
| **Intégrateur** | Automaticien ou développeur du projet | Ajoute la dépendance, configure, écrit les adaptateurs spécifiques |
| **Utilisateur** | Testeur, ingénieur QA | Déclenche, suit, relit les propositions et les verdicts, valide |

L'utilisateur principal ne doit pas avoir à coder pour se servir du harness. La surface d'interaction du testeur devient une décision à part entière (**D15**).

### 3.5 L'agnosticisme a un coût

Un noyau générique ne connaît pas le métier. Toute la pertinence dépend donc de ce que le projet apporte : contexte, connaissance, adaptateurs. La gestion du contexte (**D8**) et le contrat d'intégration d'un projet (**D14**) deviennent centraux.

Le risque est d'aboutir à un plus petit dénominateur commun, ou au contraire à des abstractions calquées sur le premier projet.
→ **Valider l'agnosticisme sur au moins deux projets hétérogènes avant de stabiliser l'API publique.**

### 3.6 Un porteur unique

Avantages : cohérence de la vision, vitesse de décision.
Risques : dépendance à une seule personne, capacité limitée, charge de support dès que d'autres projets consomment le harness.

Il en découle :

- un noyau **minimal**, et une préférence pour les standards existants plutôt que le sur-mesure ;
- des ADR et une documentation comme mémoire de continuité ;
- des évaluations **automatisées** : le porteur ne peut pas tout relire ;
- un modèle de contribution et de support à définir (**D12**) **avant** d'ouvrir le harness à d'autres équipes.

### 3.7 Le même harness sur un poste et en CI

La trajectoire A → B implique que la même dépendance fonctionne en interactif (poste du testeur) et sans interface (CI). En mode B, personne n'est là pour approuver en direct. Les actions soumises à validation produisent alors des **propositions en attente**, au lieu de bloquer ou d'agir seules.

---

## 4. Options écartées

| Option | Raison du rejet |
|---|---|
| **B d'abord** | Exige d'emblée une fiabilité et un jeu d'évaluation complets ; risque de rejet si l'agent fait du bruit en CI |
| **A seul** | Plafond de valeur bas, noyau moins exigeant |
| **C d'abord, plateforme centrale hébergée** | Risque de plateforme sans utilisateurs ; écartée de fait par le choix d'une dépendance intégrée aux projets |
| **Outil propre à un produit** | Contraire à l'objectif d'agnosticisme et de réutilisation |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D2 / D3** Problème et pilote | Le pilote couvre le cycle complet : exécution fonctionnelle → validation → cristallisation. Il doit être une **tranche verticale fine** (§6, point 4). Triage et revue de testabilité deviennent des skills secondaires |
| **D4** Rôle du LLM dans le verdict | **Devient critique** : le mode « exécution fonctionnelle » met le LLM dans la boucle de verdict. Reformuler le principe n°3 |
| **D6** Écosystème | La relation avec la gestion de tests, la CI et Codeine prend la forme de **packs d'adaptateurs** |
| **D8** Contexte | Central : c'est le seul canal de la connaissance du produit, et des conventions de test du projet |
| **D9** Données et conformité | L'agnosticisme fournisseur permet un modèle hébergé ou local selon les contraintes de données |
| **D10** Évaluation | Deux niveaux : une suite générique du harness (application témoin) et une suite propre à chaque projet consommateur |
| **D12** Organisation | Porteur unique : définir le modèle de contribution et de support avant toute ouverture |
| **D14** *(nouvelle)* | Contrat d'intégration d'un projet consommateur |
| **D15** *(nouvelle)* | Surfaces d'interaction du testeur |

---

## 6. Points confirmés (17/12/2026)

### Point 1 : types d'application visés

**Réponse :** Web, API / services et mobile. Le desktop n'est pas prioritaire.

**Conséquences :**

- Le noyau ne suppose aucune surface. Interagir avec le système sous test et l'observer relève des **packs d'adaptateurs** : navigateur, appels de services, appareil mobile.
- Le contrat d'outil doit décrire les **preuves propres à chaque surface** : captures et état de page pour le web, échanges requête/réponse pour les API, captures et journaux d'appareil pour le mobile.
- Les trois surfaces n'ont pas le même coût. L'API est la plus déterministe et la moins chère, donc idéale pour l'évaluation. Le web concentre souvent l'essentiel de l'effort de test manuel. Le mobile est la surface la plus coûteuse et la plus instable : émulateurs, appareils, lenteur.
  → **Recommandation pour D3** : pilote sur une seule surface (web ou API), mobile ensuite.

### Point 2 : cible de l'automatisation

**Réponse :** le framework et les conventions de chaque projet consommateur.

**Conséquences :**

- Un **pack d'automatisation par framework**. Le noyau ne génère aucun code lui-même ; il orchestre. *(ADR-016 : c'est l'hôte qui orchestre ; le noyau expose les outils et vérifie.)*
- Les conventions du projet (tests existants, objets de page, fixtures, nommage) deviennent du **contexte de première importance** (D8). Un test généré qui ne ressemble pas aux autres ne sera pas maintenu.
- Le code généré passe les **contrôles du projet** (compilation, lint, exécution, revue) comme n'importe quel code.
- **Nuance importante.** Le format pivot a été écarté *comme format de test exécutable*. La cristallisation a pourtant besoin d'une **représentation intermédiaire du parcours validé** : actions, observations, résultats attendus, preuves. Cette représentation ne doit dépendre d'aucun framework. C'est elle que chaque pack traduit dans son framework. Elle n'est ni exécutée ni montrée comme un format de test. Elle fait partie des contrats publics (D7, D14).

### Point 3 : fournisseur de LLM

> ⚠ **Corrigé par ADR-016** : le harness n'appelle aucun modèle. L'indépendance porte sur l'**hôte agentique**, qui choisit son modèle. Le profil de capacités minimal (vision, appel d'outils…) s'applique à l'ensemble hôte + modèle. Les conséquences ci-dessous restent valables en remplaçant « fournisseur » par « hôte ». **Exceptions** : il n'y a plus d'abstraction des fournisseurs dans le noyau, et le modèle se choisit dans l'hôte, non dans la configuration du projet (ADR-016 §2.2, §3.4) ; l'évaluation sur un second modèle passe par un second hôte, aux bilans (ADR-010 §2.4).

**Réponse :** agnostique par conception.

**Conséquences :**

- Le fournisseur est isolé derrière une abstraction du noyau. Le choix du modèle relève de la configuration du projet consommateur.
- Le noyau ne dépend d'aucune capacité propre à un fournisseur. Une capacité optionnelle doit avoir un repli.
- Chaque mode déclare un **profil de capacités minimal** attendu du modèle : appel d'outils, taille de contexte, vision (indispensable pour le web et le mobile).
- Les évaluations s'exécutent sur plusieurs modèles. C'est un coût de test assumé.
- Un modèle hébergé ou local reste possible selon les contraintes de données (D9).

### Point 4 : mode du pilote

**Réponse :** les deux modes, reliés par la cristallisation.

**Challenge.** C'est le périmètre le plus ambitieux, pour un porteur unique, avec trois surfaces et un pack par framework. La combinatoire surfaces × modes × frameworks peut faire exploser le pilote.

**Conséquence : le pilote est une tranche verticale fine.** Il traverse tout le cycle sur un périmètre volontairement étroit :

| Axe | Pilote |
|---|---|
| Projet | 1 projet du porteur |
| Surface | 1 seule (web ou API) |
| Framework | 1 pack d'automatisation |
| Cas de test | Une poignée de cas existants, choisis pour leur variété |
| Cycle | Complet : exécuter → valider → cristalliser → rejouer sans LLM |

> ⚠ *Amendé par ADR-003 §2.1 (API puis web) et ADR-013 §2.1 (deux packs d'automatisation : Bruno, Playwright).*

Le critère de succès porte sur la **qualité du cycle de bout en bout**, mesurée, et non sur l'étendue couverte. On élargit ensuite : seconde surface, second projet, second framework. Le détail se tranche en D3.

### Point 5 : consommateurs et horizon

> ⚠ **Amendé par [ADR-012](ADR-012-organisation-contribution-support.md)** : l'ouverture à d'autres équipes n'est pas prévue. Les conditions d'ouverture ci-dessous deviennent une liste de contrôle pour une éventuelle réouverture.

**Réponse :** les projets du porteur d'abord ; d'autres équipes après validation du pilote, sans date fixée.

**Conséquences :**

- **Pendant le pilote** : versions 0.x, ruptures de compatibilité autorisées. Les contrats sont tout de même conçus comme une future API publique. *(Sans engagement envers des tiers : ADR-012 §2.2.)*
- **Conditions d'ouverture** à d'autres équipes : critères de succès du pilote atteints (D3), validation sur un second projet hétérogène, contrat d'intégration (D14) et modèle de support et de contribution (D12) tranchés.
- **Question pour D3** : parmi vos projets, en avez-vous deux suffisamment différents (par exemple un web et un API ou mobile) pour valider l'agnosticisme ?
