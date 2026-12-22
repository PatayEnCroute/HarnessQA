# ADR-022 · D22 : Cristallisation

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 21/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §0 · [ADR-001](ADR-001-nature-produit-utilisateurs.md) §6 · [ADR-003](ADR-003-pilote.md) §2.4, §3.1, §3.4 · [ADR-004](ADR-004-role-llm-verdict.md) · [ADR-006](ADR-006-integration-ecosysteme.md) §2.3, §2.5 · [ADR-015](ADR-015-surface-interaction-testeur.md) · [ADR-018](ADR-018-formalisation-langage-verification.md) · [ADR-019](ADR-019-profil-securite-hote.md) · [ADR-020](ADR-020-code-distribution-installation.md) |
| **Précise** | ADR-003 §3.4 (mutation de l'attendu) · ADR-006 §2.3 (forme de la référence au cas dans Bruno) · ADR-018 §2.6 (valeurs JSON comparées strictement) |

---

## 1. Contexte

La cristallisation transforme un parcours exécuté par l'agent, puis validé par un humain, en test automatisé qui se rejoue sans LLM (ADR-001 §6). Les décisions précédentes en fixent les exigences :

| Exigence | Source |
|---|---|
| On cristallise **l'attendu, pas l'observé** : les vérifications validées deviennent les assertions | ADR-001 §6, ADR-004 §2.1 |
| Un test ordinaire du framework du projet, **sans dépendance au harness** | ADR-006 §2.5 |
| Une **référence au cas** dans le code du test : identifiant, version, formalisation | ADR-006 §2.3 |
| Un test accepté passe les contrôles du projet, donne **10 rejeux verts consécutifs** et **échoue quand on casse l'attendu** | ADR-003 §2.4 |
| Le test crée et nettoie ses propres données | ADR-003 §3.1 |
| Proposition sur branche ; acceptation dans la vue, avec les résultats des rejeux et de la mutation ; fusion par un humain (action n°6) | ADR-005, ADR-015 §2.2 |
| Rejeux exécutés par le harness, avec un environnement explicite, Bruno en mode sûr | ADR-019 §2.2, §2.9 |

**Faits vérifiés le 21/12/2026** sur la documentation de Bruno :

| Sujet | Constat |
|---|---|
| Format | Le YAML (OpenCollection) est le format par défaut depuis la v3.1. Une requête porte `info` (nom, ordre `seq`, étiquettes `tags`), `http` (méthode, adresse, en-têtes, corps, authentification), `runtime` (scripts avant requête, après réponse, de tests ; **assertions déclaratives** `expression`, `operator`, `value`) et `docs` |
| Opérateurs en YAML | Seuls `eq`, `neq`, `isString` et `isNumber` figurent dans la référence du format. La liste complète n'est documentée que pour l'interface |
| Formats mêlés | Une collection ne peut pas mêler `.bru` et YAML. L'application migre une collection `.bru` à partir de la v4.1 |
| `bru run` | Exécute une collection YAML, un fichier ou un dossier ; filtre par étiquettes ; reçoit des variables par `--env-var` ; produit un rapport JSON. **Ni le code de sortie ni la structure du rapport ne sont documentés** |
| Mode sûr | `require` n'y est pas disponible. `bru.setVar` est documenté, sans restriction signalée |

---

## 2. Décision

### 2.1 Le harness génère, l'agent intègre

**Choix du porteur.**

- **Le harness génère** le test à partir de la formalisation validée : les requêtes, leur ordre, les captures, les générateurs de données, les **assertions** et la référence au cas (§2.2).
- **L'agent intègre**, avec les outils de fichiers du harness (ADR-019 §2.3). Il range les fichiers générés selon le guide de conventions : emplacement dans la collection, nommage, environnement, authentification héritée. Il ajoute la mise en place et le nettoyage des données (§2.4).
- **L'agent ne modifie jamais** une assertion, une requête de la formalisation, une capture ou la référence (plafond n°1).
- **Le contrôle statique** relit les fichiers intégrés. Il vérifie :
  - que chaque vérification déterministe se retrouve, **à l'identique**, dans son assertion ;
  - que les requêtes de la formalisation sont présentes, dans l'ordre, avec la même méthode, le même chemin et le même corps ;
  - que la référence au cas est présente ;
  - que les adresses passent par la variable d'environnement de base, dont le domaine figure sur la liste blanche (G3) ;
  - qu'aucun fichier ne contient la valeur d'un secret déclaré (G1).

Les requêtes ajoutées par l'agent peuvent vérifier leur propre statut. Ces **vérifications techniques** sont listées à part et ne couvrent aucun attendu.

### 2.2 De la formalisation à Bruno

Un dossier par cas cristallisé, un fichier par action, dans l'ordre fixé par `info.seq` :

| Formalisation (ADR-018) | Bruno |
|---|---|
| Action `api.request` | Fichier de requête : méthode, chemin relatif à la variable de base, corps |
| `{ response: status }`, `equals` | `expression: res.status`, `operator: eq` |
| `{ response: body, path: <JSONPath> }` | `expression: res.body.<chemin>` ; les filtres passent par `res('…')` |
| `contains`, `matches` | `contains`, `matches` |
| `exists`, `absent` | `isDefined`, `isUndefined` |
| `greaterThan`, `greaterOrEqual`, `lessThan`, `lessOrEqual` | `gt`, `gte`, `lt`, `lte` |
| Propriété `count` | `length` |
| `capture` | Script après réponse : `bru.setVar(…)` |
| `{{$unique}}`, `{{$date(+3d)}}` | Variables calculées une fois par exécution, dans le script avant requête du dossier |
| `{{$prefix}}` | Variable de l'environnement Bruno du projet, par environnement |
| Authentification | `auth: inherit` ; identifiants passés par variables, jamais écrits dans un fichier |

Si la forme déclarative d'un opérateur n'est pas confirmée (§6), le harness génère à la place un **script de tests** (Chai), dans un bloc délimité que le contrôle statique sait relire.

**Bruno en YAML seulement.** Le guide de conventions du projet dit si une collection `.bru` existante est migrée, ou si les tests cristallisés vont dans une collection YAML dédiée.

### 2.3 Comparaisons identiques au run et au rejeu

Cette section **précise ADR-018 §2.6.**

- **Une valeur JSON d'API se compare strictement**, comme le `eq` de Bruno. Le verdict du run et celui du rejeu reposent ainsi sur la même règle.
- **La normalisation des espaces vaut pour le texte lu sur une page web.** L'ensemble des espaces normalisés est exactement la classe `\s` des expressions régulières JavaScript, qui comprend l'espace insécable et l'espace fine insécable.
- À l'étape web, l'égalité de texte se traduit en une expression régulière qui tolère les espaces de cette même classe. Le harness et Playwright appliquent ainsi la même règle, par construction. La lecture des nombres selon la langue du projet est générée dans le test, sans bibliothèque du harness (ADR-006 §2.5).

### 2.4 Données : écrites par l'agent, signalées

**Choix du porteur.**

- L'agent ajoute le **nettoyage** des données créées, et la **mise en place** de ce qui n'est pas une précondition, selon le guide de conventions et avec le préfixe réservé (ADR-003 §3.1).
- Ces requêtes ne portent aucune assertion d'attendu. La vue les présente comme **ajouts hors formalisation**, à relire.
- Les préconditions (étape 0, ADR-017 §2.8) restent des vérifications générées. Leurs requêtes sont nommées « Précondition : … », pour qu'un échec se lise comme tel.

### 2.5 Vérifications par jugement : attendus non couverts, affichés

**Choix du porteur.**

- Le test cristallise les vérifications **déterministes**.
- Un attendu couvert **seulement** par un jugement est **non couvert**. Il est listé dans la documentation du test et dans la vue, et l'humain décide de l'acceptation en connaissance de cause.
- Un cas sans **aucune** vérification déterministe n'est pas cristallisable : le test n'aurait aucune assertion.

Les attendus non couverts restent visibles comme dette d'automatisation (ADR-002, P11).

### 2.6 Chaîne de cristallisation

| # | Étape | Par | Si échec |
|---|---|---|---|
| 1 | Génération | Harness | Erreur du harness |
| 2 | Intégration aux conventions | Agent | — |
| 3 | Contrôle statique (§2.1) | Harness | L'agent corrige ce qui n'est pas une assertion |
| 4 | Contrôles du projet : commandes de compilation et de lint **déclarées dans la configuration** (`project.check`) | Harness | L'agent corrige ce qui n'est pas une assertion |
| 5 | **10 rejeux consécutifs** sur l'environnement de recette (`bruno.run`), arrêt au premier échec | Harness | Échec sur une assertion : test non proposé, échec remonté (§3.3). Autre échec : l'agent corrige |
| 6 | **Mutation de l'attendu** (§2.7) | Harness | Mutant survivant : test non proposé, assertion signalée |
| 7 | Proposition sur branche (`branch.propose`, C2) | Harness | — |
| 8 | Acceptation dans la vue : résultats de 3 à 6, ajouts, attendus non couverts ; temps de relecture déclaré (I3) | Humain | Refus motivé |
| 9 | Fusion | Humain | — |

Les corrections de l'agent sont bornées par le budget de la tâche (ADR-011).

### 2.7 Mutation de l'attendu : une par vérification

- **Un mutant par assertion issue d'une vérification déterministe.** Chacun est exécuté une fois et **doit échouer sur l'assertion mutée**, ce que le harness lit dans le rapport.
- Les mutations sont mécaniques :

  | Valeur ou opérateur | Mutation |
  |---|---|
  | Nombre, statut, nombre d'éléments | Valeur + 1 |
  | Texte (`eq`, `contains`, `matches`) | Valeur suivie d'un marqueur `~mutant` |
  | Booléen | Négation |
  | `exists` ↔ `absent` | Opérateur inversé |
  | `gt`, `gte`, `lt`, `lte` | Opérateur contraire (`gt` devient `lte`…) |

- **Précision d'ADR-003 §3.4.** Supprimer une vérification ne fait pas échouer un test. Ce cas est couvert autrement : le contrôle statique exige la présence de chaque vérification validée.

### 2.8 Rejeux avec le Bruno du projet

**Choix du porteur.**

- La configuration du projet déclare la **commande Bruno** du projet. Le harness vérifie sa version : 3.0 au moins, pour le mode sûr par défaut. Le rejeu est ainsi celui de la CI du projet.
- Le harness ajoute ses options : `--sandbox safe`, `--env <environnement>`, les identifiants par `--env-var` à partir des variables d'environnement (ADR-019 §2.4), l'étiquette du cas et `--reporter-json` vers le stockage.
- Les rejeux s'exécutent dans une **copie temporaire** (version du projet et zone de travail de l'agent, ADR-019 §2.3), avec un environnement explicite.
- Le harness lit le **rapport JSON**, jamais le code de sortie.

