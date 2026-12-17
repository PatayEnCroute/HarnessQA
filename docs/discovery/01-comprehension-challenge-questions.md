# QA Harness : découverte produit

## 01 · Compréhension, challenge de la vision et questions structurantes

> **Statut** : document de travail, à challenger.
> **Aucune décision n'est prise ici et aucune stack technique n'est choisie.** Les décisions seront tracées une à une dans le registre (§15).
> **Date** : 17/12/2026
>
> **Évolutions depuis la rédaction** (ce document reste l'analyse initiale ; les décisions font foi) :
> - D1 tranchée ([ADR-001](../decisions/ADR-001-nature-produit-utilisateurs.md)) : le harness devient une **dépendance agnostique du produit**, avec deux modes, l'exécution fonctionnelle par agent et la production d'automatisation, reliés par la cristallisation.
> - D2 tranchée ([ADR-002](../decisions/ADR-002-ambition-probleme-mesure.md)) : ambition de **productivité**, contre l'exécution manuelle répétitive et la dette d'automatisation invisible (problèmes P10 et P11, ajoutés à ceux du §3).
> - D3 tranchée ([ADR-003](../decisions/ADR-003-pilote.md)) : pilote **API puis web**, 5 cas mesurés et 1 cas piège par type d'application, recette partagée avec données réservées, porteur seul.
> - D4 tranchée ([ADR-004](../decisions/ADR-004-role-llm-verdict.md)) : **le LLM formalise, le harness vérifie sur preuve brute**. Seul un verdict entièrement déterministe peut devenir définitif ; le principe n°3 est reformulé.
> - D5 tranchée ([ADR-005](../decisions/ADR-005-modele-autonomie.md)) : matrice classe d'action × environnement avec des profils N0 à N4, réglée par le projet sous un noyau dur intangible ; promotion sur seuils et décision humaine, rétrogradation manuelle.
> - D9 tranchée ([ADR-009](../decisions/ADR-009-donnees-securite-conformite.md)) : données de recette fictives, donc aucun blocage ; pas de politique d'entreprise ni de validation (risque accepté, conception « prête à valider ») ; garanties de sécurité G1 à G5 intangibles.
> - D6 tranchée ([ADR-006](../decisions/ADR-006-integration-ecosysteme.md)) : Azure DevOps reste le système de référence, accédé par un pack propre au harness, sans lien avec Codeine. Le lien de traçabilité vit dans le code du test et est reporté dans Azure DevOps. Seuls les verdicts validés sont publiés, et les tests cristallisés ne dépendent pas du harness.
> - D7 tranchée ([ADR-007](../decisions/ADR-007-contrat-outil-gouvernance.md)) : quatre concepts publics (primitive, recette, skill, agent), contrat complet, trois régimes de création dès le pilote (bac à sable borné à l'analyse), découverte dynamique bornée par la politique. Une alerte de charge est posée pour le pilote.
> - D10 tranchée ([ADR-010](../decisions/ADR-010-strategie-evaluation.md)) : application témoin dédiée à défauts activables dès le pilote ; une suite générique et une suite par projet ; suite rapide à chaque changement, suite complète avant version et à chaque changement de modèle ; second fournisseur aux bilans ; 0 faux vert bloquant. *(Second hôte depuis ADR-016.)*
> - D14 tranchée ([ADR-014](../decisions/ADR-014-contrat-integration-projet.md)) : un dossier dédié dans le dépôt du projet, une configuration déclarative validée au chargement, un socle minimal par mode, des formalisations versionnées dans le dépôt, et les cas de l'application témoin en fichiers.
> - D8 tranchée ([ADR-008](../decisions/ADR-008-strategie-contexte.md)) : un socle fixe complété à la demande ; le cas fait foi et l'agent n'arbitre jamais ; une mémoire automatique encadrée (non validée, purgeable, sans effet sur les verdicts) ; exécution à l'aveugle.
> - **Correction de vision ([ADR-016](../decisions/ADR-016-correction-hotes-agentiques.md))** : le harness **se branche sur des hôtes agentiques** (Claude Code, Codex, Antigravity…) ; il n'a pas de boucle d'agent propre et n'appelle aucun modèle. Partout où ce document parle d'« orchestrer des LLM » ou de « fournisseur », lire : l'hôte orchestre et porte le modèle, le harness apporte outils, skills, verdict, politique, preuves et évaluation.
> - D15 tranchée ([ADR-015](../decisions/ADR-015-surface-interaction-testeur.md)) : l'hôte est la surface principale, une vue de revue du harness porte toutes les décisions humaines ; surface complète dès le pilote ; tout à l'aveugle au pilote, puis aveugle asymétrique avec leurres ; formalisations écrites sur branche par le harness au nom du testeur.
> - Points d'ADR-015 et ADR-016 confirmés : pilote sur **Claude Code**, **Antigravity** comme second hôte aux bilans (avec un modèle d'une autre famille) ; protection de la décision humaine confirmée ; le harness n'appelle jamais un modèle directement, y compris pour les évaluations.
> - D11 tranchée ([ADR-011](../decisions/ADR-011-modele-economique.md)) : abonnements partout, aucune consommation d'API ; coût par cas mesuré sans seuil ; rentabilité jugée par un point mort en heures (construction et maintenance face au temps net gagné), visé dans les 12 mois qui suivent la fin du pilote (ADR-012) ; budgets par run en durée, actions et part de quota, calibrés sur mesures ; passages longs planifiés et plafonnés.
> - D12 tranchée ([ADR-012](../decisions/ADR-012-organisation-contribution-support.md)) : le harness est l'outil du porteur, **sans ouverture prévue** à d'autres équipes ; porteur seul propriétaire et mainteneur ; contribution fermée (demandes seulement) ; pas de modèle de support ni de 1.0 planifiée ; règle : ne rien concevoir pour des équipes tierces tant que l'ouverture n'est pas décidée ; horizon du point mort rattaché à la fin du pilote.
> - D13 tranchée ([ADR-013](../decisions/ADR-013-stack-technique.md)) : TypeScript sur Node.js ; serveur MCP ; Bruno (API) et Playwright (web) pour le pilote ; fichiers locaux et SQLite hors du dépôt ; vue de revue en Angular, configuration en YAML validée par JSON Schema. **Toutes les décisions de la série sont tranchées.**
> - Points ouverts levés le 17/12/2026 : capacités de Claude Code et d'Antigravity vérifiées (matrice en ADR-016 §6) ; conditions d'abonnement et lecture du quota précisées (ADR-011 §3.4) ; packs d'hôte en plugins (ADR-013 §2.3) ; cas du pilote confirmés dans Azure DevOps, code du harness sur GitHub sans données de l'entreprise ; projet pilote à usage interne (ADR-009). Restent au porteur, au démarrage de chaque étape : les 5 cas et l'anomalie piège.

---

## 0. En une page

**Ce que je comprends.** Vous voulez construire un *harness* : l'ossature qui entoure un LLM (boucle d'exécution, outils, contexte, garde-fous, traces, évaluation) pour lui faire accomplir des tâches de Quality Engineering de façon fiable, et décharger les équipes QA des tâches répétitives à faible valeur ajoutée.

