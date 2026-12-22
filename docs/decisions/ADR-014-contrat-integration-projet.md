# ADR-014 · D14 : Contrat d'intégration d'un projet consommateur

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-001](ADR-001-nature-produit-utilisateurs.md) §3.1, §3.3 · [ADR-004](ADR-004-role-llm-verdict.md) §3.4 · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-006](ADR-006-integration-ecosysteme.md) · [ADR-007](ADR-007-contrat-outil-gouvernance.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) · [ADR-010](ADR-010-strategie-evaluation.md) |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : la section « Modèles » devient « **Hôtes** » ; les fichiers propres à chaque hôte sont produits par le pack d'hôte |

---

## 1. Contexte

Le harness est une dépendance intégrée à des projets qu'il ne contrôle pas (ADR-001). Chaque décision précédente a confié quelque chose au projet consommateur :

| Origine | Ce que le projet fournit ou déclare |
|---|---|
| ADR-001 | Configuration, connaissance du domaine, outils spécifiques, cas d'évaluation, données de test |
| ADR-003 | Guide de conventions de test |
| ADR-004 | Formalisations figées, rattachées à la version des cas |
| ADR-005 | Profil d'autonomie, écarts au profil, délégations, budgets |
| ADR-006 | Configuration du pack de gestion de tests, identités |
| ADR-007 | Packs et outils propres, périmètres de découverte, profils par défaut des agents |
| ADR-009 | Classification des données, domaines autorisés, sources de production, conservation des traces |
| ADR-010 | Suite d'évaluation du projet |

D14 devait en faire un **contrat** cohérent. Il fallait aussi trancher le point ouvert d'ADR-010 : où vivent les cas de l'application témoin.

---

## 2. Décision

### 2.1 Un dossier dédié dans le dépôt du projet

Tout ce que le projet fournit au harness vit dans un **dossier dédié de son dépôt**. Ce dossier est versionné avec le code, revu comme lui, et aligné avec les tests cristallisés.

```
projet/
├─ (code de l'application, tests existants, tests cristallisés)
└─ <dossier du harness>/
   ├─ configuration      déclarative, validée au chargement
   ├─ conventions        guide de conventions de test
   ├─ connaissance       glossaire, règles métier
   ├─ formalisations/    une par cas × version du cas
   ├─ outils/            outils et packs propres au projet
   └─ evaluation/        suite d'évaluation du projet
```

> ⚠ **Précisé par [ADR-020](ADR-020-code-distribution-installation.md) §2.3, §2.5** : le dossier s'appelle `qa-harness/` et ses noms sont en anglais (`config.yaml`, `conventions.md`, `knowledge/`, `formalizations/`, `tools/`, `evaluation/`). Il porte aussi le `package.json` et le fichier de verrouillage qui épinglent la version du harness ; `node_modules` n'est pas versionné. La version du harness n'est donc pas répétée dans la configuration.

**Hors du dépôt** : les traces et les preuves. Elles vont dans le stockage du harness, à l'emplacement configuré par le projet, avec la conservation définie par ADR-009 §3.3. L'emplacement choisi doit rester **hors de la zone accessible à l'agent** ; le harness le vérifie au démarrage (ADR-016 §3.3).

**Jamais dans le dépôt** : les secrets. La configuration ne contient que des **références** à des secrets, que le harness résout au niveau des outils (G1).

**Interdit en lecture à l'agent** : le dossier `evaluation/` (cas pièges, verdicts de référence), protégé par la configuration livrée par le pack d'hôte, pour préserver l'exécution à l'aveugle (ADR-008 §2.4, ADR-016 §3.3).

### 2.2 Une configuration déclarative, du code seulement pour les outils

La configuration est **déclarative**. Elle est validée par un **schéma** au chargement, et le harness **refuse de démarrer** si elle est invalide ou incomplète. Seuls les outils propres au projet sont du code.