### 2.9 Référence au cas et obsolescence

- **Référence.** Chaque fichier de requête généré porte dans `docs` une ligne au format fixe, `qa-harness: CMD-012@3#9f2c41` : l'identifiant de formalisation contient celui du cas et sa version (ADR-018 §2.2). Il porte aussi une **étiquette** propre au cas, pour filtrer les rejeux. Les attendus non couverts figurent dans `docs`.
- **Obsolescence.** Quand la version d'un cas change, sa formalisation est invalidée (ADR-004 §2.3). Le harness retrouve les tests qui la référencent et la vue les liste **à revoir**.

### 2.10 Playwright, à l'étape web

Les principes ne changent pas : génération des assertions, intégration par l'agent, contrôle statique, rejeux, mutation. Les détails sont fixés au démarrage de l'étape 2 :

- les localisateurs sémantiques correspondent un à un (ADR-018 §2.4) ;
- le texte passe par l'expression régulière de §2.3, les nombres par une lecture générée ;
- le blocage des requêtes hors liste blanche est appliqué par le harness pendant ses rejeux, sans être écrit dans le test ;
- le coût des mutations, plus élevé sur le web, sera réexaminé.

---

## 3. Conséquences

### 3.1 « Cristalliser l'attendu » devient vérifiable

Les assertions viennent du harness, pas du LLM, et le contrôle statique le prouve à chaque proposition. La mutation montre qu'elles vérifient réellement quelque chose.