**Ma reformulation.** Le QA Harness n'est pas « un LLM qui teste ». C'est **un système qui transforme des intentions de qualité en vérifications reproductibles, adossées à des preuves**. Le LLM raisonne, propose et orchestre. Des outils déterministes vérifient. L'humain décide, selon un niveau d'autonomie explicite.

**Les cinq challenges principaux :**

1. La vision décrit surtout des *capacités de solution* (sélection dynamique, création d'outils…). Les *problèmes* et les *utilisateurs* restent à expliciter et à mesurer.
2. Le mot « harness » recouvre trois produits différents (copilote, agent CI, plateforme) qui ne se conçoivent pas de la même façon.
3. Le problème le plus dur du test, l'**oracle** (savoir ce qui est correct), n'est pas résolu par un LLM. Il est même aggravé : oracles hallucinés, tests tautologiques.
4. La **fiabilité** ne viendra pas du modèle mais de l'architecture : LLM à la conception, déterminisme à l'exécution, preuves obligatoires, garde-fous appliqués par le harness et non par le prompt.
5. La **durabilité**, dans un domaine où les modèles changent tous les quelques mois, se joue sur les contrats (outil, verdict, trace, preuve) et les évaluations. Pas sur les prompts ni sur un modèle donné.

**Démarche recommandée.** Un noyau minimal mais bien découpé, validé par **un cas d'usage pilote vertical**, en lecture seule, fréquent et mesurable sur l'historique. Le jeu d'évaluation est construit **avant** la première fonctionnalité. Les abstractions de plateforme sont extraites au deuxième ou troisième cas d'usage, pas avant.

---

## 1. Ma compréhension du produit

### 1.1 Définition proposée (à challenger)

> Le **QA Harness** est un environnement d'exécution qui permet à des agents LLM de réaliser des tâches de Quality Engineering de manière **outillée, bornée, traçable et évaluée**. Il transforme des intentions de test en **vérifications reproductibles appuyées sur des preuves**, et adapte le niveau d'autonomie de l'agent au risque de chaque action.

Quatre propriétés en découlent. Elles serviront de critères pour toutes les décisions suivantes.

| Propriété | Signification |
|---|---|
| **Outillé** | L'agent agit uniquement à travers des outils déclarés, contractualisés et versionnés. |
| **Borné** | Ce que l'agent a le droit de faire est décidé et appliqué par le harness, pas par le prompt. |
| **Traçable** | Chaque run est reconstituable : contexte fourni, décisions, appels d'outils, preuves, verdict. |
| **Évalué** | Le harness est lui-même testé en continu contre un référentiel de tâches au résultat connu. |

### 1.2 Ce que le produit n'est pas (proposition)

- **Pas un framework de test de plus.** Il orchestre les frameworks et outils existants, il ne les remplace pas.
- **Pas un outil de gestion de tests.** Le système de référence des exigences, cas et résultats reste ailleurs (à décider : D6).
- **Pas un oracle.** Il n'est pas la source de vérité sur le comportement attendu.
- **Pas un décideur de mise en production.** Le go/no-go reste une responsabilité humaine.

### 1.3 Trois produits possibles derrière le mot « harness »

| | A. Copilote QA | B. Agent QA dans la chaîne CI/CD | C. Plateforme de harness |
|---|---|---|---|
| **Utilisateur** | Testeur, ingénieur QA, PO | Pipeline, équipe | Équipes qui construisent leurs propres agents QA |
| **Déclencheur** | Demande humaine | Événement (PR, US résolue, nightly) | n/a |
| **Autonomie typique** | N1–N2 | N3–N4 | Paramétrable |
| **Exigence clé** | Pertinence, ergonomie | Fiabilité, reproductibilité, coût | Extensibilité, contrats, gouvernance |
| **Risque principal** | Gadget peu utilisé | Faux verts, bruit en CI | Plateforme sans utilisateurs |

Votre vision (sélection et création d'outils, niveaux d'autonomie) penche vers **C**. Mon avis : **C est la bonne cible d'architecture, mais un mauvais point de départ produit.** Les bonnes abstractions de plateforme se découvrent en livrant A puis B sur des cas réels. Décision structurante : **D1**.

### 1.4 Modèle conceptuel (indépendant de toute technologie)

```mermaid
flowchart LR
  T["Déclencheurs<br/>humain · CI · événement · planifié"] --> K
  subgraph K["Noyau du harness"]
    O["Orchestration<br/>boucle agent"]
    P["Moteur de politique<br/>autonomie · budgets"]
    C["Assembleur de contexte"]
    R["Registre d'outils<br/>et de skills"]
    TR["Traces et preuves"]
  end
  K --> A["Adaptateurs d'outils<br/>gestion de tests · CI · navigateur<br/>API · bases · logs"]
  A --> S[("Système sous test<br/>et environnements")]
  K <--> H["Humain<br/>validation · arbitrage"]
  E["Évaluation du harness<br/>jeux de référence · métriques"] -.-> K
```

| Composant | Responsabilité |
|---|---|
| **Orchestration** | Boucle raisonnement/action de l'agent, découpage en sous-tâches, délégation. |
| **Moteur de politique** | Applique les niveaux d'autonomie, les budgets (temps, coût, nombre d'actions), les actions interdites. Décide quand une validation humaine est requise. |
| **Assembleur de contexte** | Sélectionne, filtre, masque et trace l'information fournie au LLM. |
| **Registre d'outils et de skills** | Catalogue contractualisé et versionné de ce que l'agent peut faire. |
| **Traces et preuves** | Enregistre tout pour l'audit, le rejeu et l'évaluation. |
| **Évaluation** | Mesure la qualité du harness à chaque changement (prompt, outil, modèle). |

