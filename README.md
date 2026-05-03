# Snake Game

A classic Snake game built with Java Swing. Control the snake, eat food to grow, and avoid hitting the walls or yourself.

![Snake Game Screenshot](screenshots/gameplay.jpg)

---

## Features

- 15×15 grid with a checkered green board
- Animated snake head with directional eyes
- Randomly spawning food
- Score tracking (score = snake length)
- Game-over detection on wall or self-collision
- Final score printed to the terminal on game over

## Requirements

- Java 8 or higher
- No external dependencies — uses the standard Java Swing library

## How to Run

### Option 1 — Run the pre-built JAR

```bash
java -jar out/artifacts/SnakeGame_jar/SnakeGame.jar
```

### Option 2 — Compile and run from source

```bash
javac src/*.java -d out/production/SnakeGame
java -cp out/production/SnakeGame Main
```

### Option 3 — IntelliJ IDEA

Open the project folder in IntelliJ IDEA and click **Run**.

## Controls

| Key | Action |
|-----|--------|
| ↑ Arrow | Move up |
| ↓ Arrow | Move down |
| ← Arrow | Move left |
| → Arrow | Move right |

> You cannot reverse direction into yourself (180° turns are blocked).

## Project Structure

```
SnakeGame/
├── src/
│   ├── Main.java        # Entry point — creates the JFrame window
│   ├── GamePanel.java   # Game loop, rendering, and input handling
│   ├── Snake.java       # Snake model (position, movement, collision)
│   └── Food.java        # Food model (random placement, rendering)
└── out/
    └── artifacts/
        └── SnakeGame_jar/
            └── SnakeGame.jar
```

## Game Over & Score

When the game ends, the final score is displayed in the terminal:

![Terminal Score Screenshot](screenshots/score.jpg)
