# Plugins prévus (V0) — Checklist de dev & points d’attention

Ce document liste les **17 plugins** identifiés jusqu’ici et les **points de vigilance** pour qu’ils restent compatibles avec les contrats runtime V0 (engine dumb / plugins smart).

Rappels contrats (résumé)
- Un item de quiz = **Stage** piloté par un plugin.
- Le plugin reçoit un **StageContext** (avec `stage.plugin_spec`, `engine_prompt`, `players` et leurs `consents`).
- Les joueurs envoient des **PlayerEvent** append-only (`SUBMIT/CHANGE/CLEAR`, payload opaque).
- Le plugin peut pousser des **PluginFrame** pour le live rendu.
- Le plugin rend la main via un **StageOutcome** (avec `score_deltas` optionnel, `grade_deltas` optionnel, `render_summary` optionnel).
- **Temps fiable** = `server_received_at` (jamais le client).
- **Random/bots** = `random_seed` obligatoire (déterminisme / replay).
- **Consent**:
  - `gameplay_identity` requis pour participer
  - `email_results` optionnel et uniquement en mode LOGGED
  - en mode GUEST, jamais d’email

---

## 1) Oui / Non (question fermée)
**Description :** réponse binaire.

**À surveiller :**
- Payload simple et stable (ex: `{ "answer": true }`).
- Scoring vitesse possible → utiliser `server_received_at`.

---

## 2) QCM (modes A/B/C)
**Description :**
- A: une seule sélection (kahoot-like)
- B: multi bonnes réponses, il faut toutes les trouver sinon faux
- C: multi bonnes réponses avec points +/− (anti “je coche tout”)

**À surveiller :**
- Supporter `CHANGE` si l’UX l’autorise.
- Si scoring vitesse: calcul basé sur `server_received_at` + (optionnel) `time_limit_ms`.
- Pour mode C: pénalités en `ScoreDelta` (le moteur agrège, il ne juge pas).

---

## 3) Slider (discret / continu / log / etc.)
**Description :** valeur numérique, scoring selon distance (gaussienne ou autre).

**À surveiller :**
- Payload: `{ "value": number }`, éventuellement `mode` uniquement dans `plugin_spec`.
- Distance/gaussienne = plugin-only, outcome via `score_deltas` + (optionnel) `grade_deltas`.
- Graphs de “mouvements” si tu acceptes `CHANGE` multiples.

---

## 4) Texte libre (sondage / réponse textuelle)
**Description :** saisie texte, pas forcément notée.

**À surveiller :**
- Pas de score requis.
- `render_summary` utile (ex: liste, stats).
- Respect consent pour affichage public (pseudo / texte).

---

## 5) Nuage de mots (sans points)
**Description :** mots proposés, agrégation en cloud.

**À surveiller :**
- Live rendu = `PluginFrame` (counts/weights), puis `render_summary` final.
- Pas de score/grade requis.
- Spam: prévoir un garde-fou côté plugin (rate limit logique), sans dépendre du moteur.

---

## 6) Slide (contenu simple)
**Description :** info/transition/explication, aucun input nécessaire.

**À surveiller :**
- Aucun `PlayerEvent` attendu (mais tolérer “ack” si tu veux).
- `StageOutcome` vide acceptable.

---

## 7) Rendu des scores (podium / tableau / focus question)
**Description :** affiche les scores.

**À surveiller :**
- Plugin doit utiliser `scoreboard_snapshot` (si fourni) ou données disponibles via `render_summary` précédents.
- Pas de scoring (ou seulement bonus décoratifs si tu assumes).
- Respect consent: anonymiser ou masquer joueurs non consentants.

---

## 8) Scores sous forme de graphiques
**Description :** variantes visuelles (bar charts, courbes, etc.).

**À surveiller :**
- Même points que #7 + frames live si besoin.
- Éviter gros payloads: envoyer agrégats.

---