---

## 2. Challenge de la vision

### 2.1 La solution avant le problème

La vision énumère des capacités (sélection dynamique, création d'outils, niveaux d'autonomie) avant d'énoncer les problèmes QA et les utilisateurs. Risque : un produit techniquement élégant que personne n'utilise.
→ Rattacher chaque capacité à un problème mesuré (§3). Une capacité sans problème associé sort du périmètre.

### 2.2 Le problème de l'oracle

Un LLM peut produire des tests qui *encodent le comportement actuel* plutôt que le comportement *attendu* : si l'application est buggée, le test généré valide le bug. Plus largement, le LLM excelle à produire du *plausible*, c'est-à-dire l'inverse de ce qu'on attend d'un oracle.
→ Rendre explicite le type d'oracle de chaque vérification (§9.3). Utiliser le LLM pour **formaliser** des oracles (transformer des critères d'acceptation en assertions, propriétés, tables de décision) plutôt que pour **être** l'oracle. La qualité des spécifications devient un sujet du produit, pas un prérequis externe.

### 2.3 Le faux vert est la faute capitale

Les coûts d'erreur sont asymétriques. Un faux rouge coûte du temps d'analyse. Un faux vert coûte un défaut échappé et détruit la confiance dans tout le système.
→ Préférer « non concluant » à une conclusion devinée. Le taux de faux verts est la métrique n°1 du produit.

### 2.4 L'autonomie n'est pas un objectif

L'objectif est le **gain net** : temps humain économisé, moins le temps passé à vérifier les sorties de l'agent, moins le coût de ses erreurs. Une autonomie élevée assortie d'une revue humaine fastidieuse peut avoir un gain négatif.
→ Mesurer le gain net, pas le taux d'automatisation.

### 2.5 « Plus de tests » ne veut pas dire « plus de qualité »

Générer des cas de test en masse augmente la dette de maintenance et le bruit.
→ Mesurer la valeur en risque couvert et en défauts détectés (si possible tôt), pas en nombre de tests produits.

### 2.6 La création dynamique d'outils est la capacité la plus risquée

Un agent qui crée et enregistre ses propres outils introduit des risques de sécurité, de prolifération, de dérive de qualité et de perte de reproductibilité.
→ Distinguer *composer*, *proposer* et *exécuter du code éphémère* (§7.4). Jamais d'auto-enregistrement sans pipeline de validation.

### 2.7 La durabilité ne viendra pas de là où on l'attend

Les modèles, leurs forces, leurs faiblesses et leurs prix changent tous les quelques mois. Un harness qui compense à grand renfort d'ingénierie les faiblesses du modèle actuel deviendra du poids mort au modèle suivant.
→ Investir la durabilité dans ce qui est stable : contrats d'outils, modèle de verdict et de preuve, format de trace, politiques d'autonomie, jeux d'évaluation. Traiter prompts et choix de modèle comme des **consommables remplaçables**. Garder l'échafaudage autour du modèle fin et retirable.

### 2.8 Les garde-fous ne peuvent pas vivre dans le prompt

« Ne supprime jamais de cas de test » écrit dans un prompt est une préférence, pas une garantie : un contenu injecté ou un raisonnement erroné peut la contourner.
→ Les règles d'autonomie, d'accès et de budget sont appliquées par le harness, en dehors du LLM.

---

## 3. Les problèmes QA à résoudre (hypothèses à valider)

Hypothèses issues de pratiques courantes en Quality Engineering, à confirmer ou invalider avec vos données. Pour chacune, un indicateur de base à mesurer **avant** de construire : sans lui, aucun gain ne pourra être démontré.

