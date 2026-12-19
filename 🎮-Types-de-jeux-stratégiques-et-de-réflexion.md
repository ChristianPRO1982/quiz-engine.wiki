Cette page présente des **types de jeux multijoueurs** qui dépassent
le cadre du quiz traditionnel.

Certains reposent sur des mécaniques classiques de réflexion,
d'autres sur la stratégie, le bluff, la coopération
ou la théorie des jeux.

Ces jeux :
- ne sont PAS obligatoires
- ne sont PAS tous prévus pour V1
- doivent rester accessibles depuis un smartphone
- doivent proposer des règles simples à comprendre
- doivent nécessiter le moins de préparation possible
- sont adaptés aux petits et moyens groupes

L'objectif est de permettre aux joueurs de **jouer ensemble autrement**,
sans transformer Quiz-Engine en moteur de jeux vidéo généraliste.

---

## 🎯 Tableau des jeux envisagés

| Type de jeu | Interaction joueur | Scoring possible | Scoring obligatoire | Particularités |
|-------------|-------------------|------------------|---------------------|----------------|
| **Conquête des territoires ⚔️** | QCM + placement | Oui / Non | Non | Stratégie et compétition par équipes |
| **Deux experts, un bluff 🎭** | Argumentation + vote | Oui / Non | Non | Culture générale, improvisation et bluff |
| **Optimisation stratégique 🚀** | Combinaison de paramètres | Oui / Non | Non | Coopération ou course à un objectif |
| **Les dilemmes collectifs ⚖️** | Choix stratégiques répétés | Oui / Non | Non | Théorie des jeux et restitution statistique |
| **Chiffres et lettres 🔢** | Calcul ou composition de mots | Oui / Non | Non | Deux modes indépendants, victoire unique |
| **Le mot mystère 🔤** | Déduction lexicale | Oui / Non | Non | Cinq tentatives maximum |

Les points internes nécessaires au fonctionnement d'un jeu
sont distincts de son éventuelle contribution
au score général du quiz.

---

## ⚔️ Conquête des territoires

Deux équipes s'affrontent pour contrôler plusieurs territoires.

Les connaissances permettent d'acquérir des renforts,
mais la stratégie collective détermine leur utilisation.

### Déroulement

À chaque manche :
- tous les joueurs répondent à une question
- chacun choisit le territoire qu'il souhaite renforcer
- une bonne réponse ajoute un pion de son équipe
  sur le territoire choisi
- une mauvaise réponse n'apporte aucun pion
- les renforts sont révélés à la clôture de la manche

Les pions s'accumulent au fil des manches.

L'équipe qui possède le plus de pions sur un territoire
en prend le contrôle.

En cas d'égalité, le territoire est neutre.

À la fin du jeu, l'équipe contrôlant le plus de territoires
remporte la partie.

### Dimension stratégique

Les joueurs peuvent :
- concentrer leurs forces
- disperser leurs renforts
- attaquer un territoire adverse
- défendre un territoire acquis
- coordonner leurs décisions avec leurs coéquipiers

Les intentions de placement des coéquipiers peuvent être visibles
en temps réel, sans révéler celles des adversaires.

### Paramétrage

- Nombre de territoires
- Nombre d'équipes
- Questions
- Durée des manches

Une carte constituée de simples cases peut suffire.

Il n'est pas nécessaire de gérer des déplacements,
des combats ou des pouvoirs spéciaux.

L'équilibrage des tailles d'équipes et le traitement
des égalités finales restent à définir.

---

## 🎭 Deux experts, un bluff

Un mélange de culture générale, d'improvisation,
de bluff et de psychologie.

### Phase 1 — Attribution des rôles

Une question est présentée à tous les joueurs.

Deux joueurs sont désignés :
- un expert reçoit secrètement la bonne réponse
- un bluffeur reçoit la bonne réponse ainsi qu'une
  mauvaise réponse qu'il doit défendre

Les autres joueurs connaissent l'identité des deux experts,
mais ignorent leurs rôles respectifs.

### Phase 2 — Argumentation