| Section | Contenu | Origine |
|---|---|---|
| **Identité** | Nom du projet, version du harness utilisée, version du schéma de configuration | ADR-001 §3.3 |
| **Environnements** | Environnements disponibles, domaines autorisés par environnement (liste blanche) | G3 |
| **Données** | Classification par environnement (fictives, pseudonymisées, réelles) ; masquage ; sources de production autorisées en lecture ; autorisation d'extraits de code applicatif | ADR-009 §2.5, §2.6, ADR-008 §2.1 |
| **Autonomie** | Profil (N0 à N4), écarts au profil, délégations d'actions surchargeables | ADR-005 |
| **Budgets** | Durée, nombre d'actions et part de quota par run et par type de tâche ; plafond de quota par passage d'évaluation ; plages de planification des passages longs *(« coût » remplacé par ADR-011)* | ADR-005 §2.6, ADR-011 §2.4, §2.5 |
| **Hôtes** | Hôte agentique principal, second hôte pour les bilans, packs d'hôte utilisés *(ex-« Modèles », corrigé par ADR-016)* | ADR-016, ADR-010 §2.4 |
| **Packs** | Packs officiels utilisés et leur configuration (gestion de tests, interaction, automatisation) | ADR-006, ADR-007 |
| **Outils du projet** | Outils et packs propres, déclarés explicitement | ADR-007 §2.6 |
| **Agents et skills** | Profils par défaut des agents, périmètres de découverte des skills | ADR-007 §2.1, §2.4 |
| **Traces** | Emplacement du stockage, durée de conservation | ADR-009 §3.3 |
| **Mémoire** | Activation de la mémoire automatique de l'agent, paramètres d'expiration | ADR-008 §2.3 |
| **Revue** | Proportion de leurres, échéance des demandes d'approbation | ADR-015 §2.4, §2.6 |
| **Identités** | Références aux comptes dédiés de l'agent, par environnement et pour la gestion de tests | G5, ADR-006 §3.1 |

Le **registre des flux** de données (ADR-009 §2.4) est **dérivé automatiquement** de cette configuration.

### 2.3 Un socle minimal par mode

| Niveau | Exécution fonctionnelle | Cristallisation (en plus) |
|---|---|---|
| **Obligatoire** : sans cela, le harness refuse de démarrer | Environnements et domaines autorisés · classification des données · profil d'autonomie · pack de gestion de tests configuré · un pack d'interaction (API ou web) | Pack d'automatisation · guide de conventions |
| **Recommandé** | Connaissance métier · suite d'évaluation du projet | — |
| **Avancé** | Outils propres · délégations · lecture en production | — |

