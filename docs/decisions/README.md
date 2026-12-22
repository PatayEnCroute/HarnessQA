# Registre des décisions

Chaque décision structurante du QA Harness est documentée sous forme d'ADR (*Architecture Decision Record*) dans ce dossier.
Les identifiants D1, D2… sont stables : l'ordre de traitement suit les dépendances, pas la numérotation. Le numéro d'un ADR reprend celui de sa décision (D9 → ADR-009).

Origine des décisions : [Découverte 01](../discovery/01-comprehension-challenge-questions.md), §14, pour D1 à D16 ; [Conception technique 01](../architecture/01-cadrage-technique.md), §9, pour D17 et suivantes.

## Registre

| # | Décision | Statut | Date | ADR | Dépend de |
|---|---|---|---|---|---|
| D1 | Nature du produit, utilisateurs et porteur | **Acceptée** | 17/12/2026 | [ADR-001](ADR-001-nature-produit-utilisateurs.md) | n/a |
| D2 | Ambition, problème prioritaire et mesure de base | **Acceptée** | 17/12/2026 | [ADR-002](ADR-002-ambition-probleme-mesure.md) | D1 |
| D3 | Cas d'usage pilote | **Acceptée** | 17/12/2026 | [ADR-003](ADR-003-pilote.md) | D2 |
| D4 | Rôle du LLM dans le verdict | **Acceptée** | 17/12/2026 | [ADR-004](ADR-004-role-llm-verdict.md) | D3 |
| D5 | Modèle d'autonomie | **Acceptée** | 17/12/2026 | [ADR-005](ADR-005-modele-autonomie.md) | D4 |
| D6 | Intégration à l'écosystème | **Acceptée** | 17/12/2026 | [ADR-006](ADR-006-integration-ecosysteme.md) | D1, D2, D3, D4, D9 |
| D7 | Contrat d'outil, création, sélection et gouvernance | **Acceptée** | 17/12/2026 | [ADR-007](ADR-007-contrat-outil-gouvernance.md) | D4, D5, D6, D9 |
| D8 | Stratégie de contexte et de connaissance | **Acceptée** | 17/12/2026 | [ADR-008](ADR-008-strategie-contexte.md) | D6, D14 |
| D9 | Données, sécurité et conformité | **Acceptée** | 17/12/2026 | [ADR-009](ADR-009-donnees-securite-conformite.md) | D1, D2, D3, D5 |
| D10 | Stratégie d'évaluation du harness | **Acceptée** | 17/12/2026 | [ADR-010](ADR-010-strategie-evaluation.md) | D3, D4, D5, D7 |
| D11 | Modèle économique | **Acceptée** | 17/12/2026 | [ADR-011](ADR-011-modele-economique.md) | D2, D5, D10, D14, D16 |
| D12 | Organisation, contribution et support | **Acceptée** | 17/12/2026 | [ADR-012](ADR-012-organisation-contribution-support.md) | D1, D7, D11 |
| D13 | Stack technique | **Acceptée** | 17/12/2026 | [ADR-013](ADR-013-stack-technique.md) | toutes les autres |
| D14 | Contrat d'intégration d'un projet consommateur | **Acceptée** | 17/12/2026 | [ADR-014](ADR-014-contrat-integration-projet.md) | D1, D3 à D7, D9, D10 |
| D15 | Surfaces d'interaction du testeur | **Acceptée** | 17/12/2026 | [ADR-015](ADR-015-surface-interaction-testeur.md) | D1, D3, D16 |
| D16 | Correction de vision : harness branché sur les hôtes agentiques | **Acceptée** | 17/12/2026 | [ADR-016](ADR-016-correction-hotes-agentiques.md) | D1 (corrige) |
| D17 | Modèle de domaine et cycle d'un run | **Acceptée** | 18/12/2026 | [ADR-017](ADR-017-modele-domaine-cycle-run.md) | D4, D5, D15, D16 |
| D18 | Formalisation et langage de vérification | **Acceptée** | 18/12/2026 | [ADR-018](ADR-018-formalisation-langage-verification.md) | D17 |
| D19 | Profil de sécurité de l'hôte | **Acceptée** | 21/12/2026 | [ADR-019](ADR-019-profil-securite-hote.md) | D17 |
| D20 | Code, distribution et installation | **Acceptée** | 21/12/2026 | [ADR-020](ADR-020-code-distribution-installation.md) | D19 |
| D21 | Stockage et traces | **Acceptée** | 21/12/2026 | [ADR-021](ADR-021-stockage-traces.md) | D17 |
| D22 | Cristallisation | **Acceptée** | 21/12/2026 | [ADR-022](ADR-022-cristallisation.md) | D18 |
| D23 | Application témoin | **Acceptée** | 21/12/2026 | [ADR-023](ADR-023-application-temoin.md) | D19 |
| D24 | Lanceur d'évaluations | **Acceptée** | 21/12/2026 | [ADR-024](ADR-024-lanceur-evaluations.md) | D17, D21, D23 |
| D25 | Ordre de construction | **Acceptée** | 22/12/2026 | [ADR-025](ADR-025-ordre-construction.md) | D17 à D24 |