Les experts tentent de convaincre les autres joueurs.

L'argumentation peut être :
- orale, lorsque les joueurs sont réunis
- écrite, depuis leur smartphone

### Phase 3 — Vote et révélation

- Les autres joueurs votent pour l'expert qu'ils croient
- Les rôles sont révélés
- La bonne réponse est affichée
- Les résultats du vote sont présentés

### Scoring possible

- Les votants sont récompensés s'ils identifient la bonne réponse
- L'expert est récompensé s'il réussit à convaincre les joueurs
- Le bluffeur est récompensé s'il réussit à les tromper

Le barème entre les différents rôles reste à équilibrer.

### Particularités

Le jeu exploite autant les connaissances que les capacités
d'improvisation et de persuasion des participants.

Le paramétrage reste proche de celui d'un QCM classique.

---

## 🚀 Optimisation stratégique

Ce jeu consiste à rechercher la meilleure combinaison
de paramètres pour atteindre un objectif.

Il repose sur :
- des ressources limitées
- des contraintes
- des synergies entre paramètres
- des compromis
- des conséquences interdépendantes

L'univers du jeu peut être fictif et positif.

### Exemples de scénarios

- 🚀 Concevoir une mission scientifique spatiale
- 🏙️ Construire une ville durable
- 🌳 Développer un écosystème équilibré
- 🏝️ Développer une île autonome
- 🤖 Concevoir un robot destiné à une mission

Deux modes de jeu sont envisagés.

### Mode 1 — Le projet scientifique (coopératif)

Chaque joueur ou groupe de joueurs est responsable
d'un domaine de compétences.

Pour une mission spatiale, par exemple :
- propulsion
- énergie
- structure
- équipements scientifiques
- logistique

Chaque participant ne peut modifier que les paramètres
de son propre domaine.

Cependant, ses décisions ont des conséquences sur les autres.

Par exemple :
- une propulsion plus puissante consomme davantage d'énergie
- davantage d'équipements augmente le poids de la sonde
- une structure plus résistante peut réduire son autonomie

Le groupe cherche à atteindre la meilleure performance globale.

**L'interdépendance des décisions est au cœur du jeu.**

Il ne doit pas être possible d'optimiser chaque domaine
indépendamment des autres.

### Mode 2 — La course à l'excellence (compétitif)

Chaque joueur dispose du même ensemble de paramètres.

Avant le lancement :
- le plugin calcule les performances des combinaisons possibles
- il détermine le meilleur score théoriquement accessible
- il fixe un seuil de victoire

Ce seuil peut par exemple correspondre à une valeur comprise
entre 80 et 90 % du maximum théorique.

La combinaison optimale et le maximum théorique
restent inconnus des joueurs.

Pendant le jeu :
- les joueurs modifient leurs paramètres
- ils observent les conséquences de leurs décisions
- ils tentent d'améliorer leur performance

Le premier joueur atteignant le seuil remporte la partie.

Un classement complémentaire ou un podium peut être proposé.

Pour éviter un concours de clics, les modifications peuvent
être limitées à une par manche courte.

### Particularités techniques

La difficulté principale est l'équilibrage du modèle.

Il est préférable de commencer avec :
- un scénario prédéfini
- un nombre limité de paramètres
- des valeurs discrètes
- un espace de solutions pouvant être exploré exhaustivement

Le seuil de victoire peut également tenir compte
de la distribution des scores accessibles.

Le créateur du quiz ne doit pas avoir à concevoir
lui-même un modèle mathématique complexe.

---

## ⚖️ Les dilemmes collectifs

Ce type de jeu s'inspire de la théorie des jeux
et des dilemmes sociaux.

Il n'existe pas nécessairement de bonne réponse
indépendamment des décisions des autres joueurs.

Chaque participant doit arbitrer entre :
- son intérêt individuel
- l'intérêt collectif
- la confiance
- la coopération
- l'opportunisme
- la prise de risque

Plusieurs modes de jeu sont envisageables.

---

### Mode 1 — Le dilemme du prisonnier

