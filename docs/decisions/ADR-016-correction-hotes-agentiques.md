# ADR-016 · D16 : Correction de vision, un harness branché sur les hôtes agentiques

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Corrige** | ADR-001, ADR-003, ADR-004, ADR-005, ADR-006, ADR-007, ADR-008, ADR-009, ADR-010, ADR-014 |

---

## 1. Contexte : une erreur d'interprétation

En D1, le porteur a décrit le harness comme « une dépendance à un projet permettant d'orchestrer des LLM ». Cette phrase a été interprétée comme un harness **doté de sa propre boucle d'agent**, appelant directement les modèles d'un fournisseur.

Cette lecture a conduit, dans les ADR suivants, à parler de « fournisseur de LLM », de « modèle principal » et de « second fournisseur », et à placer l'orchestration dans le noyau.

**Cette lecture était fausse.** Le porteur l'a corrigée lors de D15 : le QA Harness **se branche sur des outils agentiques existants**, comme Claude Code, Codex ou Antigravity.

---

## 2. Décision : la vision corrigée

### 2.1 Définition

> Le **QA Harness** est une **dépendance agnostique du produit et de l'hôte**. Il se branche sur des **hôtes agentiques** (Claude Code, Codex, Antigravity…) pour leur permettre de réaliser des tests fonctionnels et de produire de l'automatisation de test, de manière outillée, bornée, traçable et évaluée.
>
> **Le harness n'a pas de boucle d'agent propre et n'appelle aucun modèle.** Le raisonnement et l'orchestration appartiennent à l'hôte ; le harness apporte la discipline QA.

### 2.2 Partage des responsabilités

| L'hôte agentique fournit | Le QA Harness fournit |
|---|---|
| Le modèle et son fournisseur | Les **outils QA** (primitives, recettes), exposés par un protocole d'outils standard |
| La boucle d'agent, la planification, les sous-agents | Les **skills et agents QA**, traduits dans le format de chaque hôte |
| La fenêtre de contexte et sa compaction | Le **moteur de vérification et de verdict**, déterministe (ADR-004) |
| L'interface utilisateur : terminal, éditeur, application | La **politique d'autonomie** sur ses outils, et la **configuration de l'hôte** qui la prolonge |
| Les outils natifs : shell, fichiers, navigateur, web | Les **preuves, traces, formalisations**, la mémoire QA, le registre des flux |
| Les mécanismes de permission et d'approbation | Le **cadre d'évaluation** et l'application témoin |

### 2.3 Hôtes cibles

Claude Code, Codex, Antigravity, et tout hôte compatible avec le protocole d'outils retenu. Le pilote se déroule sur **un hôte principal**, **Claude Code**. Un **second hôte**, **Antigravity**, sert aux bilans : il remplace le « second fournisseur » d'ADR-010 §2.4 (voir §5 ci-dessous).

> **Terminologie.** Depuis cette correction, « hôte » désigne l'**hôte agentique**. La liste blanche réseau de G3 (ADR-009) parle de **domaines** autorisés.

### 2.4 Packs d'hôte : un nouveau type de pack

Un **pack d'hôte** traduit ce que fournit le harness dans les formats propres à un hôte :

- l'enregistrement des outils ;
- les skills et agents, sous forme d'instructions, de skills ou de sous-agents ;
- les règles de permission ;
- les crochets d'interception, là où l'hôte en propose.

Le noyau ne connaît aucun hôte, comme il ne connaît aucun outil de gestion de tests (ADR-006 §3.5).

```
┌──────────────────────────────────────────────────┐
│ Hôtes agentiques : Claude Code · Codex ·         │
│ Antigravity… (modèle, boucle, interface)         │
├──────────────────────────────────────────────────┤
│ Packs d'hôte : traduction dans le format de      │
│ chaque hôte (outils, skills, agents, permissions)│
├──────────────────────────────────────────────────┤
│ Projet consommateur (ADR-014)                    │
├──────────────────────────────────────────────────┤
│ Packs partagés : interaction · automatisation ·  │
│ écosystème                                       │
├──────────────────────────────────────────────────┤
│ Noyau QA Harness : serveur d'outils · politique ·│
│ vérification et verdict · preuves et traces ·    │
│ formalisations · mémoire QA · évaluation         │
└──────────────────────────────────────────────────┘
```

### 2.5 La trajectoire relue

