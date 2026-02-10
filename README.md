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
