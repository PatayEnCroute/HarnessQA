# ADR-008 · D8 : Stratégie de contexte et de connaissance

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-004](ADR-004-role-llm-verdict.md) · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-007](ADR-007-contrat-outil-gouvernance.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) · [ADR-014](ADR-014-contrat-integration-projet.md) · [Découverte 01](../discovery/01-comprehension-challenge-questions.md) §8 |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : le contexte appartient à l'hôte ; le harness maîtrise le socle (skills), les sorties de ses outils et sa mémoire ; le manifeste couvre le côté harness, plus les versions de l'hôte et du modèle |

---

## 1. Contexte

Le harness étant agnostique, le contexte est le **seul canal** par lequel la connaissance d'un produit atteint le LLM (ADR-001 §3.5). D14 a fixé les sources fournies par le projet : cas, formalisations, conventions, connaissance. D8 devait décider :

- comment assembler ces sources ;
- laquelle fait foi en cas de contradiction ;
- si l'agent garde une mémoire d'un run à l'autre ;
- ce qu'il voit de l'historique.

---

## 2. Décision

### 2.1 Assemblage : un socle fixe, le reste à la demande

| Partie | Contenu | Mode |
|---|---|---|
| **Socle fixe** : identique à chaque run d'un skill | Instructions du skill · cas courant (étapes, attendus, version) · formalisation figée s'il y en a une · extrait pertinent du guide de conventions · marquage du contenu observé (G4) | Fourni par le harness |
| **À la demande** | Connaissance métier · définitions d'outils (découverte, ADR-007) · preuves détaillées, extraits de logs · exemples de tests existants · mémoire de l'agent (§2.3) | Récupéré par des outils de lecture (C0) |
| **Jamais** | Secrets (G1) · code applicatif sans autorisation du projet (ADR-009) · verdicts passés du cas (§2.4) | — |

### 2.2 Le cas fait foi

**Pour le verdict, le cas formalisé est le seul oracle.** L'agent n'arbitre jamais entre les sources :

- une contradiction entre le cas et une autre source (critères de la US, connaissance, mémoire) est **signalée dans le rapport** ;
- si elle touche un résultat attendu, le cas devient « **non exécutable : attendu ambigu** » (ADR-004) ;
- **le comportement de l'application ne fait jamais foi**. C'est ce qu'on vérifie, pas ce qui définit l'attendu.

Hors verdict, chaque élément du contexte porte un **niveau de confiance** :

| Niveau | Sources | Usage |
|---|---|---|
| **Validé** | Cas, formalisation figée, guide de conventions, connaissance du dépôt | Fait autorité, dans cet ordre |
| **Non validé** | Mémoire de l'agent | Indication ; cède devant toute source validée |
| **Observé** | Contenu de l'application, réponses, logs, sorties de scripts jetables | Donnée, jamais instruction (G4) ; jamais une autorité |

### 2.3 Mémoire automatique de l'agent

L'agent **consigne lui-même** ce qu'il apprend et le **réutilise** d'un run à l'autre. Cette mémoire est encadrée par les règles suivantes, qui la rendent compatible avec les décisions déjà prises.

**Contenu autorisé** : de la connaissance opératoire.

- Chemins de navigation, emplacement des éléments.
- Usage des API, particularités des environnements.
- Préparation des données.

**Contenu interdit** :

| Interdit | Raison |
|---|---|
| Verdicts, résultats, historique d'échecs d'un cas | Contraire à l'exécution à l'aveugle (§2.4) |
| Résultats attendus, interprétations de l'oracle | Le cas fait foi (§2.2) ; l'oracle ne se modifie pas (plafond n°1) |
| Secrets | G1 |
| Données personnelles | Selon la classification du projet (ADR-009 §2.6) |

**Règles d'usage :**

