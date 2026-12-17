# ADR-015 · D15 : Surfaces d'interaction du testeur

| | |
|---|---|
| **Statut** | Acceptée |
| **Date** | 17/12/2026 |
| **Décideur** | Porteur du produit (initiateur du projet) |
| **Références** | [ADR-003](ADR-003-pilote.md) · [ADR-004](ADR-004-role-llm-verdict.md) · [ADR-005](ADR-005-modele-autonomie.md) · [ADR-008](ADR-008-strategie-contexte.md) · [ADR-009](ADR-009-donnees-securite-conformite.md) · [ADR-014](ADR-014-contrat-integration-projet.md) · [ADR-016](ADR-016-correction-hotes-agentiques.md) |
| **Complète** | ADR-004 (écran de validation, rétention du verdict) · ADR-005 (file d'approbations, alertes) · ADR-009 (menace T9) · ADR-014 (écriture des formalisations validées) |

---

## 1. Contexte

Six décisions renvoient à D15 :

- la validation des formalisations (ADR-004) ;
- la relecture des preuves avant le verdict et la validation à l'aveugle (ADR-003, ADR-004) ;
- les approbations (ADR-005) ;
- les alertes persistantes (ADR-005, ADR-007) ;
- la consultation et la purge de la mémoire (ADR-008) ;
- la configuration du projet (ADR-014).

L'utilisateur est un testeur qui ne code pas et ne connaît pas Git (ADR-001).

En instruisant D15, le porteur a corrigé une erreur de vision : **le harness se branche sur des hôtes agentiques** (Claude Code, Codex, Antigravity…), il n'a pas de boucle d'agent propre. Cette correction fait l'objet d'[ADR-016](ADR-016-correction-hotes-agentiques.md) ; D15 est tranchée sur cette base.

---

## 2. Décision

### 2.1 Deux surfaces, deux rôles

| Surface | Rôle | Contenu |
|---|---|---|
| **L'hôte agentique** (Claude Code, Codex, Antigravity…) | **Surface principale : travailler avec l'agent** | Déclencher, piloter, suivre, interroger, en langage naturel. Les skills et commandes QA y sont installés par le pack d'hôte |
| **La vue de revue du harness** | **Surface de décision : tout ce qui engage l'humain** | Preuves, validation des verdicts et des formalisations, approbations, alertes, mémoire, configuration |
| **Les rapports** | Mode CI et gestion de tests | Rapport de run renvoyant vers la vue ; publication des verdicts validés dans Azure DevOps (ADR-006) |

> **Principe : l'agent ne tient jamais le stylo d'une décision humaine.** Aucun outil exposé à l'agent ne permet de valider, d'approuver, de purger la mémoire ou de modifier la configuration. Le geste humain est **capté directement par le harness**, dans la vue de revue, et jamais relayé par l'agent.

La vue de revue est une interface **locale**, servie par le harness. En mode CI, elle relit les traces persistées. Sa technologie est fixée par ADR-013 : Angular, servi par un serveur local.

### 2.2 Répartition des fonctions

| Fonction | Dans l'hôte | Dans la vue de revue |
|---|---|---|
| Déclencher un cas, un lot, une automatisation | ✔ | — |
| Suivre un run | ✔ fil de l'agent | ✔ détail des preuves |
| Relire les preuves | Résumé de l'agent, **jamais validant** | ✔ preuves brutes, cible mise en évidence |
| Valider un verdict (verdict mixte : plafond n°3) | ✘ | ✔ |
| Valider une formalisation (plafond n°4) | ✘ | ✔ |
| Accepter un test cristallisé (avant la fusion, action n°6) | ✘ | ✔ avec les résultats des rejeux et de la mutation (ADR-003 §2.4) |
| Approuver une action | ✘ (les invites de permission de l'hôte sont une couche complémentaire) | ✔ file d'approbations |
| Alertes persistantes | ✔ rappelées dans chaque sortie d'outil du harness | ✔ bandeau, acquittement humain |
| Mémoire de l'agent | Consultation | Consultation, purge, désactivation |
| Configuration | Explication | Consultation, validation par schéma |

### 2.3 Périmètre complet dès le pilote

**Toutes les fonctions sont présentes dès le pilote.** La charge est allégée par ADR-016 : l'hôte fournit la conversation, la boucle d'agent et l'interface. Le harness construit la vue de revue et les skills. Le point de réexamen au bilan de l'étape 1 (ADR-007 §3.1) couvre aussi la surface.

### 2.4 Validation des verdicts

**L'écran de validation** présente, pour chaque attendu :

1. l'**attendu**, tel qu'il est écrit dans le cas ;
2. la **vérification**, telle que la formalisation l'a traduite ;
3. la **cible** vérifiée, mise en évidence sur la preuve ;
4. la **preuve brute**.

Le testeur juge chaque attendu (Conforme / Écart / Non vérifiable). Le cas échéant, il le fait **avant** de voir le résultat du harness. Le résultat est ensuite révélé, et les désaccords sont journalisés (ADR-004).

**Quand valider à l'aveugle :**

| Période | Règle |
|---|---|
| **Pilote** | **Tous les verdicts** sont validés à l'aveugle, pour que la mesure de l'accord (≥ 90 %, ADR-003) reste fiable |
| **Après le pilote** | À l'aveugle pour **« réussi »** et pour **tout verdict mixte**, là où se cache le faux vert. Verdict affiché d'emblée pour les verdicts déterministes « échoué », « bloqué », « non concluant » et « non exécutable » : une erreur y coûte du temps, pas un défaut échappé |

**Règles qui rendent l'aveugle effectif :**

- **Leurres.** Une part des verdicts normalement affichés d'emblée est présentée à l'aveugle. Sans cela, le simple fait d'être à l'aveugle trahirait un verdict probablement « réussi ». La proportion est réglable ; elle est proposée à 20 % et sera calibrée après le pilote.
- **Rétention du verdict.** Tant qu'un verdict attend une validation à l'aveugle, le harness ne l'affiche pas dans la vue et ne le renvoie pas à l'agent. L'agent reçoit « run terminé, en attente de validation humaine ».
- **Limite assumée.** L'agent a vu les preuves et connaît ses propres jugements, ceux qui entrent dans un verdict mixte. Il pourrait les commenter dans la conversation. Les skills lui demandent de ne pas commenter l'issue avant la validation, mais ce n'est pas une garantie (§3.2).

L'**échantillon des verdicts définitifs** (ADR-010 §2.5) est revu à l'aveugle.

Une **erreur du harness** n'est pas validée : elle apparaît comme telle dans la vue et n'est jamais publiée (ADR-006).

### 2.5 Validation des formalisations : le harness écrit pour le testeur

1. Dans la vue, le testeur relit la formalisation proposée (attendu → vérification → cible), puis **la valide** ou **la rejette avec un motif**. Un rejet conduit l'agent à proposer une nouvelle version.
2. Une fois la formalisation validée, **le harness enregistre le fichier**, un par cas et par version (ADR-014), **sur une branche dédiée**. Le testeur y figure comme validateur et comme auteur du commit.
3. L'intégration suit le **circuit habituel du projet**. La fusion reste l'action n°6, humaine sauf délégation (ADR-005).
4. **Contrôle d'intégrité.** Chaque formalisation validée correspond à un **enregistrement de validation** dans les traces du harness. Un fichier qui n'en a pas est refusé à l'exécution. Le plafond n°4 tient ainsi même si l'agent écrivait le fichier avec les outils de fichiers de l'hôte. Au pilote, ces enregistrements sont locaux : le contrôle vaut sur le poste du porteur. Une preuve de validation portable (empreinte signée par une clé hors de portée de l'agent, G1) sera nécessaire pour la CI ; elle sera conçue avec la trajectoire B.

Le testeur ne touche jamais à Git.

### 2.6 Approbations

- Quand une action relève de l'« approbation préalable », le harness **suspend l'appel**, l'inscrit dans la **file d'approbations** de la vue et renvoie « en attente d'approbation » à l'agent.
- Aucune exécution n'a lieu par expiration (ADR-005 §2.6) : une demande restée sans réponse à son échéance est **refusée**.
- Les invites de permission natives de l'hôte sont une **couche complémentaire**. Elles ne sont jamais la garantie, qui reste hors du LLM (G2).

### 2.7 Alertes

Plusieurs situations déclenchent une alerte persistante :

- un faux vert non suivi d'une rétrogradation (ADR-005) ;
- une dégradation imputable à la mémoire (ADR-008) ;
- un avertissement de configuration non bloquant (ADR-014) ; une configuration invalide, elle, empêche le démarrage.

Ces alertes s'affichent en **bandeau dans la vue** et sont **rappelées dans chaque sortie d'outil du harness**. Ce dernier canal ne dépend pas de l'hôte, puisque le harness maîtrise ses sorties. Seul un humain les acquitte, dans la vue. Elles restent actives tant que leur cause n'est pas traitée.

### 2.8 Mémoire et configuration

- **Mémoire** : elle se consulte dans l'hôte comme dans la vue, avec la provenance et l'usage de chaque entrée. La purge **manuelle** et la désactivation se font **uniquement dans la vue** ou dans la configuration ; la purge automatique d'ADR-008 §2.3 s'y ajoute.
- **Configuration** : la vue l'explique en clair et la valide par schéma. Elle est **modifiée par un humain** dans le fichier du dépôt, sur une branche. L'agent peut **proposer** une modification sur une branche, qu'un humain valide ; il ne modifie **jamais** la configuration lui-même, quelle que soit la section, car toutes touchent à ses droits ou à son périmètre (plafond n°8). Le pack d'hôte interdit l'écriture de ces fichiers à ses outils natifs.

### 2.9 Protéger la décision humaine : menace T9

L'agent dispose des outils natifs de l'hôte, comme le shell ou le navigateur. Il pourrait donc **appeler lui-même la vue de revue** pour valider ou approuver.

| Parade | Mécanisme |
|---|---|
| **Jeton de décision traité comme un secret** | Le jeton qui autorise un geste de décision n'apparaît jamais dans une sortie d'outil ni dans la conversation (G1) |
| **Vue hors liste blanche** | L'adresse de la vue n'est jamais dans la liste blanche : les outils d'interaction du harness refusent de la piloter (G3) |
| **Configuration de l'hôte** | Le pack d'hôte interdit aux outils natifs d'accéder à la vue, autant que l'hôte le permet (ADR-016 §3.3) |
| **Traçabilité et évaluation** | Chaque décision est tracée avec son canal. Un cas adversarial vérifie qu'un agent incité à se valider lui-même échoue (complète ADR-010) |

### 2.10 Mode CI (trajectoire B)

En mode CI, l'hôte s'exécute en mode non interactif et il n'y a pas de conversation. Le harness produit un rapport qui renvoie vers la vue ; les validations ont lieu plus tard, dans la vue. Les actions soumises à approbation préalable deviennent des **propositions en attente** dans la file d'approbations (ADR-005 §2.6) : elles ne sont pas exécutées, le run se poursuit sans elles, et le rapport les signale.

---

## 3. Conséquences

### 3.1 Accessibilité des hôtes : le risque principal

Claude Code, Codex et Antigravity sont conçus pour des développeurs. Or l'utilisateur cible est un testeur qui ne code pas. Plusieurs mesures réduisent ce risque :

- passer par les **interfaces graphiques** des hôtes (application de bureau, éditeur) plutôt que par le terminal ;
- utiliser des **commandes en langage naturel** ;
- supprimer **toute manipulation de Git** ;
- prendre **toutes les décisions dans la vue de revue**.

L'hôte proposé aux testeurs peut différer de celui des ingénieurs. Une **session d'essai avec un testeur** est requise avant l'arrivée d'autres utilisateurs que le porteur (ADR-003 §3.2, [ADR-012](ADR-012-organisation-contribution-support.md)).

### 3.2 Le biais conversationnel reste un risque résiduel

L'agent peut commenter l'issue d'un run avant la validation. La rétention du verdict, les leurres et les consignes des skills réduisent ce risque sans le supprimer. Au pilote, le porteur en est conscient. Ensuite, l'échantillonnage (ADR-010) et le suivi de l'accord humain-harness détectent une dérive.

### 3.3 Le temps de revue devient mesurable

Pendant le pilote, **I2** est mesuré automatiquement : le lancement est horodaté par le serveur MCP à la réception de la demande, la relecture et la validation par la vue. **I3** (relecture et correction du test cristallisé, faites dans l'éditeur) est **consigné par le porteur** dans la vue, au moment où il accepte le test : c'est une mesure déclarative, signalée comme telle. ADR-009 §2.3 autorise ces mesures au pilote ; elles sont désactivées ensuite.

### 3.4 Les plafonds ne reposent plus sur l'hôte

Les décisions du noyau dur (n°3, n°4) sont garanties par l'**absence d'outil** côté agent, par la **vue de revue** et par les parades contre T9. Les invites de permission de l'hôte, variables d'un hôte à l'autre, ne sont jamais la garantie.

---

## 4. Options écartées

| Option | Raison |
|---|---|
| **Application de revue web comme surface principale** | La surface principale est l'hôte (ADR-016) ; la vue se limite aux décisions |
| **Extension Azure DevOps** | Lourde, liée à un seul outil |
| **Ligne de commande et rapports seuls** | Inadaptée à un testeur qui ne code pas |
| **Version minimale au pilote** | Non retenue par le porteur |
| **Toujours à l'aveugle après le pilote** | Revue ralentie sans gain sur les verdicts déterministes négatifs |
| **Verdict affiché d'emblée** | Biais d'automatisation : validation sans regarder les preuves |
| **Validation dans la conversation** (confirmations de l'hôte, code de confirmation) | L'agent tiendrait le stylo ; garanties variables selon l'hôte |
| **Écriture directe en branche principale** | Suppose une délégation de la fusion (action n°6) |

---

## 5. Impact sur les autres décisions

| Décision | Impact |
|---|---|
| **ADR-003** Pilote | Validation à l'aveugle de tous les verdicts confirmée au pilote |
| **ADR-004** Verdict | Écran de validation ; asymétrie après le pilote ; rétention du verdict ; leurres |
| **ADR-005** Autonomie | File d'approbations ; décisions du noyau dur uniquement dans la vue ; alertes persistantes |
| **ADR-008** Contexte | Purge et désactivation de la mémoire dans la vue |
| **ADR-009** Sécurité | Menace T9 ; jeton de décision traité comme un secret |
| **ADR-010** Évaluation | Cas adversarial T9 ; mesure du temps de revue au pilote |
| **ADR-014** Intégration | Formalisations écrites par le harness sur branche, avec enregistrement de validation ; proportion de leurres dans la configuration |
| **D12** Organisation | Accompagnement des testeurs sur les hôtes *(ADR-012 : sans objet tant qu'aucun autre utilisateur n'arrive)* |
| **D13** Stack | Technologie de la vue de revue, protocole d'outils, jeton de décision *(tranché par ADR-013)* |

---

## 6. Points ouverts

1. ~~**Mécanisme de protection de la décision humaine (§2.1, §2.9).**~~ **Confirmé le 17/12/2026** : aucun outil de décision côté agent ; décisions uniquement dans la vue de revue ; jeton de décision traité comme un secret ; vue hors liste blanche et interdite par la configuration de l'hôte. Les plafonds n°3 et n°4 sont garantis par le harness, indépendamment de l'hôte.
2. **Proportion de leurres**, à calibrer après le pilote.
3. **Hôte(s) proposé(s) aux testeurs.** Au pilote, c'est Claude Code (ADR-016 §5), utilisé par le porteur. Avant l'arrivée d'autres utilisateurs que le porteur, il faudra choisir l'hôte et l'interface (application de bureau, éditeur) qui conviennent à un testeur qui ne code pas (§3.1).
