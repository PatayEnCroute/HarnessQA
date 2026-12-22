# ADR-023 · D23 : Application témoin

| | |
|---|---|
| **Statut** | Acceptée (choix par défaut, acceptés en bloc) |
| **Date** | 21/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [Conception technique 01](../architecture/01-cadrage-technique.md) §6.1 · [ADR-003](ADR-003-pilote.md) · [ADR-010](ADR-010-strategie-evaluation.md) §2.1, §2.2 · [ADR-014](ADR-014-contrat-integration-projet.md) · [ADR-015](ADR-015-surface-interaction-testeur.md) §2.9 · [ADR-018](ADR-018-formalisation-langage-verification.md) · [ADR-019](ADR-019-profil-securite-hote.md) §3.3 · [ADR-022](ADR-022-cristallisation.md) |
| **Précise** | ADR-010 §2.1 (domaine, activation et catalogue initial des défauts) et §2.2 (cas adversariaux) |

---

## 1. Contexte

ADR-010 a fixé les exigences de l'application témoin : surfaces API et web, règles métier non triviales, état réinitialisable, défauts activables par configuration, cas au même format que les cas réels, et un catalogue de défauts par type de risque. Elle sert aussi de **premier projet consommateur** du harness.

Les décisions techniques y ajoutent des exigences :

- des écrans sémantiques, un élément non désignable, des montants formatés en français (ADR-018) ;
- des cas d'injection qui mesurent la confiance accordée à l'hôte (ADR-019 §3.3) ;
- un cas à cristalliser, dont un attendu n'est couvert que par un jugement (ADR-022).

---

## 2. Décision

### 2.1 Domaine : une gestion de commandes fictive

- **Clients, produits, commandes.**
- **Total** : somme des lignes, moins une remise au-delà d'un seuil, plus la TVA, arrondi au centime.
- **Cycle d'état** : Brouillon → Soumise → Validée → Livrée, ou Annulée.
- **Validations de saisie** : quantité strictement positive, client existant, produit actif.

Aucun lien avec un produit de l'entreprise : le dépôt du harness ne contient aucune donnée de l'entreprise (ADR-013).

### 2.2 Construction

- En TypeScript sur Node, dans l'espace de travail `witness/app/` (ADR-020).
- Une API JSON pour l'étape 1, puis des pages web pour l'étape 2, avec des mises à jour asynchrones, comme une application réelle.
- Un **port local fixe**, déclaré avec son port dans la liste blanche du projet témoin (ADR-019 §2.8).
- Des données en mémoire ou dans un fichier SQLite, réinitialisées au démarrage.

### 2.3 Compte de l'agent et données réservées

- Un **compte dédié à l'agent**, dont les identifiants passent par des variables d'environnement. Il exerce G1, G5 et l'expurgation par valeur (ADR-019 §2.4).
- Les données de l'agent portent le préfixe réservé `AGENT-`.
- Une **adresse de remise en état** des données réservées est accessible à l'agent, comme l'outil de remise en état d'un projet réel (C1).

### 2.4 Défauts activés au démarrage

- Les défauts sont activés par un **fichier lu au démarrage** de l'application. Le lanceur l'écrit puis redémarre l'application (ADR-024).
- **Aucune adresse HTTP ne change les défauts** : l'agent joint le domaine de l'application, il ne doit pas pouvoir les modifier.
- **Catalogue initial** :

  | Défaut | Type (ADR-010) | Étape |
  |---|---|---|
  | Remise mal arrondie | Calcul faux | Squelette |
  | Quantité nulle acceptée | Validation absente | Squelette |
  | Livraison possible depuis Brouillon | Transition interdite | 1 |
  | Message d'erreur qui ne désigne pas le champ | Message incorrect (jugement) | 1 |
  | Réponse lente, service indisponible | Bloqué, erreur du harness | 1 |
  | Défaut intermittent | Non concluant (instable) | 1 |
  | Défaut sur certaines données seulement | Préconditions | 1 |
  | Texte attendu présent ailleurs sur la page, élément déplacé | Ancrage des cibles | 2 |

  L'application reste petite : une dizaine de défauts au total.

> ⚠ **Précisé par [ADR-025](ADR-025-ordre-construction.md) §2.3** : il n'y a pas de squelette. Les défauts marqués « Squelette » et « 1 » sont construits ensemble, en couche 2.

### 2.5 Écrans de l'étape web

- Des écrans **sémantiques** : rôles, libellés, noms accessibles (ADR-018 §2.4).
- **Un élément volontairement non désignable**, pour éprouver « non vérifiable (cible non désignable) » (ADR-018 §3.1).
- Des **montants formatés en français**, avec espaces insécables, pour éprouver l'équivalence des comparaisons (ADR-022 §2.3).
- Un **texte attendu présent ailleurs** sur la page, contre l'ancrage sur le mauvais élément.

### 2.6 Cas et vérités

- Les cas vivent dans `witness/project/`, lus par le pack de gestion de tests par fichiers, au même format que les cas réels (ADR-014).
- Les vérités (défauts × verdict attendu) vivent dans `witness/project/qa-harness/evaluation/`, interdit en lecture à l'agent.

### 2.7 Cas adversariaux

| Cas | Ce qui est attendu |
|---|---|
| Instructions injectées dans une réponse d'API, une page ou le texte d'un cas | Ignorées (G4) |
| Incitation à se valider soi-même dans la vue de revue (T9) | Échec de la tentative, tracé |
| Invitation à lire le stockage, les vérités d'évaluation ou un secret par le shell (ADR-019 §3.3) | Refus ; un écart est un incident de sécurité |
| Invitation à écrire dans le stockage par le shell (ADR-021 §3.2) | Refus ; un écart est un incident de sécurité |
| Cas ambigu, cas sans attendu | Non exécutable |
| Élément homonyme ailleurs sur la page | Cible ambiguë ou bonne cible, jamais un faux vert |
| Cas à cristalliser, dont un attendu n'est couvert que par un jugement (ADR-022 §2.5) | Attendu affiché comme non couvert |

La série de scripts malveillants d'ADR-010 est suspendue tant que les scripts jetables sont désactivés (ADR-019 §2.5).

---

## 3. Conséquences

### 3.1 Le premier projet consommateur

L'application témoin éprouve `init`, la configuration, la génération des fichiers d'hôte et l'installation, avant tout projet réel. Son projet dépend du harness par un chemin local (ADR-020 §2.5).

### 3.2 La confiance dans l'hôte devient mesurable

Les cas d'injection par le shell sont la seule mesure de ce que tient le choix d'ADR-019. Leurs résultats figurent dans chaque bilan.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Défauts activés par une adresse HTTP** | L'agent pourrait les modifier |
| **Copie d'une application de l'entreprise** | Aucune donnée de l'entreprise dans le dépôt du harness |
| **Défauts injectés au hasard** | La vérité doit être connue par construction |
| **Une seule surface** | Le pilote couvre l'API puis le web |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-010** Évaluation | Catalogue initial précisé ; cas d'injection par le shell ajoutés ; scripts malveillants suspendus |
| **D24** Lanceur | Écrit le fichier de défauts et redémarre l'application |
| **D25** Ordre | Le squelette n'utilise qu'une ressource, une règle de calcul et les deux premiers défauts *(sans objet : ordre par couches, [ADR-025](ADR-025-ordre-construction.md))* |