| # | Problème | Symptôme | Indicateur de base |
|---|---|---|---|
| P1 | Conception des tests lente | Les cas arrivent après le développement ; la QA devient le goulot du sprint | Délai entre US « résolue » et cas prêts ; temps de rédaction par US |
| P2 | Spécifications peu testables | Ambiguïtés découvertes en test, allers-retours avec le PO, défauts de malentendu | Allers-retours par US ; part des anomalies dues à une spec ambiguë |
| P3 | Maintenance des tests | Critères qui changent, interface qui bouge, cas obsolètes | Part du temps QA en maintenance ; nombre de cas obsolètes |
| P4 | Bruit d'exécution | Échecs triés à la main : vrai défaut, test cassé, environnement, données, instabilité | Temps de triage par run ; taux de tests instables |
| P5 | Régression longue ou mal ciblée | Tout est rejoué, ou au contraire on rejoue au jugé | Durée de campagne ; défauts échappés en régression |
| P6 | Traçabilité et reporting manuels | Bilans de campagne et matrices de couverture faits à la main | Temps de préparation des bilans |
| P7 | Données et environnements de test | Tests bloqués en attente ; données personnelles copiées de la production | Temps d'attente ; tests bloqués ; conformité RGPD |
| P8 | Rapports d'anomalie hétérogènes | Bugs non reproductibles, doublons, informations manquantes | Taux de « non reproductible » ; doublons |
| P9 | Connaissance concentrée | Savoir métier et méthode reposent sur quelques personnes | Dépendance à des personnes clés (qualitatif) |

**Question préalable à toutes les autres.** Cherchez-vous surtout :

- de la **productivité** : faire la même QA plus vite et moins cher ;
- de l'**efficacité** : trouver plus de défauts, plus tôt ;
- de la **capacité** : tester ce que vous ne testez pas du tout aujourd'hui (exploration, cas limites, non-fonctionnel) ?

Ces trois ambitions mènent à trois produits, trois jeux de métriques et trois niveaux de risque différents.

---

## 4. Tâches à faible valeur ajoutée automatisables

### 4.1 Grille d'évaluation

Chaque tâche candidate se juge sur cinq axes :

- **Fréquence × temps passé** (à mesurer chez vous) ;
- **Gain potentiel** ;
- **Risque d'erreur silencieuse** : une erreur de l'agent passerait-elle inaperçue ?
- **Réversibilité** de l'action ;
- **Vérifiabilité** : peut-on mesurer la qualité de la sortie sur l'historique ?

> **Point d'attention.** « Faible valeur ajoutée pour l'humain » ne veut pas dire « faible risque ». Le triage automatique et la réparation automatique de tests sont répétitifs, mais une erreur peut y masquer un vrai défaut.

### 4.2 Candidates

| # | Tâche | Gain | Risque silencieux | Vérifiable sur l'historique | Autonomie initiale suggérée |
|---|---|---|---|---|---|
| 1 | Revue de testabilité des critères d'acceptation (ambiguïtés, cas manquants, contradictions) | Élevé | Faible | Moyen | N1–N2 |
| 2 | Triage des échecs d'exécution (défaut / test / environnement / données / instable) | Élevé | **Élevé** si un vrai défaut est classé « instable » | **Élevé** (décisions humaines passées) | N2, jamais de clôture automatique |
| 3 | Proposition de mise à jour des cas après changement des critères | Moyen à élevé | Moyen | Élevé | N1–N2 |
| 4 | Rédaction de cas de test ou de scénarios Gherkin depuis les critères | Moyen | Moyen (tests tautologiques, couverture illusoire) | Moyen | N1 |
| 5 | Sélection des tests de régression selon l'impact d'un changement | Élevé | **Élevé** (test non sélectionné = défaut échappé) | Élevé | N1, en comparaison avec la régression complète |
| 6 | Détection des tests instables, proposition de quarantaine | Moyen | Moyen | Élevé | N2 |
| 7 | Rapports d'anomalie à partir de notes d'exploration, logs, traces | Moyen | Faible | Moyen | N1–N2 |
| 8 | Détection de doublons d'anomalies | Moyen | Faible | Élevé | N2 |
| 9 | Jeux de données de test synthétiques et conformes | Élevé | Moyen | Moyen | N2 en environnement isolé |
| 10 | Bilans de campagne, matrices exigences ↔ tests ↔ résultats | Moyen | Faible | Élevé | N2–N3 |
| 11 | Réparation automatique de tests (sélecteurs, données) | Moyen | **Très élevé** si elle modifie une attente | Moyen | N1 ; **interdit** de modifier une assertion sans humain |
| 12 | Revue de code de tests (conventions, anti-patterns, robustesse) | Moyen | Faible | Moyen | N1–N2 |

### 4.3 Candidats pilotes recommandés

Les meilleurs pilotes combinent gain élevé, lecture seule et vérifiabilité sur l'historique :

- **Triage des échecs d'exécution (n°2)** : volume élevé, mesurable immédiatement contre les décisions humaines passées, valeur visible par tous.
- **Revue de testabilité des critères (n°1)** : risque très faible, effet *shift-left*, oblige à traiter le problème de l'oracle à la source.
- **Maintenance des cas après changement des critères (n°3)** : si l'écosystème détecte déjà ces changements, le harness apporte la proposition de mise à jour.

À éviter en pilote : **n°5 et n°11** (risque silencieux élevé, confiance difficile à établir au départ).

---

## 5. Niveaux d'autonomie du LLM

### 5.1 Échelle proposée

| Niveau | Nom | L'agent… | L'humain… |
|---|---|---|---|
| **N0** | Déterministe | n'intervient pas (outil classique) | pilote |
| **N1** | Suggestion | propose (texte, brouillon) sans agir | relit, décide, exécute |
| **N2** | Action en lecture seule | lit, exécute en bac à sable, analyse, produit un rapport | valide avant toute écriture |
| **N3** | Écriture réversible supervisée | écrit des artefacts réversibles (brouillon de cas, commentaire, branche) | valide a posteriori ; approuve tout irréversible |
| **N4** | Autonomie bornée | agit seul dans un périmètre et un budget définis | supervise par exception (alertes, échantillonnage) |
| **N5** | Autonomie complète | agit sans supervision | *déconseillé en QA* |

### 5.2 L'autonomie n'est pas un réglage global

Elle se décide **par action** :

