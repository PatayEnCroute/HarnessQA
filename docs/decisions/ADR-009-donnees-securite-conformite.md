# ADR-009 · D9 : Données, sécurité et conformité

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-002](ADR-002-ambition-probleme-mesure.md) §3.2 · [ADR-003](ADR-003-pilote.md) §3.1 · [ADR-005](ADR-005-modele-autonomie.md) · [Découverte 01](../discovery/01-comprehension-challenge-questions.md) §11 |
| **Amende** | ADR-002 §2.4 (mesure automatique du temps humain limitée au pilote, voir §2.3) |
| **Corrigé par** | [ADR-016](ADR-016-correction-hotes-agentiques.md) : le fournisseur de modèle est **celui de l'hôte** ; G1 et G3 sont garantis sur les outils du harness et prolongés par la configuration de l'hôte pour ses outils natifs |

> Les numéros d'ADR suivent ceux des décisions (D9 → ADR-009).

---

## 1. Contexte

Les décisions précédentes avaient renvoyé plusieurs sujets à D9 :

- quelles données peuvent être envoyées à un modèle hébergé ;
- le compte dédié de l'agent et les identifiants à tenir hors du contexte du LLM ;
- la mesure du temps humain ;
- la lecture en production ;
- le modèle de menace d'un agent qui lit du contenu non fiable et dispose de droits d'écriture.

C'était aussi la seule décision susceptible de tout bloquer.

**Constats établis :**

| # | Constat |
|---|---|
| C1 | Les environnements de recette contiennent des **données fictives** : aucune personne réelle n'y figure |
| C2 | **Aucune politique d'entreprise** n'encadre aujourd'hui l'usage des LLM ni l'envoi de données vers un modèle |

---

## 2. Décision

### 2.1 Aucun blocage pour le pilote

Les données de recette étant fictives (C1), envoyer au modèle des captures d'écran, des états de page et des réponses d'API **n'expose pas de données personnelles**. Le pilote peut utiliser un modèle hébergé.

### 2.2 Pas de validation DPO / RSSI préalable

Le dispositif n'est pas soumis à une validation formelle du DPO ni du RSSI. Le porteur en assume la responsabilité (risque accepté, §3.1).

### 2.3 Temps humain : mesure automatique limitée au pilote

| Période | Règle |
|---|---|
| **Pilote** | Le porteur, seul participant, mesure **son propre temps** via le harness (I2, I3). Ce n'est pas de la surveillance |
| **Après le pilote** | **Aucune mesure automatique** du temps de travail des personnes |

Il ne faut pas confondre cette mesure avec l'**horodatage nominatif des décisions** : qui a approuvé ou validé quoi, et quand. Cet horodatage reste requis par ADR-005, au titre de la responsabilité et de l'audit. Il s'agit d'une trace de décision, pas d'une mesure de durée de travail.

### 2.4 Flux de données vers le modèle

| Donnée | Envoyée au modèle | Condition |
|---|---|---|
| Cas de test (étapes, attendus) | Oui | Nécessaire à l'exécution et à la formalisation |
| Code de test, guide de conventions | Oui | Nécessaire à la cristallisation |
| Code applicatif | **Non par défaut** | Extraits ciblés si le projet l'autorise (D8) |
| Captures et états de page de recette | Oui | Si le projet déclare des données fictives ; sinon masquage obligatoire (§2.6) |
| Requêtes et réponses d'API de recette | Oui, **expurgées** | En-têtes d'authentification, jetons et cookies retirés |
| Logs | Extraits filtrés | Prétraitement déterministe, puis masquage |
| Secrets, identifiants | **Jamais** | Garantie G1 |
| Données de production | **Non par défaut** | Voir §2.5 |

Chaque projet consommateur tient un **registre de ses flux** : quelles données, vers quel modèle et quel fournisseur, sous quelle condition. Le harness le produit à partir de la configuration du projet.

### 2.5 Production : lecture interdite par défaut

