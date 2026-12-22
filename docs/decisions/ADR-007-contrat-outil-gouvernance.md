# ADR-007 · D7 : Contrat d'outil, création, sélection et gouvernance

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) §3.1, §3.3 · [ADR-004](ADR-004-role-llm-verdict.md) · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-006](ADR-006-integration-ecosysteme.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) · [Découverte 01](../discovery/01-comprehension-challenge-questions.md) §6, §7 |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : primitives et recettes exposées par un **protocole d'outils** ; skills et agents traduits par des **packs d'hôte** ; découverte dynamique assurée par l'hôte sur le catalogue filtré ; scripts jetables exécutés par les outils de l'hôte |

---

## 1. Contexte

Les décisions précédentes ont accumulé des exigences envers les outils :

- une classe d'action et un environnement cible (ADR-005) ;
- les preuves brutes capturées et les cibles qu'un outil sait désigner (ADR-004) ;
- l'expurgation des preuves, la confiance dans les packs, le bac à sable (ADR-009) ;
- les outils du pack Azure DevOps (ADR-006).

D7 devait fixer les concepts publics, le contrat, la création d'outils par le LLM, la sélection des outils et la gouvernance. La sélection dynamique et la création d'outils figuraient dans la vision initiale.

---

## 2. Décision

### 2.1 Quatre concepts publics

| Concept | Définition | Appelle le LLM ? | Exemple |
|---|---|---|---|
| **Primitive** | Action atomique, contractualisée | Non | Lire un cas Azure DevOps, appeler une API, capturer l'état d'une page |
| **Recette** | Enchaînement **déterministe** de primitives | **Non**, jamais | Rejouer un cas, remettre les données en état, collecter les preuves |
| **Skill** | Savoir-faire d'une tâche QA : instructions, périmètre d'outils, format de sortie, critères de qualité, profil de capacités du modèle | Oui | Formaliser les attendus d'un cas ; cristalliser un parcours validé |
| **Agent** | Rôle qui combine des skills, avec un profil d'autonomie par défaut | Oui, via ses skills | Agent d'exécution fonctionnelle ; agent de cristallisation |

Les primitives, recettes, skills et agents sont distribués dans des **packs** versionnés (ADR-001).

**Règles de composition :**

- La **classe d'action d'une recette** est la plus élevée de celles de ses primitives. Une recette qui contient une primitive C2 est C2.
- Une recette qui aurait besoin du LLM est un **skill**, pas une recette.
- Le **périmètre d'autonomie** reste fixé au niveau du skill (ADR-005 §2.4). L'agent apporte un **profil par défaut**, que la configuration du projet peut ajuster.

### 2.2 Contrat d'outil

Le contrat s'applique aux primitives et aux recettes.

| Champ | Contenu |
|---|---|
| **Identité** | Nom, version sémantique, pack, propriétaire |
| **Intention** | Ce que fait l'outil, quand l'utiliser, quand **ne pas** l'utiliser. Ce texte est destiné au LLM |
| **Entrées / sorties** | Schémas typés, exemples |
| **Classe d'action** | C0 · C1 · C2 · C3 ; **absente, elle vaut C3** (ADR-005 §3.3) |
| **Environnement** | Environnements cibles autorisés, domaines joignables (G3) |
| **Propriétés** | Idempotence, déterminisme, durée maximale, coût |
| **Préconditions** | État et droits requis |
| **Erreurs** | Typées : réessayable, bloquante, entrée invalide, précondition non satisfaite |
| **Preuves** | Preuves brutes capturées, expurgation appliquée (G1) |
| **Cibles** | Ce que l'outil sait désigner et montrer dans sa preuve (ADR-004 §3.3) |
| **Données** | Données sensibles manipulées, masquage (ADR-009 §2.6) |
| **Qualité** | Tests propres de l'outil, et cas d'évaluation de sa sélection par le LLM |

Tous les champs sont **obligatoires pour les packs officiels**. Les outils propres à un projet suivent le même contrat. Seul le champ *qualité* y relève de la responsabilité du projet (§2.6).

Un **skill** déclare de son côté : ses instructions, son **périmètre de découverte** (§2.4), son format de sortie, ses critères de qualité, et le **profil de capacités minimal** attendu du modèle (ADR-001 §6, point 3).

### 2.3 Création d'outils par le LLM : les trois régimes dès le pilote

| Régime | Ce que fait le LLM | Garde-fous |
|---|---|---|
| **Composer** | Enchaîne des outils existants pendant un run | Politique d'autonomie (ADR-005) |
| **Proposer** | Rédige un nouvel outil (code, contrat, tests) à partir d'un gabarit | Proposition sur branche ; cycle de vie complet (§2.5) ; **jamais d'enregistrement par l'agent** (plafond n°8) |
| **Script jetable** | Écrit et exécute du code pour une analyse ponctuelle | Bac à sable (§2.3.1) ; script et résultat conservés dans la trace |