> **autonomie = f(tâche, classe d'effet de bord de l'outil, environnement, fiabilité démontrée, réversibilité)**

Exemple : « créer un cas de test » peut être N3 en brouillon dans un espace de travail, et N1 dans le référentiel de recette officiel.

### 5.3 L'autonomie se gagne par la preuve

Parcours proposé pour chaque cas d'usage :

1. **Mode fantôme** : l'agent travaille en parallèle des humains sans rien publier ; on compare.
2. **Assisté (N1–N2)** dès que les métriques d'évaluation atteignent un seuil fixé à l'avance.
3. **Supervisé (N3)** après une période d'acceptation stable.
4. **Par exception (N4)** uniquement pour des tâches à faible risque silencieux.

Avec **rétrogradation automatique** en cas d'incident ou de dérive des métriques.

### 5.4 Actions qui restent humaines quel que soit le niveau (proposition)

- Modifier un résultat attendu ou une assertion pour faire passer un test.
- Clôturer, supprimer ou déclasser un cas de test ou une anomalie.
- Décider d'un go/no-go de livraison.
- Agir sur un environnement partagé ou de production.
- Élargir ses propres permissions ou enregistrer un nouvel outil.

---

## 6. Sélection dynamique des outils

### 6.1 Le problème

Plus le catalogue grandit, plus la précision de sélection baisse : descriptions qui se chevauchent, contexte consommé par les définitions d'outils, choix non reproductibles.

### 6.2 Approches (à combiner, de la plus simple à la plus sophistiquée)

| Approche | Principe | Quand |
|---|---|---|
| **Toolsets par skill** | Chaque type de tâche déclare son jeu d'outils restreint | Par défaut, dès le départ |
| **Pré-filtrage déterministe** | Le harness retire les outils non autorisés (permissions, environnement, niveau d'autonomie) avant que le LLM choisisse | Toujours |
| **Découverte à la demande** | Le LLM cherche dans le catalogue et ne charge la définition complète que des outils utiles | Quand le catalogue dépasse quelques dizaines d'outils |
| **Délégation à des sous-agents** | Un orchestrateur délègue à des agents spécialisés, chacun avec peu d'outils | Tâches longues ou multi-domaines |
| **Plan validé** | Le LLM annonce son plan et les outils prévus ; le harness le valide contre la politique avant exécution | Actions à risque |

### 6.3 Recommandations

- Commencer par **toolsets par skill + pré-filtrage déterministe**. N'ajouter la découverte dynamique que lorsque le besoin est mesuré.
- **Une capacité = un outil.** Les chevauchements sont la première cause d'erreur de sélection.
- **Les descriptions d'outils sont des prompts** : elles se testent et s'évaluent comme tels.
- **Journaliser chaque choix d'outil** (outils disponibles, outil choisi, raison) pour pouvoir l'évaluer (§10).

---

## 7. Création et standardisation des outils

### 7.1 Taxonomie proposée

| Niveau | Définition | Exemple |
|---|---|---|
| **Primitive** | Action atomique, déterministe, contractualisée | Exécuter une suite de tests, appeler une API, lire des logs, interroger une base |
| **Recette** | Enchaînement déterministe de primitives | « Rejouer un test en échec 3 fois et collecter les preuves » |
| **Skill** | Savoir-faire procédural pour une tâche QA : instructions, toolset, format de sortie, critères de qualité | « Revue de testabilité d'une US » |
| **Agent** | Rôle qui combine des skills sous une politique d'autonomie | « Agent de triage » |

### 7.2 Contrat d'outil standard (champs proposés)

| Champ | Rôle |
|---|---|
| **Identité et version** | Nom, version sémantique, propriétaire |
| **Intention** | Ce que fait l'outil, quand l'utiliser, quand **ne pas** l'utiliser. Description destinée au LLM, distincte de la documentation humaine |
| **Entrées / sorties** | Schémas typés, exemples |
| **Classe d'effet de bord** | Lecture seule · écriture réversible · écriture irréversible · externe (notification, envoi) |
| **Propriétés** | Idempotence, déterminisme, durée maximale, coût |
| **Préconditions** | Environnement, permissions, état requis |
| **Taxonomie d'erreurs** | Erreurs typées et actionnables (réessayable, bloquante, entrée invalide…) |
| **Preuves émises** | Ce que l'outil produit comme preuve (log, capture, trace, état) |
| **Données sensibles** | Manipule-t-il des données personnelles ou des secrets ? Quel masquage ? |
| **Tests et évaluation** | Tests propres de l'outil + cas d'évaluation de sa sélection par le LLM |

> **Point clé.** La classe d'effet de bord déclarée dans le contrat alimente directement le moteur de politique. C'est ce qui relie standardisation des outils et niveaux d'autonomie : le harness sait qu'un outil irréversible exige une approbation sans qu'on le code au cas par cas.

### 7.3 Cycle de vie

**Proposition → Incubation** (bac à sable, N1 uniquement) **→ Validation** (tests, évaluation, revue humaine et sécurité) **→ Publication** (registre, versionné) **→ Dépréciation** (avec période de transition).

### 7.4 Création d'outils par le LLM : trois régimes distincts

| Régime | Ce que fait le LLM | Garde-fous |
|---|---|---|
| **Composer** | Enchaîne des outils existants pendant un run | Régime normal, soumis à la politique |
| **Proposer** | Rédige un nouvel outil (code, contrat, tests) à partir d'un gabarit | Cycle de vie complet ; jamais d'auto-enregistrement |
| **Script éphémère** | Écrit du code jetable pour une analyse ponctuelle | Bac à sable isolé, ni écriture ni réseau hors liste blanche, conservé dans la trace |

Les scripts éphémères récurrents sont les meilleurs candidats à devenir des outils standards : le catalogue grandit ainsi à partir de besoins réels et non anticipés.

---

## 8. Gestion du contexte fourni au LLM

### 8.1 Enjeu

Le contexte est le premier levier de qualité et le premier poste de coût. Trop peu : l'agent invente. Trop : il se dilue, coûte cher et rate l'information importante.

### 8.2 Typologie des sources

| Source | Exemples |
|---|---|
| **Instructions** | Rôle, skill, règles, format de sortie |
| **Tâche** | US, critères d'acceptation, diff de code, run en échec |
| **Connaissance** | Glossaire métier, architecture, conventions de test, règles de gestion |
| **Historique** | Runs passés, anomalies, décisions antérieures |
| **État du run** | Ce que l'agent a déjà fait et observé |
| **Sorties d'outils** | Souvent volumineuses : logs, traces, DOM |

### 8.3 Recommandations

- **Récupération à la demande plutôt que pré-remplissage** : l'agent va chercher via des outils ce dont il a besoin.
- **Prétraitement déterministe des sorties volumineuses** : un log de 50 000 lignes est filtré, résumé et indexé par le harness avant d'atteindre le LLM.
- **Budgets par catégorie** de contexte, appliqués par l'assembleur.
- **Provenance** : chaque élément porte sa source et sa date ; l'agent doit pouvoir citer d'où vient une affirmation.
- **Règle de priorité entre sources contradictoires** : quand spec, code et test divergent, qui fait foi ? C'est une décision produit (D8), pas un détail technique.
- **Hygiène** : masquage des données personnelles et des secrets avant envoi au modèle.
- **Marquage du contenu non fiable** : ce qui vient du système sous test, des tickets ou des logs est une donnée, jamais une instruction (§11, injection).
- **Manifeste de contexte par run** : la liste, avec empreintes, de tout ce qui a été fourni au modèle. C'est la condition de la reproductibilité.
- **Mémoire longue curée** : pas de mémoire qui « apprend » seule ; une base de connaissances dont les ajouts sont validés.
- **Isolation par sous-agent** pour les tâches longues : chaque sous-tâche a son propre contexte et rend un résumé.

---

## 9. Fiabilité et reproductibilité des vérifications

### 9.1 Principe directeur : le LLM à la conception, le déterminisme à l'exécution

Le LLM produit ou paramètre des artefacts de vérification (scripts, assertions, données, requêtes). Ces artefacts sont figés, versionnés, relus si nécessaire, puis exécutés **sans LLM**. Le LLM-juge n'est utilisé que pour des vérifications intrinsèquement floues (clarté d'un message, cohérence visuelle), et toujours calibré contre des jugements humains.

