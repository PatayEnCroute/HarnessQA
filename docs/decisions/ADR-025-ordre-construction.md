# ADR-025 · D25 : Ordre de construction

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 22/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §9.1 · [ADR-003](ADR-003-pilote.md) §2.3 · [ADR-010](ADR-010-strategie-evaluation.md) §2.3, §2.4 · [ADR-013](ADR-013-stack-technique.md) §3.4 · [ADR-015](ADR-015-surface-interaction-testeur.md) §2.3 · [ADR-020](ADR-020-code-distribution-installation.md) · [ADR-022](ADR-022-cristallisation.md) · [ADR-023](ADR-023-application-temoin.md) · [ADR-024](ADR-024-lanceur-evaluations.md) |
| **Amende** | ADR-013 §3.4 (sondes préalables ; premier écran de la vue dès la couche 1 ; vue complète avant Bruno) |
| **Précise** | ADR-010 §2.3, §2.4 (évaluation des versions avant le bilan de l'étape 1) · ADR-020 §5, ADR-023 §2.4 et §5, ADR-024 §5 (contenu du « premier incrément » et du « squelette ») |

---

## 1. Contexte

ADR-013 §3.4 a fixé un ordre de construction **par couches** : noyau et serveur MCP, application témoin et pack fichiers, hôte, API, Azure DevOps, Bruno, vue de revue, Antigravity.

Le cadrage technique (§9.1) a proposé à la place un **squelette vertical** : un cas trivial traverse toute la chaîne, puis chaque couche s'épaissit.

Depuis, D17 à D24 ont ajouté deux faits :

- **Des points ouverts sur l'hôte et le stockage**, à lever « au premier incrément » (ADR-017 à ADR-024). Certains touchent la signature des outils ou la façon de passer les secrets.
- **Une dépendance que l'ordre d'ADR-013 ne respecte pas.** La cristallisation part d'une formalisation **validée** (ADR-022 §2.1), et cette validation se fait **dans la vue** (ADR-015 §2.5). Bruno ne peut donc pas précéder la vue.

---

## 2. Décision

### 2.1 Par couches

**Choix du porteur.** Chaque couche est terminée avant la suivante, comme le prévoit ADR-013 §3.4. Le squelette vertical n'est pas retenu.

Deux autres choix du porteur complètent cet ordre :

- **un écran de la vue dès la première couche** : la validation à l'aveugle d'un verdict ;
- **le projet réel avant la cristallisation**.

### 2.2 Couche 0 : des sondes, avant tout code

Dans un ordre par couches, l'hôte n'arrive qu'à la couche 3. Une mauvaise surprise y obligerait à reprendre le noyau. Des essais courts lèvent donc les inconnues **avant** la couche 1 :

| Point à éprouver | Origine | Repli |
|---|---|---|
| Injection de la session par crochet dans les appels d'outils MCP | ADR-017 §6 | Dernière session ouverte dans le répertoire QA (ADR-017 §3.6) |
| Serveur MCP lors de `/clear` et de `/model` | ADR-017 §6 | Aucun changement : l'état vit dans le stockage |
| Transmission des secrets au serveur MCP : bloc `env` des réglages locaux, environnement utilisateur | ADR-019 §6 | L'un des deux emplacements suffit |
| Outils du harness pré-autorisés en `claude -p` et en `dontAsk` | ADR-024 §6 | Outils autorisés par une option de la ligne de commande |
| Sous-agents de projet en `claude -p` | ADR-020 §6 | Option `--agents` |
| Approbation du serveur MCP en interactif | ADR-020 §6 | Approbation par le porteur à la première session |
| `node:sqlite` et mode WAL, avec plusieurs processus sous Windows | ADR-021 §6 | `better-sqlite3` (ADR-021 §2.2) |

- Les scripts des sondes sont **jetés**. Leur résultat est consigné dans le point ouvert de l'ADR concerné.
- Une sonde qui échoue **sans repli** rouvre la décision concernée avant la couche 1.
- Les points propres à Bruno (ADR-022 §6) sont éprouvés de la même façon **avant la couche 7**, et les espaces insécables de Playwright (ADR-018 §6) avant l'étape web.

### 2.3 Étape 1 du pilote : l'API

| # | Couche | Contenu | Terminée quand |
|---|---|---|---|
| **1** | **Noyau, serveur MCP, premier écran** | Configuration, politique, langage de vérification, règle de verdict, machine à états, stockage, traces, expurgation ; outils `run.*` et `step.*` ; serveur local de la vue et écran de validation à l'aveugle ; CI et archive de version | Un run d'exemple, fait de preuves enregistrées, donne le bon verdict. Il est validé à l'aveugle dans l'écran, depuis une archive installée |
| **2** | **Application témoin et pack fichiers** | API de gestion de commandes, défauts de l'étape 1, remise en état ; `case.read` ; cas et vérités | Chaque défaut activé produit l'écart prévu, et lui seul |
| **3** | **Hôte Claude Code** | `init`, `check`, fichiers générés, crochets, skill d'exécution, outils `file.read` et `file.search` | Une session QA lit un cas et l'appel est rattaché à sa session. Les lectures interdites sont refusées. Un fichier généré modifié bloque le démarrage |
| **4** | **Interaction API et lanceur** | `api.request`, préconditions, ré-exécution, jugements ; `eval`, suite rapide et cas adversariaux | **Premier cycle complet** : la suite rapide passe sur l'application témoin, avec 0 faux vert |
| **5** | **Azure DevOps, en lecture** | Lecture des cas, des étapes et des versions | Les cas du projet réel se lisent comme ceux du pack fichiers |
| **6** | **Vue complète** | Validation des formalisations et écriture sur branche, approbations, alertes, mémoire, configuration, leurres, rapports d'évaluation | Une formalisation validée dans la vue est rejouée ; la suite complète passe |
| | **Projet réel, en mode fantôme** | 5 cas mesurés et 1 cas piège, validés à l'aveugle | Critères d'exécution d'ADR-003 §2.4 mesurés |
| **7** | **Bruno** | Génération, contrôle statique, rejeux, mutation ; `file.write`, `project.check`, `branch.propose` ; écran d'acceptation d'un test | Le cas à cristalliser de l'application témoin passe toute la chaîne, puis les cas validés du projet réel |
| **8** | **Antigravity, minimal** | Fichiers d'espace de travail, lancement par `agy -p` | La suite complète passe sur le second hôte |
| | **Bilan de l'étape 1** | Critères d'ADR-003, réexamen de l'option B (ADR-017 §2.6) et de la surface (ADR-015 §2.3) | Barrière avant le web |

**Pourquoi la vue passe avant Bruno.** C'est le seul déplacement par rapport à ADR-013. Il découle de trois règles :

- la cristallisation exige une formalisation validée dans la vue (ADR-022 §2.1) ;
- la constance se mesure sur la formalisation validée (ADR-024 §2.6), donc le projet réel en a besoin aussi ;
- toutes les fonctions de la vue sont présentes dès le pilote (ADR-015 §2.3).

L'écran d'acceptation d'un test cristallisé arrive avec Bruno, car il n'a rien à montrer avant.

### 2.4 Étape 2 du pilote : le web

Même logique, sur un harness déjà complet :

1. pages web de l'application témoin et défauts de l'étape 2 ;
2. pack d'interaction web : cibles sémantiques, preuves, cible mise en évidence dans la vue ;
3. projet réel, 5 cas web et 1 cas piège, en mode fantôme ;
4. pack Playwright et cristallisation ;
5. mesure du gain et bilan.

### 2.5 Règles de passage d'une couche à l'autre

- **Une couche se termine par sa preuve**, celle de la dernière colonne, et non par une liste de fonctions écrites.
- **À partir de la couche 4**, tout changement passe la suite rapide (ADR-010 §2.3). Un faux vert bloque.
- **Une couche ne contient que ce qu'une décision acceptée exige.** Rien n'y est ajouté pour un besoin supposé d'une couche suivante.
- **Corriger une couche terminée est admis** quand une couche suivante révèle un défaut de conception. La correction repasse la preuve de la couche corrigée.
- **Le projet réel installe une version publiée**, évaluée par la suite complète (ADR-010 §2.3). Avant le bilan de l'étape 1, cette suite ne passe que sur **Claude Code**, puisque le pack Antigravity n'existe pas encore. Les étiquettes posées avant la couche 4 n'éprouvent que la chaîne de publication.

### 2.6 Ce qui revient au porteur

| Échéance | À préparer |
|---|---|
| **Dès la couche 1** | Consigner les heures de construction (ADR-011) |
| **Avant le projet réel** | Les 5 cas et le cas piège ; les estimations I1 et F figées ; le compte dédié et les données réservées en recette |
| **Avant la couche 7** | Le guide de conventions minimal pour Bruno (ADR-003 §3.3) |

---

## 3. Conséquences

### 3.1 Le premier cycle complet arrive à la couche 4

C'est le prix de l'ordre par couches. Trois mesures le réduisent :

- les **sondes** traitent d'abord les inconnues de l'hôte ;
- le **run d'exemple** de la couche 1 éprouve ensemble le verdict, le stockage et la décision humaine ;
- les couches 1 à 3 restent limitées à ce que les ADR exigent (§2.5).

### 3.2 L'écran de la couche 1 travaille sur un exemple

Sans hôte ni pack d'interaction, aucun run réel n'existe encore. L'écran affiche un run d'exemple, construit à partir de preuves enregistrées. Ces mêmes preuves servent aux tests du moteur de verdict en CI (ADR-024 §2.9).

### 3.3 Le piège d'ancrage de la suite rapide attend le web

ADR-010 §2.3 demande un piège d'ancrage dans la suite rapide. Le défaut correspondant porte sur une page web (ADR-023 §2.4) : il rejoint la suite à l'étape 2.

### 3.4 La phase de conception technique est close

D25 était la dernière décision technique ouverte. La suite est la couche 0.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Squelette vertical** | Non retenu par le porteur |
| **Ordre d'ADR-013 inchangé** | Bruno y précède la vue, alors que la cristallisation exige une formalisation validée dans la vue |
| **Vue seulement à partir de la couche 6** | Non retenu par le porteur : la décision humaine est éprouvée dès la couche 1 |
| **Projet réel après la cristallisation** | Non retenu par le porteur : ses surprises arriveraient plus tard |
| **Inconnues de l'hôte levées à la couche 3** | Une mauvaise surprise obligerait à reprendre le noyau |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-010** Évaluation | Avant le bilan de l'étape 1, la suite complète d'une version ne passe que sur Claude Code ; piège d'ancrage à l'étape web |
| **ADR-013** Stack | §3.4 : sondes préalables, premier écran en couche 1, vue complète avant Bruno |
| **ADR-017 à ADR-021, ADR-024** | Les points à vérifier « au premier incrément » le sont en couche 0 |
| **ADR-020** Distribution | CI de publication en couche 1 ; `init` en couche 3 |
| **ADR-023** Application témoin | Tous les défauts de l'API sont construits en couche 2 ; il n'y a plus de « squelette » |
| **ADR-024** Lanceur | Lanceur et suite rapide en couche 4 |