### 3.2 Pour Bruno, presque tout est déterministe

La part de l'agent se réduit aux conventions et aux données. Le temps de relecture (I3) devrait s'en trouver réduit. À l'étape web, la part de l'agent grandit : objets de page, fixtures.

### 3.3 Un rejeu qui échoue sur une assertion est une information

Il signale un défaut de l'application, ou une formalisation qui ne tient pas dans la durée. Dans les deux cas, la décision revient à un humain : l'agent ne « répare » jamais une assertion (plafond n°1).

### 3.4 Les contrôles ont un coût

Un test demande 10 rejeux et un mutant par assertion. Chaque passage crée puis nettoie ses données en recette. Bruno est rapide, mais le budget de durée d'une tâche de cristallisation doit le prévoir (ADR-011).

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **L'agent écrit tout le test, le harness contrôle** | Le contrôle porterait sur du code écrit librement |
| **Le harness seul, sans agent** | Faisable pour Bruno, pas pour Playwright ; conventions figées dans des modèles |
| **Mise en place et nettoyage formalisés** | Validation plus longue, pour des requêtes qui ne portent aucun attendu |
| **Outil de remise en état avant chaque exécution** | Le test dépendrait d'une étape extérieure, y compris en CI |
| **Cristallisation refusée si un attendu n'est couvert que par un jugement** | Trop strict ; la couverture partielle reste visible |
| **Bruno épinglé par le harness** | Sa version pourrait diverger de celle de la CI du projet |
| **Mutation sur un échantillon** | Une assertion tautologique pourrait passer ; les rejeux Bruno sont rapides |
| **Normalisation des espaces sur les valeurs JSON** | Assertions en expressions régulières, illisibles, pour un cas rare |
| **Format `.bru`** | Déprécié, fin de prise en charge en janvier 2028 |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-003** Pilote | §3.4 précisé : un mutant par vérification ; la suppression est couverte par le contrôle statique |
| **ADR-006** Écosystème | §2.3 : référence dans `docs` et étiquette, pour Bruno |
| **ADR-011** Budgets | Budget de durée d'une tâche de cristallisation, rejeux et mutants compris |
| **ADR-014** Intégration | Configuration : commande Bruno, commandes de contrôle du projet, environnement Bruno par environnement |
| **ADR-015** Surface | Écran d'acceptation : contrôles, rejeux, mutants, ajouts hors formalisation, attendus non couverts ; liste des tests à revoir |
| **ADR-018** Langage | §2.6 précisé (§2.3 ci-dessus) ; points ouverts n°1 et n°3 repris ci-dessous |
| **D23** Application témoin | Un cas à cristalliser, dont un attendu couvert seulement par un jugement |
| **D24** Lanceur | Les contrôles de cristallisation entrent dans la suite générique (ADR-010) |

---

## 6. Points ouverts

À établir au premier incrément qui touche Bruno :

1. **Noms des opérateurs** dans `runtime.assertions`, au-delà de `eq` et `neq`. À défaut, script de tests généré (§2.2).
2. **Structure du rapport JSON** : chaque assertion doit y figurer avec son résultat. C'est indispensable à la mutation.
3. **Code de sortie de `bru run`** : non documenté. Le harness ne s'y fie pas.
4. **`Date` et `bru.setVar` en mode sûr**, utiles aux générateurs.
5. **Contenu de `folder.yml`** (documentation, étiquettes, scripts du dossier) : non documenté.
6. **Comparaison par `eq`** d'un nombre JSON avec une valeur écrite dans le fichier.
