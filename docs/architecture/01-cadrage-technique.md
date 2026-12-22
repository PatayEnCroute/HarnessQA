# QA Harness : conception technique

## 01 · Cadrage, architecture d'exécution et questions techniques

> **Statut** : document de travail, à challenger.
> **Aucune décision n'est prise ici.** Les décisions techniques seront tracées une à une dans le [registre](../decisions/README.md), à partir de **D17**, avec le même gabarit d'ADR.
> **Date** : 18/12/2026
> **Entrées** : les 16 ADR acceptés, en particulier [ADR-013](../decisions/ADR-013-stack-technique.md) (stack), [ADR-016](../decisions/ADR-016-correction-hotes-agentiques.md) (hôtes agentiques), [ADR-004](../decisions/ADR-004-role-llm-verdict.md) (verdict), [ADR-014](../decisions/ADR-014-contrat-integration-projet.md) (intégration) et [ADR-015](../decisions/ADR-015-surface-interaction-testeur.md) (surfaces).
>
> **Évolutions depuis la rédaction** (ce document reste l'analyse initiale ; les décisions font foi) :
> - D17 tranchée ([ADR-017](../decisions/ADR-017-modele-domaine-cycle-run.md)) : un même cycle étape par étape pour l'API et le web, tenu par une machine à états dans le stockage ; **valeurs attendues engagées avant d'agir** ; rejeu d'une formalisation figée **par l'agent** (option A), contrôlé action par action, B réexaminée au bilan de l'étape 1 ; écart reproduit = **même vérification** ; préconditions en étape 0 ; **un seul run actif par environnement** ; session et modèle injectés par crochet (à éprouver au premier incrément).
> - D18 tranchée ([ADR-018](../decisions/ADR-018-formalisation-langage-verification.md)) : fichiers YAML **en anglais** (formalisations et configuration ; l'exemple du §3.3 ci-dessous reste en français) ; une cible désigne **exactement un élément** ; cibles web **sémantiques seulement**, ni CSS ni XPath ; peu d'opérateurs (égalité, contenu, expression régulière, présence, absence, comparaison numérique ; le nombre d'éléments devient une propriété de la cible), comparaisons typées, `contains` interdit sur un nombre ; vérifications web évaluées avec attente ; données fixes et générateurs d'unicité ; actions web neutres admises sur formalisation figée.
> - D19 tranchée ([ADR-019](../decisions/ADR-019-profil-securite-hote.md)) : **confiance dans l'hôte pour ses outils natifs**, le harness garantit ce qui passe par ses outils ; **shell ouvert** (la proposition de shell fermé du §4.2 et le principe n°2 du §8 sont abandonnés ; ce qui compte pour un verdict s'exécute par un outil du harness) ; session QA dans un répertoire vide, **fichiers du projet lus et écrits par des outils du harness**, outils de fichiers natifs interdits ; **secrets en variables d'environnement**, expurgés par valeur ; scripts jetables désactivés au pilote ; deux crochets seulement (démarrage, injection de session), sans filtrage des outils natifs ; vue de revue dans un navigateur qu'aucun agent ne pilote.
> - D20 tranchée ([ADR-020](../decisions/ADR-020-code-distribution-installation.md)) : **un seul paquet**, rangé en dossiers dont les dépendances sont vérifiées en CI ; une **archive par version**, construite par la CI et jointe à la version GitHub ; installation dans le **dossier `qa-harness/` du projet**, par l'adresse de l'archive ; **pas de plugin**, `qa-harness init` génère les fichiers d'hôte dans le répertoire QA (le principe n°6 du §8 devient « aucun plugin, fichiers générés depuis la version épinglée ») ; Node 24 au minimum ; code, noms d'outils et dossiers en anglais (les noms d'outils français des §3 et §4 sont remplacés).
> - D22 tranchée ([ADR-022](../decisions/ADR-022-cristallisation.md)) : **le harness génère** requêtes, captures, assertions et référence au cas à partir de la formalisation, **l'agent intègre** aux conventions et ajoute la mise en place et le nettoyage des données, signalés dans la vue ; contrôle statique des assertions, contrôles du projet, 10 rejeux, **un mutant par assertion** ; attendus couverts seulement par un jugement affichés comme non couverts ; rejeux avec le **Bruno du projet**, en YAML ; valeurs JSON comparées strictement.
> - D21, D23 et D24 acceptées en bloc, comme défauts mis à jour ([ADR-021](../decisions/ADR-021-stockage-traces.md), [ADR-023](../decisions/ADR-023-application-temoin.md), [ADR-024](../decisions/ADR-024-lanceur-evaluations.md)) : stockage sous `%USERPROFILE%\.qa-harness\<projet>\` (`data\` et répertoire QA `session\`), `node:sqlite` derrière une interface, journal d'événements, preuves adressées par empreinte ; application témoin de gestion de commandes, défauts activés au démarrage, **cas d'injection par le shell** ; lanceur `npx qa-harness eval`, `claude -p` en **`dontAsk`**, constance sur la formalisation validée, budget en jetons mesuré seulement en non interactif.
> - D25 tranchée ([ADR-025](../decisions/ADR-025-ordre-construction.md)) : construction **par couches** (le squelette vertical du §0, du §8 et du §9.1 n'est pas retenu) ; **sondes** sur l'hôte et le stockage avant tout code ; un écran de validation à l'aveugle dès la couche 1 ; vue complète **avant** Bruno, parce que la cristallisation part d'une formalisation validée ; **projet réel avant la cristallisation** ; premier cycle complet à la couche 4. **La phase de conception technique est close.**

---

## 0. En une page

**Ce que les ADR fixent.** Le *quoi* est tranché : un harness branché sur des hôtes agentiques, sans boucle d'agent propre ; un serveur MCP en TypeScript qui applique la politique, masque les secrets et trace ; un verdict calculé par le harness sur preuve brute ; une vue de revue locale pour toutes les décisions humaines ; Bruno puis Playwright ; SQLite et fichiers hors du dépôt ; une configuration YAML validée par schéma.

**Ce qui reste à concevoir.** Le *comment* :

- le modèle de domaine et le **cycle d'un run** à travers des appels d'outils MCP indépendants les uns des autres ;
- le **format de la formalisation** et son **langage de vérification**, qui servent à la fois le verdict et la cristallisation ;
- la **frontière de sécurité réelle**, qui passe par l'hôte ;
- l'organisation du code, sa **distribution** et son **installation** dans un projet ;
- l'**ordre de construction**.

**Les cinq challenges principaux :**

1. **La frontière de sécurité est la configuration de l'hôte, pas le serveur MCP.** Le serveur ne voit passer que ses propres outils. G1, le secret du jeton de décision (T9), l'exécution à l'aveugle et l'intégrité des formalisations tombent tous si l'agent dispose d'un shell libre : il pourrait lire le stockage, les variables d'environnement, ou appeler la vue de revue. Sous Windows natif, le shell de Claude Code n'a **pas de bac à sable**, et interdire une commande n'empêche pas de la lancer autrement (§7). → Proposition : **shell natif fermé dans les sessions QA**. Tout ce qui doit s'exécuter (rejouer Bruno, lancer les contrôles du projet, proposer une branche) devient un outil du harness.
2. **Le langage de vérification est le contrat le plus structurant.** Il doit être évalué de façon déterministe sur la preuve brute, traduit mécaniquement en assertions Bruno et Playwright, et relu par un testeur. Trop riche, il devient un langage de test ; trop pauvre, tout bascule en jugement LLM.
3. **La cristallisation peut être déterministe pour l'essentiel.** Les assertions se génèrent à partir de la formalisation validée. Le LLM n'apporte que la structure et l'adaptation aux conventions du projet. Le harness contrôle que chaque vérification se retrouve, à l'identique, dans le test. « On cristallise l'attendu » devient vérifiable, et la mutation de l'attendu devient mécanique.
4. **Un run est un état tenu par le harness, pas une conversation.** Sans machine à états côté serveur, « le harness calcule le verdict » reste déclaratif : l'agent pourrait sauter la ré-exécution, ou rattacher une vérification à la mauvaise preuve. Le harness doit rattacher chaque vérification à une étape, et l'évaluer dès que la preuve de l'étape est capturée.
5. **L'ordre de construction d'ADR-013 §3.4 est horizontal.** Construire le noyau, puis l'application témoin, puis le pack d'hôte… retarde le premier cycle complet. Je propose un **squelette vertical** : un cas trivial de l'application témoin traverse tout le cycle (hôte → MCP → preuve → verdict retenu → validation dans la vue), puis chaque couche s'épaissit.

**Un piège propre au poste du porteur.** Sous Windows, les processus lancés par l'application de bureau Claude voient une **copie privée** de `%APPDATA%`, de `%LOCALAPPDATA%` et de la plupart des clés `HKCU`. Un stockage placé là par le serveur MCP serait invisible pour la vue de revue lancée hors de l'application (§4.4).

---

## 1. Ce qui est figé

Exigences techniques déjà tranchées, regroupées par thème. Elles ne se rediscutent pas ici.

| Thème | Exigence | Source |
|---|---|---|
| **Nature** | Aucune boucle d'agent, aucun appel de modèle, aucune clé d'API | ADR-016 |
| | TypeScript sur Node.js ; Angular pour la vue ; Vitest | ADR-013 |
| **Outils** | Serveur MCP, point de passage unique des outils du harness : politique, masquage, trace | ADR-013, G2 |
| | Contrat à 12 champs ; une classe absente vaut C3 ; une recette est déterministe | ADR-007, ADR-005 |
| | Catalogue exposé filtré par la politique ; aucun outil de décision humaine côté agent | ADR-007, ADR-015 |
| **Politique** | Matrice C0–C3 × environnement, profils N0–N4, noyau dur n°1, 3, 4, 7, 8 ; refus par défaut ; jamais d'exécution par expiration | ADR-005 |
| | Budgets par run : durée, actions, part de quota (en jetons sur Claude Code) | ADR-011 |
| **Verdict** | Règle ordonnée 0 à 6, motifs « budget atteint » et « quota atteint » ; nature, statut, références | ADR-004, ADR-011 |
| | Évaluation sur la preuve brute ; une preuve par attendu ; rejouer avant « échoué » | ADR-004 |
| | Vérification avec sa cible, montrée dans la preuve ; formalisation figée par version de cas | ADR-004 |
| | Verdict retenu tant qu'une validation à l'aveugle est attendue | ADR-015 |
| **Preuves et traces** | Preuves brutes expurgées, empreintes SHA-256, 90 jours ; manifeste côté harness, avec les versions de l'hôte et du modèle | ADR-008, ADR-009, ADR-013 |
| | Prétraitement des sorties ; réduction signalée, jamais de troncature silencieuse | ADR-008, ADR-013 |
| | Fichiers et SQLite, hors du dépôt, hors de portée de l'agent, emplacement vérifié au démarrage | ADR-013, ADR-014, ADR-016 |
| **Sécurité** | G1 secrets par référence, résolus dans les outils · G3 liste blanche de domaines · G4 contenu observé balisé · G5 compte dédié | ADR-009 |
| | Démarrage refusé en mode de contournement des permissions | ADR-016 |
| **Projet** | Dossier dédié dans le dépôt du projet ; YAML validé par JSON Schema ; démarrage refusé si invalide, avec un message utile | ADR-014 |
| | Formalisations écrites sur branche par le harness, testeur auteur ; enregistrement de validation exigé à l'exécution | ADR-015 |
| **Écosystème** | Azure DevOps en lecture au pilote ; pack de gestion de tests par fichiers pour l'application témoin | ADR-006, ADR-014 |
| | Tests cristallisés sans dépendance au harness, avec une référence au cas (identifiant, version, formalisation) | ADR-006 |
| **Hôtes** | Plugin Claude Code : serveur MCP, skills, sous-agents, crochets bloquants en cas de panne ; permissions livrées dans le dépôt | ADR-013 |
| | Plugin Antigravity minimal, catalogue sobre (20 000 jetons) | ADR-013, ADR-016 |
| **Évaluation** | Lanceur qui pilote `claude -p` et `agy -p`, mode d'exécution fixé explicitement ; planificateur du système | ADR-010, ADR-013, ADR-016 |
| | Application témoin web + API, défauts activables, état réinitialisable | ADR-010 |
| **Distribution** | Paquet npm à version exacte, récupéré par étiquette Git depuis GitHub ; aucune donnée de l'entreprise dans le dépôt du harness | ADR-013 |

---

## 2. Architecture d'exécution

### 2.1 Quatre processus, un stockage, aucun service permanent

```
Hôte (Claude Code, interactif ou claude -p)
 ├─ plugin qa-harness : skills, sous-agents, crochets, déclaration du serveur MCP
 ├─ crochets ────► qa-harness hook      processus court, à chaque événement
 └─ outils MCP ──► qa-harness mcp       processus enfant (stdio), le temps de la session
                         │
                         ▼
             ┌────────────────────────┐
             │ Stockage du harness    │ ◄── qa-harness review   lancé par l'humain :
             │ SQLite + preuves       │                         serveur local + vue Angular
             │ hors du dépôt,         │
             │ hors de portée de      │ ◄── qa-harness eval     lancé par le planificateur :
             │ l'agent                │                         application témoin, claude -p
             └────────────────────────┘
```

| Processus | Lancé par | Rôle | Durée de vie |
|---|---|---|---|
| `qa-harness mcp` | L'hôte, via le plugin | Outils, politique, preuves, vérifications, verdict | La session de l'hôte |
| `qa-harness hook` | Les crochets de l'hôte | Contrôle d'intégrité au démarrage, filtrage des outils natifs | Un événement |
| `qa-harness review` | **L'humain**, depuis son terminal ou un raccourci | Vue de revue, décisions humaines, écriture des formalisations validées | Tant que l'humain la garde ouverte |
| `qa-harness eval` | Le planificateur du système, ou le porteur | Suites d'évaluation | Un passage |

**Propositions :**

- **Un seul exécutable**, avec des sous-commandes (`mcp`, `hook`, `review`, `eval`, `check`) : une seule version à épingler, un seul point d'entrée.
- **Aucun service permanent.** Le serveur MCP et la vue ne se parlent pas : ils partagent le stockage. La vue inscrit une décision (validation, approbation), le serveur la lit au prochain appel. SQLite en mode WAL accepte plusieurs processus, avec des écritures sérialisées.
- **La vue est lancée par l'humain**, ni par l'agent, ni par le serveur MCP. Elle survit à la session de l'hôte, sert aussi après un run en CI, et son jeton de décision ne naît jamais dans un processus que l'agent observe (T9).
- **Le plugin reste mince.** Il déclare le serveur MCP en appelant la version du harness **installée dans le projet**, qui porte toute la logique : la version épinglée par le projet est celle qui s'exécute. Au démarrage, le serveur vérifie que la version du plugin et celle du paquet concordent.

### 2.2 Le serveur MCP

Chaque appel d'outil suit le même chemin :

```
appel reçu
  → run courant et séquence attendue          machine à états (§3.2)
  → décision de politique                     matrice, noyau dur, budgets → tracée
  → approbation requise ?                     file d'approbations, réponse « en attente »
  → exécution                                 secrets résolus ici seulement (G1), domaine vérifié (G3)
  → preuve brute                              expurgée, empreinte, stockée
  → vérifications de l'étape                  moteur de vérification
  → sortie                                    prétraitée, réduction signalée, contenu observé
                                              balisé (G4), alertes persistantes rappelées
  → événement de trace
```

**Au démarrage**, le serveur charge et valide la configuration, puis contrôle : stockage hors du projet et interdit à l'agent, configuration de l'hôte intacte, absence du mode de contournement, concordance des versions, correspondance entre formalisations validées et enregistrements de validation.

**Rester sous les limites de sortie de l'hôte.** Claude Code plafonne une sortie d'outil MCP à 25 000 jetons par défaut. Au-delà de 50 000 caractères, il range la sortie dans un fichier que l'agent lit à la demande, hors du contrôle du harness. Le prétraitement doit donc ramener chaque sortie sous ces seuils lui-même, en signalant la réduction.

**Refuser de démarrer, mais visiblement.** Un serveur MCP qui s'arrête n'apparaît, côté hôte, que comme « serveur en échec », et son message se perd dans les journaux. Or ADR-014 §3.2 exige des messages qui disent quoi, où et pourquoi. Proposition : en cas d'échec, le serveur **démarre en mode refus** : tous ses outils renvoient l'erreur de configuration et n'agissent pas. Le crochet de démarrage de session l'affiche aussi d'emblée.

### 2.3 Les crochets

Les règles de permission de l'hôte sont la première ligne ; les crochets sont la seconde, pour ce que les règles ne savent pas exprimer :

| Événement | Rôle |
|---|---|
| Démarrage de session | `qa-harness check` : intégrité, versions, mode de contournement ; message clair en cas d'échec |
| Avant un outil natif | Chemins calculés à partir de la configuration (stockage, `evaluation/`, `formalisations/`, code de l'application témoin) ; blocage en cas de panne |

Les outils MCP du harness n'ont pas besoin de crochet : le serveur applique lui-même sa politique.

**Par défaut, un crochet en panne laisse passer l'appel** (plantage, code de sortie inattendu, délai dépassé). Le blocage en cas de panne qu'exige ADR-013 s'obtient par l'option `"onFailure": "block"`, disponible à partir de Claude Code v2.1.295. Le contrôle de démarrage vérifie donc aussi la **version minimale de l'hôte**.

### 2.4 La vue de revue

- `qa-harness review` démarre un serveur HTTP sur `127.0.0.1`, génère le **jeton de décision en mémoire** et ouvre le navigateur sur une adresse à usage unique, échangée contre un cookie de session. Le jeton n'est jamais écrit sur disque.
- L'interface Angular est compilée avec le harness et livrée dans le paquet, comme des fichiers statiques.
- Les formalisations validées sont écrites sur une branche dédiée **sans extraction** (commandes de bas niveau de Git) : la copie de travail de l'humain n'est jamais touchée, et le testeur figure comme auteur du commit.

---

## 3. Modèle de domaine et cycle d'un run

### 3.1 Entités

| Entité | Contenu principal |
|---|---|
| **Cas** | Source (pack), identifiant, version, titre, préconditions, étapes, attendus |
| **Formalisation** | Cas et version, versions du harness et du schéma, étapes (actions, vérifications, cibles), outils, statut, validateur, empreinte |
| **Vérification** | Attendu d'origine, type (déterministe ou jugement), cible, opérateur, valeur attendue |
| **Run** | Cas, formalisation, hôte et modèle avec leurs versions, environnement, tentative, état, consommation des budgets |
| **Preuve** | Type (échange HTTP, état de page, capture, extrait de journal), empreinte, expurgation appliquée, cible mise en évidence |
| **Résultat d'étape** | Conforme · Écart · Non vérifiable, vérification, preuve |
| **Verdict** | Valeur et motif, nature, statut (proposé, validé, définitif), références |
| **Décision de politique** | Outil, classe, environnement, décision, raison |
| **Approbation, validation, désaccord, alerte, entrée de mémoire** | Objets des décisions humaines et de leur trace |

### 3.2 Le cycle d'un run, en appels d'outils

Proposition de base, pour une première exécution :

```
Agent (skill « exécuter un cas »)          Serveur MCP
cas.lire(id)                         ──►   cas et version, balisés « validé »
run.demarrer(cas, environnement)     ──►   run R, tentative 1, budgets armés
  (ou cas.signaler_ambiguite)        ──►   verdict 0 « non exécutable », retenu
etape.ouvrir(R, attendu)             ──►   étape E1 ouverte
api.requete(R, …) / web.cliquer(R, …)──►   action exécutée par le harness, preuve capturée
etape.verifier(R, vérifications)     ──►   preuve finale de l'étape capturée maintenant ;
                                           vérifications évaluées ; ajoutées au brouillon
                                           de formalisation
  … étapes suivantes
run.terminer(R)                      ──►   écart ? → ré-exécution exigée (tentative 2)
                                           sinon règle 0–6 : verdict calculé et retenu
                                     ◄──   « run terminé, en attente de validation humaine »
```

Ce cycle tient les règles d'ADR-004 par construction :

- **une vérification est liée à l'étape** dont la preuve est capturée par le harness au moment de `etape.verifier`, et non à une preuve que l'agent désignerait ;
- **la ré-exécution est exigée par la machine à états** : sans elle, un écart ne peut pas devenir « échoué » ;
- **un appel hors séquence est refusé** par une erreur typée, que l'agent sait interpréter.

**Questions à trancher (D17) :**

1. **Qui rejoue une formalisation figée ?** C'est la question la plus lourde de conséquences.

   | Option | Principe | Pour | Contre |
   |---|---|---|---|
   | **A** | L'agent pilote à chaque run ; le harness vérifie la conformité de ses actions à la formalisation | Conforme à la lettre d'ADR-004 §3.1 ; mesure bien la constance de l'agent | Coût et variabilité à chaque run |
   | **B** | Le harness rejoue seul la formalisation figée, comme une recette ; l'agent n'intervient qu'en première exécution, ou quand le rejeu échoue | Coût quasi nul, constance maximale | La formalisation devient un format exécutable, ce qu'ADR-001 §6 (point 2) avait écarté : amendement nécessaire |
   | **C** | B pour l'API, A pour le web | Les requêtes d'API se figent bien, les parcours web moins | Deux régimes à maintenir |

   **Constat** : la cristallisation exige de toute façon des actions concrètes dans la formalisation (une collection Bruno a besoin de la requête exacte). La formalisation contiendra donc, de fait, tout ce qu'il faut pour la rejouer. **Ma recommandation : A pour le pilote**, conforme aux ADR et à la mesure prévue ; B se réexamine au bilan de l'étape 1, chiffres de coût et de constance en main.
2. **Écart d'action sur formalisation figée** : si l'agent n'exécute pas l'action formalisée, le run devient « non concluant (action non conforme) ». Proposé.
3. **Remise en état des données réservées** entre deux tentatives : par un outil de préparation déclaré par le projet (C1). Proposé.
4. **Jugement LLM** : un outil dédié, `etape.juger(R, vérification, conforme | écart, justification)`, dont le résultat est marqué « jugement » et rend le verdict mixte. Proposé.

### 3.3 Formalisation et langage de vérification

Exemple, pour fixer les idées :

```yaml
schema: qa-harness/formalisation@0
cas: { source: fichiers, id: CMD-012, version: 3 }
statut: a_valider
etapes:
  - id: E1
    attendu: "La commande est créée au statut Brouillon"
    actions:
      - outil: api.requete
        requete: { methode: POST, chemin: /commandes, corps: { client: AGENT-001, lignes: [...] } }
        extraire: { commande: $.id }
    verifications:
      - id: V1
        type: deterministe
        cible: { preuve: http, chemin: $.statut }
        operateur: egal
        valeur: Brouillon
  - id: E4
    attendu: "Un message indique que la quantité doit être positive"
    verifications:
      - id: V7
        type: deterministe
        cible: { preuve: page, localisateur: { role: alert }, propriete: visible }
        operateur: egal
        valeur: true
      - id: V8
        type: jugement
        critere: Le message explique quelle quantité est invalide
        cible: { preuve: page, localisateur: { role: alert } }
```

**Propositions :**

- **Peu d'opérateurs**, choisis dans l'intersection de ce que Bruno et Playwright expriment directement : égal, contient, correspond (expression régulière), existe, absent, comparaison numérique, nombre d'éléments. Correspondance exacte à établir en D18.
- **Cibles d'API** : un chemin JSONPath (RFC 9535), restreint aux requêtes qui désignent une seule valeur ; filtres autorisés pour ne pas dépendre de l'ordre d'un tableau.
- **Cibles web** : des localisateurs Playwright par rôle, libellé, texte ou identifiant de test ; pas de CSS ni de XPath par défaut. Ils sont lisibles par un testeur et robustes.
- **Variables** extraites d'une étape et réutilisées dans les suivantes, comme le fait Bruno.
- **Langue** : les schémas que lit le testeur (configuration, formalisation) en français ; le code en anglais.

### 3.4 Le verdict, une fonction pure

Le calcul du verdict est une **fonction pure** : formalisation, résultats d'étapes par tentative, événements d'outillage, budgets → verdict, motif, nature. Elle se teste **sans hôte ni LLM**, sur des **preuves enregistrées** : un jeu de preuves capturées une fois sert ensuite de batterie de tests déterministes, y compris pour les pièges d'ancrage. C'est la partie du harness qui doit être la mieux testée, et c'est la moins chère à tester.

---

## 4. Sécurité et stockage

### 4.1 Ce que le serveur MCP ne voit pas

| Garantie | Ce qui la casserait côté hôte | Fermeture proposée |
|---|---|---|
| **G1** Secrets | Shell : lecture des variables d'environnement, d'un fichier, du coffre | Secrets dans le **coffre du système**, jamais en variables d'environnement ; shell fermé |
| **Aveugle**, traces | Lecture du stockage avec les outils de fichiers | Stockage hors du projet ; lecture interdite par les règles de l'hôte et par le crochet |
| **T9** Décision humaine | Appel de la vue depuis le shell ou la récupération web ; lecture du jeton | Shell fermé ; récupération web fermée (aucune règle documentée pour viser l'adresse locale seule) ; jeton en mémoire de la vue seulement |
| **Plafond n°4** Formalisations | Écriture directe dans `formalisations/` | Écriture interdite ; enregistrement de validation exigé à l'exécution (ADR-015) |
| **Plafond n°8** Droits | Écriture dans `.claude/` ou dans la configuration du harness | Écriture interdite ; contrôle d'intégrité au démarrage |
| **Vérités d'évaluation** | Lecture de `evaluation/` ou du code de l'application témoin | Lecture interdite |
| **G3** Domaines | Shell, récupération web, navigateur natif | Fermés dans les sessions QA ; seuls les outils du harness joignent l'application |

### 4.2 Proposition : des sessions QA à shell fermé

Le shell ouvert rend la plupart des garanties déclaratives. Mais le fermer prive l'agent de ce qu'il utilise pour cristalliser : lancer les tests, le lint, Git. Ces besoins deviennent des **outils du harness**, sous sa politique :

| Besoin | Outil du harness | Classe |
|---|---|---|
| Rejouer une collection Bruno, une suite Playwright | `bruno.executer`, `playwright.executer` | C1 |
| Compilation, lint, contrôles du projet | `projet.controler` : **commandes déclarées dans la configuration**, jamais une commande libre | C0 |
| Proposer des fichiers sur une branche | `proposition.branche` | C2 |

**Séparer une session QA d'une session de développement.** Les règles de permission d'un projet s'appliquent à toutes ses sessions : fermer le shell dans `.claude/settings.json` gênerait le porteur quand il développe dans le même dépôt. Proposition : les sessions QA s'ouvrent dans un **répertoire dédié** (une copie de travail Git distincte du projet), où `qa-harness init` écrit des réglages **locaux, non versionnés**, et où seul le plugin est activé. Le contrôle de démarrage vérifie que ces réglages sont en place.

**Les règles de permission ne voyagent pas avec le plugin.** Un plugin Claude Code ne peut pas livrer de règles de permission : elles vivent dans les réglages de l'utilisateur, du projet ou de l'entreprise. Les réglages locaux générés par `qa-harness init` sont donc le seul moyen de les livrer sans gêner les sessions de développement.

**Périmètre d'outils par skill.** Dans un skill, `allowed-tools` **pré-autorise** des outils sans restreindre les autres. Ce qui restreint, c'est `disallowed-tools` dans un skill, ou le champ `tools` d'un sous-agent. Le périmètre par skill (ADR-007 §2.4, ADR-016) passe donc par des **sous-agents à outils limités**, ou par des interdictions explicites dans les skills.

**Scripts jetables.** Leur isolement dépend du bac à sable de l'hôte (ADR-016). Or ce bac à sable **n'existe pas sous Windows natif** : Claude Code ne le propose que sous macOS, Linux et WSL2. Deux voies : désactiver les scripts jetables au pilote, ce qu'ADR-007 §3.1 permet par amendement, ou les confier à un outil du harness qui les exécute dans un processus contraint. Ma recommandation : **les désactiver au pilote**. Leur bénéfice n'est pas démontré, et un outil d'exécution contraint serait un composant de sécurité de plus à construire et à éprouver.

### 4.3 Secrets

Les variables d'environnement sont lisibles par tout processus de l'utilisateur. Proposition : les secrets vivent dans le **coffre du système** (Gestionnaire d'identification sous Windows), et la configuration n'en contient que les références. Le serveur MCP les résout au moment de l'appel, dans l'outil (G1).

### 4.4 Stockage

| Sujet | Proposition |
|---|---|
| **Emplacement** | **Pas** dans `%APPDATA%` ni `%LOCALAPPDATA%` (copies privées pour les processus de l'application de bureau) ; par défaut `%USERPROFILE%\.qa-harness\<projet>\`, configurable ; vérifié au démarrage |
| **Moteur** | `node:sqlite`, intégré à Node et sans module natif, si sa stabilité suffit sur la version LTS retenue ; sinon `better-sqlite3` |
| **Preuves** | Fichiers **adressés par leur empreinte** : intégrité vérifiable et dédoublonnage gratuits |
| **Schéma** | Migrations numérotées, appliquées au démarrage |
| **Conservation** | Purge des preuves échues au démarrage du serveur ou de la vue, sans service dédié |

---

## 5. Code, distribution et installation

### 5.1 Un paquet ou plusieurs ?

ADR-013 prévoit un dépôt découpé en paquets et une installation par étiquette Git. Or **npm ne sait pas installer un sous-dossier** d'un dépôt Git : les paquets d'un monorepo ne s'installent pas séparément par cette voie.

| Option | Pour | Contre |
|---|---|---|
| **Un seul paquet** `qa-harness`, couches rangées en dossiers, frontières vérifiées par un outil d'analyse des dépendances | Installation par étiquette triviale ; une seule version | Les packs ne s'installent pas séparément, ce dont personne n'a besoin (ADR-012) |
| Monorepo de paquets et registre privé (GitHub Packages) | Packs séparés | Jeton d'accès au registre sur chaque poste ; publication à outiller |
| Monorepo et archives `.tgz` jointes aux versions GitHub | Pas de registre | Script de publication à maintenir |

**Recommandation** : un seul paquet pour le code distribué. Des espaces de travail séparés seulement pour ce qui n'est pas distribué tel quel : les sources Angular de la vue et l'application témoin. La règle « une dépendance ne va que vers le bas » reste vérifiée automatiquement, entre dossiers.

### 5.2 Organisation proposée du dépôt

```
HarnessQA/
├─ src/
│  ├─ core/              contrats, politique, vérification, verdict, traces, stockage, configuration
│  ├─ mcp/               serveur d'outils (registre de packs, machine à états des runs)
│  ├─ packs/
│  │  ├─ api/            interaction API
│  │  ├─ bruno/          automatisation
│  │  ├─ files/          gestion de tests par fichiers
│  │  └─ azure-devops/   gestion de tests, lecture
│  ├─ hosts/
│  │  └─ claude-code/    plugin, génération des réglages locaux
│  ├─ review/            serveur de la vue
│  ├─ eval/              lanceur d'évaluations
│  └─ cli.ts             point de composition : assemble noyau et packs
├─ skills/               SKILL.md, écrits une fois pour tous les hôtes
├─ review-ui/            interface Angular (compilée dans le paquet)
├─ witness/
│  ├─ app/               application témoin (interdite en lecture à l'agent)
│  └─ project/           dossier d'intégration : configuration, cas, formalisations, evaluation/
└─ docs/
```

Les dossiers `web/`, `playwright/` et `antigravity/` arrivent avec l'étape 2 et le bilan.

### 5.3 Installation dans un projet

- **Où** : dans le dossier du harness du projet (ADR-014), avec son propre `package.json`. Le harness s'installe ainsi de la même façon dans un projet Node ou non, sans toucher aux dépendances du projet.
- **Construction** : installé depuis une étiquette Git, un paquet TypeScript doit être compilé à l'installation, ce qui exige ses outils de développement. Alternative : une étiquette qui porte le code déjà compilé. À trancher en D20.
- **Plugin** : distribué depuis le dépôt HarnessQA (catalogue de plugins), activé dans le répertoire QA seulement (§4.2).

---

## 6. Évaluation et application témoin

### 6.1 Application témoin

| Sujet | Proposition |
|---|---|
| **Domaine** | Gestion de commandes, fictive : total avec remise et TVA, cycle d'état (Brouillon → Soumise → Validée → Livrée, ou Annulée), validations de saisie. Aucun lien avec un produit de l'entreprise |
| **Défauts** | Activés par un fichier ou une variable lus au démarrage de l'application. **Pas d'adresse HTTP** pour les activer : l'agent joint le domaine de l'application, il ne doit pas pouvoir changer ses défauts |
| **Données** | Remise en état des données réservées par une adresse dédiée, accessible à l'agent (C1), comme dans un vrai projet |
| **Isolement** | `witness/app/` interdit en lecture à l'agent : le code révélerait les défauts |

### 6.2 Lanceur d'évaluations

Pour chaque combinaison cas × défauts × répétition :

1. réinitialiser l'application témoin et activer les défauts ;
2. lancer l'hôte en mode non interactif, mode d'exécution fixé explicitement ;
3. lire le **verdict calculé dans le stockage**, jamais le texte de l'hôte ;
4. le comparer à la vérité par construction ;
5. consigner versions, consommation et durée dans le rapport.

Le run d'évaluation est relié à son passage par un identifiant que le lanceur place dans son environnement. La déclaration du serveur MCP dans le plugin le reprend (`${QA_HARNESS_EVAL_RUN:-}`), car Claude Code développe ces variables. Le lanceur **ne passe jamais `--bare`**, qui désactive les crochets : il lit l'identité du modèle dans l'événement d'initialisation du flux `stream-json`.

**En CI (GitHub)**, seule la partie déterministe tourne : tests unitaires, contrats d'outils, politique, moteur de vérification et verdict sur preuves enregistrées, contrôles de cristallisation sur des exemples, application témoin.

---

## 7. Risques techniques et points vérifiés

Vérification faite le 18/12/2026 sur la documentation officielle de Claude Code (code.claude.com). **À revérifier à chaque changement de version de l'hôte**, comme la matrice d'ADR-016 §6.

| # | Point | Constat | Conséquence |
|---|---|---|---|
| R1 | Dossiers de l'application de bureau sous Windows | Ses processus voient une copie privée de `%APPDATA%`, `%LOCALAPPDATA%` et de la plupart des clés `HKCU` | Stockage ailleurs (§4.4) ; aucun réglage dans le registre |
| R2 | Bac à sable du shell sous Windows natif | **Absent** : macOS, Linux et WSL2 seulement. Une interdiction de commande ne bloque pas `curl` lancé par un autre chemin | Shell fermé (§4.2) ; scripts jetables désactivés au pilote, ou outil dédié |
| R3 | Règles de permission dans un plugin | **Non documenté** : elles vivent dans les réglages de l'utilisateur, du projet ou de l'entreprise | Réglages locaux générés dans le répertoire QA (§4.2) |
| R4 | `allowed-tools` dans un skill | **Pré-autorise seulement** ; `disallowed-tools` et le champ `tools` d'un sous-agent restreignent | Périmètre par skill tenu par les sous-agents (§4.2) |
| R5 | Crochets en panne ou hors délai | **Laissent passer** par défaut ; blocage avec `"onFailure": "block"` (Claude Code ≥ v2.1.295) | Version minimale de l'hôte contrôlée au démarrage (§2.3) |
| R6 | Identité du modèle | **Partielle** : champ `model` facultatif à l'entrée du crochet de démarrage, et événement d'initialisation de `stream-json` en non interactif. Le serveur MCP ne la reçoit pas directement | Session injectée par crochet dans chaque appel, modèle enregistré au démarrage (ADR-017 §2.12) |
| R7 | Budgets en jetons en mode interactif | Le serveur MCP ne voit pas la consommation. Les crochets reçoivent le chemin de la transcription, qui la contient | Contrôle par crochet, ou budget en jetons limité aux passages non interactifs (D24) |
| R8 | Variable du lanceur vers le serveur MCP | **Résolu** : les variables `${VAR}` sont développées dans la déclaration du serveur | Corrélation des runs d'évaluation (§6.2) |
| R9 | `claude -p --bare` | Pas encore le mode par défaut ; annoncé. Il désactive crochets, skills et sous-agents | Le lanceur fixe son mode et ne passe jamais `--bare` ; surveillance continue |
| R10 | Stack du projet pilote | Inconnue ici | Installation dans un projet non Node (D20) |
| R11 | Limites de sortie MCP | 25 000 jetons par défaut ; au-delà de 50 000 caractères, sortie rangée dans un fichier | Prétraitement sous les seuils (§2.2) |

---

## 8. Principes techniques proposés (à valider ensemble)

1. **Le serveur MCP est la seule porte vers l'application testée.**
2. **Le shell est fermé ; ce qui doit s'exécuter devient un outil.**
3. **Aucune décision humaine ne transite par l'agent**, ni son jeton.
4. **Le verdict est une fonction pure**, testée sur des preuves enregistrées.
5. **Un seul exécutable, aucun service permanent.**
6. **Le plugin est mince** ; la logique vit dans la version épinglée par le projet.
7. **Squelette vertical d'abord**, épaississement ensuite.
8. **Évaluation d'abord** : l'application témoin et deux défauts existent avant la première fonctionnalité.

---

## 9. Décisions techniques à trancher

| # | Décision | Questions | Nature | Dépend de |
|---|---|---|---|---|
| **D17** | Modèle de domaine et cycle d'un run | Entités, machine à états, liaison vérification ↔ étape, qui rejoue une formalisation figée (A, B, C), jugement LLM | Arbitrage | — |
| **D18** | Formalisation et langage de vérification | Opérateurs, cibles API et web, variables, données de test, correspondance avec Bruno et Playwright, langue des schémas | Arbitrage | D17 |
| **D19** | Profil de sécurité de l'hôte | Shell fermé, outils compensatoires, répertoire QA dédié, périmètre par sous-agents, secrets dans le coffre, jeton de la vue, scripts jetables sous Windows | Arbitrage | D17 ; R2 à R5 vérifiés |
| **D20** | Code, distribution et installation | Un paquet ou plusieurs, vérification des frontières, compilation à l'installation, emplacement dans le projet, plugin | Arbitrage | R10 |
| **D21** | Stockage et traces | Emplacement, moteur SQLite, schéma, événements, manifeste, conservation | Défaut proposé (§4.4) | D17 |
| **D22** | Cristallisation | Génération déterministe des assertions, part du skill, contrôles (statique, rejeux, mutation), référence au cas | Arbitrage | D18 |
| **D23** | Application témoin | Domaine, catalogue de défauts, activation, isolement | Défaut proposé (§6.1) | D19 |
| **D24** | Lanceur d'évaluations | Pilotage des hôtes, corrélation, budgets en jetons, rapport | Défaut proposé (§6.2) | D17, D21, D23 |
| **D25** | Ordre de construction | Vertical ou horizontal ; contenu du premier incrément | Arbitrage | Peut se trancher tôt |

Les décisions marquées « défaut proposé » peuvent s'accepter en bloc, comme les choix par défaut d'ADR-013 §2.2.

**Ordre de traitement proposé** : D17, puis D18 et D19, qui en découlent ; D20, indépendante, à tout moment avant la première ligne de code ; D22 ; les défauts D21, D23 et D24 en bloc ; D25 pour clore.

### 9.1 Premier incrément proposé (pour D25)

Un **squelette vertical** sur l'application témoin, sans épaisseur :

| Couche | Contenu minimal |
|---|---|
| Application témoin | Une ressource d'API, une règle de calcul, deux défauts activables |
| Pack fichiers | Lecture d'un cas |
| Serveur MCP | `cas.lire`, `run.demarrer`, `etape.ouvrir`, `api.requete`, `etape.verifier`, `run.terminer` |
| Noyau | Configuration validée, moteur de vérification (deux opérateurs), règle de verdict, stockage, traces |
| Pack d'hôte | Plugin Claude Code : un skill, réglages restrictifs, crochet de démarrage |
| Vue | Un écran : validation à l'aveugle d'un verdict |
| Évaluation | Un cas, avec et sans défaut, via `claude -p` |

Tout le reste (ré-exécution, approbations, alertes, mémoire, cristallisation, Azure DevOps, Antigravity) épaissit ce squelette, dans un ordre fixé par D25.
