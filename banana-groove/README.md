# Banana Groove

A rhythm runner starring Dizzy, the trumpet-playing gorilla. Dizzy runs through the banana plantation by himself. You keep him in time with the band.

Play it at **https://brassmonkeyman.github.io/games/banana-groove/**.

## How to play

- Notes slide in from the right. When one reaches the glowing line, press the matching action.
- **Jump** (Space, Up, W, F or Z, or tap the left half of the screen): rocks and floating bananas, shown with blue rings.
- **Blast** (J, K, Down, S or X, or tap the right half): crates, barrels and scarecrows, shown with orange rings.
- Perfect hits (within 75 ms) score more than good hits (within 150 ms). Combos raise your multiplier up to x4.
- A missed note, or a tap with no note nearby, pushes the **farmer** meter up and turns the music sour. Perfect hits push him back. If it fills, he wakes up and you start the stage again.
- Golden pints are worth bonus points and calm the farmer right down.
- Pressing Start (or Next stage, Retry) switches to full screen landscape, with Jump and Blast as big buttons in the bottom corners. Press Exit to turn that off. Pause with P or Escape. Use the Timing buttons to shift the judging window by up to 200 ms if your audio is delayed.

## Stages

| # | Name | BPM | Bars |
| --- | --- | --- | --- |
| 1 | Plantation Dawn | 96 | 16 |
| 2 | Jungle Jive | 108 | 20 |
| 3 | Banana Boat Blues | 118 | 24 |
| 4 | Farmer's Fury | 128 | 28 |

Each stage is generated fresh every time: a random chord progression and a random note pattern. Stars (1 to 3) are based on accuracy and unlock the next stage. Progress is stored in your browser (`localStorage` key `bananaGroove`).

## Technical notes

One self-contained `index.html`, no build step. Canvas 2D graphics, and all music and sound effects are synthesised with the Web Audio API, scheduled ahead of time against the audio clock so the notes stay in sync with the beat. If audio cannot start, the game falls back to a silent timer.
