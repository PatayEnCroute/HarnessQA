# ADR-004 · D4 : Rôle du LLM dans le verdict

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) §3.2 · [ADR-003](ADR-003-pilote.md) · [Découverte 01](../discovery/01-comprehension-challenge-questions.md) §9 |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : inchangé sur le fond : le LLM est celui de l'hôte, le moteur de verdict reste dans le harness, qui peut **retenir** le verdict jusqu'à la validation humaine |
| **Reformule** | Principe directeur n°3 (Découverte 01, §13) |

---

## 1. Contexte

D1 a introduit le mode « exécution fonctionnelle », qui place le LLM dans la boucle de verdict. Ce mode contredisait le principe « LLM à la conception, déterminisme à l'exécution ». D4 devait trancher plusieurs questions :

- **qui** produit le verdict, et selon quel mécanisme ;
- **quand** un verdict d'agent peut être définitif ;
- avec **quelles règles** de conclusion ;
- et ce que deviennent les **désaccords** entre l'agent et l'humain.

L'enjeu : le faux vert est la faute capitale du produit (critère bloquant du pilote).

---

## 2. Décision

### 2.1 Mécanisme : le LLM formalise, le harness vérifie

Pour chaque étape d'un cas de test :

```
Attendu (texte du cas)          « Le statut passe à Validée »
    │  le LLM formalise
    ▼
Vérification                    statut = "Validée"   (déterministe)
    │  le LLM agit, le harness capture
    ▼
Preuve brute                    réponse HTTP · capture + état de page
    │  le harness évalue
    ▼
Résultat d'étape                Conforme · Écart · Non vérifiable
```

- Chaque résultat attendu est **traduit par le LLM en une vérification**, que le **harness évalue de façon déterministe** sur la preuve capturée.
- Un attendu **non formalisable mais clair** (« le message est compréhensible ») passe par un **jugement LLM**, explicitement **marqué comme tel**.
- Les vérifications validées deviennent les **assertions du test cristallisé**. La règle d'ADR-001 est donc tenue par construction : on cristallise l'attendu, pas l'observé.

**Règle fondamentale : le harness vérifie sur la preuve brute, jamais sur la description qu'en fait le LLM.** « Je vois le statut Validée », dit par le LLM, n'est pas une preuve. Le texte de l'élément, capturé par le harness, en est une.

### 2.2 Un verdict définitif sans humain : seulement s'il est déterministe

| Nature du verdict d'un cas | Pendant le pilote | Après le pilote |
|---|---|---|
| **Déterministe** : toutes les vérifications le sont | Proposé, validé par le porteur | **Peut devenir définitif**, si le niveau d'autonomie le permet (D5 ; profil à fixer avant activation, ADR-005 §6) |
| **Mixte** : au moins une vérification par jugement LLM | Proposé, validé par le porteur | **Toujours validé par un humain** |

Un jugement LLM ne conditionne **jamais seul** une décision.

### 2.3 Règles de conclusion

1. **Une preuve par attendu.** Un cas n'est « réussi » que si chaque résultat attendu a été vérifié avec une preuve attachée. Sinon, il est « non concluant ».
2. **Rejouer avant « échoué ».** Un écart déclenche une ré-exécution complète du cas, après remise en état des données réservées.
   - Un écart reproduit donne « échoué ».
   - Un écart non reproduit donne « **non concluant : instable** ». Il est signalé et n'est jamais ignoré : il peut révéler un défaut intermittent.
3. **Formalisation figée.** Une fois validée par l'humain, la formalisation des attendus d'un cas est **figée pour cette version du cas** et réutilisée telle quelle. Toute modification du cas l'invalide : elle repasse alors « à valider ».

### 2.4 Désaccords : journalisés

Quand l'humain corrige un verdict de l'agent, le désaccord est **journalisé dans les traces**, sans enrichir automatiquement le jeu d'évaluation.

### 2.5 Modèle de verdict

**Résultat d'étape** : Conforme · Écart · Non vérifiable. Chaque vérification porte son type : *déterministe* ou *jugement LLM*.

**Verdict de cas**, calculé par une règle déterministe du harness, appliquée dans cet ordre :

| # | Condition | Verdict |
|---|---|---|
| 0 | *Avant exécution* : un attendu est ambigu (plusieurs lectures possibles, ou attendu absent) | **Non exécutable : attendu ambigu** |
| 1 | Une précondition n'est pas satisfaite | **Bloqué : précondition non satisfaite** |
| 2 | Au moins un écart, reproduit à la ré-exécution | **Échoué** |
| 3 | Un écart non reproduit à la ré-exécution | **Non concluant : instable** |
| 4 | Défaillance de l'outillage, sans écart avéré | **Erreur du harness** |
| 5 | Au moins une étape non vérifiable ou sans preuve | **Non concluant** |
| 6 | Toutes les étapes conformes, chacune avec sa preuve | **Réussi** |

Un écart avéré (2) l'emporte sur une défaillance d'outillage (4), parce qu'il constitue une information prouvée.

> *Motifs ajoutés par [ADR-011](ADR-011-modele-economique.md) §2.4 : un run arrêté par son **budget** est « non concluant (budget atteint) », au niveau 5 (sauf écart avéré, niveau 2), et compte dans les taux de non concluants. Un run interrompu par l'**épuisement du quota de l'hôte** est une « erreur du harness (quota atteint) », au niveau 4 : ni validé, ni publié, exclu des taux, relancé.*

