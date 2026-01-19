# Types de questions — Catalogue (plugins)

Cette page liste les **types de questions possibles** dans Quiz-Engine.  
Chaque type correspond à **un plugin** ou à une **variante de plugin**.

Le moteur :
- ne connaît pas ces types
- ne connaît pas le scoring
- orchestre uniquement les phases

Le **scoring est configurable question par question**, sauf mention contraire.

---

## Tableau des types de questions

| Type de question | Interaction joueur | Scoring possible | Scoring obligatoire | Particularités / modes |
|------------------|-------------------|------------------|---------------------|------------------------|
| **Oui / Non** | Choix binaire | Oui / Non | Non | Cas simple de QCM |
| **QCM – choix unique** | 1 réponse | Oui / Non | Non | Une ou plusieurs réponses justes |
| **QCM – 1 choix joueur, plusieurs bonnes** | 1 réponse | Oui / Non | Non | Pièges, subtilités |
| **QCM – multi réponses (all or nothing)** | Plusieurs réponses | Oui / Non | Non | Mode examen |
| **QCM – multi réponses (partiel / pénalités)** | Plusieurs réponses | Oui / Non | Non | Stratégie, risque |
| **Slider continu** | Curseur libre | Oui / Non | Non | Estimation, intuition |
| **Slider discret** | Valeurs fixes | Oui / Non | Non | Échelles, ressenti |
| **Texte libre** | Texte court | Non | Oui (non scoré) | Réflexion, discussion |
| **Slide / Information** | Aucune | Non | Oui (non scoré) | Cours, narration |
| **Classement / Ordonnancement** | Réorganisation | Oui / Non | Non | Chronologie, logique |
| **Association / Matching** | Associer des paires | Oui / Non | Non | Apprentissage |
| **Vote / Sondage** | Choix libre | Non | Oui (non scoré) | Décision collective |
| **Nuage de mots** | Mot / phrase | Non | Oui (non scoré) | Brainstorming |
| **Estimation numérique** | Nombre | Oui / Non | Non | “Au plus proche” |
| **Les moutons** 🐑 | Vote | Oui / Non | Non | Majorité / minorité |
| **Le plus proche mais pas trop** 🎯 | Slider | Oui | Non | Sans dépasser la cible |
| **Chaos total – humain** 🐒 | QCM / Slider | Oui / Non | Non | Choix visibles en live, réponses modifiables |
| **Chaos total – avec robots** 🤖 | QCM / Slider | Oui / Non | Non | Joueurs artificiels (aléatoire, pro/anti distribution) |
| **Créatif à deux phases (type Dixit)** 🎴 | Texte + vote | Non / Symbolique | Non | 2 phases internes au plugin |

---

## Principes structurants

- Le **scoring n’est jamais global**
- Chaque question décide :
  - si elle est scorée
  - comment elle est scorée
  - si le score est visible ou non
- Une question peut être :
  - interactive mais non scorée
  - créative
  - purement informative
  - volontairement chaotique 😄

---

## Exemples d’enchaînements possibles

### Exemple 1 — Mode cours + quiz
- Slide explicative (non scorée)
- QCM simple de compréhension (scoring désactivé)
- Slider “à ton avis ?” (non scoré)
- QCM multi réponses avec score activé (évaluation finale)

➡️ Un seul quiz, plusieurs intentions pédagogiques.

---

### Exemple 2 — Animation fun de groupe
- Vote “les moutons”
- Chaos total avec visualisation live
- Slider “le plus proche sans dépasser”
- Classement final (optionnel)

➡️ Fun, dynamique, discussion garantie.

---

### Exemple 3 — Créativité et discussion
- Slide image
- Question créative (1 à 5 mots)
- Vote sur les propositions
- Pas de score, mais échange collectif

➡️ Inspiré de Dixit, parfait pour veillée ou temps calme.

---

## Note importante

Cette page est **descriptive**, pas contractuelle.  
Elle n’impose **aucune implémentation**.

> Si une idée peut être décrite ici sans casser l’architecture,
> alors l’architecture est saine.