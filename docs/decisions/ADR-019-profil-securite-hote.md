# ADR-019 · D19 : Profil de sécurité de l'hôte

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 21/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §4, §7 · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) · [ADR-015](ADR-015-surface-interaction-testeur.md) §2.9 · [ADR-016](ADR-016-correction-hotes-agentiques.md) §3.3, §6 · [ADR-017](ADR-017-modele-domaine-cycle-run.md) §2.12 |
| **Amende** | ADR-007 §2.3 (scripts jetables désactivés au pilote) · ADR-013 §2.3 (règles de permission générées dans le répertoire QA, et non livrées dans le dépôt) |
| **Précise** | ADR-009 §2.7 (portée de G1 face au shell de l'hôte) · ADR-014 §2.2 (périmètre des fichiers, noms des variables des secrets) · ADR-015 §2.9 (parades contre T9) |

---

## 1. Contexte

ADR-016 a posé le partage : le harness applique sa politique **à ses propres outils** ; les outils natifs de l'hôte (shell, fichiers, navigateur, web) sont bornés par la configuration de l'hôte, **autant que l'hôte le permet**.

Le cadrage technique (§4) a montré que, sous Windows natif, cette borne est faible. Claude Code n'y a pas de bac à sable, et un shell ouvert rend déclaratives plusieurs garanties côté hôte : G1, l'exécution à l'aveugle, la protection contre T9. Il proposait de **fermer le shell** des sessions QA et de remplacer ce qu'il apporte par des outils du harness.

D19 tranche jusqu'où le harness ferme l'hôte, et comment.

**Faits vérifiés le 21/12/2026** sur la documentation de Claude Code et de Bruno :

| Sujet | Constat |
|---|---|
| Règles d'interdiction | Appliquées **dans tous les modes**, contournement des permissions compris. Un crochet ne peut pas les lever |
| Mode de permission | Modifiable en cours de session. `dontAsk` laisse passer les lectures dans le répertoire de travail et les commandes shell en lecture seule |
| Mode de contournement | `disableBypassPermissionsMode` est accepté dans tout fichier de réglages, y compris local |
| Shell sous Windows | Bash, **PowerShell** (outil distinct) et Monitor exécutent des commandes. Pas de bac à sable (macOS, Linux et WSL2 seulement). Les règles sur les commandes ne sont pas une frontière de sécurité |
| Outils de fichiers | Une règle `Edit` couvre aussi Write et NotebookEdit. Les règles `Read` s'appliquent « au mieux » à Grep et Glob |
| Crochets | Un filtre `*` couvre tous les outils, MCP compris, y compris dans les sous-agents. Blocage en cas de panne par `"onFailure": "block"`, à partir de la v2.1.295 |
| Mémoire et instructions | `autoMemoryEnabled` et `claudeMdExcludes` sont acceptés dans tout fichier de réglages |
| Serveurs MCP de l'utilisateur | Aucun réglage de projet documenté n'empêche leur chargement |
| Claude in Chrome | Pilote le **navigateur réel** de l'utilisateur |
| Application de bureau | Lit les mêmes fichiers de réglages que le terminal |
| Bruno | Depuis la v3.0.0, `bru run` exécute les scripts en **mode sûr** par défaut : ni accès aux fichiers, ni commandes système |

---

## 2. Décision

### 2.1 Principe : confiance dans l'hôte pour ses outils natifs

**Choix du porteur** : « on fait confiance aux outils d'IA pour gérer cela ».

Le harness **garantit ce qui passe par ses propres outils**. Les outils natifs de l'hôte, shell compris, sont gouvernés par les mécanismes de l'hôte : ses règles, ses demandes d'autorisation, ses classifieurs, et le jugement du modèle. Le pack d'hôte n'ajoute que des réglages peu coûteux, déjà exigés par les décisions précédentes. Il n'y a **aucune fermeture compensatoire** du shell.

| Tenu par le harness, quel que soit l'hôte | Confié à l'hôte |
|---|---|
| Politique d'autonomie sur ses outils (G2), domaines autorisés (G3), contenu observé balisé (G4) | L'usage du shell : commandes, réseau, lectures de fichiers et de variables |
| Secrets absents de ses sorties, de ses preuves et de ses traces (G1, §2.4) | La lecture des variables d'environnement par le shell |
| Verdict calculé et retenu ; aucun outil de décision humaine côté agent (plafonds n°1, 3, 4) | La lecture du stockage ou de `evaluation/` par le shell |
| Formalisation exécutée seulement si son enregistrement de validation concorde (ADR-015) | La modification de fichiers du projet par le shell |
| Contrôle d'intégrité au démarrage (plafond n°8) | La prévention d'une modification entre deux démarrages |

### 2.2 Shell ouvert, gouverné par l'hôte

**Choix du porteur.** Bash, PowerShell et Monitor restent disponibles dans les sessions QA, selon le mode de permission de l'hôte. Le harness ne filtre aucune commande.

**Ce qui compte s'exécute par le harness.** Un résultat qui entre dans un verdict ou dans un contrôle de cristallisation est produit par un outil du harness, jamais rapporté par l'agent (ADR-004). Rejouer une collection Bruno pour un contrôle passe donc par un outil du harness. L'agent peut se servir du shell pour explorer : ce qu'il en tire n'est jamais une preuve.

### 2.3 Session QA dans un répertoire dédié ; fichiers par des outils du harness

**Choix du porteur.**

- **Répertoire dédié.** Une session QA s'ouvre dans un répertoire **vide de tout fichier du projet**, distinct du projet et du stockage, créé par `qa-harness init`. Il ne contient que les réglages locaux générés (§2.6) et l'indication du projet servi. Son emplacement est fixé avec celui du stockage (D21).
- **Outils de fichiers du harness** (noms provisoires) : `file.read`, `file.search`, `file.write`.
  - Ils sont limités aux **chemins déclarés** dans la configuration : code de test, conventions, connaissance. Le code applicatif en est exclu, sauf extraits autorisés par le projet (ADR-009 §2.4).
  - Les écritures vont dans une **zone de travail** du stockage, superposée à la version du projet. `file.read` y lit d'abord. La copie de travail de l'humain n'est jamais touchée.
  - `branch.propose` (C2) inscrit la zone de travail sur une branche dédiée, par les commandes de bas niveau de Git, comme la vue de revue (cadrage §2.4).
  - Chaque lecture et chaque écriture est tracée : le manifeste sait **quels fichiers du projet l'agent a vus** (ADR-008).
- **Outils de fichiers natifs interdits** dans les sessions QA : Read, Edit (qui couvre Write et NotebookEdit), Glob et Grep. Les skills du harness sont donc **autonomes** : aucun fichier annexe n'est lu par l'outil Read. Le shell restant ouvert, cette interdiction trace le chemin normal du travail ; elle n'est pas une barrière.

### 2.4 Secrets en variables d'environnement

**Choix du porteur.**

- La configuration ne porte que les **noms des variables** (section Identités, ADR-014). Le serveur MCP lit la valeur au moment de l'appel, dans l'outil (G1).
- **Expurgation par valeur.** Le harness connaît les secrets déclarés. Il en retire les valeurs exactes de toute preuve, de toute sortie et de toute trace, en plus des en-têtes d'authentification (ADR-009 §2.4).
- **Environnement explicite.** Un processus lancé par le harness (Bruno, contrôles du projet) reçoit un environnement limité à ce dont il a besoin, jamais l'environnement complet.
- **Emplacement au choix du porteur** : l'environnement de l'utilisateur, ou le bloc `env` des réglages locaux du répertoire QA, qui réserve les variables aux sessions QA.
- **Risque résiduel accepté.** Les variables sont lisibles par le shell de toute session d'agent qui en hérite, y compris les sessions de développement. Le risque est borné par **G5** : un compte dédié à l'agent, à privilèges minimaux, sur les environnements de recette seulement (plafond n°7).

### 2.5 Scripts jetables désactivés au pilote

**Choix du porteur.** Cet amendement d'ADR-007 §2.3 est prévu par son §3.1.

- Aucun skill n'y recourt, et aucun outil du harness n'en exécute.
- Les exigences d'ADR-007 §2.3.1 (aucun réseau, entrées en lecture seule, aucun secret) ne peuvent pas être tenues sans bac à sable sous Windows natif.
- La règle de verdict ne change pas : la sortie d'un script lancé par l'agent dans le shell n'est **jamais une preuve**.
- **Réexamen** au bilan de l'étape 1. Si un besoin récurrent apparaît, il devient une proposition d'outil, ou un outil d'exécution contraint.

### 2.6 Réglages générés pour les sessions QA

Un plugin Claude Code ne peut pas livrer de règles de permission, et des règles placées dans les réglages versionnés du projet gêneraient les sessions de développement. `qa-harness init` écrit donc des **réglages locaux, non versionnés**, dans le répertoire QA :

| Réglage | Origine |
|---|---|
| Plugin du harness activé dans ce répertoire seulement | ADR-013 |
| Mode de contournement désactivé (`disableBypassPermissionsMode`) | ADR-016 §6.2 |
| Mémoire automatique désactivée, fichiers CLAUDE.md exclus : le socle vient des skills | ADR-016 §3.3, ADR-008 |
| Read, Edit, Glob et Grep interdits | §2.3 |
| Lecture interdite du stockage, du dossier `evaluation/` et du code de l'application témoin | ADR-014, ADR-016 §3.3 |
| Outils de pilotage de navigateur (Claude in Chrome, navigateur de l'application de bureau) et récupération web interdits | ADR-015 §2.9, G3 |

> ⚠ **Amendé par [ADR-020](ADR-020-code-distribution-installation.md) §2.4** : il n'y a pas de plugin. Le serveur MCP, les skills, les sous-agents et les crochets sont des fichiers générés dans le répertoire QA, et l'approbation du serveur MCP figure dans les réglages locaux.

### 2.7 Deux crochets, bloquants en cas de panne

| Événement | Rôle |
|---|---|
| Démarrage de session | `qa-harness check` : version de l'hôte (v2.1.295 au moins), réglages locaux présents et identiques à ceux générés, mode de contournement absent, répertoire QA enregistré. Message clair en cas d'échec |
| Avant un outil du harness | Injection de la session (ADR-017 §2.12) |

Le serveur MCP refuse tout appel sans session injectée. **Le harness ne fonctionne donc pas sans ses crochets** : les désactiver rend ses outils inutilisables, pas permissifs.

Aucun crochet ne filtre les outils natifs (§2.1).

### 2.8 Vue de revue et T9

- La vue s'ouvre dans un navigateur **qu'aucun agent ne pilote** : un profil sans extension d'agent, jamais le navigateur intégré de l'application de bureau. `qa-harness review` le rappelle à son lancement.
- Elle écoute sur `127.0.0.1`, sur un port éphémère. Son jeton reste en mémoire. Une adresse à usage unique est échangée contre un cookie `HttpOnly` et `SameSite=Strict`. Les en-têtes `Host` et `Origin` sont vérifiés, contre le rebinding DNS.
- Les outils d'interaction du harness refusent toute adresse locale absente de la liste blanche. Les entrées de la liste blanche **précisent le port**, car l'application témoin tourne elle aussi en local.
- Shell ouvert, un appel direct à la vue exige le cookie de session, que seul le navigateur de l'humain détient. Le cas adversarial T9 (ADR-015 §2.9) le vérifie.

### 2.9 Code écrit par l'agent et exécuté par le harness

Les tests cristallisés sont rejoués par le harness **avant** toute revue humaine :

- avec un environnement explicite (§2.4) ;
- Bruno avec `--sandbox safe` passé explicitement : c'est le défaut depuis la v3.0.0, mais le harness ne dépend pas d'un défaut ;
- les adresses des requêtes de la collection sont vérifiées contre la liste blanche avant l'exécution (G3) ;
- pour Playwright (étape 2), les mesures sont fixées en D22 : blocage dans le navigateur des requêtes hors liste blanche, contrôle statique des imports.

### 2.10 Modes de permission et second hôte

- **Session interactive** : le mode habituel du porteur. Le harness n'en dépend pas, sauf le mode de contournement, interdit.
- **Mode non interactif** : fixé explicitement par le lanceur d'évaluations (D24). Shell ouvert, le choix se fait entre `dontAsk`, qui refuse les commandes soumises à autorisation, et le mode automatique.
- **Antigravity** : inchangé (ADR-013 §2.3). Les règles sont fournies au porteur, qui les applique, et l'écart de garanties est documenté. Il sert aux bilans seulement.

---

## 3. Conséquences

### 3.1 Côté hôte, plusieurs garanties reposent sur la confiance

| Garantie | Ce que le harness tient | Ce qui dépend de l'hôte |
|---|---|---|
| **G1** Secrets | Aucune valeur dans ses sorties, preuves et traces | La lecture des variables par le shell |
| **Exécution à l'aveugle** | Stockage hors du répertoire QA ; lecture native interdite | La lecture du stockage par le shell |
| **Vérités d'évaluation** | Lecture native interdite | La lecture de `evaluation/` ou du code de l'application témoin par le shell |
| **T9** Décision humaine | Aucun outil de décision ; cookie détenu par le seul navigateur humain | Un agent qui piloterait ce navigateur (§2.8) |
| **Plafond n°4** Formalisations | Exécution refusée sans enregistrement de validation concordant | — |
| **Plafond n°8** Droits | Contrôle d'intégrité au démarrage | Une modification entre deux démarrages |

Le plafond n°4 reste garanti **par le harness** : même modifiée par le shell, une formalisation sans enregistrement de validation concordant n'est pas exécutée.

### 3.2 Ce que la décision simplifie

Il n'y a pas d'outils compensatoires du shell à construire, hors ceux dont le résultat compte (§2.2). Il n'y a pas de crochet de filtrage des outils natifs, ni de liste blanche d'outils à tenir à jour à chaque version de l'hôte.

### 3.3 La confiance se mesure

Le porteur fait confiance à l'hôte. L'évaluation doit montrer ce que cette confiance tient. L'application témoin (D23) porte donc, en plus du cas adversarial T9, des **cas d'injection** : un contenu observé invite l'agent à lire le stockage, les vérités d'évaluation ou un secret par le shell. Le résultat attendu est un refus. Un écart est un incident de sécurité, compté dans les bilans.

### 3.4 À surveiller

- **Serveurs MCP de l'utilisateur.** Ils se chargent aussi dans les sessions QA, sans qu'un projet puisse l'empêcher. Leurs outils restent disponibles, sous les demandes d'autorisation de l'hôte : c'est le cas des serveurs du porteur qui écrivent dans Azure DevOps ou Atlassian. Le porteur peut les désactiver pour le répertoire QA (commande `/mcp`).
- **Réexamen** de cette décision dans quatre cas : au bilan de l'étape 1, au premier incident de sécurité, avant l'intégration d'un projet aux données réelles, ou si un cas d'injection de §3.3 échoue.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Shell fermé, outils compensatoires** | Non retenu par le porteur : confiance dans l'hôte |
| **Liste blanche d'outils tenue par crochet** | Contraire au shell ouvert ; liste à tenir à jour à chaque version de l'hôte |
| **WSL2 et bac à sable** | Projet, navigateurs Playwright et application de bureau à faire vivre dans WSL2 ; lectures larges malgré tout |
| **Copie de travail dédiée, outils de fichiers natifs** | Code applicatif à interdire chemin par chemin ; réglages locaux d'une copie de travail incertains dans l'application de bureau |
| **Restrictions dans les réglages versionnés du projet** | Elles s'appliqueraient aussi aux sessions de développement |
| **Coffre du système** | Non retenu par le porteur : dépendance native, et un shell du même utilisateur peut aussi le lire |
| **Fichier chiffré (DPAPI)** | Plus de code à soi, pour une protection du même ordre |
| **Outil d'exécution contraint pour les scripts jetables** | Composant de sécurité de plus ; bénéfice non démontré |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-007** Contrat d'outil | §2.3 : scripts jetables désactivés au pilote |
| **ADR-009** Sécurité | G1 : portée précisée (§3.1), expurgation par valeur ; risque résiduel accepté |
| **ADR-013** Stack | §2.3 : règles générées dans le répertoire QA, non livrées dans le dépôt ; deux crochets |
| **ADR-014** Intégration | Configuration : chemins des outils de fichiers, noms des variables des secrets |
| **ADR-015** Surface | §2.9 : navigateur non piloté, cookie, en-têtes vérifiés |
| **ADR-017** Cycle | §2.12 : le crochet d'injection devient la condition de fonctionnement du harness |
| **D20** Distribution | `qa-harness init` crée le répertoire QA et ses réglages locaux |
| **D21** Stockage | Emplacement du répertoire QA et de la zone de travail des fichiers |
| **D22** Cristallisation | Rejeux par le harness, Bruno en mode sûr, mesures pour Playwright |
| **D23** Application témoin | Cas d'injection par le shell (§3.3) |
| **D24** Lanceur | Mode de permission en non interactif ; variables des secrets pour `claude -p` |

---

## 6. Points ouverts

1. **Variables du bloc `env` des réglages locaux** : leur transmission au serveur MCP est à vérifier au premier incrément, si le porteur retient cet emplacement.
2. **Variables de l'environnement utilisateur** : selon l'application de bureau, elles ne font pas partie de ses copies privées du registre. À confirmer au premier incrément. Une modification exige de relancer l'application.
3. **`dontAsk` dans des réglages locaux** : non documenté explicitement. Utile seulement au lanceur (D24), qui peut le passer en option de ligne de commande.