**Distinction utile.** Un attendu *non formalisable* mais clair relève du jugement LLM. Un attendu *ambigu* rend le cas non exécutable. Le harness ne tranche pas une ambiguïté à la place du rédacteur du cas.

Chaque verdict porte aussi :

- sa **nature** : déterministe ou mixte ;
- son **statut** : proposé, validé ou définitif ;
- ses **références** : version du cas, version de la formalisation, modèle, preuves. *(ADR-016 : hôte et modèle, avec leurs versions.)*

---

## 3. Conséquences

### 3.1 Un gradient de déterminisme

La décision fait progresser chaque cas du jugement vers le déterminisme :

| Étape | Rôle du LLM | Vérification | Reproductibilité |
|---|---|---|---|
| **1re exécution** | Formalise les attendus et pilote l'application | Harness, sur preuve brute | R2 (rejeu) |
| **Exécutions suivantes** | Pilote l'application ; la formalisation est figée | Harness, vérifications figées | R2+ |
| **Test cristallisé** | Aucun | Assertions du test | R3 (ré-exécution) |

C'est la réponse à la tension soulevée en D1. Le LLM n'a pas à être déterministe, puisque ce n'est pas lui qui conclut. Et il disparaît progressivement de la boucle.

### 3.2 Principe directeur n°3 reformulé

> ~~LLM à la conception, déterminisme à l'exécution.~~
> **Le LLM agit et formalise ; le harness vérifie sur preuve ; l'humain tranche ce qui reste jugement.**

### 3.3 Risque résiduel : l'ancrage des vérifications

Une vérification déterministe peut être juste et porter sur le **mauvais élément**. Par exemple, le LLM désigne la mauvaise zone de la page, qui contient par hasard le texte attendu. C'est la voie principale vers un faux vert dans ce mécanisme. Pour la contenir :

- la vérification formalisée **inclut sa cible** (l'élément ou le champ vérifié), et c'est cette cible que l'humain valide ;
- la preuve **montre la cible** : élément mis en évidence sur la capture, chemin exact dans la réponse ;
- une fois validée, la cible est **figée** avec la formalisation.

### 3.4 La formalisation figée est un artefact du projet

La formalisation validée d'un cas est la **représentation intermédiaire du parcours validé** annoncée en ADR-001 (§6, point 2) : actions, vérifications, cibles, preuves attendues. Elle sert à la fois à la réexécution et à la cristallisation. Son stockage et son versionnement relèvent du **contrat d'intégration (D14)**. Elle est rattachée à la version du cas de test, et toute évolution du cas l'invalide.

### 3.5 Pas de double jugement LLM : un choix cohérent

Le double jugement n'est pas retenu. C'est cohérent avec le §2.2 : tout jugement LLM est de toute façon validé par un humain, et la redondance aurait doublé le coût sans changer la décision finale.

Le risque reporté est le **biais d'automatisation** de l'humain qui valide. La surface de validation (D15) doit donc présenter l'attendu, la vérification, la cible et la preuve **avant** le verdict de l'agent. C'est le prolongement de la validation à l'aveugle d'ADR-003.

### 3.6 Des désaccords seulement journalisés : le jeu d'évaluation devra venir d'ailleurs

Les corrections humaines n'alimentent pas automatiquement le jeu d'évaluation. D10 devra donc constituer ce jeu par d'autres sources : cas pièges, historique, application témoin.

Le journal des désaccords doit néanmoins rester **structuré** (cas, étape, verdict de l'agent, verdict humain, motif). Il pourra ainsi être exploité si D10 en décide autrement : c'est la source la plus représentative des erreurs réelles.

### 3.7 Le coût de la ré-exécution

« Rejouer avant échoué » double la durée et le coût de chaque cas en écart. En recette partagée, c'est le prix de la distinction entre défaut et interférence. Ce coût sera mesuré au pilote (coût par cas, ADR-003 §2.4).

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Verdict d'étape jugé par le LLM, agrégé** | Chaque étape reste un jugement : pas de verdict déterministe possible, pas de matière directe pour la cristallisation |
| **Jugement global du LLM** | Invérifiable et non reproductible |
| **Jamais de verdict définitif** | Annulerait le gain de la trajectoire B (agent sur événement) |
| **Jugements LLM définitifs si fiabilité prouvée** | Contraire à la tolérance zéro sur les faux verts ; un jugement LLM ne conditionne jamais seul une décision |
| **Double jugement LLM** | Redondant avec la validation humaine systématique des jugements LLM (§3.5) |
| **Désaccords versés au jeu d'évaluation** | Non retenu ; le journal reste structuré pour une exploitation ultérieure (§3.6) |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D5** Autonomie | Le caractère définitif d'un verdict dépend de sa nature (déterministe uniquement) et du niveau d'autonomie gagné |
| **D6** Écosystème | Correspondance entre ce modèle de verdict et les statuts de la gestion de tests |
| **D7** Contrat d'outil | Les outils d'observation déclarent les preuves brutes qu'ils capturent et les cibles qu'ils savent désigner |
| **D10** Évaluation | Jeu d'évaluation à constituer hors désaccords ; métriques au niveau de l'étape (vérifications justes, cibles justes) |
| **D14** Intégration | Stockage et versionnement de la formalisation figée, rattachée à la version du cas |
| **D15** Surface | Validation présentant attendu, vérification, cible et preuve avant le verdict de l'agent |