| Étape | Avant | Après correction |
|---|---|---|
| **A · Copilote** | Le testeur sollicite le harness | Le testeur travaille dans une **session interactive de l'hôte**, où le harness est branché |
| **B · Agent sur événement** | Le harness tourne en CI | L'**hôte tourne en mode non interactif** en CI, avec le harness branché |

---

## 3. Conséquences

### 3.1 Ce qui reste vrai

L'essentiel des décisions tient. Elles portent sur la discipline QA, pas sur la boucle d'agent :

- l'ambition de productivité et la mesure (D2) ;
- le pilote et ses critères (D3) ;
- « le LLM formalise, le harness vérifie sur preuve » (D4) : le LLM est celui de l'hôte, et le moteur de verdict reste dans le harness ;
- la matrice d'autonomie et le noyau dur (D5) ;
- l'intégration à Azure DevOps (D6) ;
- le dossier du projet (D14) ;
- le cas fait foi et l'exécution à l'aveugle (D8) ;
- les garanties G1 à G5 (D9), dont la portée est précisée ci-dessous.

### 3.2 Corrections, ADR par ADR

| ADR | Ce qui change |
|---|---|
| **ADR-001** | Définition corrigée (§2.1). « Agnostique du fournisseur de LLM » devient **agnostique de l'hôte** : le modèle se choisit dans l'hôte. L'orchestration sort du noyau. Ajout des packs d'hôte |
| **ADR-003** | Le pilote se déroule sur un hôte principal, et un second hôte sert aux bilans |
| **ADR-004** | Inchangé sur le fond, et renforcé : comme le verdict est calculé par le harness, celui-ci peut le **retenir** jusqu'à la validation humaine (ADR-015) |
| **ADR-005** | La politique s'applique **aux outils du harness**. Les outils natifs de l'hôte sont bornés par la **configuration de l'hôte**, livrée par le pack d'hôte. Le plafond n°8 s'étend aux **fichiers de configuration de l'hôte** |
| **ADR-006** | Le mode CI (B) correspond à l'hôte en mode non interactif |
| **ADR-007** | Les primitives et recettes deviennent des outils exposés par protocole ; les skills et agents sont traduits dans les formats de l'hôte ; les packs incluent les packs d'hôte. La **découverte dynamique** est assurée par l'hôte, sur le catalogue déjà filtré que le harness expose. Les **scripts jetables** passent par les outils d'exécution de l'hôte : leur isolement dépend de l'hôte et de sa configuration |
| **ADR-008** | Le contexte appartient à l'hôte. Le harness maîtrise le socle (via les skills), les sorties de ses outils et sa mémoire. Le **manifeste** se limite au côté harness, complété des versions de l'hôte et du modèle |
| **ADR-009** | Le fournisseur de modèle est **celui de l'hôte** ; le registre des flux inclut le flux hôte → fournisseur. G1 et G3 sont garantis sur les outils du harness, et prolongés par la configuration de l'hôte pour ses outils natifs |
| **ADR-010** | Un **second hôte** remplace le second fournisseur. Les évaluations s'exécutent via le mode non interactif des hôtes. Les versions de l'hôte et du modèle sont consignées |
| **ADR-014** | La section « Modèles » de la configuration devient « **Hôtes** ». Les fichiers propres à chaque hôte sont produits par le pack d'hôte, là où l'hôte les attend |
| **D11** *(tranchée : ADR-011)* | Le coût est la consommation de l'hôte, mesurée à partir de ce que l'hôte rapporte |
| **D13** *(tranchée : ADR-013, MCP)* | Le protocole d'outils doit être **commun aux hôtes cibles** |

### 3.3 Nouveaux risques

