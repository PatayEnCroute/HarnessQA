# ADR-011 · D11 : Modèle économique

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-002](ADR-002-ambition-probleme-mesure.md) §2.4 · [ADR-003](ADR-003-pilote.md) · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) §2.3 · [ADR-010](ADR-010-strategie-evaluation.md) · [ADR-016](ADR-016-correction-hotes-agentiques.md) |
| **Amende** | ADR-005 (le budget « coût » devient une part de quota) · ADR-014 (section Budgets) | · ADR-002 (coût exprimé en consommation de l'hôte) · ADR-004 (motifs « budget atteint » et « quota atteint ») · ADR-010 (passages planifiés et plafonnés)

---

## 1. Contexte

D11 devait fixer le budget par tâche et le budget global, la rentabilité attendue et son horizon. ADR-003 mesurait le coût d'un cas sans seuil, en renvoyant le modèle économique à D11.

Depuis ADR-016, le harness n'appelle aucun modèle : **tout passe par les hôtes agentiques**. Le coût d'un run n'est donc plus une facture d'appels au modèle, mais l'usage d'un hôte.

---

## 2. Décision

### 2.1 Financement : des abonnements partout

**Les hôtes (Claude Code, Antigravity) sont utilisés sous abonnement par siège**, en interactif, pour les évaluations et, plus tard, en CI. **Aucune consommation d'API n'est utilisée**, ce qui prolonge ADR-016 §5.

Le coût marginal d'un run en euros est donc **nul**. La ressource rare devient le **quota d'usage** des abonnements, partagé avec le travail quotidien.

### 2.2 Coût par cas : mesure seule

Le coût d'un cas est **mesuré et rapporté par type de cas, sans seuil**, comme le prévoyait ADR-003. Il n'est jamais valorisé en euros.

| Mesure | Source |
|---|---|
| Durée machine | Harness |
| Nombre d'actions et d'appels d'outils | Harness |
| Consommation (jetons ou équivalent) et part de quota | Ce que l'hôte rapporte |

### 2.3 Rentabilité globale : point mort en heures

La rentabilité se juge **en heures**, l'unité de D2, sans conversion en euros :

```
point mort atteint  ⇔  Σ temps humain net gagné  ≥  Σ heures de construction et de maintenance du harness
```

- **Temps humain net gagné** : la formule de gain d'ADR-002 §2.4, cumulée sur tous les cas exécutés.
- **Heures de construction et de maintenance** : le temps passé sur le noyau, les packs (y compris les packs d'hôte), l'application témoin et les évaluations, consigné par le porteur dans un simple journal.
- **Objectif** : point mort atteint **dans les 12 mois qui suivent la fin du pilote**. *(Initialement « après l'ouverture » ; rattaché à la fin du pilote par [ADR-012](ADR-012-organisation-contribution-support.md), l'ouverture n'étant pas prévue.)*

**Mesure du gain après le pilote.** ADR-009 interdit alors la mesure automatique du temps des personnes. Le gain est donc **extrapolé** :

- on compte automatiquement le nombre de cas exécutés et validés, par type ; c'est un comptage d'activité, pas une mesure du temps des personnes ;
- ce nombre est multiplié par le **gain net unitaire** mesuré au pilote pour ce type de cas ;
- le résultat est réétalonné ponctuellement par estimation d'experts (ADR-002 §2.5) ;
- il est présenté en fourchette (ADR-002 §3.1).

### 2.4 Budgets par run

Un budget ne se compte plus en argent. Il porte sur :

- la **durée** ;
- le **nombre d'actions** ;
- la **part de quota consommée**.

| Étape | Règle |
|---|---|
| **Étape API du pilote** | Valeurs larges, pour mesurer sans couper |
| **Ensuite** | Calibrage par type de tâche : **2 × le 95e centile** observé. Réétalonnage à chaque bilan et à chaque changement d'hôte ou de modèle |

Un run interrompu parce que le **quota de l'hôte est épuisé** n'a rien d'un défaut de l'application : il est traité comme une **erreur du harness (quota atteint)**, au niveau 4. Il n'est ni validé ni publié, il est exclu des taux, et il est relancé.

### 2.5 Protection du quota

- Les **passages longs** (suite complète, bilans sur deux hôtes, et la CI plus tard) sont **planifiés hors des heures de travail**.
- Chaque passage a un **plafond de quota**. Un passage qui l'atteint s'arrête, et ses résultats sont déclarés **incomplets** : une évaluation incomplète ne vaut jamais réussite (ADR-010).
- Un **siège dédié au harness** sera envisagé si le quota partagé ne suffit plus, notamment pour la CI.

---

## 3. Conséquences

### 3.1 Le coût réel est le quota et le temps humain

En euros, un run ne coûte rien de plus ; il consomme en revanche du quota. Le risque économique change de nature : il ne s'agit plus d'une facture qui dérape, mais d'un **quota saturé** qui bloque le travail quotidien ou interrompt les runs. Les budgets par run, les plafonds par passage et la planification y répondent.

### 3.2 « Mesure seule » : pas d'alarme sur un type de cas non rentable

Sans seuil, un type de cas qui consomme beaucoup pour peu de gain n'est pas bloqué. C'est acceptable, puisque son coût marginal en euros est nul. Le gain reste protégé par le critère du temps de revue (I2 ≤ 40 % de I1, ADR-003) et par le point mort. *(I2 n'est mesuré qu'au pilote, ADR-009 §2.3 : ensuite, seul le point mort protège le gain.)*

### 3.3 Le coût des abonnements reste hors du calcul en heures

Le point mort ignore le prix des abonnements. C'est cohérent tant qu'ils existent **indépendamment du harness**, comme Claude Code aujourd'hui. Un abonnement **créé pour le harness** est un coût fixe qui lui est imputable : celui d'Antigravity pour les bilans s'il n'existe pas déjà, ou un siège dédié. Il est **déclaré à part** dans les bilans.

### 3.4 Points à vérifier

1. ~~**Conditions d'utilisation des abonnements.**~~ **Vérifié le 17/12/2026** (ADR-016 §6) :
   - **Antigravity** autorise explicitement le CLI en mode non interactif, y compris comme outil ou sous-agent d'un autre harness. Les crédits payants au-delà du quota sont **désactivés**, pour rester dans l'abonnement seul.
   - **Claude Code** documente un jeton longue durée pour les scripts et la CI, mais ses limites supposent un **usage individuel ordinaire**, et les produits destinés à des tiers doivent passer par une clé d'API. L'usage du porteur seul, sans ouverture (ADR-012), reste dans le cadre individuel. Les évaluations planifiées restent toutefois **modestes**. **Avant toute CI ou automatisation intensive sur Claude Code, il faut obtenir une confirmation d'Anthropic.**
2. ~~**Ce que les hôtes rapportent.**~~ **Vérifié le 17/12/2026** :
   - **Antigravity** donne le quota restant et sa date de renouvellement (`agy usage --json`). Le budget de quota du §2.4 s'y applique pleinement.
   - **Claude Code** rapporte les jetons et un coût **estimé** par run, qui n'est pas une facture, mais **pas le quota restant**. Le budget de quota y est donc exprimé **en jetons**, calibré comme les autres budgets. Un « quota atteint » est détecté par le signal de limite que l'hôte émet quand il met une requête en attente.
3. **Évolution des quotas.** Les éditeurs peuvent modifier leurs quotas. Les budgets exprimés en part de quota sont réétalonnés en conséquence.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Abonnement en interactif, consommation en CI** | Aucune consommation d'API n'est utilisée |
| **Consommation partout** | Idem |
| **Ratio coût / temps gagné** | Coût marginal nul en euros ; mesure seule retenue |
| **Budget global fixe en euros** | Idem |
| **Gain net par sprint seul** | Rendrait invisible l'investissement de construction |
| **ROI financier en euros** | Exige un coût horaire de référence et l'avis du contrôle de gestion ; les heures suffisent |
| **Budgets fixés a priori** | Couperaient des runs légitimes ou laisseraient filer des boucles |
| **Siège dédié dès le pilote** | Coût fixe prématuré ; envisagé si le quota sature |
| **Suite complète réduite** | Affaiblirait la mesure de constance et la détection des régressions |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-002** Mesure | « Coût LLM » devient « consommation rapportée par l'hôte » ; gain extrapolé après le pilote |
| **ADR-003** Pilote | Coût mesuré sans seuil, confirmé ; consigner les heures de construction dès le pilote |
| **ADR-005** Autonomie | Budgets par run : durée, actions, part de quota ; « non concluant (budget atteint) » |
| **ADR-010** Évaluation | Passages longs planifiés et plafonnés ; une évaluation incomplète ne vaut jamais réussite |
| **ADR-014** Intégration | Section Budgets : durée, actions, part de quota par type de tâche ; plafond par passage ; plages de planification |
| **D12** Organisation | Tranchée par [ADR-012](ADR-012-organisation-contribution-support.md) : outil du porteur, pas d'ouverture prévue |
| **D13** Stack | Lecture de la consommation rapportée par chaque hôte ; planificateur des passages longs | *(tranché par ADR-013 §2.2)*
