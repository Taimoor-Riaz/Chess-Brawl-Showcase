# Chess Brawl

**1v1 multiplayer chess fighting game · Unity 6 · Android first · 2026 · My own game, in development**

Chess Brawl is chess where every capture is a fight. The board follows standard chess rules, but when one piece attacks another, both players enter a 3D arena and fight for the square in real time. Win and you take the piece. Lose and your attacker is gone.

[![Watch the Chess Brawl gameplay video](https://img.youtube.com/vi/5oahk_LX3g0/hqdefault.jpg)](https://www.youtube.com/watch?v=5oahk_LX3g0)

🎬 [Watch the gameplay video](https://www.youtube.com/watch?v=5oahk_LX3g0)

## How a match works

1. Both sides play normal chess: castling, en passant, promotion, check, checkmate and draws all work as expected.
2. When a piece captures, the chess clocks pause and the two pieces enter the fight arena.
3. The fight decides the capture:
   - **Attacker wins:** the capture goes through as in normal chess.
   - **Defender wins:** the attacker is removed, the defender stays and the turn passes.
   - **A king that attacks and loses** survives and returns to its square.
4. If time runs out, the fighter with the higher health percentage wins, then the one who dealt more damage, then the defender. The result is never random.

## Fighting system

- **Six fighters:** Pawn, Knight, Bishop, Rook, Queen and King, each with its own health, damage and meter values
- **Attacks:** light, medium and heavy, with combo routes and cancel windows
- **Defence:** blocking, dashes, and heavy attacks that break a guard
- **Special moves and an ultimate** powered by a meter that fills as you fight
- **Two control styles:** simple special buttons, or classic fighting game motion inputs
- **Deterministic simulation** at 60 ticks per second using integer maths only, so the same inputs always give the same fight. Fights can be replayed and checked by hash, which is the base for fair online play.

## Multiplayer

- **FishNet** networking over Epic Online Services peer-to-peer, using the FishyEOS transport, with one player hosting
- **Private rooms** with a room code to share with a friend
- **Quick match** that finds a waiting player, or opens a room and waits. If two players open rooms at the same moment, they are still brought together.
- **Version check** so different builds of the game are never paired
- **Live ping** measured in both directions between host and guest
- **Reconnect attempts** when a guest joins before the host is ready

## Backend and accounts

- **Trusted server** in TypeScript on **Cloudflare Workers** with a **D1** database. It verifies each player's login token before answering.
- **Firebase Authentication:** play as a guest, then link Google Play Games to keep your progress
- **Firestore player profiles** with security rules: players can edit only their own name and avatar, never their level or XP
- **Remote Config, Analytics and Crashlytics**, with analytics kept off until the player agrees

```mermaid
flowchart LR
  A[Player 1: host] <-->|FishNet over Epic P2P| B[Player 2: guest]
  A --> C[Epic Online Services: rooms and matchmaking]
  B --> C
  A --> D[Firebase: login, profiles, config]
  B --> D
  A --> E[Cloudflare Workers + D1: trusted server]
  B --> E
```

## Chess engine and AI

- **My own chess engine in C#**, with bitboards, full rules, draw detection and move notation, checked against reference move counts
- **Computer opponent with five levels:** Beginner, Easy, Normal, Hard and Master
- **Adaptive difficulty** that moves up or down with the player's results, or a fixed level if they prefer
- **Fight-aware decisions:** the AI can weigh the risk of losing a capture fight

## Architecture

- Chess, combat and AI are separate pure C# modules with no Unity code inside, so they can be tested on their own
- Online services sit behind interfaces, so a provider can be replaced without touching gameplay
- Dependency injection with VContainer, async code with UniTask, content loading with Addressables
- Quality levels picked from the device's hardware, for low-end Android phones
- Automated tests for chess rules, AI, combat, room codes and profiles

## Project status

| Area | Status |
|---|---|
| Chess rules and board | ✅ Built |
| Computer opponent with five levels | ✅ Built |
| 3D capture fights | ✅ Playable, being polished |
| Accounts, profiles and trusted server | ✅ Built |
| Private rooms, quick match and FishNet connection | ✅ Built |
| Full online match played over that connection | 🔨 In progress |
| Ranked mode, leaderboards and cosmetics | 📋 Planned |

## Tech stack

Unity 6 · C# · URP · FishNet · Epic Online Services · Firebase · Cloudflare Workers · D1 · TypeScript · VContainer · UniTask · Addressables

## Source code

The game is unreleased, so the source code is private. I'm happy to walk you through the architecture or share relevant code samples on a call.

## Need a multiplayer game built?

I'm **Taimoor Riaz**, a Senior Unity Game Developer specializing in real-time multiplayer and mobile games.

📧 [mughaltaimoor298@gmail.com](mailto:mughaltaimoor298@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/taimoor-riaz-04068599/) · 🌐 [Portfolio](https://taimoor-riaz.github.io)
