# Multiplayer Bomberman — Node.js Server + Custom JavaScript Framework

A **multiplayer Bomberman-inspired** web game where the **Node.js backend is authoritative** (handles game logic, state, collisions, bombs, and power-ups), and the frontend renders the game using a **custom-built JavaScript framework** (VDOM + router + event system).

Players move on a grid, place bombs, collect power-ups, and try to be the last one standing.

---

## Highlights
- ✅ **Multiplayer** (real-time gameplay)
- ✅ **Authoritative server**: all core rules/physics are validated on the backend
- ✅ Real-time networking (typically WebSockets)
- ✅ Deterministic / seeded utilities available (`seededRandom.js`)
- ✅ Custom frontend framework:
  - Virtual DOM rendering (`vdom.js`, `VDOMmanager.js`)
  - Router (`router.js`)
  - Event handling system (`eventhandler.js`)
- ✅ Sprites, avatars, and power-up assets included

---

## Tech Stack
- **Backend:** Node.js (ESM) — `server/server.mjs`
- **Frontend:** Vanilla JavaScript + custom framework (VDOM/router/events)
- **Rendering:** DOM/Canvas (depends on your implementation in `gameUI.js`)
- **Assets:** PNG sprites for players/powerups + background images

---

## Project Structure

```txt
.
├── client/
│   ├── core/
│   │   ├── ChatManager.js
│   │   ├── Main.js
│   │   └── SocketManager.js
│   ├── framework/
│   │   ├── README.md
│   │   ├── VDOMmanager.js
│   │   ├── eventhandler.js
│   │   ├── router.js
│   │   └── vdom.js
│   ├── game/
│   │   ├── Bomb.js
│   │   ├── Map.js
│   │   ├── Player.js
│   │   ├── bomber.js
│   │   ├── constant.js
│   │   ├── gameUI.js
│   │   ├── input.js
│   │   └── seededRandom.js
│   ├── media/
│   │   ├── avatar1/ (move_* sprites)
│   │   ├── avatar2/ (move_* sprites)
│   │   ├── avatar3/ (move_* sprites)
│   │   ├── avatar4/ (move_* sprites)
│   │   ├── powerups/
│   │   │   ├── bomb_pwup.png
│   │   │   ├── flame_pwup.png
│   │   │   └── speed_pwup.png
│   │   ├── background.jpg
│   │   ├── banner.png
│   │   └── bomb.png
│   ├── index.html
│   └── style.css
├── server/
│   └── server.mjs
├── package.json
├── package-lock.json
├── README.md
└── .gitignore
```

---

## How the Game Works

### 1) Server-authoritative gameplay (backend)
The backend is the source of truth for:
- Player positions and movement validation
- Bomb placement rules + bomb timers
- Explosion propagation and collision checks
- Power-up spawning and pickup rules
- Death / elimination rules
- Match lifecycle (lobby → game → end)

Clients **send inputs**, the server updates the world state, and then broadcasts snapshots/events.

### 2) Client rendering (frontend)
The frontend:
- Captures input (`client/game/input.js`)
- Sends actions to the server through `SocketManager.js`
- Renders the current state with:
  - `client/game/gameUI.js` (UI / drawing)
  - `client/game/Map.js`, `Player.js`, `Bomb.js` for entity representation
- Uses your custom framework to manage views and UI updates.

### 3) Custom JavaScript framework
Located in `client/framework/`:
- `vdom.js` + `VDOMmanager.js`: virtual DOM rendering layer
- `router.js`: navigation between screens (menu, lobby, game, etc.)
- `eventhandler.js`: app event wiring
- `client/core/Main.js`: application entry point (bootstraps framework + game)

---


### Client → Server (inputs)
Examples:
- `move` (up/down/left/right)
- `place_bomb`
- `chat_message`
- `join_lobby`

### Server → Client (state / events)
Examples:
- `state_snapshot` (players, bombs, map, powerups)
- `explosion_event`
- `player_dead`
- `match_start` / `match_end`
- `chat_message`

> Your actual message format depends on your implementation in `SocketManager.js` and `server.mjs`.

---

## Getting Started

### Requirements
- **Node.js** (version depends on your environment; use an LTS version if unsure)

### Install dependencies
From the project root:

```bash
npm install
```

### Run the server
```bash
npm run start
```

If you don’t have a start script, run directly:
```bash
node server/server.mjs
```

### Open the client
If your server serves the client, just open the server URL in the browser.

If the client is static, run a small static server:

**Option A (Node)**
```bash
npx serve client
```

**Option B (Python)**
```bash
cd client
python3 -m http.server 5173
```

Then open:
- `http://localhost:5173`

> If you use WebSockets, ensure the client’s WS URL matches the server host/port.

---

## Gameplay Basics
- Move around the grid and avoid getting trapped.
- Place bombs to destroy obstacles and opponents.
- Bombs explode after a short delay and fire spreads in lines.
- Pick up power-ups to increase:
  - 💣 Bomb count
  - 🔥 Explosion range (flame)
  - ⚡ Movement speed

---

## Configuration
Common places to tune gameplay:
- `client/game/constant.js` (grid size, timers, speeds, ranges)
- `server/server.mjs` (tick rate, match rules, validation)

---

## Troubleshooting

### WebSocket connection fails
- Confirm the WS URL in `client/core/SocketManager.js`
- If client and server ports differ, ensure CORS/WS settings allow it.
- Use `ws://` for local HTTP, `wss://` for HTTPS.

### Players desync / jitter
- Prefer server snapshots at a fixed tick rate.
- Use client-side interpolation (optional) but keep server authoritative.

### Static assets not loading
- Serve the `client/` folder with a local server (avoid opening `index.html` with `file://`).

---

## Roadmap Ideas
- [ ] Lobby system with ready state and matchmaking
- [ ] Spectator mode
- [ ] Reconnect support
- [ ] Ranked mode / ELO
- [ ] Replays (save inputs or snapshots)
- [ ] Better anti-cheat (server-side strict validation, rate limits)

---
