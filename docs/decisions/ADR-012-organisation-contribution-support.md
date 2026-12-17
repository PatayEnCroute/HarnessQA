# ADR-012 · D12 : Organisation, contribution et support

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) §2.6, §6 · [ADR-007](ADR-007-contrat-outil-gouvernance.md) §2.5 · [ADR-011](ADR-011-modele-economique.md) · [ADR-014](ADR-014-contrat-integration-projet.md) |
| **Amende** | ADR-001 §2.6 (ouverture non prévue) · ADR-011 §2.3 (horizon du point mort) | · ADR-007 (signature et stabilisation reportées sans échéance) · ADR-015 (déclencheur de la session avec un testeur)

---

## 1. Contexte

ADR-001 prévoyait d'ouvrir le harness à d'autres équipes après validation du pilote. Il demandait de trancher au préalable la contribution et le support. D12 devait dire qui construit, maintient et possède le harness, et comment les autres équipes y contribuent et sont soutenues.

En instruisant D12, le porteur a précisé : **l'ouverture à d'autres équipes n'est pas prévue pour le moment.** Concevoir dès maintenant un modèle de support et de contribution **biaiserait le développement** vers des besoins qui n'existent pas.

---

## 2. Décision

### 2.1 Le harness est l'outil du porteur

| Sujet | Décision |
|---|---|
| **Périmètre d'usage** | Les projets du porteur. **Aucune ouverture à d'autres équipes n'est prévue** |
| **Propriété et maintenance** | **Le porteur seul** construit, maintient, valide et publie le noyau et les packs. Il reste le seul validateur du cycle de vie des outils (ADR-007 §2.5) |
| **Contribution** | **Fermée.** D'éventuels utilisateurs expriment des **demandes** ; seul le porteur développe |
| **Support** | **Aucun modèle de support n'est conçu.** Le sujet sera rouvert si l'ouverture est décidée |
| **Versions** | **Pas de 1.0 planifiée.** Les versions 0.x restent épinglées exactement par chaque projet (ADR-014) |

### 2.2 Règle de conception : ne pas anticiper l'ouverture

Tant que l'ouverture n'est pas décidée, **aucun développement n'est guidé par des besoins d'équipes tierces** : signature des packs, documentation de contribution, garanties de compatibilité, outillage de support, promesse de stabilité de l'API.

La visée C d'ADR-001 (noyau doté d'une API publique et de points d'extension) **reste une exigence d'architecture** : modularité, contrats explicites, couches. Ce n'est **pas un engagement envers des tiers**.

### 2.3 Si l'ouverture est décidée un jour

D12 est alors **rouverte**. Les conditions d'ouverture déjà posées restent valables comme liste de contrôle :

- critères du pilote atteints (ADR-003) ;
- validation sur un second projet métier hétérogène (ADR-001) ;
- session d'usage avec au moins un testeur (ADR-003, ADR-015) ;
- modèle de contribution et de support ;
- signature des packs (ADR-007) ;
- validation DPO/RSSI à reconsidérer (ADR-009).

---

## 3. Conséquences

### 3.1 Dépendance à une seule personne : risque accepté

Le harness repose entièrement sur le porteur. S'il est absent ou change de poste, le harness s'arrête. Ce risque est **accepté**, puisqu'aucune autre équipe n'en dépend. La seule mesure retenue, qui ne crée pas de charge supplémentaire, est celle-ci : les ADR et le dépôt documentent déjà les décisions et leurs raisons.

### 3.2 Ajustements des décisions antérieures

| ADR | Ajustement |
|---|---|
| **ADR-001** | « D'autres équipes après validation du pilote » devient : **ouverture non prévue** ; les conditions d'ouverture deviennent une liste de contrôle pour une éventuelle réouverture (§2.3) |
| **ADR-007** | Signature des packs et stabilisation des recettes et agents : reportées **sans échéance** |
| **ADR-011** | Le point mort était visé « 12 mois après l'ouverture ». Faute d'ouverture prévue, l'horizon est rattaché à **la fin du pilote : point mort visé dans les 12 mois qui la suivent**. Le siège dédié n'est plus lié à l'ouverture, mais à la saturation du quota |
| **ADR-015** | La session d'essai avec un testeur et le choix d'un hôte adapté aux testeurs interviennent **avant l'arrivée d'autres utilisateurs que le porteur** |

### 3.3 Le gain se concentre sur les projets du porteur

Le point mort (ADR-011) doit être atteint avec les seuls projets du porteur. C'est un objectif plus exigeant : moins de cas exécutés pour amortir la construction. Le bilan de l'étape 1 devra vérifier que le volume de cas de ces projets suffit à l'atteindre dans les 12 mois.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Porteur et co-mainteneur** | Sans ouverture, la charge de formation d'un second mainteneur n'est pas justifiée |
| **Équipe QA transverse** | Ni mandat ni besoin à ce stade |
| **Inner source** | Aucune équipe tierce ne contribue |
| **Fédéré** | Idem |
| **Référents et canal unique, support direct** | Ouverture non prévue : concevoir le support biaiserait le développement |
| **1.0 après deux projets et deux équipes, ou dès l'ouverture** | Aucune équipe tierce à qui promettre la stabilité |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D13** Stack | Choisie pour **un mainteneur unique** : privilégier la simplicité, peu de composants à exploiter et des technologies que le porteur maîtrise. Ni la distribution à d'autres équipes ni la signature des packs ne sont des critères |