| Risque | Mécanisme | Parade |
|---|---|---|
| **Outils natifs hors politique** | L'agent contourne les outils du harness : il agit sur l'application par le shell, ou lit un secret dans un fichier | Le pack d'hôte livre une **configuration restrictive** (permissions, interdictions, crochets). G2 vaut pleinement pour les outils du harness, et pour les outils natifs **autant que l'hôte le permet** ; l'écart est documenté par hôte |
| **Altération de la configuration de l'hôte** | L'agent élargit ses propres permissions en modifiant les fichiers de l'hôte | Ces fichiers sont **interdits en écriture à l'agent** (plafond n°8 étendu) ; contrôle d'intégrité au démarrage |
| **Accès aux verdicts passés** | L'agent lit les traces avec les outils de fichiers de l'hôte, ce qui casse l'exécution à l'aveugle | Traces stockées **hors de la zone accessible** à l'agent **et** interdites par la configuration de l'hôte ; emplacement vérifié au démarrage (ADR-014) |
| **Accès aux vérités d'évaluation** | L'agent lit le dossier `evaluation/` du projet (cas pièges, verdicts de référence) ou le catalogue des défauts actifs de l'application témoin | Lecture interdite à l'agent par la configuration de l'hôte ; outil « anomalies ouvertes » réservé au porteur (ADR-006 §3.1) |
| **Contexte complet opaque** | Le prompt système de l'hôte, ses autres outils et la conversation échappent au harness : le rejeu n'est que partiel | Manifeste côté harness, versions de l'hôte et du modèle, formalisations figées |
| **Capacités hétérogènes** | Sous-agents, crochets, demandes de saisie à l'utilisateur, vision : tous les hôtes n'offrent pas tout | Le profil de capacités d'un skill s'étend à l'hôte ; **matrice de compatibilité par hôte** ; dégradations documentées |
| **Hôtes qui évoluent vite** | Les formats changent d'une version à l'autre | Packs d'hôte versionnés, isolés du noyau ; suite d'évaluation par hôte |
| **Mémoire native de l'hôte** | Elle échappe aux règles d'ADR-008 et peut retenir un verdict passé | Le pack d'hôte la **désactive** et interdit l'écriture de ses fichiers quand l'hôte le permet ; sinon, l'écart est documenté (§6.1) |

### 3.4 Ce que la correction simplifie

Le harness n'a plus à construire de boucle d'agent, d'abstraction des fournisseurs, d'interface conversationnelle, de mécanisme de découverte ni de compaction : les hôtes les fournissent. **L'alerte de charge d'ADR-007 §3.1 s'allège nettement.** L'effort se concentre sur ce qui fait la valeur propre du harness :

- les outils QA ;
- le moteur de verdict ;
- la politique ;
- les preuves ;
- les packs ;
- l'évaluation.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Boucle d'agent propre au harness, qui appelle les modèles** | Interprétation initiale, erronée |
| **Un seul hôte** | Contraire à la cible Claude Code, Codex, Antigravity ; l'agnosticisme vis-à-vis de l'hôte est le pendant de l'agnosticisme vis-à-vis du produit |

---

## 5. Points confirmés le 17/12/2026

| Point | Décision |
|---|---|
| **Hôte principal du pilote** | **Claude Code** : c'est sur lui que le premier pack d'hôte est construit |
| **Second hôte pour les bilans** | **Antigravity** |
| **Appel direct à un modèle** | **Jamais**, y compris pour les évaluations, qui passent par les hôtes. Le harness ne gère donc aucune clé d'API de modèle, et les évaluations mesurent l'ensemble réellement vécu par les testeurs : hôte, modèle et harness |

**Conséquences :**

- **Deux packs d'hôte au pilote.** Le pack Claude Code est complet. Le pack Antigravity doit au minimum permettre de passer la suite de bilan. La charge du pilote augmente d'autant ; le réexamen au bilan de l'étape 1 en tient compte.
- **Indépendance vis-à-vis du modèle.** Pour que le bilan teste aussi cette indépendance, la suite tourne sur Antigravity avec un **modèle d'une autre famille** que celui de l'hôte principal.
- ~~**À vérifier.** Antigravity sait-il exécuter la suite sans interaction ? Les capacités d'extension d'Antigravity sont aussi à vérifier.~~ **Vérifié** : voir §6.

---

## 6. Capacités vérifiées des hôtes (17/12/2026)

Vérification faite sur la documentation officielle (code.claude.com, antigravity.google/docs) et sur les conditions d'utilisation, à la date indiquée. **Ces capacités évoluent vite : à revérifier à chaque changement de version d'un hôte.**

### 6.1 Matrice de compatibilité

