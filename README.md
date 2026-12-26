# Flappy Bird

A 2D game inspired by Flappy Bird, made with Unity and C#. Fly through the gaps between the pipes and score a point for each one you pass.

## How to play

Press **Space** to flap. Hitting a pipe ends the game.

## How it works

- **`birdscript`** controls the flap with 2D physics and detects collisions.
- **`PipeSpawnerScript`** creates pipes at regular intervals and random heights.
- **`PipeMoveScript`** moves the pipes and removes them once they leave the screen.
- **`PipeMiddleScript`** detects when the bird passes through a gap.
- **`LogicScript`** handles the score, game over screen and restart.

## Run it

1. Clone the repository.
2. Open the folder in Unity Hub with Unity **2022.3.55f1**.
3. Open `Assets/Scenes/SampleScene.unity` and press Play.
