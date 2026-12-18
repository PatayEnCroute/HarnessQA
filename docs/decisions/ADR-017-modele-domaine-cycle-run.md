# ADR-017 · D17 : Modèle de domaine et cycle d'un run

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 18/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §3 · [ADR-004](ADR-004-role-llm-verdict.md) · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-007](ADR-007-contrat-outil-gouvernance.md) · [ADR-011](ADR-011-modele-economique.md) · [ADR-015](ADR-015-surface-interaction-testeur.md) · [ADR-016](ADR-016-correction-hotes-agentiques.md) |
| **Précise** | ADR-004 (écart reproduit, préconditions, motifs de verdict) · ADR-001 §3.2 (cristalliser l'attendu, pas l'observé) |

---

## 1. Contexte

ADR-004 a fixé le mécanisme du verdict : le LLM formalise, le harness vérifie sur la preuve brute, selon une règle ordonnée. ADR-015 a ajouté la rétention du verdict jusqu'à la validation humaine.

Or le harness ne voit que des **appels d'outils MCP indépendants les uns des autres** (ADR-016). Si rien ne relie ces appels, « le harness calcule le verdict » reste une intention : l'agent pourrait sauter la ré-exécution, rattacher une vérification à la mauvaise preuve, ou fixer une valeur attendue après avoir vu l'écran.

D17 devait fixer les entités, le cycle d'un run, sa machine à états, et trancher quatre arbitrages :

- qui rejoue une formalisation figée ;
- quand les valeurs attendues sont fixées ;
- ce qu'est un écart « reproduit » ;
- si plusieurs runs peuvent tourner en même temps.

---

## 2. Décision

### 2.1 Entités

| Entité | Contenu principal | Où elle vit |
|---|---|---|
| **Cas** | Identifiant, version, préconditions, étapes, attendus | Gestion de tests (pack) ; copie et empreinte dans la trace |
| **Formalisation** | Cas et version, étapes, statut (brouillon, validée, invalidée), validateur, empreinte | Brouillon : stockage du harness · Validée : fichier du dépôt du projet (ADR-014) |
| **Étape de formalisation** | Attendu d'origine, actions, vérifications. L'**étape 0** porte les préconditions (§2.8) | Dans la formalisation |
| **Vérification** | Type (déterministe ou jugement), cible, opérateur, valeur attendue ou critère | Dans la formalisation ; format en D18 |
| **Session d'hôte** | Identifiant, hôte et version, modèle (ou « non déterminé »), répertoire, début | Stockage |
| **Run** | Cas, formalisation, session, environnement, état, consommation des budgets | Stockage |
| **Tentative** | Numéro (1 ou 2), résultats d'étapes | Stockage |
| **Preuve** | Type, empreinte, expurgation appliquée, cible mise en évidence, étape et tentative | Fichiers adressés par empreinte, métadonnées en stockage |
| **Résultat de vérification** | Conforme · Écart · Non vérifiable, par vérification et par tentative | Stockage |
| **Verdict** | Valeur et motif, nature, statut, références | Stockage |
| **Décision de politique, approbation, enregistrement de validation, désaccord, alerte, entrée de mémoire** | Définis par ADR-005, ADR-008 et ADR-015 | Stockage |

Le schéma de stockage relève de D21.