### 9.2 Modèle de verdict

- Verdicts : **Réussi · Échoué · Non concluant · Bloqué · Erreur du harness**. On distingue l'échec du système sous test de l'échec de l'outillage.
- **Pas de verdict sans preuve** : un verdict sans preuve attachée est automatiquement « non concluant ».
- Chaque verdict porte sa **nature** (déterministe ou jugement LLM) et son **origine** (outil, oracle, versions).
- La confiance auto-déclarée par un LLM est mal calibrée. Préférer une confiance **structurelle** : nombre de preuves indépendantes, accord entre plusieurs exécutions, recoupement déterministe.

### 9.3 Types d'oracle, à rendre explicites pour chaque vérification

| Oracle | Exemple | Fiabilité | Rôle possible du LLM |
|---|---|---|---|
| **Spécifié** | Résultat attendu écrit dans le critère | Élevée si la spec est claire | Formaliser le critère en assertion |
| **Référence** | Comparaison à une sortie validée | Élevée | Choisir quoi comparer |
| **Propriété / invariant** | « Le total est la somme des lignes » | Élevée | Proposer des invariants |
| **Différentiel** | Comparer version N et N-1 | Moyenne (détecte des changements, pas des erreurs) | Interpréter les écarts |
| **Heuristique** | « Pas d'erreur 500, pas de texte tronqué » | Moyenne | Proposer des heuristiques |
| **Jugement LLM** | « Le message d'erreur est compréhensible » | Faible à moyenne, à calibrer | Être le juge |
| **Humain** | Validation experte | Variable | Préparer la décision |

### 9.4 Niveaux de reproductibilité

| Niveau | Garantie | Cible |
|---|---|---|
| **R1 Trace** | On voit exactement ce qui s'est passé | Tous les runs |
| **R2 Rejeu** | Rejouer le run avec les réponses du modèle enregistrées redonne les mêmes appels et le même verdict | Toutes les analyses de l'agent |
| **R3 Ré-exécution** | L'artefact figé, ré-exécuté sur le même système et le même environnement, redonne le même verdict | **Tout ce qui conditionne une décision** |
| **R4 Équivalence de régénération** | Relancer le LLM produit un résultat sémantiquement équivalent | Mesurée statistiquement, jamais garantie |

Une température nulle ou une graine fixe ne garantissent pas le déterminisme d'un modèle hébergé : ne pas bâtir la reproductibilité dessus.

### 9.5 Sources d'instabilité souvent hors LLM

État des environnements, données de test partagées, dépendances externes, horloge, ordre d'exécution. Une bonne part de la « non-fiabilité attribuée à l'IA » viendra de là, et doit être traitée comme telle.

### 9.6 Anti-patterns à interdire par conception

- Modifier l'assertion pour faire passer le test.
- Réparer automatiquement un test sans exposer le diff de l'attente.
- Classer un échec « instable » sans l'avoir rejoué.
- Conclure « réussi » sur la seule absence d'erreur visible.

---

## 10. Évaluation du harness lui-même

### 10.1 Principe

**Les évaluations sont la spécification exécutable du produit.** Aucun changement de prompt, d'outil ou de modèle ne part sans passer le jeu d'évaluation, exactement comme du code sans tests.

