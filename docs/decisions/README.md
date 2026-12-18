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
| D19 | Profil de sécurité de l'hôte | À trancher | | | D17 |
| D20 | Code, distribution et installation | À trancher | | | n/a |
| D21 | Stockage et traces | À trancher | | | D17 |
| D22 | Cristallisation | À trancher | | | D18 |
| D23 | Application témoin | À trancher | | | D19 |
| D24 | Lanceur d'évaluations | À trancher | | | D17, D21, D23 |
| D25 | Ordre de construction | À trancher | | | n/a |

**Amendements entre ADR** (le détail figure dans l'en-tête de chaque ADR) :

| ADR | Amende ou corrige |
|---|---|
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