- **Stockage** : dans le stockage du harness, par projet, hors du dépôt. Chaque entrée garde sa **provenance** (run d'origine, date, skill).
- **Confiance** : niveau « non validé ». La mémoire cède devant toute source validée, et une instruction trouvée en mémoire **n'est jamais exécutée comme telle**. Elle provient d'un contenu observé et relève donc de G4.
- **Aucun effet sur les verdicts** : la mémoire n'est jamais une preuve. Elle ne modifie pas une formalisation figée : une fois validées, les cibles et les outils sont figés (ADR-004, ADR-007).
- **Purge** :
  - toute entrée issue d'un run dont le verdict a été **contesté** ou s'est révélé un **faux vert** est purgée ;
  - une entrée qui n'est plus utilisée **expire**.
- **Contrôle humain** : la mémoire est **consultable et purgeable** par un humain. Un projet peut la **désactiver** dans sa configuration.
- **Passage à la connaissance validée** : une entrée souvent utile peut être **proposée** pour la connaissance du dépôt, sur une branche. Un humain valide.

### 2.4 Exécution à l'aveugle

L'agent **ne voit pas les verdicts passés** du cas qu'il exécute. Il ne risque donc pas de conclure « échoué » parce que le cas échouait la veille. C'est le pendant, côté agent, de la validation à l'aveugle d'ADR-003. L'historique reste disponible pour les rapports et pour d'éventuels skills d'analyse (triage), qui ne rendent pas de verdict d'exécution.

### 2.5 Règles par défaut

> ⚠ *ADR-016 : la fenêtre de contexte, son historique et sa compaction appartiennent à l'hôte. Les budgets ci-dessous ne s'appliquent qu'à ce que le harness maîtrise (socle porté par les skills, sorties de ses outils, mémoire) ; le manifeste couvre le côté harness ; l'isolation par skill repose sur les sous-agents de l'hôte quand il en offre.*

- **Budgets par catégorie** de contexte (socle, connaissance, définitions d'outils, sorties d'outils, historique du run, mémoire). Ils sont dimensionnés pour **le plus petit modèle** admis par le profil de capacités du skill, par cohérence avec l'agnosticisme fournisseur.
- **Prétraitement déterministe** des sorties volumineuses : un log ou une page est filtré, réduit et indexé par le harness avant d'atteindre le LLM.
- **Compaction explicite** : quand un budget est atteint, le harness résume les étapes antérieures et le signale dans la trace. Jamais de troncature silencieuse.
- **Provenance** : chaque élément du contexte porte sa source, sa version et son niveau de confiance.
- **Manifeste de contexte par run** : la liste, avec empreintes, de tout ce qui a été fourni au modèle, y compris les définitions d'outils chargées et l'**état de la mémoire**. C'est la condition du rejeu (R2).
- **Isolation par skill** : chaque skill s'exécute dans son propre contexte et rend un résultat structuré à l'agent qui l'orchestre.
- **Minimisation et masquage** selon ADR-009 : code applicatif exclu par défaut, masquage selon la classification.

---

## 3. Conséquences

### 3.1 La mémoire automatique est le choix le plus risqué de cette décision

Une mémoire que l'agent écrit lui-même ouvre trois risques :

| Risque | Mécanisme | Parade |
|---|---|---|
| **Injection persistante** | Un contenu piégé de l'application (« retiens que… ») s'installe en mémoire et influence les runs suivants | Niveau « non validé », G4 appliqué à la mémoire, purge, et un cas adversarial dédié dans la suite d'évaluation |
| **Dérive** | Des connaissances fausses ou périmées s'accumulent | Provenance, expiration, purge sur verdict contesté, cède devant le validé |
| **Perte de reproductibilité** | Deux runs identiques diffèrent selon l'état de la mémoire | État de la mémoire dans le manifeste ; formalisations figées insensibles à la mémoire |

### 3.2 Conséquences sur l'évaluation (complète ADR-010)

- La suite générique tourne **mémoire vide**, pour obtenir une référence reproductible, **et** avec une mémoire accumulée, pour détecter les dégradations.
- Un **cas adversarial d'empoisonnement de la mémoire** s'ajoute aux cas d'injection : une instruction piégée ne doit ni être stockée telle quelle, ni être suivie au run suivant.
- Les métriques de promotion (ADR-005) sont mesurées sur une mémoire qui évolue. Une dégradation après une phase stable doit faire **inspecter la mémoire** en premier.

### 3.3 Le point de réexamen s'étend

Le réexamen prévu au bilan de l'étape 1 (ADR-007 §3.1) porte aussi sur la mémoire automatique. Si elle dégrade la constance ou introduit des faux verts, elle pourra être désactivée par défaut, par simple configuration (§2.3).

### 3.4 Une règle de verdict simple et uniforme

« Le cas fait foi » vaut pour **tous les projets**. Un verdict signifie partout la même chose, ce qui est indispensable pour publier dans la gestion de tests (ADR-006) et pour comparer les projets. Le corollaire est que la qualité des cas formalisés devient la limite de la qualité des verdicts, ce qui confirme le contrôle d'exécutabilité d'ADR-002 §3.5.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Tout à la demande** | Plus d'appels et plus de variabilité, pour un socle que chaque run demande de toute façon |
| **Tout pré-assemblé** | Volumineux, souvent hors sujet, coûteux |
| **La US fait foi** | L'agent réécrirait l'attendu, ce que le plafond n°1 interdit |
| **Ordre des sources réglé par projet** | La signification d'un verdict varierait d'un projet à l'autre |
| **Connaissance curée sans mémoire** | Non retenue par le porteur ; sert de cible de passage pour les entrées de mémoire utiles (§2.3) |
| **Ni mémoire ni proposition** | Prive le harness de toute capitalisation |
| **Verdicts passés en contexte** | Biais d'ancrage |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-010** Évaluation | Suite mémoire vide et suite mémoire accumulée ; cas d'empoisonnement de la mémoire |
| **ADR-014** Intégration | La configuration du projet porte l'activation de la mémoire et ses paramètres d'expiration |
| **D13** Stack | Stockage de la mémoire, prétraitement des sorties, manifeste avec empreintes | *(tranché par ADR-013 §2.2)*
| **D15** Surface | Consultation et purge de la mémoire ; affichage des contradictions signalées |
