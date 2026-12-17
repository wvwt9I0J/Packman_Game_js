# Pac-Man Game (HTML5 Canvas & JavaScript)

A classic browser-based **Pac-Man** arcade clone built from scratch using **Vanilla JavaScript** and **HTML5 Canvas** (`500x500`), complete with animated sprites, a 21x23 tile maze, four autonomous ghosts, lives tracking, and win/game-over states.

<p align="center">
  <img width="473" height="546" alt="Pac-Man Game Screenshot" src="https://github.com/user-attachments/assets/664b8797-e30a-47b6-b9c1-82e2835acbc3" />
</p>

## Features

- **30 FPS Canvas Game Loop:** Custom tile-based rendering for maze walls, pellets, animated Pac-Man sprite frames, and ghosts.
- **4 Autonomous Ghosts:** Ghost pathing and chase/wander movement implemented in `ghost.js` using sprite-sheet rendering (`assets/ghost.png`).
- **Dual Controls:** Play with either **Arrow Keys** or **`W` `A` `S` `D`**.
- **Score & Lives System:** Starts with 3 lives; collects pellets across the maze to reach the win state or loses a life upon ghost collision.
- **No Build Step Required:** Zero external libraries or bundlers.

## Project Structure

```text
Packman_Game_js/
├── index.html              # Canvas entry point and hidden sprite loaders
├── game.js                 # 21x23 maze map, 30 FPS game loop, HUD, input handling
├── packman.js              # Pacman class: movement, wall collision, pellet eating, sprite animation
├── ghost.js                # Ghost class: range detection, directional AI, collision checks
└── assets/
    ├── animations.gif      # Pac-Man sprite sheet
    ├── ghost.png           # Ghost sprite sheet
    └── sample.png          # Reference preview image
```

## Controls

| Action | Keys |
| :--- | :--- |
| Move Up | `Up Arrow` or `W` |
| Move Down | `Down Arrow` or `S` |
| Move Left | `Left Arrow` or `A` |
| Move Right | `Right Arrow` or `D` |

## Running Locally

```bash
git clone https://github.com/wvwt9I0J/Packman_Game_js.git
cd Packman_Game_js
```

Open `index.html` in your web browser and start playing immediately.
