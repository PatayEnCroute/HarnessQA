# ADR-013 · D13 : Stack technique

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | Toutes les décisions précédentes, en particulier [ADR-012](ADR-012-organisation-contribution-support.md) (mainteneur unique), [ADR-014](ADR-014-contrat-integration-projet.md), [ADR-015](ADR-015-surface-interaction-testeur.md) et [ADR-016](ADR-016-correction-hotes-agentiques.md) (hôtes agentiques) |
| **Lève** | ADR-003 §6, point ouvert n°1 (couverture de l'API par le framework) |

---

## 1. Contexte

D13 venait en dernier, une fois le produit défini. Les décisions précédentes en fixent les exigences :

- le harness **se branche sur des hôtes agentiques** (Claude Code au pilote, Antigravity aux bilans) et n'appelle aucun modèle (ADR-016) ;
- il est **maintenu par une seule personne**, sans ouverture prévue (ADR-012), et doit donc rester simple ;
- il expose ses outils par un protocole commun aux hôtes, applique la politique hors du LLM (G2) et garde les secrets hors du contexte (G1) ;
- il comporte une **vue de revue locale** (ADR-015), un stockage hors du dépôt pour les traces, preuves, mémoire, validations et approbations (ADR-008, ADR-009, ADR-015), une configuration déclarative validée par schéma (ADR-014) et une application témoin (ADR-010).

---

## 2. Décision

### 2.1 Choix tranchés par le porteur

| Sujet | Choix |
|---|---|
| **Langage** | **TypeScript sur Node.js** : le noyau, les packs, l'application témoin et le lanceur d'évaluations sont écrits dans un seul langage |
| **Protocole d'outils** | **MCP** (Model Context Protocol), commun à Claude Code, Codex et Antigravity. Le noyau est un **serveur MCP** : chaque appel d'outil y passe, ce qui permet d'appliquer la politique, de masquer les secrets et de tracer |
| **Frameworks d'automatisation du pilote** | **Bruno** pour l'étape API, **Playwright** pour l'étape web : deux packs d'automatisation |
| **Stockage hors du dépôt** | **Fichiers locaux et SQLite embarqué** : preuves brutes en fichiers ; index, traces, mémoire, enregistrements de validation et file d'approbations dans SQLite. Le tout est rangé dans un dossier du harness **hors de portée de l'agent** |

### 2.2 Choix par défaut, cohérents avec les précédents

Ces choix découlent des précédents et des technologies que le porteur maîtrise. Ils restent révisables sans nouvelle décision structurante.

| Sujet | Choix par défaut | Raison |
|---|---|---|
| **Organisation du code** | Un dépôt (HarnessQA) découpé en **paquets** : noyau, packs d'interaction (API, web), packs d'automatisation (Bruno, Playwright), packs d'écosystème (Azure DevOps, gestion de tests par fichiers), packs d'hôte (Claude Code, Antigravity), application témoin | Les couches d'ADR-001 deviennent des frontières de paquets ; une règle de dépendances, vérifiée automatiquement, interdit qu'un paquet dépende d'une couche supérieure |
| **Pilotage web** | Playwright, en Node | Natif en TypeScript ; sert à la fois à l'exécution fonctionnelle et au pack d'automatisation |
| **Pilotage API** | Client HTTP natif de Node | Aucune dépendance de plus |
| **Pack Bruno** | Génère des collections Bruno et les exécute avec la ligne de commande Bruno, elle-même en Node | Même écosystème |
| **Vue de revue** | Interface **Angular**, servie par un petit serveur web local du harness | Technologie déjà maîtrisée par le porteur ; le serveur n'écoute que sur la machine locale |
| **Configuration et formalisations** | Fichiers **YAML**, validés par un **JSON Schema** | Lisibles par un humain ; le schéma fait partie de l'API publique (ADR-014), sans engagement envers des tiers (ADR-012) |
| **Traces** | Événements horodatés ; **manifeste de contexte** avec empreintes SHA-256 (ADR-008) | Rejeu et provenance |
| **Secrets** | Résolus par le harness depuis des variables d'environnement ou le coffre du système, **uniquement à l'intérieur des outils** | G1 : jamais dans une sortie d'outil, jamais dans le contexte |
| **Distribution** | Paquet npm installé par le projet, **version exacte épinglée** (ADR-014), récupéré par étiquette Git depuis le **dépôt GitHub du porteur**, où vit le code du harness | Le plus simple pour un usage par le seul porteur |
| **Séparation des données** | **Aucune donnée de l'entreprise dans le dépôt du harness** : cas, formalisations et configuration vivent dans le dépôt du projet consommateur (ADR-014) ; traces et preuves dans le stockage local hors dépôt. Le dépôt du harness ne contient que du code, des packs et l'application témoin aux données fictives | Le code est sur GitHub, alors que les cas du pilote sont dans Azure DevOps |
| **Tests du harness** | Vitest | Déjà utilisé par le porteur |
| **Évaluations** | Le lanceur pilote les hôtes en **mode non interactif** ; jamais d'appel direct à un modèle (ADR-016 §5) | Mesure de l'ensemble hôte, modèle et harness |
| **Planification des passages longs** | Planificateur du système d'exploitation, qui lance le lanceur d'évaluations hors des heures de travail | ADR-011 §2.5 ; aucun service de plus |
| **Lecture de la consommation** | Sortie JSON de `claude -p` (jetons) ; `agy usage --json` (quota restant) | ADR-011 §3.4, ADR-016 §6 |
| **Prétraitement des sorties** | Dans le serveur MCP, avant de rendre une sortie d'outil : filtrage, réduction **signalée**, index des preuves brutes | ADR-008 §2.5 ; jamais de troncature silencieuse |

> ⚠ **Amendé par [ADR-020](ADR-020-code-distribution-installation.md) §2.1, §2.2, §2.3** : le code distribué forme **un seul paquet**, rangé en dossiers dont les dépendances sont vérifiées en CI. Chaque étiquette produit, par la CI, une **archive npm jointe à la version GitHub**. Le projet l'installe par son adresse dans le dossier de son harness, sans compilation sur le poste.

### 2.3 Packs d'hôte

| Hôte | Contenu du pack |
|---|---|
| **Claude Code** (complet, au pilote) | Un **plugin Claude Code** qui regroupe la déclaration du serveur MCP, les skills et sous-agents QA, et des crochets d'interception configurés pour **bloquer en cas de panne**. S'y ajoutent des règles de permission restrictives livrées dans le dépôt (outils natifs, accès aux traces, à la vue de revue, aux fichiers de configuration de l'hôte). Les skills sont fournis **par le plugin et non par le serveur MCP**, car les skills issus d'un serveur MCP ne fonctionnent pas en mode non interactif |
| **Antigravity** (minimal, pour les bilans) | Un **plugin Antigravity** : déclaration du serveur MCP (`.agents/mcp_config.json`), skills (`.agents/skills/`), crochets (`.agents/hooks.json`) et règles. Le catalogue est **sobre** pour tenir dans le budget de 20 000 jetons. Les règles de permission sont **fournies au porteur, qui les applique lui-même**, faute de fichier de permissions dans le dépôt (ADR-016 §6) |

> ⚠ **Amendé par [ADR-019](ADR-019-profil-securite-hote.md) §2.6, §2.7** : un plugin ne peut pas livrer de règles de permission. Elles sont **générées par `qa-harness init` dans les réglages locaux d'un répertoire QA dédié**, et non livrées dans le dépôt. Les crochets se limitent au démarrage de session et à l'injection de session ; aucun ne filtre les outils natifs.

> ⚠ **Amendé par [ADR-020](ADR-020-code-distribution-installation.md) §2.4** : **pas de plugin**. `qa-harness init` génère dans le répertoire QA les fichiers de l'hôte (`.mcp.json`, skills, sous-agents, réglages locaux et crochets) à partir de la version installée. Même principe pour Antigravity, avec ses fichiers d'espace de travail.

Les skills suivent le même format `SKILL.md` sur les deux hôtes : ils sont écrits **une seule fois**, et chaque pack d'hôte n'ajoute que ce qui est propre à son hôte.

---

## 3. Conséquences

### 3.1 Le point ouvert n°1 d'ADR-003 est levé, et la charge du pilote augmente

Il faut un framework par surface : **deux packs d'automatisation** dès le pilote, Bruno à l'étape API et Playwright à l'étape web. Ils s'ajoutent aux packs déjà prévus :

| Étape | Packs à construire |
|---|---|
| **Étape 1 (API)** | Noyau · interaction API · automatisation Bruno · Azure DevOps (lecture) · gestion de tests par fichiers (application témoin) · hôte Claude Code · hôte Antigravity (minimal, pour le bilan) · vue de revue |
| **Étape 2 (web)** | Interaction web · automatisation Playwright |

Le réexamen au bilan de l'étape 1 (ADR-007 §3.1) en tient compte.

### 3.2 Un langage pour tout, sauf l'interface

Le noyau, les packs, l'application témoin et les évaluations sont en TypeScript. La vue de revue est en Angular, qui est aussi du TypeScript. Le porteur ne maintient donc qu'**un écosystème**. Les tests cristallisés, eux, sont dans le framework de chaque projet (ADR-006) et ne dépendent pas du harness.

### 3.3 La vue de revue est une surface d'attaque locale

Elle n'écoute que sur la machine locale. Ses gestes de décision exigent un jeton qui n'entre jamais dans le contexte de l'agent, conformément aux parades de la menace T9 (ADR-015 §2.9). Son adresse ne figure jamais dans la liste blanche.

### 3.4 La série de décisions est close

D13 était la dernière décision ouverte. La suite consiste à construire, en commençant par l'étape 1 du pilote, dans l'ordre suivant :

1. le noyau et le serveur MCP ;
2. l'application témoin et le pack de gestion de tests par fichiers ;
3. le pack d'hôte Claude Code ;
4. le pack d'interaction API ;
5. le pack Azure DevOps, en lecture ;
6. le pack Bruno ;
7. la vue de revue ;
8. le pack d'hôte Antigravity, minimal, avant le bilan.

> ⚠ **Amendé par [ADR-025](ADR-025-ordre-construction.md) §2.2, §2.3** : l'ordre par couches est confirmé, avec des **sondes** sur l'hôte et le stockage avant tout code, un **premier écran de la vue dès la couche 1**, et la **vue complète avant Bruno**, car la cristallisation part d'une formalisation validée dans la vue. Le projet réel est branché avant la cristallisation.

Les points ouverts d'ADR-003 et les vérifications d'hôtes ont été levés le 17/12/2026 (ADR-003 §6, ADR-016 §6). Restent au porteur, au démarrage de chaque étape : le choix des 5 cas et de l'anomalie piège. Le lancement d'Antigravity depuis un sous-processus est à tester au premier bilan (ADR-016 §6.2).

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **C# / .NET** | Recommandé pour la maîtrise du porteur côté serveur ; non retenu par le porteur au profit d'un langage unique, aussi utilisé pour l'interface |
| **Python** | Une stack de plus à maintenir seul |
| **Ligne de commande via le shell** | Il faudrait ouvrir le shell à l'agent, et la politique ne verrait plus passer chaque appel |
| **Playwright pour l'API et le web** | Non retenu : Bruno est le framework API en place |
| **Base serveur (PostgreSQL)** | Un service à exploiter, sans besoin pour un utilisateur unique |
| **Fichiers seuls** | Les requêtes de la vue de revue deviendraient laborieuses |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-003** Pilote | Point ouvert n°1 levé : deux packs d'automatisation, Bruno puis Playwright |
| **ADR-007** Outils | Les outils sont des outils MCP ; leur contrat (12 champs) est porté par la déclaration MCP et par un descripteur propre au harness |
| **ADR-014** Intégration | Configuration en YAML, validée par JSON Schema ; harness installé comme paquet npm à version exacte |
| **ADR-016** Hôtes | Protocole commun : MCP |