#### 2.3.1 Bac à sable des scripts jetables

> ⚠ *ADR-016 : les scripts jetables s'exécutent avec les outils de l'hôte, dans **son** bac à sable. Les règles ci-dessous sont exigées de la configuration livrée par le pack d'hôte et tenues **autant que l'hôte le permet** (matrice ADR-016 §6.1). Script et sortie sont capturés par les crochets du pack d'hôte.*

> ⚠ **Amendé par [ADR-019](ADR-019-profil-securite-hote.md) §2.5** : les scripts jetables sont **désactivés au pilote**, faute de bac à sable sous Windows natif. Aucun skill n'y recourt, aucun outil du harness n'en exécute. Réexamen au bilan de l'étape 1.

Le bac à sable est borné à **l'analyse** :

- **Aucun accès réseau.** Un script qui doit joindre l'application testée doit devenir un outil proposé.
- **Entrées en lecture seule** : uniquement les données que le harness lui transmet (preuves, extraits, sorties d'outils).
- **Aucune écriture** hors d'un espace temporaire détruit en fin d'exécution.
- **Aucun secret** accessible (G1).
- **Limites** de durée, de mémoire et de processeur.

Un script jetable relève ainsi de la classe **C0**. Il ne peut ni agir sur l'application testée, ni écrire dans un référentiel.

**Règle de verdict.** La sortie d'un script jetable **n'est jamais une preuve** pour une vérification déterministe. Le harness évalue les vérifications sur les preuves brutes, avec son propre moteur (ADR-004 §2.1). Un script écrit par le LLM peut être faux : sa sortie est une **aide à l'analyse**, marquée comme telle.

**Promotion.** Un script jetable qui revient souvent est candidat à une proposition d'outil. C'est ainsi que le catalogue grandit à partir de besoins réels.

### 2.4 Sélection des outils : découverte dynamique, dans un périmètre borné

L'agent **cherche** dans le catalogue et **charge à la demande** les outils dont il a besoin. Cette découverte reste bornée par trois filtres successifs, appliqués par le harness avant toute recherche :

```
catalogue des packs chargés
  → filtré par la politique d'autonomie du projet (ADR-005, G2)
    → filtré par le périmètre de découverte du skill
      → recherche par le LLM, sur le champ « intention »
```

- L'agent ne découvre **jamais** un outil que la politique interdit : la découverte opère sur le catalogue autorisé.
- Chaque découverte est **journalisée** : requête, outils proposés, outil choisi. Ce journal sert au rejeu (R2) et à l'évaluation de la sélection.

> *ADR-016 : la découverte est faite par l'hôte. Le harness filtre le catalogue MCP qu'il expose (politique, environnement) ; le périmètre par skill passe par le pack d'hôte ; le journal se limite aux appels d'outils reçus par le serveur MCP, et la justesse de la sélection (ADR-010 §2.5) se mesure sur ces appels.*
- **La formalisation figée fige aussi les outils.** Une fois validée, la formalisation d'un cas enregistre les outils et les cibles utilisés (ADR-004 §3.4). Les réexécutions ne refont donc pas la découverte.

### 2.5 Cycle de vie des outils des packs officiels

```
Proposition ─→ Incubation ─→ Validation ─→ Publication ─→ Dépréciation
(humain ou     (bac à sable,  (tests, cas     (version       (période de
 agent)         profil N1)     d'évaluation,   sémantique)    transition)
                               revue de sécurité :
                               classe, hôtes,
                               expurgation)
```

À ce stade, **le porteur est le seul validateur**. Le modèle de contribution sera défini en D12.

### 2.6 Gouvernance et confiance (règles par défaut)

- **Outils et packs propres à un projet** : chargés **seulement s'ils sont déclarés explicitement** dans la configuration du projet. Leur contrat est **vérifié au chargement** : schéma complet, classe déclarée (sinon C3), domaines compris dans la liste blanche du projet. Ils sont placés sous la responsabilité du projet.
- **Packs officiels** : soumis au cycle de vie complet.
- **Signature des packs** : reportée à l'ouverture à d'autres équipes (D12). *([ADR-012](ADR-012-organisation-contribution-support.md) : ouverture non prévue, report sans échéance.)*
- **Les descriptions d'outils sont des prompts** : toute modification du champ *intention* d'un pack officiel passe par les cas d'évaluation de sélection.

---

## 3. Conséquences

### 3.1 Alerte de charge pour le pilote

Avec vos choix, le pilote doit livrer, pour un porteur seul :

- le noyau ;
- le modèle à quatre niveaux ;
- un bac à sable sûr ;
- la découverte dynamique ;
- les packs Azure DevOps, API, web et d'automatisation ;
- les deux modes, la cristallisation et l'évaluation.

C'est **nettement plus** que la « tranche verticale fine » d'ADR-001 et d'ADR-003. *(ADR-010 y ajoute l'application témoin.)* Pour garder le pilote tenable : *(Bilan au 17/12/2026 : ADR-016 retire la boucle d'agent, la découverte et le bac à sable, fournis par les hôtes ; ADR-013 à ADR-016 ajoutent deux packs d'hôte, la vue de revue, deux packs d'automatisation et le pack de gestion de tests par fichiers. Liste à jour : ADR-013 §3.1.)*

- **les critères de succès d'ADR-003 restent inchangés**. Les nouvelles capacités ne créent pas de nouveaux critères, seulement des mesures (§3.4) ;
- **un point de réexamen** est posé au bilan de l'étape 1 (API). Si le bac à sable ou la découverte dynamique mettent le pilote en danger, un ADR d'amendement permettra de revenir aux toolsets explicites ou d'exclure les scripts jetables, **sans toucher au reste**.

### 3.2 La découverte dynamique se paie d'avance

Au pilote, le catalogue comptera quelques dizaines d'outils au plus. La découverte y apporte peu de bénéfice immédiat. Son coût, lui, est immédiat :

- un catalogue interrogeable ;
- une qualité de rédaction élevée du champ *intention* ;
- des choix moins prévisibles, donc plus difficiles à évaluer.

**Mesure recommandée, facultative** : comparer sur les cas pilotes la justesse de sélection avec découverte et avec la liste explicite des outils du skill. On saura ainsi, preuves à l'appui, si la découverte dégrade la sélection.

### 3.3 Le bac à sable devient un composant de sécurité critique

Exécuter du code écrit par un LLM sur le poste du porteur ou en CI est la menace **T5** (ADR-009). Borner le bac à sable à l'analyse (pas de réseau, entrées en lecture seule, pas de secrets) le rend réaliste à construire. Mais sa robustesse conditionne la sécurité de tout le harness. Il fait partie de ce que le porteur doit **tester en priorité**, y compris avec des scripts malveillants délibérés.

### 3.4 Nouvelles mesures pour le pilote

| Mesure | Pourquoi |
|---|---|
| Justesse de la sélection d'outils | La découverte dynamique ne doit pas dégrader les choix |
| Scripts jetables : nombre, récurrence, incidents de bac à sable | Repérer les candidats à la promotion ; vérifier l'étanchéité |
| Propositions d'outils : nombre, taux d'acceptation | Savoir si le régime « proposer » produit de la valeur |

### 3.5 Une surface publique plus large

Quatre concepts publics, c'est davantage d'API à maintenir et à faire évoluer avec compatibilité (ADR-001 §3.3). Pendant les versions 0.x, recettes et agents peuvent évoluer librement. Leur stabilisation sera réexaminée avant l'ouverture. *(ADR-012 : reportée sans échéance, ouverture non prévue.)*

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Pack, outil, skill (trois concepts)** | Non retenu : le porteur veut distinguer explicitement primitives et recettes, et donner une existence à l'agent |
| **Outils seulement** | Les projets ne pourraient pas adapter la méthode |
| **Contrat allégé pour le pilote** | Non retenu ; les champs découlent de décisions déjà prises |
| **Composer et proposer, sans scripts jetables au pilote** | Non retenu ; réexamen possible au bilan de l'étape 1 (§3.1) |
| **Composer uniquement** | Contraire à la vision initiale |
| **Toolsets explicites par skill** | Non retenu ; solution de repli si la découverte dégrade la sélection (§3.1, §3.2) |
| **Catalogue complet exposé** | Se dégrade avec la taille du catalogue |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D8** Contexte | Les définitions d'outils chargées à la demande sont une catégorie de contexte ; les sorties de scripts jetables sont marquées comme aide à l'analyse |
| **D10** Évaluation | Évaluation de la sélection, du bac à sable (scripts malveillants) et des propositions d'outils |
| **D12** Organisation | Modèle de contribution et de validation des packs ; signature avant l'ouverture |
| **D13** Stack | Le bac à sable et le catalogue interrogeable sont des exigences techniques fortes *(fournis par les hôtes depuis ADR-016 ; voir ADR-016 §6)* |
| **D14** Intégration | Déclaration des packs et outils du projet, périmètres de découverte, profils par défaut des agents |