### 10.2 Quatre niveaux d'évaluation

| Niveau | Question | Méthode |
|---|---|---|
| **Outil** | L'outil fait-il ce que dit son contrat ? | Tests classiques, déterministes |
| **Sélection** | L'agent choisit-il le bon outil avec les bons paramètres ? | Cas étiquetés, journal des choix |
| **Tâche** | L'agent accomplit-il correctement la tâche QA ? | Jeu de référence au résultat connu |
| **Production** | Le harness apporte-t-il un gain réel ? | Échantillonnage avec revue humaine, métriques d'usage |

### 10.3 Jeux d'évaluation à constituer

- **Historique réel** : échecs de runs à cause racine connue, anomalies échappées, US dont les ambiguïtés ont été relevées en affinage, maintenances de tests passées.
- **Application témoin à défauts injectés** : un système contrôlé où l'on sème des bugs connus (approche par mutation) pour mesurer la capacité de détection.
- **Cas adversariaux** : spécifications contradictoires, contenu piégé (injection), outils en panne, environnement indisponible.

### 10.4 Métriques

| Famille | Métriques |
|---|---|
| **Justesse** | Taux de faux verts (**métrique n°1**), taux de faux rouges, rappel sur défauts injectés |
| **Constance** | Proportion de tâches réussies à *chacune* de k exécutions (pass^k), et pas seulement à *au moins une* (pass@k) |
| **Utilité** | Taux d'acceptation des propositions, ampleur des corrections humaines, temps humain net économisé |
| **Coût** | Coût et durée par tâche, nombre d'appels d'outils |
| **Sécurité** | Actions bloquées par la politique, tentatives hors périmètre |

### 10.5 Pièges

- Un LLM-juge utilisé pour évaluer doit lui-même être calibré contre des jugements humains.
- Loi de Goodhart : une métrique optimisée cesse d'être un bon indicateur. Croiser les métriques.
- Un changement de modèle déclenche une campagne de régression complète du harness.

---

## 11. Limites et risques

| Risque | Impact | Principe de mitigation |
|---|---|---|
| Faux verts, verdicts hallucinés | Défauts échappés, perte de confiance | Preuves obligatoires, « non concluant » par défaut, métrique n°1 |
| Tests tautologiques | Couverture illusoire | Oracles explicites, défauts injectés |
| Biais d'automatisation | Les humains valident sans lire | Revue ciblée, échantillonnage, preuves et incertitudes mises en avant |
| Érosion des compétences QA | Dépendance, perte d'expertise | L'agent explique ; l'humain reste auteur des décisions de test |
| Injection de prompt via le système sous test, les tickets, les logs | L'agent exécute des instructions malveillantes | Contenu marqué non fiable, politique appliquée hors LLM, moindre privilège |
| Actions destructrices | Environnement ou référentiel corrompu | Classes d'effets de bord, approbations, bac à sable |
| Données personnelles et secrets envoyés au modèle | Non-conformité RGPD, fuite | Masquage, choix d'hébergement, données synthétiques |
| Coûts imprévisibles | Boucles d'agent coûteuses | Budgets et coupe-circuits appliqués par le harness |
| Dépendance à un fournisseur ou un modèle | Rupture lors d'une dépréciation | Abstraction du modèle, évaluations portables |
| Prolifération d'outils | Dette de maintenance | Cycle de vie, propriétaire par outil, dépréciation |
| Indisponibilité du modèle | Blocage de la chaîne | Mode dégradé : les parties déterministes continuent de fonctionner |
| Plateforme sans utilisateurs | Investissement perdu | Cas d'usage pilote d'abord, abstractions extraites ensuite |
| Responsabilité floue | Qui répond d'un défaut échappé ? | Décisions de livraison humaines, traçabilité complète |
| Réglementation (AI Act, contrats clients) | Obligations de transparence, interdiction d'envoi de données | Qualification juridique en amont (D9) |

**Limites intrinsèques à assumer.** Le LLM ne connaît pas votre métier mieux que vos spécifications. Il ne remplace ni l'exploration humaine fine, ni le jugement sur le risque métier. Il ne rend pas fiable un environnement de test qui ne l'est pas.

---

## 12. Angles morts de la vision