La lecture en production (C0) est **interdite par défaut**. Un projet peut l'autoriser explicitement, sur des sources désignées (par exemple certains logs), avec **masquage obligatoire**. Toute action en production (C1 à C3) reste hors de portée de l'agent (plafond n°7, ADR-005).

### 2.6 Classification des données déclarée par le projet

Le harness est agnostique : il ne peut pas présumer que tous les projets ont des données fictives. Chaque projet déclare donc la **classification des données** de ses environnements :

- **fictives** : flux du §2.4 autorisés tels quels ;
- **réelles, pseudonymisées** ou **réelles** : masquage obligatoire avant tout envoi au modèle.

Le harness **refuse l'envoi** si les données sont déclarées réelles et qu'aucun masquage n'est configuré. *(ADR-016 : le harness n'envoie rien lui-même ; il refuse de renvoyer à l'hôte des sorties non masquées, et le pack d'hôte interdit les outils natifs de lecture de l'application quand les données sont réelles.)*

**Limite connue.** Le masquage des **images** (captures d'écran) est bien moins fiable que celui du texte. Pour un projet aux données réelles, l'exécution web avec un modèle hébergé suppose soit un masquage d'image éprouvé, soit un modèle local, si l'hôte le permet (ADR-016).

### 2.7 Garanties de sécurité intangibles du noyau

Ces garanties complètent le noyau dur d'ADR-005. Aucune configuration de projet ne peut les lever.

| # | Garantie |
|---|---|
| **G1** | **Les secrets n'entrent jamais dans le contexte du LLM ni dans les traces.** Les outils reçoivent les identifiants du harness par référence ; le LLM ne manipule que des références |
| **G2** | **La politique s'applique hors du LLM.** Un contenu injecté ne peut pas faire dépasser la matrice d'autonomie |
| **G3** | **Les outils d'interaction ne joignent que les domaines déclarés** par le projet (liste blanche). Il n'existe aucun outil de requête sortante arbitraire |
| **G4** | **Le contenu observé est marqué comme non fiable** dans le contexte : c'est une donnée, jamais une instruction |
| **G5** | **Un compte dédié à l'agent par environnement**, à privilèges minimaux, distinct des comptes humains |

> ⚠ **Précisé par [ADR-019](ADR-019-profil-securite-hote.md) §2.1, §2.4, §3.1** : le shell de l'hôte reste ouvert, par confiance dans l'hôte. G1 est tenu par le harness sur ses sorties, ses preuves et ses traces (expurgation par valeur des secrets déclarés). La lecture des variables d'environnement par le shell relève de l'hôte. Ce risque résiduel est accepté et borné par G5.

---

## 3. Conséquences

### 3.1 Risque accepté : pas de politique d'entreprise et pas de validation

Les données de recette sont fictives, donc l'exposition au titre du RGPD est faible. Mais trois sujets restent ouverts :

- **Confidentialité de la propriété intellectuelle** : cas de test, code de test et extraits de code applicatif partent chez un fournisseur tiers.
- **Contrats clients** : certains contrats peuvent interdire l'envoi de code ou de spécifications à un service d'IA tiers. C'est **à vérifier par le porteur, projet par projet**, avant d'y intégrer le harness. *(17/12/2026 : le projet pilote est à **usage interne**, sans client externe ; la question ne se pose pas pour lui.)*
- **Politique à venir** : si l'entreprise adopte une politique sur les LLM, le harness devra s'y conformer.

**Conception « prête à valider ».** Le registre des flux (§2.4), la classification déclarée (§2.6), les garanties G1 à G5 et l'agnosticisme du fournisseur (ADR-001) permettent de répondre à une future politique ou à une demande d'audit **sans refonte**. Il suffit de changer de modèle, d'hôte ou de configuration.

**Réexamen** de cette décision dans quatre cas :

- avant l'ouverture à d'autres équipes ;
- à l'intégration d'un projet aux données réelles ;
- à la publication d'une politique d'entreprise sur les LLM ;
- au premier incident de sécurité.

### 3.2 Modèle de menace

| # | Menace | Vecteur | Parade |
|---|---|---|---|
| T1 | **Injection d'instructions** | Pages et réponses de l'application, cas de test, tickets, logs, commentaires de code | G4 · G2 · G3 |
| T2 | **Fuite de secrets** | Contexte du LLM, preuves capturées (en-têtes d'API), traces | G1 · preuves d'API expurgées (§2.4) |
| T3 | **Abus des droits de l'agent** | Compte trop privilégié, action hors périmètre | G5 · matrice d'autonomie (ADR-005) |
| T4 | **Exfiltration vers l'extérieur** | Agent amené à joindre un hôte tiers ; contexte trop large envoyé au fournisseur | G3 · minimisation du contexte (D8) · registre des flux |
| T5 | **Code généré dangereux** | Tests cristallisés, scripts jetables | Propositions sur branche et fusion humaine (ADR-005) · bac à sable de l'hôte pour les scripts jetables, configuré par le pack d'hôte (ADR-007 §2.3, ADR-016 §6) |
| T6 | **Chaîne d'approvisionnement** | Packs tiers, dépendances du harness | Confiance et vérification des packs (D7) |
| T7 | **Traces comme gisement de données** | Preuves conservées sans limite | Durée de conservation (§3.3) · contrôle d'accès aux traces |
| T8 | **Dérive de coût** | Boucles d'agent, contexte surdimensionné | Budgets et coupe-circuit (ADR-005) |
| T9 | **Usurpation de la décision humaine** *(ajoutée par ADR-015)* | L'agent appelle lui-même la vue de revue avec les outils natifs de l'hôte pour valider ou approuver | Jeton de décision traité comme un secret (G1) · vue hors liste blanche (G3) · configuration de l'hôte · cas adversarial (ADR-015 §2.9) |

### 3.3 Conservation des traces

Valeurs par défaut proposées, réglables par le projet :

| Élément | Conservation par défaut |
|---|---|
| Preuves brutes (captures, réponses, extraits de logs) | 90 jours |
| Verdicts, décisions de politique, métriques, formalisations | Avec l'historique du projet |

Les preuves rattachées à un verdict **contesté** ou à un **faux vert** sont conservées jusqu'à la clôture de l'analyse.

### 3.4 Mesurer le gain après le pilote

Sans mesure automatique du temps après le pilote, le gain hors pilote reposera sur des **estimations** ou des **temps déclarés volontairement**. Le gain mesuré du pilote reste la référence. Les indicateurs non personnels (coût, durée machine, taux de verdicts, traçabilité) restent mesurés automatiquement.

### 3.5 AI Act

Le harness est un outil interne d'assurance qualité. Il ne relève a priori d'aucune catégorie à haut risque. Cette qualification **n'a pas été validée formellement**, ce qui est cohérent avec §2.2. Elle est à réexaminer dans les mêmes cas que §3.1.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Validation DPO / RSSI avant le pilote ou avant l'ouverture** | Non retenue par le porteur ; risque accepté, conception prête à valider (§3.1) |
| **Mesure agrégée ou nominative du temps hors pilote** | Non retenue ; le gain hors pilote sera estimé (§3.4) |
| **Présumer des données fictives pour tous les projets** | Contraire à l'agnosticisme ; remplacé par une classification déclarée (§2.6) |
| **Lecture en production autorisée par défaut** | Exposition inutile ; reste possible par autorisation explicite (§2.5) |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-002** | §2.4 amendé : I2 et I3 ne sont mesurés automatiquement que pendant le pilote |
| **D7** Contrat d'outil | Les outils d'observation expurgent leurs preuves ; confiance et vérification des packs ; bac à sable des scripts jetables |
| **D8** Contexte | Minimisation : code applicatif exclu par défaut ; masquage selon la classification |
| **D14** Intégration | La configuration du projet déclare la classification des données, les domaines autorisés, les sources de production éventuelles, la conservation des traces ; le registre des flux en est produit |
| **D15** Surface | Pas de mesure du temps hors pilote ; horodatage des décisions conservé |