Les joueurs sont répartis en duels simultanés.

Chaque joueur doit choisir secrètement :
- coopérer
- ne pas coopérer

| | B coopère | B ne coopère pas |
|---|---|---|
| **A coopère** | A : 3 / B : 3 | A : 0 / B : 5 |
| **A ne coopère pas** | A : 5 / B : 0 | A : 1 / B : 1 |

Sur une manche isolée, ne pas coopérer maximise
le gain individuel, quelle que soit la décision de l'autre.

Cependant, la coopération mutuelle permet d'obtenir
un meilleur résultat collectif.

Le dilemme devient particulièrement intéressant
lorsqu'il est rejoué plusieurs fois.

Les partenaires peuvent être :
- conservés entre les manches
- redistribués entre les manches

---

### Mode 2 — La caisse commune

Adaptation multijoueur du jeu des biens publics
(Public Goods Game).

Chaque joueur dispose de jetons qu'il peut :
- conserver pour lui-même
- investir dans une caisse commune

Les contributions sont secrètes.

Le contenu de la caisse commune profite ensuite
à l'ensemble des joueurs, y compris ceux
qui n'ont rien investi.

**Exemple pour 10 joueurs :**
- chaque joueur dispose de 5 jetons
- chaque jeton conservé rapporte 10 points à son propriétaire
- chaque jeton investi rapporte 2 points à chacun des joueurs

| Situation | Gain individuel | Gain collectif |
|-----------|-----------------|----------------|
| Personne n'investit | 50 | 500 |
| Tout le monde investit intégralement | 100 | 1 000 |
| Je conserve tout, les autres investissent tout | 140 | 950 |
| J'investis tout, les autres conservent tout | 10 | 550 |

Le barème doit être adapté au nombre de participants
afin de préserver le dilemme entre intérêt individuel
et intérêt collectif.

---

### Mode 3 — Le projet commun

Variante du jeu des biens publics introduisant
un seuil de réussite collective.

Chaque joueur dispose de ressources qu'il peut conserver
ou investir dans un projet commun.

Le projet ne peut aboutir que si le groupe
atteint un seuil de financement.

**Exemple pour 10 joueurs :**
- chaque joueur dispose de 10 jetons
- chaque jeton conservé rapporte 1 point
- le projet nécessite au minimum 60 jetons
- si le projet aboutit, chaque joueur reçoit 15 points
  de bonus
- si le projet échoue, les jetons investis sont perdus

Contrairement à la caisse commune, contribuer peut
devenir individuellement avantageux lorsque sa contribution
permet d'atteindre le seuil de réussite.

La mécanique introduit :
- la coordination
- la prise de risque
- la confiance
- l'opportunisme
- le suspense lors de la révélation du résultat

---

### Mode 4 — La ressource commune

Adaptation de la tragédie des biens communs.

Les joueurs exploitent une ressource partagée
qui se renouvelle entre les manches.

**Exemple : un lac contenant initialement 100 poissons.**

À chaque manche :
- chaque joueur choisit secrètement combien de poissons
  il souhaite pêcher, dans la limite de 10
- chaque poisson effectivement pêché rapporte 1 point
- les poissons pêchés sont retirés de la population
- la population restante augmente de 50 %
- la population ne peut dépasser sa capacité maximale

Le renouvellement de la ressource utilise
des valeurs entières.

Les décisions prises lors d'une manche ont
des conséquences sur les suivantes.

Une exploitation excessive peut conduire
à l'épuisement de la ressource et à la fin prématurée du jeu.

Une règle de répartition équitable doit être prévue lorsque
les demandes dépassent les ressources disponibles.

---

### 🎲 Variantes entre les manches

Les différents dilemmes peuvent être rejoués
en modifiant certaines conditions.

| Variante | Particularité |
|----------|----------------|
| Anonymat | Les décisions individuelles restent secrètes |
| Transparence | Les décisions des manches précédentes sont visibles |
| Concertation | Les joueurs peuvent discuter avant de jouer |
| Engagement | Les joueurs annoncent leur intention avant de jouer secrètement |
| Information en direct | Le résultat collectif évolue pendant les contributions |
| Modification des gains | Les avantages individuels ou collectifs évoluent |
| Dernière manche annoncée | Les joueurs savent qu'ils jouent pour la dernière fois |