**Règle de promotion.** La suite d'évaluation du projet est recommandée pour démarrer. Elle devient **obligatoire pour demander une promotion d'autonomie** (ADR-005 §2.4) : sans vérité de référence propre au projet, les seuils ne sont pas mesurables. *(Vérité de référence : cette suite et les validations à l'aveugle, ADR-010 §2.5.)*

### 2.4 Formalisations figées

Une formalisation est un fichier par **cas × version du cas**, dans `formalisations/`. Elle contient :

- les références : identifiant et version du cas, version du harness et du schéma qui l'ont produite ;
- les **actions** du parcours ;
- les **vérifications**, chacune avec son type (déterministe ou jugement LLM) et sa **cible** ;
- les **outils** utilisés (ADR-007 §2.4) ;
- les **preuves attendues** ;
- le **statut** (à valider, validée, invalidée), le **validateur** et la date.

Elle est **invalidée** dès que la version du cas change (ADR-004 §2.3, ADR-006 §3.3). Le harness la produit sous forme de **proposition**. Sa validation reste une décision humaine (plafond n°4, ADR-005), dont le mécanisme relève de **D15**. Le test cristallisé référence l'identifiant de la formalisation dont il est issu (ADR-006 §2.3). Les deux vivent dans le même dépôt et restent donc cohérents.

### 2.5 Cas de l'application témoin : des fichiers et un petit pack

Les cas de test de l'application témoin vivent **en fichiers**, dans le dépôt du harness. Un **pack minimal de gestion de tests par fichiers** les lit, en lecture seule (C0).

- Le format reprend la **structure des cas réels** : titre, préconditions, étapes, attendus, version.
- La suite d'évaluation générique tourne **partout**, y compris dans la CI du harness, **sans accès à Azure DevOps**. *(En CI, seulement sa partie déterministe ; la partie qui passe par les hôtes est lancée en local et planifiée, ADR-011 §2.5, §3.4.)*
- Ce pack sert aussi aux projets qui n'ont **pas d'outil de gestion de tests**.

### 2.6 Versions et compatibilité

- Le projet **épingle la version du harness**. Pendant les versions 0.x, il l'épingle exactement.
- La configuration déclare la **version de son schéma**. Le harness refuse une configuration incompatible, avec un message qui indique quoi changer.
- Chaque rupture de compatibilité est accompagnée d'une **note de migration** dans le journal des changements (ADR-001 §3.3, réduit par ADR-012).
- La **structure du dossier et le schéma de configuration font partie de l'API publique**. *(Sans engagement envers des tiers, ADR-012.)*

---

## 3. Conséquences

### 3.1 Le dépôt comme mémoire de l'intégration

Configuration, formalisations, conventions et tests cristallisés partagent le même historique. Une modification de la politique d'autonomie se revoit comme du code. Une formalisation et le test qui en est issu évoluent ensemble. Et l'état exact de l'intégration à une date donnée se retrouve dans l'historique.

### 3.2 Refuser de démarrer : un choix de sécurité qui exige de bons messages

Refuser de démarrer sur une configuration invalide ou incomplète protège les garanties d'ADR-009. C'est aussi le premier obstacle que rencontre un nouveau projet. Les messages d'erreur doivent donc dire **ce qui manque, où, et pourquoi c'est exigé**. Leur qualité conditionne l'adoption.

### 3.3 L'application témoin, intégration de référence

Premier projet consommateur (ADR-010 §2.1), l'application témoin contient un **dossier complet**, qui sert d'exemple. La documentation d'intégration destinée aux futurs projets se construit à partir d'elle.

### 3.4 Un troisième pack d'écosystème

Le pack de gestion de tests par fichiers s'ajoute aux packs du pilote. Il est petit, en lecture seule et sans dépendance externe. Il apporte la preuve concrète qu'Azure DevOps n'est qu'un pack (ADR-006 §3.5). Il s'ajoute néanmoins à l'alerte de charge (ADR-007 §3.1).

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Dépôt séparé par projet** | Les formalisations et les tests cristallisés divergeraient |
| **Stockage du harness pour tous les artefacts** | Contraire au modèle de dépendance, sans revue de code |
| **Intégration entièrement en code** | Politique et flux difficiles à lire et à auditer |
| **Tout obligatoire dès l'intégration** | Intégration trop lourde ; la suite d'évaluation reste exigée pour la promotion (§2.3) |
| **Cas de l'application témoin dans Azure DevOps** | Les évaluations dépendraient d'un accès externe, et le projet exemple ne serait pas autonome |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **D8** Contexte | Conventions, connaissance, formalisations et cas sont les sources de contexte fournies par le projet ; budgets limités au socle, aux sorties d'outils et à la mémoire (ADR-008 §2.5, ADR-016) |
| **D12** Organisation | Documentation d'intégration et support, construits à partir de l'application témoin | *(ADR-012 : sans objet tant que l'ouverture n'est pas décidée)*
| **D13** Stack | Tranché par [ADR-013](ADR-013-stack-technique.md) : YAML validé par JSON Schema ; traces en fichiers et SQLite hors du dépôt ; harness installé comme paquet npm à version exacte |
| **D15** Surface | Mécanisme de validation des formalisations ; lecture de la configuration effective |