1. **Les utilisateurs.** Qui utilise le harness, à quel moment de son travail, et qui en est le « client » interne ? Testeurs, automaticiens, développeurs, PO, responsables QA n'ont pas les mêmes besoins.
2. **La mesure de départ.** Sans indicateurs mesurés avant (§3), aucun gain ne sera démontrable ; le produit sera jugé à l'impression.
3. **L'oracle et la qualité des spécifications** (§2.2). C'est le vrai goulot : un harness brillant sur des spécifications floues produira des vérifications floues.
4. **Données et environnements de test.** Souvent le premier frein réel à l'automatisation, absent de la vision.
5. **Le modèle de menace.** Le système sous test, les tickets et les logs sont des entrées non fiables pour un agent qui a des droits d'écriture.
6. **L'écosystème existant.** Que réutilise-t-on, qu'orchestre-t-on, que remplace-t-on ? L'environnement de travail contient déjà un connecteur (Codeine) qui expose les données QA d'Azure DevOps (US, cas de test, Gherkin, maintenance des tests, cahiers d'exploration) et une notion de « skill » de méthode QA. Composant du harness, source de données, ou périmètre voisin ?
7. **Le cycle de vie des artefacts produits.** Qui possède, relit, maintient et supprime les tests, rapports et données générés par l'agent ?
8. **L'économie.** Coût par tâche, budget, retour sur investissement attendu, horizon.
9. **Le facteur humain.** Calibrage de la confiance, ergonomie de la revue (la fatigue de revue tue l'adoption), explicabilité des décisions.
10. **Le mode dégradé.** Que fait le produit quand le modèle est indisponible, trop lent ou trop cher ?
11. **La boucle d'apprentissage.** Comment les corrections humaines améliorent-elles le harness, sans auto-modification incontrôlée ?
12. **La gouvernance.** Qui possède le harness, les outils, les prompts, les évaluations ? Quel modèle de contribution entre équipes ?
13. **Le multi-équipes, multi-produits.** Configuration, isolation des données et des connaissances par produit.
14. **Le périmètre de test.** Fonctionnel seulement, ou aussi performance, sécurité, accessibilité ? Tests scriptés seulement, ou aussi exploration autonome ?
15. **La conformité.** RGPD, AI Act, clauses clients sur l'usage de l'IA et l'envoi de données à des tiers.

---

## 13. Principes directeurs proposés (à valider ensemble)

1. **Le problème avant la capacité** : toute fonctionnalité se rattache à un problème mesuré.
2. **Preuve avant verdict** : pas de verdict sans preuve ; « non concluant » plutôt que deviné.
3. ~~LLM à la conception, déterminisme à l'exécution.~~ **Le LLM agit et formalise ; le harness vérifie sur preuve ; l'humain tranche ce qui reste jugement.** *(reformulé par [ADR-004](../decisions/ADR-004-role-llm-verdict.md))*
4. **Les garde-fous vivent dans le harness, pas dans le prompt.**
5. **L'autonomie se gagne par la preuve**, action par action, ~~et se perd automatiquement~~ et se perd sur décision humaine, après alerte. *(précisé par [ADR-005](../decisions/ADR-005-modele-autonomie.md) §2.5)*
6. **Contrat d'abord** : outil, verdict, preuve et trace ont des contrats stables et versionnés.
7. **Tout run est traçable et rejouable.**
8. **Évaluation d'abord** : le jeu d'évaluation précède la fonctionnalité.
9. **Le contenu observé est une donnée, jamais une instruction.**
10. **Prompts et modèles sont des consommables** ; la durabilité est dans les contrats et les évaluations.
11. **Orchestrer l'existant avant de reconstruire.**
12. **Produit vertical d'abord, plateforme ensuite.**

---

## 14. Questions structurantes et séquence de décisions

### 14.1 Les six questions qui conditionnent le plus le reste

1. Qui est l'utilisateur principal, et à quel moment : un humain dans son flux de travail, ou un pipeline ?
2. Quel est aujourd'hui le poste de temps QA le plus coûteux, et peut-on le mesurer ?
3. Quelles données (code, spécifications, logs, données de test) ont le droit d'être envoyées à un modèle hébergé ?
4. Quel est le rapport entre ce harness et l'outillage existant (gestion de tests, CI, Codeine) ?
5. Le harness a-t-il vocation à émettre un jour, sans validation humaine, un verdict qui conditionne une livraison ?
6. Que signifie « durable » pour vous : quel horizon, quelle équipe pour le maintenir ?

### 14.2 Séquence de décisions proposée

Ordonnée pour que chaque décision débloque les suivantes.

> *Séquence initiale. Le registre à jour (statuts, dépendances réelles, D16, amendements) est dans [docs/decisions/README.md](../decisions/README.md).*

| # | Décision | Questions à trancher | Dépend de |
|---|---|---|---|
| **D1** | Nature du produit et utilisateurs | Copilote, agent CI ou plateforme ? Utilisateurs principaux et moment d'usage ? Sponsor ? | n/a |
| **D2** | Ambition et problème prioritaire | Productivité, efficacité ou capacité ? Quel problème (§3) d'abord ? Quels indicateurs de base, mesurés comment ? | D1 |
| **D3** | Cas d'usage pilote | Lequel (§4) ? Critères de succès chiffrés ? Équipe pilote ? | D2 |
| **D4** | Rôle du LLM dans le verdict | Le LLM peut-il émettre un verdict seul ? Pour quels types d'oracle ? | D3 |
| **D5** | Modèle d'autonomie | Échelle retenue, actions toujours humaines, critères de promotion et de rétrogradation | D4 |
| **D6** | Intégration à l'écosystème | Système de référence des exigences, cas et résultats ? Que réutilise-t-on (gestion de tests, CI, frameworks, Codeine) ? | D1 |
| **D7** | Contrat d'outil et gouvernance | Champs du contrat, cycle de vie, qui propose et valide un outil, relation outil / skill / agent | D5, D6 |
| **D8** | Stratégie de contexte et de connaissance | Sources de vérité, priorité entre sources, mémoire, budgets | D6 |
| **D9** | Données, sécurité, conformité | Quelles données vers un modèle hébergé ? Exigences d'hébergement ? Modèle de menace ? | D1 ; **à lancer tôt, peut bloquer** |
| **D10** | Stratégie d'évaluation | Jeux d'évaluation, seuils d'acceptation (faux verts tolérés ?), régression du harness | D3, D4 |
| **D11** | Modèle économique | Budget par tâche et global, ROI attendu, horizon | D2 |
| **D12** | Organisation | Qui construit, maintient, possède ? Modèle de contribution ? | D1 |
| **D13** | Stack technique | Seulement une fois les autres décisions tranchées | toutes |
| **D14** | Contrat d'intégration d'un projet consommateur *(issue de D1)* | Ce que le projet fournit, ce que le harness fournit, points d'extension, versionnement | D1 |
| **D15** | Surfaces d'interaction du testeur *(issue de D1)* | Comment le testeur déclenche, suit, relit et valide, sans coder | D1, D3 |

---

## 15. Registre des décisions

Le registre est tenu dans [docs/decisions/README.md](../decisions/README.md), avec un ADR par décision.