| Capacité | Claude Code | Antigravity |
|---|---|---|
| **Serveurs MCP** | ✔ local (stdio) et distant | ✔ local (stdio) et distant (HTTP en flux seulement). Outils chargés **à la demande** par défaut |
| **Budget d'extension** | Non documenté | ⚠ **20 000 jetons partagés** entre skills, workflows et outils MCP |
| **Mode non interactif** | ✔ `claude -p`, sortie JSON ; MCP et sous-agents actifs ; skills invoqués par `/nom` en tête de consigne | ✔ `agy -p`, sortie JSON ; une connexion interactive préalable est requise |
| **Code de sortie fiable** | ✔ non nul en cas d'échec | ⚠ une action bloquée est refusée silencieusement et le code de sortie reste **0** : il faut lire la sortie d'erreur |
| **Skills** | ✔ `SKILL.md` | ✔ `SKILL.md`, même principe |
| **Paquet d'extension** | ✔ plugin : skills, agents, crochets, serveurs MCP | ✔ plugin : règles, skills, crochets, serveurs MCP |
| **Règles de permission** | ✔ interdire, demander, autoriser, par commande, domaine, chemin ou outil MCP ; une interdiction l'emporte à tous les niveaux ; **livrables dans le dépôt** | ✔ interdire, demander, autoriser, même granularité ; ⚠ **aucun fichier de permissions dans le dépôt documenté** : réglage par l'utilisateur |
| **Crochets bloquants** | ✔ avant chaque outil, y compris shell et MCP ; peuvent être configurés pour **bloquer en cas de panne** | ✔ avant chaque outil ; ⚠ un crochet en erreur est **ignoré** (il laisse passer), sauf crochet imposé par une politique d'entreprise |
| **Bac à sable d'exécution** | ✔ bac à sable pour le shell, avec liste de domaines réseau (détails à vérifier) | ✔ bac à sable du terminal, avec liste réseau (détails à vérifier) |
| **Protection de sa configuration** | ✔ écritures sur `.claude`, `.git`, `.mcp.json` soumises à confirmation ou refusées, sauf en mode de contournement des permissions | Non documenté |
| **Mémoire native** | CLAUDE.md et mémoire automatique | Aucune mémoire de conversation ; `/learn` écrit des règles ou skills après approbation |
| **Modèles** | Claude | Gemini, et Claude sur certains abonnements |
| **Consommation lisible** | Coût par run **estimé** (pas une facture) et jetons ; **quota restant non lisible** ; l'atteinte d'une limite est signalée pendant une attente de nouvelle tentative | ✔ `agy usage --json` : quota restant et date de renouvellement par groupe de modèles |
| **Usage automatisé sous abonnement** | Jeton longue durée documenté pour les scripts et la CI ; les limites d'usage supposent un **usage individuel ordinaire** ; les produits destinés à des tiers doivent utiliser une clé d'API | ✔ **explicitement autorisé** : le CLI non modifié en mode non interactif, y compris comme outil ou sous-agent d'un autre harness |

### 6.2 Conséquences

- **Claude Code reste l'hôte de référence pour les garanties.** Permissions livrées dans le dépôt, crochets qui bloquent en cas de panne, configuration protégée : G2 y est tenu pour les outils natifs autant que l'hôte le permet.
- **Antigravity offre des garanties plus faibles, et l'écart est documenté.** Les permissions ne sont pas livrables dans le dépôt, et ses crochets laissent passer quand ils sont en erreur. Au bilan, le porteur applique lui-même les règles de permission fournies par le pack. Le contrôle d'intégrité au démarrage vérifie ce qui peut l'être.
- **Mode de contournement interdit.** Le pack d'hôte proscrit le mode de contournement des permissions de Claude Code et l'option équivalente d'Antigravity. Le harness refuse de démarrer s'il détecte l'un ou l'autre.
- **Budget de 20 000 jetons d'Antigravity.** Le catalogue exposé à Antigravity doit être **sobre** : descriptions courtes, outils chargés à la demande, skills réduits au nécessaire.
- **Évaluations sur Antigravity.** Le lanceur ne se fie pas au code de sortie et analyse la sortie d'erreur. Un blocage signalé lors d'un lancement depuis un sous-processus (source secondaire) est à tester dès le premier bilan.
- **Évolution annoncée de Claude Code.** Un mode « dépouillé » (`--bare`) doit devenir le mode par défaut de `claude -p`. Il ignore la connexion par abonnement, les crochets et les serveurs MCP déclarés dans le projet. Le lanceur d'évaluations doit donc **fixer explicitement** son mode d'exécution, et cette évolution est à surveiller : elle pourrait rendre les évaluations sous abonnement impossibles sur Claude Code.
