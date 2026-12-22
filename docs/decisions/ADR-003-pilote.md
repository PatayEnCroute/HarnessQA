# ADR-003 · D3 : Cas d'usage pilote

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) · [ADR-002](ADR-002-ambition-probleme-mesure.md) |
| **Amende** | ADR-002 §2.5 (protocole d'estimation : un seul estimateur, voir §3.2) |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : le pilote se déroule sur **Claude Code** ; **Antigravity** sert de second hôte aux bilans |

---

## 1. Contexte

D1 et D2 ont fixé le cadre :

- un pilote en **tranche verticale fine** couvrant le cycle complet : exécuter → valider → cristalliser → rejouer sans LLM ;
- l'ambition est la **productivité** ;
- les cas pilotes sont choisis selon des critères déjà posés ;
- la traçabilité cas ↔ test automatisé est un livrable.

Il restait à fixer le terrain, le contenu, les critères de succès et l'organisation du pilote.

---

## 2. Décision

### 2.1 Terrain

| Dimension | Décision |
|---|---|
| **Projet** | Un projet du porteur. Un second projet, différent, est disponible pour valider l'agnosticisme métier avant l'ouverture |
| **Types d'application** | **API puis web**, dans le même pilote, enchaînés |
| **Framework cible** | Le framework d'automatisation du projet, **en place mais peu utilisé** |
| **Environnement** | **Recette partagée**, avec des **données réservées** à l'agent |
| **Participants** | **Le porteur seul** |

### 2.2 Contenu

Pour chaque type d'application :

- **5 cas mesurés**, choisis selon les critères d'ADR-002 :
  - formalisés ;
  - exécutés souvent à la main ;
  - sans équivalent automatisé connu ;
  - avec des attendus stables ;
  - et assez variés entre eux.
- **1 cas piège**, exclu des mesures de productivité. Il sert à vérifier que l'agent ne conclut pas à tort :
  - **soit** un cas qui couvre une **anomalie connue et encore ouverte** : l'agent doit conclure « échoué » ;
  - **soit** une **copie de travail** d'un cas dont on a rendu l'attendu ambigu : l'agent doit répondre « non exécutable ». L'original dans la gestion de tests n'est jamais modifié.

### 2.3 Déroulé

> **Amendé par [ADR-010](ADR-010-strategie-evaluation.md) §2.1** : une application témoin dédiée est construite pendant le pilote. Sa partie API l'est à l'étape 1 et sa partie web à l'étape 2. Elle sert à développer et évaluer le harness ; le projet réel reste le terrain de mesure du gain.

```
Étape 0 · Préparation
  sélection des cas (5 + 1 piège par type d'application)
  estimations I1 et F figées · données et compte dédiés à l'agent dans la recette
  conventions minimales du framework fixées

Étape 1 · API
  exécution en mode fantôme, validation à l'aveugle
  → cristallisation → rejeux sans LLM → bilan d'étape
  ── barrière : critères atteints (hors gain) avant de passer au web

Étape 2 · Web
  même cycle → mesure du gain de productivité

Étape 3 · Bilan
  critères de succès → décision : poursuivre · ajuster · arrêter
```

**Pourquoi l'API d'abord.** Le cycle complet tourne d'abord sur la surface la plus déterministe et la moins chère, ce qui donne des retours rapides et des évaluations simples. Le web vient ensuite et porte la mesure du gain. Disposer de deux surfaces dès le pilote empêche aussi le noyau d'être calqué sur le web.

### 2.4 Critères de succès

**Exécution par l'agent**

| Critère | Seuil |
|---|---|
| Faux verts | **0** (bloquant) |
| Accord de verdict avec la validation humaine | ≥ 90 % |
| Verdicts non concluants + bloqués | ≤ 20 % *(erreurs du harness, y compris « quota atteint », exclues : ADR-004, ADR-011 §2.4)* |
| Même verdict sur 3 exécutions | ≥ 80 % des cas |
| Temps humain avec le harness (I2) | ≤ 40 % du temps manuel estimé (I1), **à l'étape web** ; mesuré sans seuil à l'étape API |

**Cristallisation**

| Critère | Seuil |
|---|---|
| Tests acceptés | ≥ 80 % des cas validés |
| Traçabilité | 100 % des tests cristallisés reliés à leur cas |

Un **test accepté** remplit trois conditions :

1. il passe les contrôles du projet (compilation, lint, revue) ;
2. il donne **10 rejeux verts consécutifs sans LLM** ;
3. il **échoue quand on casse l'attendu** (voir §3.4).

**Coût** : le coût LLM et la durée machine par cas sont mesurés et rapportés, **sans seuil** au pilote (le modèle économique relève de D11). *(Confirmé par ADR-011 : le coût est la consommation rapportée par l'hôte, sans seuil ; le porteur consigne ses heures de construction dès le pilote, pour le calcul du point mort.)*

### 2.5 Règles de décision en fin de pilote

| Situation | Décision |
|---|---|
| Tous les critères atteints | **Poursuivre** : second projet, trajectoire vers l'agent sur événement (B) |
| Critères partiellement atteints, causes identifiées et corrigeables | **Ajuster**, puis rejouer l'étape concernée |
| Faux vert dont la cause n'est pas corrigeable par conception, ou gain nul | **Arrêter ou réorienter**, avec un ADR dédié |

Tout faux vert **suspend le pilote** jusqu'à ce que sa cause soit analysée.

### 2.6 Autonomie pendant le pilote

| Action | Règle |
|---|---|
| Lire la gestion de tests | Autorisé (lecture seule) |
| Agir sur l'application en recette | Autorisé, **uniquement** sur les données réservées et avec le compte dédié |
| Écrire dans la gestion de tests | **Interdit** pendant le pilote |
| Produire des tests cristallisés | Sous forme de **proposition** (branche) ; seul le porteur intègre |
| Lien de traçabilité | **Provisoirement dans le code de test** (référence au cas), en attendant D6 / D14 |

---

## 3. Conséquences

### 3.1 La recette partagée affaiblit la reproductibilité

L'état de l'environnement n'est pas maîtrisé : d'autres personnes y travaillent. Pour limiter les effets :

- **Données réservées et identifiables**, par exemple avec un préfixe dédié, et **compte dédié à l'agent** à privilèges minimaux. Ses actions restent ainsi traçables et distinctes de celles des testeurs.
- **Vérification des préconditions** avant chaque exécution. Si l'état attendu n'est pas là, le verdict est « **bloqué : précondition non satisfaite** », jamais « échoué ».
- **Remise en état des données réservées** entre deux exécutions, indispensable au critère « même verdict sur 3 exécutions ».
- **Aucune action globale** : pas de modification de paramétrage partagé, pas de suppression en masse. La politique du harness l'interdit, le prompt ne suffit pas.
- Les **identifiants du compte dédié** ne transitent jamais par le contexte du LLM (à instruire en D9).
- Les tests cristallisés tourneront dans le même environnement. Ils doivent donc **créer et nettoyer leurs propres données**.

Si les interférences dépassent le seuil des non concluants et des bloqués, passer à un environnement dédié et réinitialisable.

### 3.2 Un porteur seul : trois biais à neutraliser

| Biais | Risque | Neutralisation |
|---|---|---|
| **Estimateur unique** | Le protocole d'ADR-002 suppose deux estimateurs indépendants | Estimation en trois points par le porteur, figée avant le démarrage. **Recommandé** : une relecture rapide et asynchrone des estimations par un testeur, et/ou la calibration par chronométrage de 2 ou 3 exécutions (ADR-002 §3.1) |
| **Juge et partie** | Celui qui construit le harness valide ses propres résultats : biais de confirmation | **Validation à l'aveugle** : le porteur établit son verdict avant de voir celui de l'agent, et le consigne. Les **cas pièges** fournissent une vérité indépendante du validateur |
| **Absence des utilisateurs cibles** | Les testeurs ne participent pas : l'ergonomie (D15) n'est pas validée | **Condition** : une session d'usage avec au moins un testeur avant l'arrivée d'autres utilisateurs que le porteur *(ADR-012, ADR-015 §3.1)* |

### 3.3 Un framework peu utilisé : les conventions sont à établir

Avec peu de tests existants, le harness a peu de modèles à suivre. Le risque est que **ses productions deviennent de fait les conventions du projet**.
→ En étape 0, le porteur fixe un **guide de conventions minimal** : structure, motifs (objets de page, clients d'API), nommage, gestion des données, référence au cas d'origine. Ce guide est un **artefact fourni par le projet consommateur** (D14) et un contexte de première importance (D8).
→ C'est aussi une chance : partir de conventions saines plutôt que d'imiter un existant fragile.

### 3.4 « Échoue quand on casse l'attendu » sans toucher à l'application

En recette partagée, on ne peut pas injecter de défaut dans l'application. La vérification se fait donc côté test, par **mutation de l'attendu** :

- on altère une valeur attendue, ou on supprime une vérification, dans une copie du test cristallisé ;
- le test muté **doit échouer**.

Cette mutation démontre que les assertions vérifient réellement quelque chose : elle détecte les tests tautologiques. Elle ne prouve pas que le test détecterait tout défaut réel. Les cas pièges et, plus tard, une application témoin (D10) compléteront.

> ⚠ **Précisé par [ADR-022](ADR-022-cristallisation.md) §2.7** : **un mutant par assertion** issue d'une vérification déterministe, qui doit échouer sur l'assertion mutée. Supprimer une vérification ne ferait pas échouer le test : sa présence est vérifiée par le contrôle statique.

### 3.5 Les cas pièges rendent la validation objective

Pour un porteur seul, les cas pièges sont la seule vérité qui ne dépend pas de son jugement. Le cas couvrant une anomalie ouverte est le plus précieux : un « réussi » sur ce cas est un faux vert avéré.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Un seul type d'application** | Deux surfaces dès le pilote valident l'agnosticisme du noyau ; le coût est contenu par l'enchaînement |
| **Web puis API** | On construirait le noyau sur la surface la plus difficile |
| **Web et API en parallèle** | Deux fronts ouverts pour une seule personne |
| **10 ou 3 cas par type** | Trop de validations ou mesures non significatives |
| **Environnement dédié réinitialisable** | Non retenu pour le pilote ; c'est la solution de repli si les interférences sont trop fortes (§3.1) |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D4** Verdict | Le modèle de verdict doit couvrir : réussi, échoué, non concluant, **bloqué (précondition non satisfaite)**, **non exécutable (attendu ambigu)**, erreur du harness |
| **D5** Autonomie | Les règles du §2.6 forment la première instance concrète du modèle d'autonomie |
| **D6 / D14** | Emplacement définitif du lien de traçabilité ; guide de conventions comme artefact du projet consommateur |
| **D8** Contexte | Guide de conventions et cas formalisés comme sources de premier rang |
| **D9** Sécurité | Compte dédié à l'agent, secrets hors du contexte LLM, mesure du temps humain |
| **D10** Évaluation | Les cas pièges et la mutation de l'attendu sont le premier embryon du jeu d'évaluation |
| **D15** Surface | Session d'usage avec un testeur avant l'arrivée d'autres utilisateurs que le porteur (ADR-015 §3.1) |

---

## 6. Points ouverts

1. ~~**Le framework du projet couvre-t-il aussi l'API ?** Sinon, il faudra deux packs d'automatisation dès le pilote.~~ **Levé par [ADR-013](ADR-013-stack-technique.md)** : Bruno pour l'étape API, Playwright pour l'étape web, soit deux packs d'automatisation.
2. **Existe-t-il des cas manuels formalisés qui portent sur l'API ?** Les testeurs exécutent rarement des cas API à la main. Il faut s'assurer que l'étape 1 dispose de 5 cas qui remplissent les critères. *(17/12/2026 : confirmé que les cas du pilote sont dans Azure DevOps. Le code du harness vit, lui, sur le GitHub du porteur, sans données de l'entreprise (ADR-013). Le porteur identifie les 5 cas **au démarrage de l'étape 1**.)*
3. **Anomalie ouverte pour le cas piège** : en identifier une par type d'application, reproductible en recette. *(Reste au porteur, au démarrage de chaque étape.)*