**Tout l'état d'un run vit dans le stockage**, jamais dans la seule mémoire du serveur MCP. Le serveur peut ainsi redémarrer sans perdre un run, et plusieurs processus (sessions, lanceur d'évaluations) partagent le même état, y compris les verrous (§2.10).

### 2.2 Le cycle d'un run

Le cycle est **le même pour l'API et le web**. Il se construit étape par étape :

```
Agent                                       Serveur MCP
cas.lire(id)                          ──►   cas et version, balisés « validé »
run.demarrer(cas, environnement)      ──►   verrou de l'environnement, run R, tentative 1,
                                            formalisation validée chargée s'il y en a une
  (ou cas.signaler_ambiguite)         ──►   verdict 0 « non exécutable », run clos
pour chaque étape, à partir de l'étape 0 :
  etape.ouvrir(R, étape, valeurs)     ──►   valeurs attendues engagées (§2.5)
  outils d'action (api.requete…)      ──►   action contrôlée (§2.6), exécutée, preuve capturée
  outils d'observation                ──►   libres (C0)
  etape.verifier(R, cibles)           ──►   preuve finale capturée, vérifications évaluées
  etape.juger(R, vérification, …)     ──►   jugement LLM marqué (§2.9)
run.terminer(R)                       ──►   écart ? → ré-exécution exigée (§2.7)
                                            sinon règle d'ADR-004 : verdict calculé, retenu
                                      ◄──   « run terminé, en attente de validation humaine »
```

Les noms d'outils sont provisoires ; ils seront fixés à l'implémentation.

| Outil | Classe | Rôle |
|---|---|---|
| `cas.lire` | C0 | Lire le cas et sa version, par le pack de gestion de tests |
| `cas.signaler_ambiguite` | C0 | Déclarer un attendu ambigu : verdict 0, run clos |
| `run.demarrer`, `run.rejouer`, `run.terminer` | C0 | Ouvrir un run, ouvrir la tentative 2, clore une tentative |
| `etape.ouvrir`, `etape.verifier`, `etape.juger` | C0 | Engager, vérifier, juger les vérifications d'une étape |
| Outils d'action (`api.requete`, `web.cliquer`…) | C1 | Agir sur l'application ; preuve rattachée à l'étape ouverte |
| Outils d'observation (`web.instantane`…) | C0 | Observer sans agir |
| Outil de remise en état déclaré par le projet | C1 | Remettre en état les données réservées |

La classe C0 des outils de cycle s'entend ainsi : ils n'écrivent que dans le stockage du harness, jamais dans l'application ni dans un référentiel.

### 2.3 Machine à états

| État | Appels admis côté agent | Sortie |
|---|---|---|
| **Ouvert** | `etape.ouvrir` (étape 0 d'abord), `cas.signaler_ambiguite` | → En cours, ou Clos (verdict 0) |
| **En cours** (tentative n) | Ouvrir, agir, observer, vérifier, juger, dans l'ordre des étapes ; `run.terminer` | → Ré-exécution exigée (écart en tentative 1), ou Terminé |
| **Ré-exécution exigée** | Remise en état des données, `run.rejouer` | → En cours (tentative 2) |
| **Terminé** | Aucun | Verdict calculé et retenu ; validation dans la vue (ADR-015) |
| **Interrompu** | Aucun | Erreur du harness (§2.11) |

**Règles de séquence :**

- les étapes s'exécutent **dans l'ordre** de la formalisation, une seule ouverte à la fois ;
- un outil d'action n'est admis que **dans une étape ouverte** ;
- `etape.verifier` **clôt** l'étape ;
- une étape non ouverte quand la tentative se termine a ses vérifications « non vérifiables » ;
- un appel hors séquence est **refusé** par une erreur typée qui dit quel appel est attendu.

### 2.4 Liaison vérification ↔ preuve : par l'étape

Chaque vérification appartient à une étape. Elle est évaluée sur ce que le **harness a capturé pendant cette étape** : les échanges des actions de l'étape, et l'état de la page capturé au moment de `etape.verifier`. Pour l'API, la vérification porte par défaut sur le dernier échange de l'étape ; sa cible peut en désigner un autre (format en D18).

**L'agent ne désigne jamais une preuve.**

### 2.5 Valeurs attendues engagées avant d'agir

**Choix du porteur.** Lors d'une première exécution, l'agent déclare les vérifications d'une étape **à son ouverture, avant ses actions** :

- le type, l'opérateur et la **valeur attendue** pour une vérification déterministe ;
- le **critère** pour un jugement LLM.

Ces éléments sont figés pour toute la durée du run. La **cible** peut être précisée au moment de `etape.verifier`, car un parcours web s'explore. L'agent ne peut donc pas recopier ce que l'application affiche : la règle « on cristallise l'attendu, pas l'observé » (ADR-001 §3.2) est tenue **par construction**, et pas seulement par la relecture humaine.

**Signalement.** Le harness signale toute valeur attendue **absente du texte du cas**. Ce signalement ne bloque pas, car une valeur peut être légitimement déduite du cas (un total calculé, par exemple). Il est affiché dans l'écran de validation de la formalisation (ADR-015).

Sur une formalisation validée, les valeurs viennent du fichier : `etape.ouvrir` ne prend que l'identifiant de l'étape, et l'agent ne peut pas les modifier (plafond n°1).

### 2.6 Rejeu d'une formalisation figée : par l'agent

**Choix du porteur : option A.** L'agent pilote l'application à chaque run, y compris sur une formalisation validée. Le harness contrôle que ses actions suivent la formalisation :

- chaque outil d'action est comparé à l'**action suivante** de l'étape : même outil, même cible, mêmes valeurs, après substitution des variables ;
- une action différente est **refusée** sans être exécutée, et l'erreur indique l'action attendue ;
- les **outils d'observation** (C0) restent libres ;
- une étape vérifiée sans toutes ses actions formalisées a ses vérifications « non vérifiables », avec le motif « **action non conforme** ».

Les critères exacts de conformité, et la tolérance éventuelle d'actions web non formalisées (fermer une bannière, attendre un chargement), relèvent de D18.

**Réexamen.** L'option B, un rejeu par le harness seul, sans LLM, est **réexaminée au bilan de l'étape 1**, avec les mesures de coût et de constance. Elle exigerait d'amender ADR-001 §6 (point 2), qui écarte un format de test exécutable.

### 2.7 Ré-exécution et écart reproduit

Une tentative 1 qui compte au moins un écart (hors étape 0) passe à l'état « ré-exécution exigée ». L'agent remet les données réservées en état, puis ouvre la tentative 2 par `run.rejouer`. La tentative 2 rejoue **la même formalisation** : celle du brouillon, figée pour la durée du run, ou la formalisation validée.

**Choix du porteur : un écart est reproduit si la même vérification est en écart aux deux tentatives.**

| Tentative 1 | Tentative 2 | Verdict (ADR-004 §2.5) |
|---|---|---|
| Écart sur V | Écart sur V | **Échoué** |
| Écart sur V | Pas d'écart sur V | **Non concluant : instable** |
| Écart sur V | Écart sur W seulement | **Non concluant : instable** |
| Écart | Tentative 2 non faite (budget, remise en état impossible) | **Non concluant (ré-exécution non faite)** |

Une tentative se poursuit autant que possible après un écart : les écarts suivants sont aussi une information.

### 2.8 Préconditions : l'étape 0

Les préconditions du cas forment une **étape 0**, formalisée et vérifiée comme les autres. Un écart à l'étape 0 donne « **bloqué : précondition non satisfaite** », jamais « échoué », et n'entraîne pas de ré-exécution (ADR-003 §3.1). L'agent peut remettre les données en état et démarrer un nouveau run.

### 2.9 Jugement LLM

`etape.juger(R, vérification, conforme | écart, justification)` n'est admis que pour une vérification déclarée de type **jugement**. Il est appelé après la capture de la preuve de l'étape. Son résultat est marqué comme jugement et rend le verdict **mixte** (ADR-004 §2.2). À la tentative 2, le jugement est refait.

### 2.10 Un seul run actif par environnement

**Choix du porteur.** Un **verrou** par projet et par environnement, tenu dans le stockage, empêche deux runs simultanés. La remise en état des données réservées d'un run ne peut donc pas casser un autre run.

- `run.demarrer` est refusé si le verrou est pris ; l'erreur désigne le run qui le détient.
- Le verrou est libéré quand le run est terminé, clos ou interrompu.
- Un run resté sans activité au-delà de son budget de durée est déclaré interrompu au démarrage suivant, et son verrou est libéré.

Les évaluations sur l'application témoin s'exécutent donc **en séquence** sur une même instance. Plusieurs instances, chacune déclarée comme un environnement distinct, permettraient plus tard de paralléliser sans changer la règle.

### 2.11 Runs interrompus

Un run laissé ouvert (session fermée, quota atteint, panne) est clos comme « **erreur du harness (run interrompu)** » : il n'est ni validé, ni publié, ni compté dans les taux, et il est relancé (ADR-011 §2.4). Quand l'hôte signale l'épuisement du quota, en particulier dans un passage d'évaluation, le motif devient « quota atteint ».

### 2.12 Session d'hôte et références du verdict

Le verdict doit porter l'hôte et le modèle, avec leurs versions (ADR-004, ADR-016). Le serveur MCP ne reçoit pas ces informations, et Claude Code ne lui transmet pas l'identifiant de session. Mécanisme retenu :

1. **Au démarrage de session**, un crochet enregistre la session dans le stockage : identifiant, hôte et version, modèle quand l'hôte le fournit, répertoire.
2. **Avant chaque appel d'un outil du harness**, un crochet **injecte l'identifiant de session** dans les paramètres de l'appel. Il écrase toute valeur fournie par l'agent. Ce crochet bloque en cas de panne.
3. **Le serveur MCP refuse tout appel sans session connue.** C'est aussi la preuve que les crochets de l'hôte sont actifs : un hôte lancé sans eux (`--bare`, crochets désactivés) ne peut pas exécuter de run.
4. Sans modèle fourni, la référence indique « **modèle non déterminé** ». Un changement de modèle en cours de session n'est pas détecté : c'est une **limite documentée**. En évaluation, le lanceur relève le modèle dans le flux de l'hôte (`stream-json`), et cette valeur fait foi.

---

## 3. Conséquences

### 3.1 Sur une formalisation figée, l'agent a peu de latitude

L'agent suit les actions formalisées dans l'ordre ; seules l'observation et la conduite de l'interface lui restent. La surface de faux vert se concentre sur la **première exécution**, dont la formalisation est validée par un humain. C'est l'effet recherché. Cela rend aussi l'option B tentante : le bilan de l'étape 1 dira, chiffres en main, si l'agent apporte encore quelque chose au rejeu.

### 3.2 Une définition stricte de l'écart produit plus d'« instables »

En recette partagée, des interférences peuvent produire des écarts différents d'une tentative à l'autre. Ils donnent « non concluant : instable » plutôt qu'« échoué ». C'est conforme à la priorité donnée à la prudence, mais ces verdicts comptent dans le plafond de 20 % de non concluants (ADR-003). Si ce plafond est dépassé à cause des interférences, la solution de repli reste l'environnement dédié (ADR-003 §3.1).

### 3.3 Formaliser avant d'agir fait remonter l'ambiguïté plus tôt

L'agent doit tirer ses valeurs attendues du seul texte du cas. Un attendu flou se révèle donc dès la formalisation, ce qui sert le contrôle d'exécutabilité (ADR-002 §3.5). En contrepartie, les valeurs légitimement déduites sont signalées et demandent un regard de plus à la validation.

### 3.4 Des évaluations plus longues

Un run à la fois par environnement rend séquentiels les passages d'évaluation (cas × défauts × 3 exécutions). Leur durée est à mesurer dès le premier incrément ; la planification hors des heures de travail (ADR-011 §2.5) l'absorbe.

### 3.5 Trois nouveaux motifs de verdict

Ils s'ajoutent à ceux d'ADR-004 et d'ADR-011, sans changer les niveaux de la règle :

| Motif | Niveau (ADR-004 §2.5) |
|---|---|
| Non concluant (action non conforme) | 5 |
| Non concluant (ré-exécution non faite) | 5 |
| Erreur du harness (run interrompu) | 4 |

### 3.6 La corrélation de session repose sur un mécanisme à éprouver

La documentation de Claude Code décrit la réécriture des paramètres d'un appel par un crochet (`updatedInput`), sans la mentionner explicitement pour les outils MCP. Elle est à **éprouver au premier incrément**. Repli : rattacher le run à la dernière session ouverte dans le répertoire QA. Le porteur étant seul et le répertoire dédié (Conception technique 01 §4.2), l'ambiguïté est rare, et elle est détectée quand deux sessions sont actives. Le repli perd la preuve de l'activité des crochets à chaque appel ; le serveur vérifie alors au moins qu'un crochet de démarrage a enregistré une session dans son répertoire.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Rejeu par le harness seul (B)** | Amende ADR-001 ; réexaminée au bilan de l'étape 1 avec les mesures |
| **B pour l'API, A pour le web (C)** | Deux régimes à construire et à maintenir |
| **Valeurs attendues fixées au moment de vérifier** | La validation humaine resterait le seul rempart contre une valeur recopiée de l'écran |
| **Écart reproduit : au moins un écart à chaque tentative** | Compterait comme reproduits des écarts différents, que des interférences peuvent expliquer |
| **Runs parallèles sur un environnement** | Remises en état concurrentes des données réservées |
| **L'agent désigne la preuve d'une vérification** | Ouvre la voie à l'ancrage sur la mauvaise preuve |
| **Formalisation complète avant exécution pour l'API** | Deux cycles ; l'engagement des valeurs à l'ouverture de l'étape apporte la même protection |
| **Réutiliser un brouillon non validé d'un run à l'autre** | Contournerait la validation ; chaque run sans formalisation validée formalise à nouveau |
| **État du run dans la mémoire du serveur MCP** | Perdu au redémarrage ; non partagé entre processus |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-004** Verdict | Écart reproduit = même vérification ; préconditions en étape 0 ; trois motifs ajoutés (§3.5) |
| **ADR-001** §3.2 | « Cristalliser l'attendu » tenu par l'engagement des valeurs avant l'action |
| **ADR-007** Outils | Outils de cycle du serveur MCP ; outils d'action contrôlés par la formalisation figée, outils d'observation libres |
| **ADR-015** Surface | Signalement « valeur absente du cas » dans l'écran de validation ; motif d'un rejet de formalisation transmis à l'agent au run suivant |
| **D18** Formalisation | Format des étapes, actions, variables, cibles et valeurs ; critères de conformité des actions ; tolérance des actions web non formalisées |
| **D19** Sécurité | Crochets d'enregistrement et d'injection de session, bloquants en cas de panne |
| **D21** Stockage | Sessions, runs, tentatives, résultats, verrous |
| **D24** Évaluation | Exécution séquentielle ; modèle relevé dans `stream-json` ; protocole de mesure de la constance |

---

## 6. Points ouverts

1. **Injection de la session par crochet sur les outils MCP** : à éprouver au premier incrément ; repli décrit au §3.6.
2. **Comportement du serveur MCP lors de `/clear` et `/model`** : non documenté, à tester. La conception tolère un redémarrage, puisque l'état vit dans le stockage.
3. **Mesure de la constance sur le projet réel** (même verdict sur 3 exécutions, ADR-003) : exécutions sur la formalisation validée, ou chacune avec sa propre formalisation ? Le choix pèse sur la charge de validation du porteur. À trancher en D24.
