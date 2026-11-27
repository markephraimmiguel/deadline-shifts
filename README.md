# DEADLINE SHIFTS

> *October 1994. Meet your quota. Keep your eyes on the screen. Do not let the lights go out.*

**DEADLINE SHIFTS** is a 1994 analog-horror night-shift typing game built in **Unity**. You play as a late-night archive transcriber working in isolation at the Department of Metaphysical Sciences—transcribing redacted logs on an aging CRT terminal while managing system corruption, productivity deadlines, and whatever is watching from behind your desk.

---

## Core Gameplay
- **CRT Terminal Transcription:** Type incoming archive logs accurately before your shift deadline.
- **Corruption & Reboot Protocol:** On later shifts, terminal text buffers corrupt—type `REBOOT` to clear corrupted output and continue working.
- **Look Behind (`TAB`):** Turn around to check the darkened office behind you with your flashlight and inspect anomalies, while watching your **Productivity Risk** meter so you don't fall behind.
- **Multi-Shift Progression:** Survive each night shift to unlock the next, with escalating mechanics and hazards.

## Controls
| Key / Input | Action |
|---|---|
| **Keyboard** | Type archive logs / enter `REBOOT` on corruption |
| **TAB** | Look behind you / Return to desk |
| **Mouse** | Aim flashlight & interact with office / UI elements |
| **Space / Enter / Esc** | Advance or skip intro / boot sequences |

---

## Development Stages

### Stage 1 — Core Prototype & Night 1
- [x] Opening intro cutscene & Shift Title Card sequence
- [x] Eye-opening transition & retro BIOS bootup sequence
- [x] Core CRT typing system, quota tracking, and timer
- [x] Main Menu, Victory, and Game Over screens

### Stage 2 — Night 2 Systems & UI/UX Overhaul *(Current)*
- [x] Shift continuation flow (skipping intro cutscene on Night 2+ while keeping Shift Title Card)
- [x] Office Behind view with flashlight & retro inspection panels
- [x] Persistent Productivity Risk meter & Game Over visibility across Desk and Office Behind views
- [x] Night 2 `REBOOT` protocol instructions for corrupted text
- [x] CRT terminal wrapping, BIOS boot bounds, and corner HUD layout fixes

### Stage 3 — Upcoming
- [ ] Night 2 hallway/office-behind entity AI
- [ ] Story-driven inter-shift narrative cutscenes
- [ ] Additional night shifts, audio polish, and final balancing

---

## Built With
- **Engine:** Unity
- **Language:** C#
- **UI:** TextMeshPro (uGUI)

## How to Open
1. Clone or download this repository.
2. Open **Unity Hub** → **Add → Add project from disk** and select this folder.
3. Open `Assets/Scenes/MainMenu.unity` (or `GameScene.unity`) and press **Play**.
