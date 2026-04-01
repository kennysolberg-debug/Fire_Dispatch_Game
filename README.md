[README.md](https://github.com/user-attachments/files/26418587/README.md)
# FIRE DISPATCHER — Training Simulator
**Designed by Kenny Solberg**
*Spokane Regional Emergency Communications (SREC)*

---

## Overview

Fire Dispatcher is a browser-based dispatch training simulation built for emergency services personnel. Inspired by the classic MS-DOS Air Traffic Controller game, it places the player in the role of a fire dispatcher managing units across a 20×20 street grid. The game trains unit awareness, multi-call management, and spatial thinking — the core mental skills that make real dispatch decisions faster and more accurate.

There are no shortcuts. Every unit must be dispatched, navigated to scene, and cleared by hand. Miss a command, let a unit drift off the map, or stack two medics at the ER — and you start over.

---

## How to Play

Open `fire_dispatcher_game.html` in any modern web browser. No installation, no internet connection required after the file is loaded.

Navigate the four title screens using the arrow keys or the NEXT button, then click **BEGIN TRAINING** to start at Level 1.

---

## Gameplay

Units are stationed at three fire stations on the map. When a call comes in, a notification appears in the center of the map and the incident flashes on the grid. Use the command bar at the bottom of the screen to dispatch units, navigate them to the scene, and manage patient transport.

Units auto-advance one block every 15 seconds in whatever direction they are currently facing. You steer them by typing the unit ID and pressing an arrow key. A unit on scene is frozen in place until you issue the next command.

---

## Commands

All commands are typed into the command bar and submitted with **Enter**. Backspace corrects mistakes before sending.

| Command | Format | Description |
|---|---|---|
| Dispatch | `D E1 247` | Send a unit to an incident number |
| Steer | `E1 ↑` | Type unit ID then press an arrow key |
| On Scene | `SCENE M1` | Place unit on scene when adjacent to incident |
| Transport | `TR M1 HOSP` | Begin patient transport to hospital (medical calls) |
| Hospital Clear | `H M1` | Clear medic at ER drop point |
| Skip | `SKIP E1` | Advance unit one block immediately, bypassing the 15-second timer |

---

## Units & Stations

| Station | Location | Units |
|---|---|---|
| Station 1 | Mid-Left | E1 (Engine), M1 (Medic), L1 (Ladder) |
| Station 2 | Upper-Right | E2 (Engine), L2 (Ladder) |
| Station 3 | Lower-Right | E3 (Engine), M3 (Medic) |

**Engine** — Responds to Structure Fire, MVA, and Medical calls.
**Medic** — Responds to Medical calls only. Required for patient transport.
**Ladder** — Responds to Structure Fire and MVA only. Cannot transport patients.

---

## Incident Types

- 🔥 **Structure Fire** (orange flame) — Dispatch Engine or Ladder. Unit auto-clears after 60 seconds on scene.
- 🚑 **Medical** (blue cross) — Dispatch Medic or Engine. After 30 seconds on scene, a transport notification appears. Issue the `TR` command and navigate to the hospital ER. One medic at the ER at a time.
- 🚗 **MVA** (red car) — Dispatch Engine or Ladder. Unit auto-clears after 60 seconds on scene.

All incidents must be responded to within **3 minutes** of appearing or the level fails.

---

## Levels

| Level | Incidents |
|---|---|
| 1 | 1 Medical |
| 2 | 2 Medical |
| 3 | 3 Medical, 1 Structure Fire |
| 4 | 2 Medical, 1 MVA, 1 Structure Fire |
| 5 | 3 Medical, 2 MVA, 1 Structure Fire |

Levels are played in order. Complete all incidents without a fail condition to advance.

---

## Fail Conditions

The game ends immediately and restarts the current level if:

- A unit exits the map boundary
- Two units collide on the street
- A call is not responded to within 3 minutes
- Two medic units arrive at the hospital ER simultaneously

---

## Timing Reference

| Event | Time |
|---|---|
| Unit advances one block | Every 15 seconds |
| Medic transport notification | 30 seconds on scene |
| Fire / MVA auto-clear | 60 seconds on scene |
| Maximum response time | 3 minutes |

---

## Deployment

This game is a single self-contained HTML file. No build process, no dependencies, no server required.

**To host online:**
- **Netlify Drop** — Drag `fire_dispatcher_game.html` onto [netlify.com/drop](https://netlify.com/drop). Live in seconds.
- **GitHub Pages** — Upload to a GitHub repository and enable Pages in repository settings.
- **Itch.io** — Upload as an HTML game for browser play. Set to unlisted for team-only access.

---

## Version History

| Version | Notes |
|---|---|
| 1.0.0 | Initial release — 5 levels, 7 units, 3 incident types, full command bar |

---

*Built for training purposes at Spokane Regional Emergency Communications.*
*Not for operational use.*
