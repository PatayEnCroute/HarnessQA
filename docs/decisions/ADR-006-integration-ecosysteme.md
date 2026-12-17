# ADR-006 · D6 : Intégration à l'écosystème

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) §3.1 · [ADR-002](ADR-002-ambition-probleme-mesure.md) §2.3, §3.4 · [ADR-003](ADR-003-pilote.md) §2.6 · [ADR-004](ADR-004-role-llm-verdict.md) §2.5 · [ADR-009](ADR-009-donnees-securite-conformite.md) |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : le mode CI (B) correspond à l'**hôte agentique en mode non interactif** |

---

## 1. Contexte

Le harness est une dépendance agnostique. Tout ce qui touche à un outil précis relève de **packs d'écosystème** (ADR-001). Il restait à fixer :

- la relation avec l'outillage existant : Azure DevOps, où vivent les cas de test, et Codeine, qui les expose déjà ;
- l'emplacement du lien de traçabilité (ADR-002) ;
- la publication des verdicts ;
- le statut des tests cristallisés vis-à-vis du harness.

---

## 2. Décision

### 2.1 Systèmes de référence

| Objet | Système de référence | Rôle du harness |
|---|---|---|
| Exigences et cas de test | **Azure DevOps** | Lit ; n'écrit jamais pendant le pilote |
| Résultats d'exécution | **Azure DevOps**, après le pilote | Publie les verdicts validés ou définitifs (§2.4) |
| Tests cristallisés | **Dépôt de code du projet** | Propose, sur une branche (ADR-005) |
| Lien cas ↔ test | **Code du test** (source de vérité), reporté dans Azure DevOps | Écrit la référence, puis la reporte (§2.3) |
| Preuves, traces, décisions | **Le harness** | Produit et conserve (ADR-009 §3.3) |

Le harness **n'est pas un système de référence** pour les cas ni pour les résultats, ce qui confirme Découverte 01 §1.2.

### 2.2 Codeine : aucun lien

Le harness et Codeine restent **indépendants**. Le harness accède à Azure DevOps par **son propre pack d'écosystème**. Le noyau ne connaît ni Azure DevOps ni Codeine.

### 2.3 Traçabilité : dans le code, reportée dans Azure DevOps

- **Source de vérité** : chaque test cristallisé porte, dans son code, une **référence au cas d'origine**. La référence est versionnée avec le test et résiste aux renommages et déplacements. Elle contient :
  - l'**identifiant du cas** ;
  - la **version du cas** au moment de la cristallisation ;
  - l'**identifiant de la formalisation** figée dont le test est issu (ADR-004).
- **Report** : après le pilote, le harness reporte ce lien dans Azure DevOps (association du test automatisé, statut d'automatisation du cas). Ce report est une écriture soumise à approbation selon la matrice d'autonomie. La dette d'automatisation devient ainsi visible dans l'outil.
- **Mécanisme** : la forme de la référence est propre à chaque framework (étiquette, attribut, convention de nommage). Elle relève du **pack d'automatisation**, sans bibliothèque du harness (§2.5).

### 2.4 Publication des verdicts : seulement les verdicts validés, après le pilote

Après le pilote, seuls les verdicts **validés** ou **définitifs** sont publiés dans Azure DevOps comme résultats d'exécution. Les propositions non validées n'y vont jamais.

| Verdict du harness (ADR-004) | Résultat publié |
|---|---|
| Réussi | Passed |
| Échoué | Failed |
| Non concluant (y compris instable) | Inconclusive |
| Bloqué : précondition non satisfaite | Blocked |
| Non exécutable : attendu ambigu | Not Executed, avec le motif |
| Erreur du harness | **Non publié** : c'est un incident d'outillage, pas un résultat de test |

Chaque résultat publié porte un **lien vers les preuves**, sa **nature** (déterministe ou mixte) et son **statut** (validé ou définitif). *(Les preuves restent dans le stockage local du porteur, 90 jours (ADR-009 §3.3, ADR-013) : ce lien n'est utilisable que sur son poste et pendant cette durée. Le contenu de preuve joint au résultat publié sera fixé à l'activation de la publication, après le pilote.)*

### 2.5 Tests cristallisés : aucune dépendance au harness

Un test cristallisé est un **test ordinaire du framework du projet** :

- il s'exécute dans la CI existante, **sans le harness** ;
- il n'importe aucune bibliothèque du harness ;
- seule la référence au cas (§2.3) le rattache à son origine.

Les rejeux sans LLM exigés par le pilote (ADR-003 §2.4) se font avec l'outillage d'exécution du projet.

---

## 3. Conséquences

### 3.1 Le harness doit construire son propre accès à Azure DevOps

Sans lien avec Codeine, le **pack Azure DevOps** est à construire. Il recouvre en partie ce que Codeine fait déjà. C'est le prix de l'indépendance, accepté.

| Capacité du pack | Classe d'action (ADR-005) | Quand |
|---|---|---|
| Lire un cas : étapes, attendus, version | C0 | Pilote |
| Lire les anomalies ouvertes (cas pièges, ADR-003) | C0, **réservé au porteur, jamais exposé à l'agent** (exécution à l'aveugle, ADR-008 §2.4) | Pilote |
| Reporter le lien de traçabilité et le statut d'automatisation | C2, sur approbation | Après le pilote |
| Publier un résultat d'exécution | Écriture, classe déclarée par l'outil (D7) *(classe et délégation à fixer avant activation, ADR-005 §6)* | Après le pilote |

