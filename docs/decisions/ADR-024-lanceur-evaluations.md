# ADR-024 · D24 : Lanceur d'évaluations

| | |
|---|---|
| **Statut** | Acceptée (choix par défaut, acceptés en bloc) |
| **Date** | 21/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §6.2 · [ADR-010](ADR-010-strategie-evaluation.md) · [ADR-011](ADR-011-modele-economique.md) §2.4, §2.5 · [ADR-016](ADR-016-correction-hotes-agentiques.md) §6 · [ADR-017](ADR-017-modele-domaine-cycle-run.md) · [ADR-019](ADR-019-profil-securite-hote.md) · [ADR-020](ADR-020-code-distribution-installation.md) · [ADR-021](ADR-021-stockage-traces.md) · [ADR-023](ADR-023-application-temoin.md) |
| **Précise** | ADR-017 §6, point 3 (protocole de mesure de la constance) · ADR-020 §2.4 (outils du harness autorisés dans les réglages générés) |

---

## 1. Contexte

Ce qui est déjà fixé :

- les évaluations passent par les hôtes **en mode non interactif**, jamais par un appel direct à un modèle (ADR-016 §5) ;
- le mode d'exécution est **fixé explicitement**, et le lanceur ne passe jamais `--bare` (ADR-016 §6.2) ;
- le **verdict se lit dans le stockage**, et les versions de l'hôte et du modèle sont consignées (ADR-010) ;
- chaque passage a un **plafond de quota** ; une évaluation incomplète ne vaut jamais réussite (ADR-011 §2.5) ;
- les passages longs sont planifiés par le **planificateur du système** (ADR-013) ;
- la suite rapide et la suite complète sont définies, et le second hôte intervient aux bilans (ADR-010) ;
- la CI ne passe que la partie déterministe.

---

## 2. Décision

### 2.1 Une commande

Depuis le dossier `qa-harness/` du projet témoin (ADR-020) :

```powershell
npx qa-harness eval rapide
```

Options : la suite (`rapide` ou `complete`), l'hôte (`claude-code` par défaut, `antigravity` aux bilans), le nombre de répétitions.

### 2.2 Un passage, cas par cas

Pour chaque combinaison cas × défauts × répétition, **en séquence** (un seul run actif par environnement, ADR-017 §2.10) :

1. écrire le fichier de défauts, redémarrer l'application témoin et réinitialiser ses données (ADR-023 §2.4) ;
2. lancer l'hôte dans le répertoire QA du projet témoin ;
3. lire le **verdict calculé dans le stockage**, jamais le texte de l'hôte ;
4. le comparer à la vérité par construction ;
5. consigner les versions, la consommation et la durée.

### 2.3 Claude Code

```powershell
claude -p "/<skill> <cas>" --output-format stream-json --permission-mode dontAsk
```

- **`dontAsk`** : tout ce qui demanderait une autorisation est refusé, sans attente ni classifieur. Le passage reste reproductible. Les outils du harness sont pré-autorisés par une règle des réglages générés par `init` (précise ADR-020 §2.4). Le harness leur applique de toute façon sa propre politique.
- **Jamais `--bare`**, qui désactive les crochets.
- **Modèle** : lu dans l'événement d'initialisation du flux `stream-json`. **Consommation** : jetons et coût estimé, lus dans l'événement de résultat.
- **Corrélation** : le lanceur place l'identifiant du passage dans `QA_HARNESS_EVAL_RUN`. Le `.mcp.json` généré le transmet au serveur (`${QA_HARNESS_EVAL_RUN:-}`).
- **Identifiants** du compte de l'agent : dans l'environnement du lanceur (ADR-019 §2.4).

### 2.4 Antigravity, aux bilans

- `agy -p` avec sortie JSON, et un modèle d'une autre famille (ADR-016 §5).
- Le code de sortie n'est pas fiable : le lanceur lit la sortie d'erreur (ADR-016 §6.2).
- Les règles de permission sont appliquées par le porteur (ADR-013 §2.3).

### 2.5 Budgets et quota

