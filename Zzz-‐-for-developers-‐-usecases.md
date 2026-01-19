# Quiz-Engine — Product Use Cases

This document lists the **functional use cases of the final product**.
It is intended for:
- Product Owners
- Technical leads
- Developers
- AI assistants (prompting reference)

This is NOT user-facing documentation.
This document describes **what the system must support**, not how it is implemented.

---

## 1. Actors

The product defines the following actors:

- **Host**
  - Controls a live quiz session
  - Owns the session lifecycle

- **Player**
  - Joins a live session
  - Interacts in real time using a smartphone

- **Quiz Creator** (future)
  - Designs quizzes as JSON workflows
  - Does not run live sessions

- **Admin** (future)
  - Manages platform-level configuration
  - Manages retention and system settings

---

## 2. Session Management Use Cases

### UC-01 — Create Session
**Actor**: Host  
The Host can create a new live session.
- A unique session code is generated
- A join URL is created
- The session starts in `LOBBY` state

---

### UC-02 — View Lobby
**Actor**: Host  
The Host can see the current lobby state in real time.
- List of connected players
- Player join / leave updates are live

---

### UC-03 — Start Session
**Actor**: Host  
The Host can start the session.
- Session state transitions from `LOBBY` to `RUNNING`
- All connected clients are notified

---

### UC-04 — End Session
**Actor**: Host  
The Host can end the session.
- Session state transitions from `RUNNING` to `ENDED`
- No further interaction is allowed

---

### UC-05 — Recover Session (Soft Recovery)
**Actor**: System  
If the server crashes:
- The session resumes from the last completed step
- The current step may be lost

---

## 3. Player Interaction Use Cases

### UC-06 — Join Session via Code
**Actor**: Player  
A Player can join a session using a session code.
- Nickname is provided or generated
- No persistent identity is required

---

### UC-07 — Join Session via QR Code
**Actor**: Player  
A Player can join a session by scanning a QR code.
- QR code points to a join URL
- Optimized for smartphone browsers

---

### UC-08 — Leave Session
**Actor**: Player  
A Player can leave the session voluntarily.
- The Host is notified in real time

---

### UC-09 — Handle Disconnect
**Actor**: System  
If a Player disconnects unexpectedly:
- The Player is removed from the session
- A leave event is broadcast

---

## 4. Quiz Execution Use Cases (Engine-Level)

### UC-10 — Load Quiz Definition
**Actor**: Engine  
The engine can load a quiz defined as a JSON workflow.
- The engine does not interpret quiz content
- Validation is structural only

---

### UC-11 — Execute Quiz Nodes
**Actor**: Engine  
The engine executes quiz nodes sequentially.
- One plugin per node
- Order is deterministic

---

### UC-12 — Delegate Question Logic
**Actor**: Engine / Plugin  
For each node:
- The engine delegates execution to a plugin
- The plugin owns all logic and rules

---

## 5. Plugin Use Cases

### UC-13 — Plugin Execution
**Actor**: Plugin  
A plugin can:
- Interpret its configuration
- Collect player answers
- Compute results
- Produce a QuestionResult

---

### UC-14 — Plugin Result Storage
**Actor**: Engine  
The engine:
- Stores plugin results
- Does not interpret them
- Aggregates numeric score deltas only

---

### UC-15 — Plugin Reveal Phase
**Actor**: Plugin  
A plugin can define:
- How results are revealed
- Optional interlude or animation data

---

## 6. Scoring Use Cases

### UC-16 — Score Calculation
**Actor**: Plugin  
Score calculation is entirely plugin-owned.
- Time-based scoring
- Correctness-based scoring
- Partial scoring
- Penalties

The engine does not know scoring rules.

---

### UC-17 — Score Aggregation
**Actor**: Engine  
The engine aggregates scores by summing `delta_score`.
- No interpretation
- No weighting
- No correction

---

### UC-18 — Score Visibility Modes
**Actor**: Plugin / Host  
Score visibility may vary:
- Shown after each question
- Shown only at the end
- Never shown

---

## 7. Replay and Review Use Cases

### UC-19 — Session Replay
**Actor**: Host  
After a session ends:
- Results can be reviewed question by question
- Aggregated statistics are displayed

---

### UC-20 — Read-Only Replay Sharing
**Actor**: Host  
A read-only replay link can be shared.
- No interaction allowed
- No identity required

---

## 8. Privacy and Data Use Cases

### UC-21 — Anonymous Participation
**Actor**: Player  
Players participate without persistent identity.
- Nicknames are session-scoped
- No account is required

---

### UC-22 — Data Retention
**Actor**: Admin  
Session data retention:
- Is configurable
- Defaults to minimal retention

---

## 9. Non-Use Cases (Explicitly Out of Scope)

The system does NOT support:
- LMS features
- Long-term player profiles
- Global leaderboards
- Real-time analytics dashboards
- Horizontal scaling in early versions

---

## 10. Guiding Principle

> The engine orchestrates.
> Plugins provide intelligence.
> Contracts define truth.