**Identités.** Pendant le pilote, l'accès est en **lecture seule**. Après le pilote, les écritures passent par une **identité dédiée au harness**, distincte des comptes humains, conformément à G5. Elles restent ainsi attribuables. L'humain qui a approuvé est consigné dans la trace et dans le commentaire de l'écriture. Les jetons d'accès restent hors du contexte du LLM (G1).

### 3.2 Une surface du testeur toujours à trouver

Codeine écarté, la question de **D15** reste entière : par quoi le testeur, qui ne code pas, déclenche-t-il le harness, relit-il les preuves et valide-t-il ? *(Tranchée depuis par ADR-015 : l'hôte agentique et la vue de revue.)*

### 3.3 La version du cas dans la référence : détecter l'obsolescence

La référence porte la version du cas au moment de la cristallisation. Si le cas évolue ensuite dans Azure DevOps, l'écart est **détectable** : le test cristallisé est peut-être obsolète, et sa formalisation est invalidée (ADR-004 §2.3). C'est une première prise sur le problème de maintenance (P3), sans effort supplémentaire.

### 3.4 Deux circuits de résultats, à ne pas confondre

| Circuit | Ce qui s'exécute | Qui publie les résultats |
|---|---|---|
| **Exécution par l'agent** | Cas manuel exécuté par le harness | Le harness, après validation (§2.4) |
| **Rejeu cristallisé** | Test automatisé ordinaire | La CI du projet, par ses moyens habituels |

Un même cas peut donc avoir des résultats issus des deux circuits. La nature du résultat (agent ou test automatisé) doit être lisible dans Azure DevOps.

### 3.5 Agnosticisme préservé

Azure DevOps n'est qu'un **pack**. Un projet sous un autre outil de gestion de tests aurait besoin d'un autre pack, sans modifier le noyau. La correspondance du §2.4 appartient au pack Azure DevOps, et non au modèle de verdict.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Codeine comme source de données, comme surface, ou les deux** | Non retenu : indépendance du harness vis-à-vis de Codeine |
| **Lien dans le code seul** | La dette resterait invisible dans Azure DevOps |
| **Lien dans Azure DevOps seul** | Fragile face aux renommages et déplacements du test |
| **Verdicts conservés dans les rapports du harness seuls** | Double saisie pour les équipes qui suivent leurs campagnes dans Azure DevOps |
| **Dépendance légère ou exécution par le harness** | Couplerait la régression du projet au harness ; contraire au gradient de déterminisme (ADR-004 §3.1) |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D7** Contrat d'outil | Classes d'action des outils du pack Azure DevOps ; mécanisme de référence propre à chaque pack d'automatisation |
| **D8** Contexte | Azure DevOps comme source des cas, des versions et des anomalies |
| **D14** Intégration | Configuration du pack Azure DevOps (organisation, projet, identités) ; format de la référence au cas |
| **D15** Surface | Entièrement ouverte, Codeine étant écarté *(tranchée depuis par ADR-015)* |