Ces variantes permettent d'observer l'évolution
des stratégies au cours du jeu.

### 🏆 Résultats individuels et collectifs

Deux résultats peuvent coexister :
- le classement individuel
- la performance collective

Le meilleur joueur individuellement n'est pas
nécessairement celui qui a le plus contribué
à la réussite du groupe.

Cette tension constitue le cœur du jeu.

### 📊 Restitution statistique

Une phase finale peut présenter :
- l'évolution des contributions
- le taux de coopération
- les gains individuels et collectifs
- les écarts entre les gains des joueurs
- la dispersion des choix
- les changements de stratégie
- les écarts entre engagements et contributions effectives
- le nombre de réussites collectives
- la performance collective par rapport au maximum théorique,
  lorsque celui-ci est calculable

Les statistiques peuvent servir de support
à une discussion collective.

Elles ne doivent pas être interprétées comme
un diagnostic de la personnalité ou de l'altruisme
des participants.

Elles ne constituent pas non plus, à elles seules,
une démonstration scientifique de liens de causalité.

### Usages

- Jeux de stratégie
- Veillées
- Ateliers pédagogiques
- Découverte de la théorie des jeux
- Débats sur la coopération
- Réflexion sur le bien commun
- Sensibilisation à la gestion des ressources

---

## 🔢 Chiffres et lettres

Un même type de plugin propose deux modes
de fonctionnement distincts :
- les chiffres
- les lettres

Une occurrence du plugin correspond à une seule manche.

Pour alterner entre chiffres et lettres, le créateur du quiz
ajoute plusieurs occurrences successives du plugin.

---

### Mode 1 — Le mot le plus long

- Tous les joueurs disposent du même tirage de lettres
- Les joueurs cherchent à former le mot valide
  le plus long possible
- Chaque lettre ne peut être utilisée que dans la limite
  de sa présence dans le tirage
- Plusieurs propositions peuvent être soumises
- Le plugin vérifie leur validité grâce à un dictionnaire

Le plugin peut calculer à l'avance la longueur maximale
des mots réalisables avec le tirage.

Le premier joueur proposant un mot de longueur maximale
remporte la manche.

Si personne n'atteint cette longueur avant la clôture,
le joueur ayant proposé le mot valide le plus long
peut être récompensé.

En cas d'égalité, la rapidité permet de départager les joueurs.

---

### Mode 2 — Le nombre cible

- Tous les joueurs disposent du même tirage de nombres
- Un nombre cible est affiché
- Les joueurs utilisent les opérations arithmétiques autorisées
  pour atteindre ce nombre
- Chaque nombre du tirage ne peut être utilisé qu'une seule fois
- Le plugin vérifie les calculs et leurs étapes

Le premier joueur atteignant exactement le nombre cible
remporte la manche.

Si personne ne trouve la solution avant la clôture,
deux possibilités sont envisageables :
- récompenser le joueur le plus proche
- ne désigner aucun gagnant

### 🏆 Principe de victoire unique

Dans les deux modes :
- un seul joueur remporte les gains de la manche
- tous les autres joueurs obtiennent zéro point
  si le scoring est activé

### Génération automatique

Le plugin peut disposer de solveurs permettant :
- de générer des tirages automatiques
- de vérifier leur intérêt
- de déterminer les solutions possibles
- de proposer différents niveaux de difficulté

Le créateur du quiz peut également définir
manuellement un tirage.

---

## 🔤 Le mot mystère

Un jeu de déduction lexicale dans lequel tous les joueurs
cherchent simultanément le même mot.

### Déroulement

- Le plugin sélectionne un mot secret
- Tous les joueurs connaissent sa longueur
  et sa première lettre
