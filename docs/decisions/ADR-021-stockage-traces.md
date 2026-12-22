# ADR-021 · D21 : Stockage et traces

| | |
|---|---|
| **Statut** | Acceptée (choix par défaut, acceptés en bloc) |
| **Date** | 21/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §4.4 · [ADR-008](ADR-008-strategie-contexte.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) §3.3 · [ADR-013](ADR-013-stack-technique.md) · [ADR-017](ADR-017-modele-domaine-cycle-run.md) · [ADR-019](ADR-019-profil-securite-hote.md) · [ADR-020](ADR-020-code-distribution-installation.md) |
| **Précise** | ADR-014 §2.2 (section Traces : emplacement par défaut) |

---

## 1. Contexte

Ce qui est déjà fixé :

- **fichiers et SQLite, hors du dépôt**, hors de portée de l'agent, emplacement vérifié au démarrage (ADR-013, ADR-014, ADR-016) ;
- **preuves brutes conservées 90 jours**, empreintes SHA-256 (ADR-009 §3.3) ;
- **manifeste** côté harness, avec les versions de l'hôte et du modèle (ADR-008) ;
- **tout l'état d'un run dans le stockage** : sessions, runs, tentatives, résultats, verrous (ADR-017) ;
- l'emplacement du **répertoire QA** et de la **zone de travail** des outils de fichiers, renvoyé ici par ADR-019 et ADR-020.

Deux faits pèsent sur ces choix :

- sous Windows, les processus lancés par l'application de bureau Claude voient une **copie privée** de `%APPDATA%` et de `%LOCALAPPDATA%` (cadrage, R1) ;
- `node:sqlite` est intégré à Node, sans module natif. Il est utilisable sans option depuis Node 22.13, et en version candidate depuis Node 25.7 ; sur Node 24, le minimum retenu (ADR-020), il reste expérimental.

---

## 2. Décision

### 2.1 Une racine par projet, hors des dossiers de l'application

```
%USERPROFILE%\.qa-harness\<projet>\
├─ data\
│  ├─ harness.db        SQLite, en mode WAL
│  ├─ evidence\         preuves, adressées par leur empreinte
│  ├─ workspaces\       zones de travail des outils de fichiers (ADR-019 §2.3)
│  ├─ checkouts\        copies temporaires pour les contrôles et les rejeux (ADR-022)
│  └─ reports\          rapports de Bruno et des évaluations
└─ session\             répertoire QA (ADR-019 §2.3), créé par qa-harness init
```

