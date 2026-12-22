# ADR-018 · D18 : Formalisation et langage de vérification

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 18/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §3.3 · [ADR-001](ADR-001-nature-produit-utilisateurs.md) §6 · [ADR-003](ADR-003-pilote.md) · [ADR-004](ADR-004-role-llm-verdict.md) · [ADR-014](ADR-014-contrat-integration-projet.md) · [ADR-017](ADR-017-modele-domaine-cycle-run.md) |
| **Précise** | ADR-014 §2.4 (contenu d'une formalisation) · ADR-017 §2.6 (conformité des actions, actions web non formalisées) |

---

## 1. Contexte

La formalisation est la représentation intermédiaire du parcours validé (ADR-001 §6, point 2). Elle sert trois usages :

- le **harness** l'évalue de façon déterministe sur la preuve brute (ADR-004) ;
- un **pack d'automatisation** la traduit en test Bruno ou Playwright (cristallisation, D22) ;
- un **humain** la valide, à travers la vue de revue (ADR-015).

ADR-017 a fixé le cycle d'un run et renvoyé ici le format des étapes, des actions, des cibles et des valeurs, les critères de conformité des actions, et la tolérance des actions web non formalisées.

La vérification des documentations de Bruno et de Playwright, le 18/12/2026, a établi quatre faits utiles ici :

- les localisateurs Playwright sont **stricts** : une action échoue si le localisateur désigne plusieurs éléments ;
- `toHaveText` **normalise les espaces** ; le cas des espaces insécables n'est pas documenté ;
- Bruno interroge les réponses par `res('…')`, avec recherche profonde et filtres, et accepte des tests en JavaScript avec Chai ;
- le format `.bru` de Bruno est **déprécié** (fin de prise en charge en janvier 2028) ; le YAML est le format par défaut des nouvelles collections.

---

## 2. Décision

### 2.1 Langue : clés et valeurs énumérées en anglais

**Choix du porteur.** Les clés et les valeurs énumérées des fichiers YAML du projet sont **en anglais**, comme le code du harness, Bruno et Playwright. Cela vaut pour les formalisations **et pour la configuration** (ADR-014). Il n'y a ainsi aucune table de correspondance à maintenir.

Les **textes libres** (attendus cités, critères de jugement, données de test) restent dans la langue des cas. La vue de revue présente les formalisations en français.

### 2.2 Un fichier par cas et par version

Une formalisation est un fichier YAML, rangé dans `formalizations/<source>/<identifiant du cas>@<version>.yaml`. Il porte :

- la **version du schéma** (`qa-harness/formalization@0`) ;
- son **identifiant** : cas, version du cas et empreinte courte du contenu. C'est cet identifiant que référence le test cristallisé (ADR-006 §2.3) ;
- la **validation** : validateur et date (ADR-014 §2.4) ;
- les **étapes**, de l'étape 0 (préconditions, ADR-017 §2.8) à la dernière.

Le brouillon d'une première exécution a la même structure ; il vit dans le stockage du harness jusqu'à sa validation (ADR-017).

### 2.3 Étapes, actions et vérifications

Une étape de formalisation correspond à une étape du cas. Elle porte :

- **`expected`** : l'attendu de l'étape, **recopié du cas par le harness**, jamais rédigé par l'agent ;
- **`actions`** : les actions, dans l'ordre ;
- **`checks`** : les vérifications.

**Une preuve par attendu.** Toute étape dont le cas porte un attendu doit avoir au moins une vérification. Sinon, le harness refuse l'ouverture de l'étape (ADR-017 §2.5). Une étape du cas sans attendu (une action intermédiaire) se formalise sans vérification. Un cas **entièrement** dépourvu d'attendu est « non exécutable » (ADR-004, niveau 0).

Exemple :

```yaml
schema: qa-harness/formalization@0
id: CMD-012@3#9f2c41
case: { source: files, id: CMD-012, version: 3 }
validation: { by: Porteur, at: 2026-12-20T10:12:00Z }
steps:
  - id: S0
    expected: "Un client AGENT-CLI-01 existe"
    actions:
      - id: A1
        tool: api.request
        request: { method: GET, path: /clients/AGENT-CLI-01 }
    checks:
      - id: C1
        kind: deterministic
        target: { response: status }
        operator: equals
        value: 200
  - id: S1
    expected: "La commande est créée au statut Brouillon, pour un total de 120,50 €"
    actions:
      - id: A2
        tool: api.request
        request:
          method: POST
          path: /orders
          body:
            client: AGENT-CLI-01
            reference: "AGENT-CMD-{{$unique}}"
            lines: [{ product: P-01, qty: 2, unitPrice: 60.25 }]
        capture: { orderId: $.id }
    checks:
      - id: C2
        kind: deterministic
        target: { response: body, path: $.status }
        operator: equals
        value: Brouillon
      - id: C3
        kind: deterministic
        target: { response: body, path: $.total }
        operator: equals
        value: 120.5
  - id: S4
    expected: "Un message indique que la quantité doit être positive"
    actions:
      - id: A7
        tool: web.fill
        target: { locator: { label: Quantité }, within: { role: row, name: P-01 } }
        value: "0"
      - id: A8
        tool: web.click
        target: { locator: { role: button, name: Valider } }
    checks:
      - id: C9
        kind: deterministic
        target: { page: element, locator: { role: alert }, property: visible }
        operator: equals
        value: true
      - id: C10
        kind: judgment
        criterion: "Le message indique quelle quantité est invalide"
        target: { page: element, locator: { role: alert } }
```

### 2.4 Cibles

#### Règle commune : exactement un élément

Une cible doit désigner **exactement un élément** au moment de l'évaluation :

| Résultat de la cible | Résultat de la vérification |
|---|---|
| Un élément | Évaluée |
| Aucun élément | **Écart** (« cible absente »), sauf pour l'opérateur `absent` |
| Plusieurs éléments | **Non vérifiable** (« cible ambiguë ») |

C'est la principale parade contre l'ancrage sur le mauvais élément, la voie principale des faux verts (ADR-004 §3.3). Seule la propriété `count` porte, par nature, sur un ensemble.

#### Cibles d'API

| Cible | Forme |
|---|---|
| Statut | `{ response: status }` |
| En-tête | `{ response: header, name: Content-Type }` |
| Corps | `{ response: body, path: <JSONPath> }` |
| Nombre d'éléments | `{ response: body, path: <JSONPath>, property: count }` |

- Les chemins suivent **JSONPath (RFC 9535)**. Les filtres (`$.lines[?@.product=='P-01'].qty`) sont admis : ils évitent de dépendre de l'ordre d'un tableau.
- Une vérification porte par défaut sur le **dernier échange de l'étape** ; `from: <action>` en désigne un autre (ADR-017 §2.4).

#### Cibles web : sémantiques seulement

**Choix du porteur.** Une cible web s'exprime **uniquement** par un localisateur sémantique :

| Localisateur | Correspondance Playwright |
|---|---|
| `role` et `name` | `getByRole(role, { name, exact: true })` |
| `label` | `getByLabel` |
| `text` | `getByText` |
| `testId` | `getByTestId` |
| `placeholder`, `altText`, `title` | `getByPlaceholder`, `getByAltText`, `getByTitle` |

- **Correspondance exacte** des noms et des textes par défaut : une correspondance partielle élargirait la cible.
- **Restriction à un conteneur** par `within`, lui-même sémantique et soumis à la règle « exactement un élément » (chaînage de localisateurs Playwright).
- **Ni CSS ni XPath.** Un élément sans rôle accessible, sans libellé, sans texte propre et sans identifiant de test **n'est pas désignable** : la vérification est « non vérifiable (cible non désignable) », et la vue de revue indique quel élément manque de sémantique. Le remède est d'ajouter un identifiant de test dans l'application.

Propriétés d'un élément : `text`, `value`, `visible`, `checked`, `enabled`, `attribute` (avec `name`), `count`. Cibles de page : `{ page: url }`, `{ page: title }`.

### 2.5 Opérateurs et comparaisons

| Opérateur | Sens | Bruno | Playwright |
|---|---|---|---|
| `equals` | Égalité typée (§2.6) | `equals` | `toHaveText`, `toHaveValue`, `toHaveURL`, `toBeVisible`… |
| `contains` | Le texte contient la valeur ; **interdit sur un nombre** | `contains` | `toContainText` |
| `matches` | Expression régulière (syntaxe ECMAScript) | `matches` | `toHaveText(/…/)` |
| `exists` | La cible désigne exactement un élément | `isDefined` | `toHaveCount(1)` |
| `absent` | La cible ne désigne aucun élément | `isUndefined` | `toHaveCount(0)` |
| `greaterThan`, `greaterOrEqual`, `lessThan`, `lessOrEqual` | Comparaison numérique | `gt`, `gte`, `lt`, `lte` | Lecture de la valeur, puis comparaison |

Les noms des opérateurs Bruno sont ceux de sa documentation. La syntaxe exacte des fichiers de collection relève de D22. Tout opérateur se traduit aussi en test JavaScript avec Chai côté Bruno, ce qui couvre les cibles à filtre.

**`contains` est interdit sur un nombre** : « 120 » est contenu dans « 1 120,00 € ».

### 2.6 Comparaisons typées

Le type de la comparaison suit le **type YAML de la valeur attendue** :

| Valeur attendue | Comparaison |
|---|---|
| Texte | Espaces normalisés de part et d'autre : tout espace Unicode (y compris insécable et fine insécable) devient une espace, les espaces consécutives sont réduites, le texte est rogné. Casse respectée |
| Nombre | Égalité exacte, sans tolérance. Sur une page web, le texte est lu comme un nombre selon la **langue déclarée par le projet** (« 1 234,50 € » vaut 1234.5). Un texte qui ne contient pas exactement un nombre rend la vérification **non vérifiable (valeur imprécise)** : la cible doit être plus précise |
| Booléen | Propriétés `visible`, `checked`, `enabled` |

> ⚠ **Précisé par [ADR-022](ADR-022-cristallisation.md) §2.3** : une valeur JSON d'API se compare **strictement**, comme dans Bruno. La normalisation des espaces vaut pour le texte lu sur une page web, et porte exactement sur la classe `\s` des expressions régulières JavaScript.

### 2.7 Évaluation des vérifications web : avec attente

Une page évolue après une action. Comme le fait Playwright, le harness évalue une vérification web **en la réessayant jusqu'à ce qu'elle soit conforme ou qu'un délai expire** (5 secondes par défaut, réglable par le projet). La preuve est l'état de la page au moment où l'évaluation conclut. Les vérifications d'API, elles, portent sur une réponse figée.

Cette règle aligne le harness sur le comportement des tests cristallisés : un écart que Playwright n'aurait pas vu n'apparaît pas au run.

### 2.8 Variables et données de test

**Variables.** Une action peut capturer une valeur :

- d'une réponse d'API, par JSONPath (`capture: { orderId: $.id }`) ;
- d'un élément web, par une cible.

On la réutilise ensuite en `{{orderId}}`, comme dans Bruno. Une variable ne peut servir qu'après l'étape qui la capture.

**Les actions s'écrivent avec leurs variables.** L'agent transmet l'action telle qu'elle figure dans la formalisation ; **le harness substitue** les variables et les générateurs au moment de l'exécution. Les valeurs effectives figurent dans la preuve. Les identifiants d'authentification ne figurent jamais dans une formalisation : le harness les injecte à partir des références de la configuration (G1).

**Données de test : fixes, avec des générateurs d'unicité.** *Choix du porteur.* Les données sont écrites dans la formalisation. Deux générateurs couvrent ce qui doit changer d'un run à l'autre :

| Générateur | Valeur |
|---|---|
| `{{$unique}}` | Suffixe court, unique à chaque tentative |
| `{{$date(+3d)}}` | Date relative au jour du run, au format ISO |

Le **préfixe réservé** aux données de l'agent (ADR-003 §3.1) est déclaré dans la configuration, par environnement, et disponible en `{{$prefix}}`.

**Valeurs attendues issues d'une capture.** Une valeur capturée peut désigner (une cible, un chemin, une action). Employée comme **valeur attendue**, elle ferait d'une observation un oracle. Elle est donc **signalée** à la validation, comme une valeur absente du texte du cas (ADR-017 §2.5).

### 2.9 Conformité des actions sur une formalisation figée

Les critères annoncés par ADR-017 §2.6 :

| Surface | Une action est conforme si… |
|---|---|
| **API** | même outil, même méthode, même chemin, mêmes paramètres, même corps et mêmes en-têtes déclarés, **comparés avant substitution** des variables. L'authentification, injectée par le harness, est hors comparaison |
| **Web** | même outil, même cible, même valeur |

**Actions web non formalisées.** *Choix du porteur.* Sur une formalisation figée, quatre **actions neutres** restent admises sans figurer dans la formalisation : **attendre, défiler, survoler, touche Échap**. Elles sont tracées. Tout autre clic ou saisie non formalisé est refusé (ADR-017 §2.6). Une action nécessaire au parcours, même neutre (un survol qui ouvre un menu, une bannière à fermer), **doit être formalisée** : une action neutre non formalisée ne passe pas dans le test cristallisé.

### 2.10 Vérifications par jugement

Une vérification de type `judgment` porte un **critère** en langage naturel et une **cible** facultative, qui oriente le regard et apparaît en évidence dans la preuve. Elle n'a ni opérateur ni valeur. Elle est jugée par `etape.juger` (ADR-017 §2.9) et rend le verdict mixte.

### 2.11 Versions du schéma

Chaque fichier déclare la version de son schéma. Le harness refuse une version inconnue, avec un message qui dit quoi faire (ADR-014 §2.6). Une évolution du schéma qui **préserve le sens** s'accompagne d'une migration mécanique des fichiers. Une évolution qui **change le sens** invalide les formalisations concernées, qui repassent à la validation.

---

## 3. Conséquences

### 3.1 La sémantique devient une exigence de testabilité

Sans CSS ni XPath, une application peu accessible donnera des « non vérifiables (cible non désignable) » à l'étape web du pilote. Le remède est d'ajouter des identifiants de test, ou mieux des rôles et des libellés, dans l'application. C'est un coût pour le projet. Mais le projet pilote appartient au porteur, et ce coût améliore à la fois l'accessibilité et la robustesse des tests cristallisés. Ces non vérifiables comptent dans le plafond de 20 % de non concluants (ADR-003) : **un audit rapide de la sémantique des écrans visés** est recommandé en préparation de l'étape web.

### 3.2 La normalisation du harness doit être celle du test cristallisé

Le harness normalise les espaces Unicode, alors que la documentation de Playwright ne dit rien des espaces insécables. Si les deux règles diffèrent, un texte jugé conforme au run peut faire échouer le test cristallisé. D22 doit garantir l'**équivalence**, par exemple en générant des expressions régulières tolérantes aux espaces. L'application témoin doit contenir des montants formatés en français pour l'éprouver.

### 3.3 Une formalisation lisible, mais dense

Une formalisation complète est longue : le testeur ne la lit pas en YAML. La vue de revue la présente en clair, attendu → vérification → cible (ADR-015 §2.5). Le YAML est relu par le porteur, sur la branche, comme du code.

### 3.4 Trois raisons de « non vérifiable »

| Raison | Origine |
|---|---|
| Cible ambiguë | Plusieurs éléments désignés |
| Cible non désignable | Aucun localisateur sémantique possible |
| Valeur imprécise | Texte sans nombre unique pour une comparaison numérique |

Elles s'ajoutent à « action non conforme » (ADR-017 §3.5). Toutes conduisent au niveau 5 de la règle de verdict (non concluant). La raison est affichée dans la vue pour orienter la correction.

### 3.5 Une configuration en anglais

Les sections de la configuration définies par ADR-014 §2.2 en français s'écrivent en anglais dans le fichier (`environments`, `data`, `autonomy`, `budgets`…). La configuration gagne trois réglages : la **langue** de lecture des nombres, le **délai** d'attente des vérifications web, et le **préfixe réservé** par environnement.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Clés en français** | Une correspondance de plus à maintenir ; le code, Bruno et Playwright sont en anglais |
| **CSS toléré et signalé** | Cible fragile ; le porteur préfère rendre l'application testable |
| **XPath** | Fragile et illisible pour un testeur |
| **Données toujours fixes** | Imposerait une remise en état complète avant chaque run, et des collisions sur les champs uniques |
| **Données choisies par l'agent à chaque run** | La conformité des actions ne pourrait plus porter sur les valeurs |
| **Actions web strictes** | Un parcours qui dépend d'un aléa d'affichage échouerait |
| **Toutes les actions web admises** | La conformité ne garantirait plus que le parcours validé a été suivi |
| **Tous les opérateurs de Bruno** | Une surface plus large à traduire, évaluer et relire, sans besoin identifié |
| **JSON Pointer** | Désigne par position dans les tableaux, donc dépend de leur ordre |
| **Tolérance numérique** | Masquerait des défauts d'arrondi ; aucun besoin identifié |
| **Évaluation web sur un instantané unique** | Faux écarts sur les pages qui se mettent à jour ; divergence avec Playwright |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-014** Intégration | Configuration en anglais ; langue, délai web et préfixe réservé ajoutés ; contenu de la formalisation précisé |
| **ADR-015** Surface | Signalements « valeur issue d'une capture » et raisons de « non vérifiable » affichées ; formalisation présentée en clair |
| **ADR-017** Cycle | Critères de conformité fixés ; actions neutres admises ; `etape.verifier` évalue avec attente sur le web |
| **D22** Cristallisation | Cible Bruno en YAML ; correspondance des opérateurs ; équivalence de la normalisation des espaces ; générateurs traduits en variables dynamiques ou en scripts |
| **D23** Application témoin | Écrans sémantiques ; un élément volontairement non désignable ; montants formatés en français ; texte attendu présent ailleurs sur la page |

---

## 6. Points ouverts

1. **Syntaxe des assertions dans les collections YAML de Bruno** : à établir en D22, avec la traduction des filtres JSONPath vers `res('…')` ou vers Chai.
2. **Espaces insécables dans `toHaveText`** : comportement non documenté, à éprouver sur l'application témoin (§3.2).
3. **Code de sortie de `bru run` en cas d'échec** : non documenté ; à vérifier pour les rejeux (D22, D24).