**Amendements entre ADR** (le détail figure dans l'en-tête de chaque ADR) :

| ADR | Amende ou corrige |
|---|---|
| ADR-025 | Amende ADR-013 §3.4 (sondes préalables, premier écran de la vue en couche 1, vue complète avant Bruno) ; précise ADR-010 §2.3 et §2.4 (avant le bilan de l'étape 1, versions évaluées sur Claude Code seul ; piège d'ancrage à l'étape web), ADR-020 §5, ADR-023 §2.4 et ADR-024 §5 (répartition entre les couches) |
| ADR-024 | Précise ADR-017 §6, point 3 (la constance rejoue la formalisation validée) et ADR-020 §2.4 (outils du harness pré-autorisés dans les réglages générés) |
| ADR-023 | Précise ADR-010 §2.1 (domaine, activation et catalogue initial des défauts) et §2.2 (cas d'injection par le shell) |
| ADR-021 | Précise ADR-014 §2.2 (section Traces : emplacement par défaut) |
| ADR-022 | Précise ADR-003 §3.4 (un mutant par vérification), ADR-006 §2.3 (référence au cas dans Bruno) et ADR-018 §2.6 (valeurs JSON comparées strictement, normalisation des espaces réservée au texte des pages) |
| ADR-020 | Amende ADR-013 §2.2 (un paquet ; archive de version construite par la CI) et §2.3 (pas de plugin : fichiers d'hôte générés), ainsi qu'ADR-019 §2.6 et §2.7 ; précise ADR-014 §2.1 et §2.2 (dossier `qa-harness/`, noms en anglais, version portée par le `package.json`) |
| ADR-019 | Amende ADR-007 §2.3 (scripts jetables désactivés au pilote) et ADR-013 §2.3 (règles de permission générées dans le répertoire QA) ; précise ADR-009 §2.7 (portée de G1 face au shell de l'hôte), ADR-014 §2.2 et ADR-015 §2.9 |
| ADR-018 | Précise ADR-014 §2.4 (contenu d'une formalisation ; configuration en anglais) et ADR-017 §2.6 (conformité des actions, actions web neutres) |
| ADR-017 | Précise ADR-004 (écart reproduit, étape 0 des préconditions, motifs de verdict) et ADR-001 §3.2 (valeurs attendues engagées avant l'action) |
| ADR-016 | ADR-001, 003, 004, 005, 006, 007, 008, 009, 010, 014 (correction de vision) |
| ADR-012 | ADR-001, 007, 011, 015 (pas d'ouverture prévue) |
| ADR-011 | ADR-002, 004, 005, 010, 014 (abonnements, budgets, motifs de verdict) |
| ADR-015 | Complète ADR-004, 005, 009, 010, 014 (surfaces, T9) |
| ADR-013 | Lève ADR-003 §6 n°1 ; tranche les renvois à D13 |
| ADR-010 | ADR-003, 007 (application témoin, charge) |
| ADR-009 | ADR-002 (mesure du temps humain limitée au pilote) |
| ADR-003 | ADR-002 (un seul estimateur) |

## Gabarit d'ADR

```markdown
# ADR-NNN · Dn : Titre

| | |
|---|---|
| **Statut** | Proposée · Acceptée · Remplacée par ADR-XXX · Abandonnée |
| **Date** | JJ/MM/AAAA |
| **Décideur** | |
| **Références** | |

## 1. Contexte
Le problème à trancher, les contraintes, ce qui rend la décision nécessaire maintenant.

## 2. Décision
Ce qui est décidé, formulé de manière vérifiable.

## 3. Conséquences
Ce que la décision implique, y compris les coûts et les risques acceptés.

## 4. Options écartées
Chaque option et la raison de son rejet.

## 5. Impact sur les autres décisions

## 6. Points à confirmer
```
