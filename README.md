# Tiny Office 🏠

A cozy pixel-art virtual office for remote workers — because remote working can be incredibly lonely, and I miss the feeling of being in an office with my coworkers.

**[▶ Play it here](https://codingstephy.github.io/tiny-office/)**

![Tiny Office demo](tiny_office_demo.gif)

## The idea

Instead of setting a status from a menu, you move your avatar to meaningful places in the office — and **where you are tells the room what you're doing**:

- 🖥️ **Your desk** — focusing (press `H` for headphones / do-not-disturb)
- 📋 **Meeting room** — in a meeting, behind a sliding glass door (knock when it's locked!)
- ☕ **Coffee corner** — free to chat
- 🍜 **Lunch table** — eating lunch (everyone gets their own meal)
- 🛋️ **Sofa nook** — taking it easy, with private support preferences
- 🌿 **Garden path** — taking a walk
- 🔑 **Front door** — the brass key ends your day with a small ritual

The office runs on **your real clock** by default — five simulated coworkers arrive around 9, hold an 11:00 stand-up, eat lunch at noon, and lock up around 5. Or hit **⏩ demo day** to watch a full workday in ~5 minutes.

## Controls

`WASD` / arrow keys to move · click any floor tile to walk · `1`–`7` travel to a zone · `E` interact (wave, invite, knock, brass key) · `N` leave a note on a desk

## Tech

A single self-contained HTML file: canvas rendering, programmatic pixel art, BFS pathfinding, a schedule-driven coworker simulation, and zero dependencies. Built with Claude.
