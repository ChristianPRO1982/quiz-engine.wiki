# Types de questions — Vue d’ensemble

Ce tableau liste les **types de questions supportés par le moteur**, implémentés sous forme de plugins.  
Le moteur ne connaît pas ces types : il les orchestre uniquement.

Pour chaque question, le **scoring est configurable au niveau de la question**, sauf mention contraire.

---

## Tableau des types de questions

| Type de question | Interaction joueur | Scoring possible | Scoring obligatoire | Usages typiques |
|------------------|-------------------|------------------|---------------------|-----------------|
| **Oui / Non** | Choix binaire | Oui / Non | Non | Vérification rapide, sondage, quiz simple |
| **QCM – choix unique** | 1 réponse sélectionnable | Oui / Non | Non | Quiz classique, jeu rapide |
| **QCM – plusieurs bonnes réponses (1 choix joueur)** | 1 réponse parmi plusieurs | Oui / Non | Non | Pièges, subtilités, réflexion |
| **QCM – multi réponses (all or nothing)** | Plusieurs réponses | Oui / Non | Non | Examen, validation stricte |
| **QCM – multi réponses (partiel / pénalités)** | Plusieurs réponses | Oui / Non | Non | Jeu avancé, stratégie |
| **Slider continu** | Valeur libre sur une plage | Oui / Non | Non | Estimation, intuition |
| **Slider discret** | Valeurs prédéfinies | Oui / Non | Non | Échelles, ressentis |
| **Texte libre** | Champ texte | Non (par défaut) | Oui (non scoré) | Réflexion, discussion |
| **Slide / Information** | Aucune | Non | Oui (non scoré) | Cours, transition, narration |
| **Classement / Ordonnancement** | Réorganisation d’éléments | Oui / Non | Non | Logique, chronologie |
| **Association / Matching** | Associer des paires | Oui / Non | Non | Apprentissage, vocabulaire |
| **Nuage de mots** | Mot ou phrase courte | Non | Oui (non scoré) | Brainstorming, opinion |
| **Vote / Sondage** | Choix libre | Non | Oui (non scoré) | Décision collective |
| **Estimation numérique** | Valeur numérique | Oui / Non | Non | Culture générale, “au plus proche” |

---

## Principes clés à retenir

- Le **scoring n’est jamais global au quiz**
- Chaque **question décide si elle impacte le score ou non**
- Une question peut être :
  - interactive mais non scorée
  - scorée mais sans affichage immédiat
  - totalement informative

Cela permet de mixer **cours, entraînement et jeu** dans un même quiz.

---

## Exemples concrets d’utilisation

### Exemple 1 — Mode cours + quiz final
- Slide d’introduction (non scorée)
- QCM simple pour vérifier la compréhension (scoring désactivé)
- Slider “à ton avis ?” (non scoré)
- Slide explicative (non scorée)
- QCM multi réponses avec score activé (quiz final)
- Classement avec chrono (jeu)

👉 Un seul quiz, plusieurs intentions pédagogiques.

---

### Exemple 2 — Mode examen
- Toutes les questions avec scoring activé
- QCM multi réponses (all or nothing)
- Réponses verrouillées
- Aucun score affiché pendant la session
- Résultats visibles uniquement à la fin (ou jamais)

👉 Le moteur ne change pas, seule la configuration des questions évolue.

---

### Exemple 3 — Animation fun de groupe
- Vote pour lancer le thème
- Nuage de mots pour recueillir les idées
- QCM rapide chronométré
- Slider “le plus proche gagne”
- Classement final avec scores visibles

👉 Fun, participatif, sans aucune donnée personnelle persistée.

---

## En résumé

> Le moteur orchestre.  
> Les plugins définissent l’expérience.  
> Le scoring est une **option locale**, jamais une contrainte globale.

Ce choix rend l’outil :
- plus souple
- plus pédagogique
- plus fun
- et beaucoup plus durable.