- **Jamais** dans `%APPDATA%` ni dans `%LOCALAPPDATA%`. La vue de revue et le lanceur, lancés hors de l'application de bureau, voient ainsi les mêmes fichiers que le serveur MCP.
- Le nom `<projet>` vient de la configuration. L'emplacement se règle dans la section Traces (ADR-014).
- **Contrôle au démarrage** : `data\` est hors du projet et hors de `session\`, et couvert par les règles de lecture interdite (ADR-019 §2.6). Le répertoire `session\` est enregistré dans la base par `init`.

### 2.2 `node:sqlite`, derrière une interface

- Le stockage passe par une **interface du noyau**. `node:sqlite` en est la première implémentation : intégrée à Node, sans module natif, cohérente avec une installation sans compilation (ADR-020).
- Si elle se révèle instable, `better-sqlite3` la remplace sans toucher au reste.
- **Mode WAL** : le serveur MCP, la vue et le lanceur ouvrent la même base ; les écritures sont sérialisées.

### 2.3 Schéma et migrations

- **Migrations numérotées**, appliquées dans une transaction par le premier processus qui ouvre la base.
- Une base plus récente que le code est **refusée**, avec un message qui dit quoi faire.
- Tables principales, alignées sur ADR-017 §2.1 : sessions, runs, tentatives, étapes, vérifications, preuves, verdicts, décisions de politique, approbations, validations, désaccords, alertes, mémoire, verrous, passages d'évaluation, et la table des événements (§2.4).

### 2.4 Traces : un journal d'événements

Une table d'événements **en ajout seul** : horodatage, session, run, type, contenu JSON. Elle enregistre :

- les appels d'outils (nom, décision de politique, durée) ;
- les preuves capturées et les vérifications évaluées ;
- les verdicts calculés, retenus, validés ;
- les décisions humaines, avec leur canal (ADR-015) ;
- les lectures et écritures des outils de fichiers (ADR-019 §2.3) ;
- les alertes et la consommation des budgets.

Aucune valeur de secret n'y entre (expurgation par valeur, ADR-019 §2.4).

### 2.5 Preuves adressées par leur empreinte

- Chaque preuve est un fichier nommé par l'empreinte SHA-256 de son contenu (`evidence\ab\abcdef…`). Ses métadonnées sont dans la base : type, run, étape, expurgation appliquée, cible mise en évidence.
- L'intégrité se revérifie à tout moment, et un contenu identique n'est stocké qu'une fois.

### 2.6 Manifeste d'un run

Pour chaque run (ADR-008) :

- version du harness ;
- hôte, version de l'hôte, et modèle, ou « modèle non déterminé » (ADR-017 §2.12) ;
- empreintes de la configuration, de la formalisation, des skills et des fichiers d'hôte générés (ADR-020) ;
- fichiers du projet lus par l'agent ;
- réductions de sortie signalées.

### 2.7 Conservation et nettoyage

- Les preuves sont purgées après **90 jours** par défaut, au démarrage du serveur ou de la vue, sans service dédié.
- Elles sont gardées tant qu'elles se rattachent à un verdict contesté ou à un faux vert (ADR-009 §3.3).
- Verdicts, décisions, métriques et identifiants de formalisation restent avec l'historique.
- Les zones de travail et les copies temporaires sont supprimées en fin de tâche, ou au démarrage suivant.

### 2.8 Un seul run actif par environnement

Le verrou d'ADR-017 §2.10 est une ligne de la base, entretenue par un signal de vie. Un verrou abandonné est libéré.

---

## 3. Conséquences

### 3.1 Tout un projet sous une seule racine

Purger, sauvegarder ou inspecter le stockage d'un projet revient à traiter un seul dossier.

### 3.2 Le stockage n'est pas protégé contre un shell

Le shell reste ouvert (ADR-019 §2.1) : l'agent pourrait lire ou écrire la base. C'est le risque accepté d'ADR-019. Un enregistrement de validation est de toute façon confronté au fichier de formalisation que la vue a écrit sur une branche (ADR-015) : le falsifier demande d'altérer les deux. Les cas d'injection de l'application témoin (ADR-023) comprennent une tentative d'écriture dans le stockage.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **`%APPDATA%` ou `%LOCALAPPDATA%`** | Copies privées pour les processus de l'application de bureau |
| **Stockage dans le répertoire QA** | L'hôte y laisse lire librement |
| **`better-sqlite3` par défaut** | Module natif, dépendant de binaires précompilés |
| **Fichiers seuls** | Les requêtes de la vue deviendraient laborieuses (ADR-013) |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-014** Intégration | Section Traces : emplacement par défaut `%USERPROFILE%\.qa-harness\<projet>\` |
| **ADR-017** Cycle | Tables des sessions, runs, tentatives et verrous |
| **ADR-019** Sécurité | Répertoire QA : `session\` sous la racine du projet ; zones de travail dans `data\workspaces\` |
| **ADR-020** Distribution | `init` crée `session\` et l'enregistre |
| **D24** Lanceur | Rapports dans `data\reports\` |

---

## 6. Points ouverts

1. **Avertissement expérimental de `node:sqlite` sur Node 24** : à traiter au premier incrément, sans masquer les autres avertissements.
2. **Mode WAL et accès simultanés de plusieurs processus sous Windows** : à éprouver au premier incrément.
