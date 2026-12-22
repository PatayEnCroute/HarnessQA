# ADR-020 · D20 : Code, distribution et installation

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 21/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §5 · [ADR-012](ADR-012-organisation-contribution-support.md) · [ADR-013](ADR-013-stack-technique.md) · [ADR-014](ADR-014-contrat-integration-projet.md) · [ADR-018](ADR-018-formalisation-langage-verification.md) · [ADR-019](ADR-019-profil-securite-hote.md) |
| **Amende** | ADR-013 §2.2 (organisation du code, distribution) et §2.3 (pas de plugin : fichiers d'hôte générés) · ADR-019 §2.6, §2.7 (fichiers générés au lieu du plugin) |
| **Précise** | ADR-014 §2.1 (contenu du dossier du harness, noms en anglais) et §2.2 (version du harness portée par le `package.json`) |

---

## 1. Contexte

ADR-013 avait fixé par défaut un dépôt découpé en paquets, un paquet npm récupéré par étiquette Git et un plugin Claude Code. Le cadrage (§5) a relevé deux difficultés : npm ne sait pas installer un sous-dossier d'un dépôt Git, et un paquet TypeScript installé depuis Git se compile à l'installation. D19 a ensuite placé les sessions QA dans un répertoire dédié, hors du projet.

**Faits vérifiés le 21/12/2026** sur la documentation de npm, de Node.js et de Claude Code :

| Sujet | Constat |
|---|---|
| Installation depuis Git | npm installe les dépendances de développement et lance le script `prepare` : TypeScript et Angular sur chaque poste. Aucune option pour un sous-dossier |
| Installation depuis une archive | `npm install <adresse d'archive>` est pris en charge, et l'adresse peut figurer dans les dépendances d'un `package.json`. Le dépôt GitHub du harness est **public** : ses archives se téléchargent sans jeton |
| Node.js | Node 26 est en LTS active, Node 24 en LTS de maintenance jusqu'au 30/04/2028 ; le poste du porteur a Node 24. L'exécution directe du TypeScript simple est stable depuis Node 24.12, **sauf dans `node_modules`** |
| Configuration de Claude Code sans plugin | Serveur MCP par `.mcp.json`, skills dans `.claude/skills/`, sous-agents dans `.claude/agents/`, crochets dans `.claude/settings.local.json`. En `claude -p`, les crochets des réglages s'exécutent et les serveurs de `.mcp.json` se connectent sans approbation. En interactif, un serveur de `.mcp.json` s'approuve une fois |
| Plugins | Épinglage possible à une étiquette ou un commit. Le catalogue de plugins a une portée utilisateur ; la version du plugin s'ajoute à celle du paquet npm |

---

## 2. Décision

### 2.1 Un seul paquet, rangé en dossiers

**Choix du porteur.** Le code distribué forme **un seul paquet**, `qa-harness`. Le noyau, les packs et les hôtes sont rangés en dossiers. Un outil d'analyse des dépendances vérifie en CI qu'une dépendance ne va **que vers le bas** (ADR-001) :

```
HarnessQA/
├─ src/
│  ├─ core/              contrats, politique, vérification, verdict, traces, stockage, configuration
│  ├─ mcp/               serveur d'outils, machine à états des runs
│  ├─ packs/
│  │  ├─ api/            interaction API
│  │  ├─ bruno/          automatisation
│  │  ├─ files/          gestion de tests par fichiers
│  │  └─ azure-devops/   gestion de tests, lecture
│  ├─ hosts/
│  │  └─ claude-code/    génération des fichiers d'hôte (§2.4)
│  ├─ review/            serveur de la vue
│  ├─ eval/              lanceur d'évaluations
│  └─ cli.ts             point de composition
├─ skills/               SKILL.md, écrits une fois pour tous les hôtes
├─ review-ui/            sources Angular (espace de travail, compilé dans le paquet)
├─ witness/
│  ├─ app/               application témoin (espace de travail, non distribuée)
│  └─ project/           dossier d'intégration de l'application témoin
└─ docs/
```

Seules les sources de la vue et l'application témoin sont des **espaces de travail** séparés, car elles ne sont pas distribuées telles quelles. Les dossiers `web/`, `playwright/` et `antigravity/` arrivent avec l'étape 2 et le bilan.

### 2.2 Une archive par version, construite par la CI

**Choix du porteur.** Une étiquette `vX.Y.Z` déclenche la CI GitHub, qui :

1. compile le TypeScript et la vue Angular ;
2. passe les tests et la vérification des dépendances ;
3. produit l'archive npm `qa-harness-X.Y.Z.tgz` ;
4. la joint à la version GitHub de l'étiquette.

L'archive contient le code compilé, la vue, les schémas JSON et les skills. Elle s'installe **sans compilation** sur le poste.

### 2.3 Installation dans le dossier du harness du projet

**Choix du porteur.** Le harness s'installe dans le **dossier du harness du projet** (ADR-014), avec son propre `package.json` :

```json
{
  "private": true,
  "dependencies": {
    "qa-harness": "https://github.com/<compte>/HarnessQA/releases/download/v0.3.0/qa-harness-0.3.0.tgz"
  }
}
```

- **Épinglage.** L'adresse de l'archive fixe la version exacte, et le fichier de verrouillage est versionné avec le projet (ADR-012, ADR-014). La version du harness n'est **pas répétée** dans la configuration : elle n'a qu'une source.
- **`node_modules` n'est pas versionné.** `qa-harness init` place un `.gitignore` dans le dossier du harness.
- **Un projet qui n'est pas en Node** n'est pas touché : le `package.json` du harness reste dans son dossier, isolé des dépendances du projet.
- **Premier démarrage**, depuis le dossier du harness du projet :

  ```powershell
  npm install https://github.com/<compte>/HarnessQA/releases/download/v0.3.0/qa-harness-0.3.0.tgz
  npx qa-harness init
  ```

- **Mise à jour** : changer l'adresse sur une branche, relue par un humain (plafond n°8), puis `npm install` et `npx qa-harness init`.
- **Les autres commandes** (`review`, `eval`) se lancent de la même façon, avec `npx qa-harness`, depuis le dossier du harness : c'est toujours la version épinglée par le projet qui s'exécute.

### 2.4 Pas de plugin : fichiers d'hôte générés

**Choix du porteur.** `qa-harness init` crée le répertoire QA (ADR-019 §2.3) et y **génère les fichiers de l'hôte** à partir de la version installée :

| Fichier | Contenu |
|---|---|
| `.mcp.json` | Le serveur MCP, appelé par chemins absolus : `node <dossier du harness>/node_modules/qa-harness/dist/cli.js mcp --project <projet>` |
| `.claude/skills/` | Les skills de la version installée |
| `.claude/agents/` | Les sous-agents à outils limités (périmètre par skill) |
| `.claude/settings.local.json` | Les réglages d'ADR-019 §2.6, l'approbation du serveur MCP, et les deux crochets d'ADR-019 §2.7 |

- **Une seule version.** Skills, sous-agents, crochets et serveur viennent du même paquet. Il n'y a ni catalogue de plugins à épingler, ni concordance de versions à vérifier entre plugin et paquet.
- **Chemins absolus**, écrits par `init` : le répertoire QA est propre au poste et n'est pas versionné. Aucune variable d'environnement n'est nécessaire pour trouver le harness.
- **Intégrité.** Au démarrage de session, `qa-harness check` vérifie que les fichiers générés sont identiques à ceux que produirait la version installée. En cas d'écart, il refuse de démarrer et demande de relancer `init` (plafond n°8).
- **Première session interactive** : l'hôte demande de faire confiance au répertoire et d'approuver le serveur MCP, une fois.
- **Antigravity**, avant le bilan : même principe, avec ses fichiers d'espace de travail (`.agents/`).

### 2.5 Choix par défaut

| Sujet | Choix | Raison |
|---|---|---|
| **Node.js** | Version 24 au minimum ; CI sur Node 24 et 26 | Installé sur le poste ; maintenu jusqu'au 30/04/2028 |
| **Modules** | ECMAScript, compilés par `tsc` | Format natif de Node |
| **Langue** | Code, noms d'outils, clés et noms de dossiers **en anglais** ; textes destinés à l'humain (vue, messages d'erreur, rapports) **en français** | Suite de D18 |
| **Outils du projet** | En TypeScript, chargés directement par Node, sans compilation : ils vivent dans le dépôt du projet, hors de `node_modules` | Exécution directe stable depuis Node 24.12 ; syntaxe effaçable seulement |
| **Projet témoin** | `witness/project/` dépend du harness par un chemin local | Développement du harness sans publier |
| **CI** | Partie déterministe seulement (ADR-013) : compilation, tests, dépendances entre couches, application témoin | Aucun hôte en CI |

**Noms en anglais.** Le dossier du harness du projet devient :

```
<projet>/qa-harness/
├─ package.json, package-lock.json
├─ config.yaml
├─ conventions.md
├─ knowledge/
├─ formalizations/
├─ tools/
└─ evaluation/
```

Les noms provisoires des outils deviennent :

| Avant | Après |
|---|---|
| `cas.lire`, `cas.signaler_ambiguite` | `case.read`, `case.flag_ambiguity` |
| `run.demarrer`, `run.rejouer`, `run.terminer` | `run.start`, `run.replay`, `run.finish` |
| `etape.ouvrir`, `etape.verifier`, `etape.juger` | `step.open`, `step.check`, `step.judge` |
| `bruno.executer`, `playwright.executer` | `bruno.run`, `playwright.run` |
| `projet.controler`, `proposition.branche` | `project.check`, `branch.propose` |

---

## 3. Conséquences

### 3.1 Deux dossiers par projet

| Dossier | Versionné | Contenu |
|---|---|---|
| **Dossier du harness**, dans le dépôt du projet | Oui, sauf `node_modules` | Version épinglée, configuration, conventions, connaissance, formalisations, outils, évaluation |
| **Répertoire QA**, propre au poste | Non | Fichiers d'hôte générés, qui pointent vers le dossier du harness |

Le répertoire QA se régénère à volonté. Ce qui fait foi est versionné dans le projet.

### 3.2 Le pack d'hôte devient un générateur

Un pack d'hôte n'est plus un plugin livré à part : c'est un **générateur** de fichiers d'hôte, testé comme le reste du code (un fichier généré se compare à un fichier attendu). Le principe n°6 du cadrage, « le plugin est mince », devient : **aucun plugin ; les fichiers d'hôte sont générés depuis la version épinglée**.

### 3.3 Publier une version demande une étiquette

Le porteur ne publie rien à la main. Une version invalide, dont la compilation ou les tests échouent, ne produit pas d'archive.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Installation dans le répertoire QA** | Non retenue par le porteur : l'installation reste avec le projet, et son verrouillage est versionné avec lui |
| **Plugin Claude Code** | Une seconde version à faire concorder ; un catalogue de portée utilisateur, délicat avec une version par projet |
| **Compilation à l'installation** | TypeScript et Angular sur chaque poste ; lent et fragile |
| **Code compilé dans les étiquettes** | Historique alourdi par des commits de publication |
| **Espaces de travail assemblés en un paquet** | Une étape d'assemblage de plus, pour des frontières qu'un outil d'analyse vérifie aussi bien |
| **Registre privé (GitHub Packages)** | Jeton d'accès sur chaque poste, inutile pour un dépôt public |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-013** Stack | §2.2 : un paquet ; archive de version construite par la CI. §2.3 : fichiers d'hôte générés, pas de plugin |
| **ADR-014** Intégration | Dossier `qa-harness/` avec `package.json` et verrouillage ; noms en anglais ; version portée par le `package.json` et non par la configuration |
| **ADR-017** Cycle | Noms d'outils en anglais (§2.5) |
| **ADR-019** Sécurité | §2.6 : le plugin activé devient les fichiers générés ; §2.7 : crochets dans les réglages locaux générés |
| **D21** Stockage | Emplacement du répertoire QA ; enregistrement du répertoire QA par `init` |
| **D22** Cristallisation | Version de Bruno utilisée par les rejeux : celle du harness ou celle du projet |
| **D24** Lanceur | `npx qa-harness eval` ; `claude -p` lancé dans le répertoire QA de l'application témoin |
| **D25** Ordre | Le premier incrément inclut la CI de publication et `init` *(précisé par [ADR-025](ADR-025-ordre-construction.md) §2.3 : CI en couche 1, `init` en couche 3)* |

---

## 6. Points ouverts

1. **Sous-agents de projet en `claude -p`** : leur chargement est implicite dans la documentation, sans y être écrit. À vérifier au premier incrément ; à défaut, le lanceur les passe par l'option `--agents`.
2. **Approbation du serveur MCP en interactif** : la documentation ne cite pas les réglages locaux parmi les sources d'approbation. À vérifier ; à défaut, le porteur l'approuve à la première session.
3. **Intégrité d'une archive dans le fichier de verrouillage** : non vérifiée dans la documentation de npm. Le contrôle de démarrage vérifie de toute façon la version qui s'exécute.
4. **Répertoire de travail d'un serveur MCP lancé par `.mcp.json`** : non documenté ; d'où les chemins absolus de §2.4.