## 9) Ordonnancement (drag & drop d’une séquence)
**Description :** remettre des items dans l’ordre.

**À surveiller :**
- Payload: `{ "order": ["id1", "id2", ...] }`.
- Autoriser `CHANGE` (drag progressif).
- Scoring = plugin-only (exact match / distance / partiel).

---

## 10) Association (relier gauche → droite)
**Description :** matching en paires.

**À surveiller :**
- Payload structuré: `{ "pairs": [{"left_id": "...", "right_id": "..."}, ...] }`.
- Capturer changements successifs (replay/timing) via `CHANGE`.
- Validation de cohérence côté plugin (pas de doublons, etc.).

---

## 11) Sondage live (type Mentimeter)
**Description :** comme un QCM mais rendu live riche (fioles, etc.).

**À surveiller :**
- `PluginFrame` fréquent (live aggregation).
- Pas de score requis.
- `CHANGE` optionnel selon mode.

---

## 12) “Mouton” (répondre comme la majorité)
**Description :** scoring dépend du groupe (majorité).

**À surveiller :**
- Le plugin doit exploiter **StageTrace global** (toutes réponses).
- Évaluation potentiellement **retardée** jusqu’à close (ou live en frames).
- Attention au déterminisme en cas de tie-break (définir règle dans plugin_spec).

---

## 13) “Chaos” (QCM live + changements + bots)
**Description :** QCM à 1 réponse, live tally, joueurs changent, bots selon modes.

**À surveiller :**
- `CHANGE` illimité + frames live (tally).
- Bots: **random_seed obligatoire** + génération déterministe.
- Prévoir policy claire sur “réponse finale” à la clôture (last-wins) côté plugin.

---

## 14) “Le plus long gagne” (inverse de Kahoot)
**Description :** chronomètre à vitesse aléatoire, dernier correct = max points, répondre tôt = moins.

**À surveiller :**
- Scoring basé sur rang temporel inverse → calcul souvent **à la clôture**.
- Random_seed si chrono “aléatoire”.
- Bien définir ce qui est “correct” (plugin-only) et comment gérer les changements.

---

## 15) “Dixit” (submit texte → vote → points = votes)
**Description :** multi-phase: proposition puis vote.

**À surveiller :**
- **Multi-phase**: soit 1 stage avec phases internes (frames + plugin_state), soit 2–3 stages chaînés.
- Votes: payload distinct (ex: `{ "vote_for": "entry_id" }`).
- Consent: afficher textes/pseudos uniquement si permis.

---

## 16) Vote / positionnement (jauge live, type “êtes-vous d’accord ?”)
**Description :** distribution sur échelle (oui/presque/neutre/…).

**À surveiller :**
- `CHANGE` optionnel.
- Frames live “jauge/distribution”.
- Pas de score requis.

---

## 17) Révélation progressive (QCM mutables sur plusieurs “slides”)
**Description :** le contenu (question/choices) évolue dans le temps, pour faire changer d’avis.

**À surveiller :**
- Stage à contenu évolutif: utiliser `PluginFrame` pour pousser de nouveaux prompts/choices.
- Garder **même stage_id** si tu veux une seule trace continue.
- Tracer les changements de vote via `CHANGE` pour graphes.
- Définir comment scorer/valuer à la fin (si score) : dernière réponse ? meilleur moment ? (plugin-only).

---

## Points transverses à tester pour TOUS les plugins
- **Consent**: un joueur sans `gameplay_identity` ne doit pas participer (engine doit le bloquer, plugin doit rester safe).
- **Guest vs Logged**:
  - en GUEST: pas d’email, pas de persistance de consent.
- **Timing**: utiliser `server_received_at` partout pour scoring vitesse.
- **Replay**:
  - résultat reproductible (déterminisme)
  - random_seed si nécessaire
- **Payloads**:
  - JSON-like uniquement
  - éviter les gros dumps (frames = agrégats)