- Chaque joueur dispose de cinq tentatives maximum
- Après chaque proposition valide, le plugin indique :
  - les lettres correctement placées
  - les lettres présentes mais mal placées
  - les lettres absentes

Chaque joueur progresse sur sa propre interface.

Les lettres découvertes ne sont pas communiquées
aux autres participants.

Les indications ne doivent pas reposer exclusivement
sur les couleurs, afin de rester accessibles.

### Écran général

L'écran général peut afficher :
- le nombre de tentatives de chaque joueur
- leur progression
- le nombre de joueurs ayant trouvé le mot
- le chronomètre

La solution ne doit pas être révélée pendant la partie.

### Conditions de victoire

Deux modes sont envisageables.

**Mode rapidité**
- Le premier joueur trouvant le mot remporte la manche
- La manche se termine immédiatement

**Mode nombre de tentatives**
- Le joueur ayant trouvé le mot en le moins de tentatives gagne
- En cas d'égalité, la rapidité permet de départager les joueurs
- Les autres joueurs doivent pouvoir terminer leurs tentatives
  avant de déterminer le gagnant

Le mode de victoire reste à arbitrer
ou à rendre paramétrable.

### Particularités

- Génération automatique à partir d'un dictionnaire
- Différentes longueurs de mots
- Niveaux de difficulté possibles
- Très faible préparation de la part de l'animateur
- Forte rejouabilité

---

## 🎲 Génération automatique des jeux

Plusieurs de ces jeux présentent un avantage important :
ils ne nécessitent pas nécessairement de rédiger
manuellement chaque question.

Le créateur du quiz peut simplement sélectionner :
- un type de jeu
- un scénario
- un niveau de difficulté
- une durée
- un nombre de manches

Les contenus peuvent ensuite être générés automatiquement
par le plugin, lorsque cela est possible.

Cela permet notamment de préparer rapidement
une animation ou une veillée complète.

---

## 🧱 Des briques techniques mutualisables

Plusieurs jeux peuvent partager des composants techniques
sans nécessairement appartenir au même plugin.

Par exemple :
- un dictionnaire local, versionné et redistribuable
- un validateur lexical
- un solveur mathématique
- un solveur d'optimisation
- un générateur de tirages
- des mécanismes de manches successives
- des mécanismes d'informations privées
- des mécanismes de révélation simultanée
- des indicateurs de progression en temps réel

La logique métier, les règles de victoire et les calculs
propres aux jeux restent de la responsabilité des plugins.

Le moteur conserve son rôle d'orchestrateur :
- gestion des sessions
- gestion des événements
- chronométrage
- persistance
- scoring général

Les scores transmis au moteur restent des nombres entiers.

Les pourcentages éventuels servent uniquement
à la restitution ou au calcul interne des objectifs.

Les jeux reposant sur la rapidité doivent également prévoir :
- une validation des solutions côté serveur
- une règle déterministe de départage
- la prise en compte des événements concurrents
- la prise en compte de la latence réseau

---

## ❤️ Pourquoi ces jeux sont importants

Ces jeux complètent les autres familles
de questions de Quiz-Engine.

Ils permettent d'explorer :
- la connaissance au service de la stratégie
- la confiance et la coopération
- le bluff et l'improvisation
- la réflexion et la déduction
- l'optimisation sous contraintes
- la compétition en temps réel

Ils démontrent également qu'un quiz peut être
autre chose qu'une succession de questions
possédant chacune une bonne réponse.

Certains jeux peuvent être rejoués plusieurs fois
avec les mêmes participants sans perdre leur intérêt.

Ils constituent également un moyen d'éprouver
la robustesse et l'extensibilité du moteur.

---

## 🎯 Règle d'or

> Des règles simples.
> Des interactions accessibles.
> Une mécanique suffisamment riche pour donner envie de rejouer.

L'originalité ne doit jamais se faire au détriment
du plaisir de jouer.

---

*Cette page est volontairement non normative.*  
*Elle sert à explorer, expérimenter et imaginer de nouvelles
expériences de jeu.*  
*Elle ne constitue ni une roadmap de développement,
ni un contrat technique définitif.*