- Les **budgets par run** (durée, actions, part de quota) sont appliqués par le harness (ADR-011 §2.4).
- Le **plafond de quota d'un passage** se compte en jetons, additionnés depuis `stream-json`. Atteint, il arrête le passage, dont les résultats sont déclarés **incomplets**.
- Un signal de limite de l'hôte donne une **erreur du harness (quota atteint)**. Le run est relancé plus tard (ADR-011 §2.4).
- **En session interactive, le budget en jetons n'est pas mesuré** : le serveur MCP ne voit pas la consommation, et le format de la transcription de l'hôte n'est pas un contrat. Les budgets de durée et d'actions s'y appliquent.

### 2.6 Constance

- La suite complète répète chaque cas **3 fois** (ADR-010 §2.3).
- Les répétitions **rejouent la même formalisation validée** (option A d'ADR-017 §2.6). Cela répond au point ouvert n°3 d'ADR-017, sur l'application témoin comme sur le projet réel : la constance mesure le rejeu d'un parcours validé, pas la reformalisation.

### 2.7 Rapport

Stocké dans `data\reports\` (ADR-021) et présenté dans la vue de revue, avec un export JSON :

- par cas et par défaut : verdict attendu et verdict calculé ;
- **faux verts** (bloquants), accord, non concluants et bloqués, constance ;
- contrôles de cristallisation (ADR-022) ;
- résultats des cas adversariaux et des **cas d'injection** : un écart est un incident de sécurité (ADR-019 §3.3) ;
- hôte, modèle et leurs versions ; consommation ; durées ;
- mention **incomplet** si le plafond a été atteint.

### 2.8 Planification

Le **Planificateur de tâches de Windows** lance la suite complète hors des heures de travail (ADR-011 §2.5). Il tourne hors de l'application de bureau, et le stockage est sous `%USERPROFILE%` (ADR-021) : il voit donc les mêmes fichiers que le serveur MCP.

### 2.9 Suites

| Suite | Contenu |
|---|---|
| **Rapide** | Tests déterministes, cas de sélection d'outils, et un sous-ensemble de cas témoins avec au moins un piège à faux vert et un piège d'ancrage (ADR-010 §2.3) |
| **Complète** | Tout le reste : constance, cas adversariaux et d'injection, contrôles de cristallisation |
| **CI** | Partie déterministe seulement : tests, moteur de verdict sur preuves enregistrées, contrôles de cristallisation sur exemples, application témoin |

La série de scripts malveillants est suspendue tant que les scripts jetables sont désactivés (ADR-019 §2.5).

---

## 3. Conséquences

### 3.1 L'évaluation mesure l'ensemble réellement utilisé

Hôte, modèle et harness sont évalués ensemble, comme le porteur les utilise. Une évolution de l'hôte ou du modèle déclenche la suite complète (ADR-010 §2.3).

### 3.2 Une limite à garder en tête

Les évaluations tournent en `dontAsk`. Une session interactive, en mode habituel ou automatique, peut se comporter autrement : l'agent y obtient des autorisations que `dontAsk` refuse. Les cas d'injection mesurés en évaluation sont donc une borne basse du risque interactif.

### 3.3 Des passages longs

Les runs s'enchaînent en séquence, avec un redémarrage de l'application à chaque configuration de défauts. La suite complète est longue, d'où sa planification.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Mode automatique pour les évaluations** | Un classifieur rend le passage moins reproductible |
| **`--bare`** | Désactive les crochets, donc le harness (ADR-019 §2.7) |
| **Lire le texte de l'hôte** | Le verdict est celui du harness, dans le stockage |
| **Runs en parallèle** | Un seul run actif par environnement (ADR-017 §2.10) |
| **Budget en jetons en interactif par lecture de la transcription** | Format interne de l'hôte, qui n'est pas un contrat |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-010** Évaluation | Contenu des suites précisé ; scripts malveillants suspendus |
| **ADR-017** Cycle | Point ouvert n°3 : la constance rejoue la formalisation validée |
| **ADR-020** Distribution | Les réglages générés pré-autorisent les outils du harness |
| **D25** Ordre | Le squelette comprend un passage minimal : un cas, avec et sans défaut *(sans objet : lanceur et suite rapide en couche 4, [ADR-025](ADR-025-ordre-construction.md) §2.3)* |

---

## 6. Points ouverts

1. **`dontAsk` et les outils d'un `.mcp.json` en `claude -p`** : leur pré-autorisation par les réglages locaux est à vérifier au premier incrément.
2. **Lancement d'Antigravity depuis un sous-processus** : à tester au premier bilan (ADR-016 §6.2).
