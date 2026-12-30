# Iron Protocol

Workout app with two routines. Pick one at the top of the home screen.

## Dumbbell

Six exercises, always in this order:

1. Lateral Lunge to Overhead Press: 3 × 8 / side
2. Romanian Deadlift: 3 × 8-10
3. Side Lunge Gorilla Row: 3 × 8 / side
4. Incline Dumbbell Press: 3 × 8-10
5. Dumbbell Pullover: 3 × 10-12
6. Kneeling Dumbbell Core Halo: 3 × 10 / each side

Rest 2 min between sets.

## No equipment (30-day home circuit)

Three rounds, moves back to back, 1 min rest between rounds:

| Move | Level 1 (Mon/Wed/Fri) | Level 2 (Mon/Wed/Fri/Sat) |
|---|---|---|
| Bodyweight Squat | 10 | 12 |
| Push-Up | 8 | 10 |
| Glute Bridge | 12 | 14 |
| Forearm Plank | 20 s | 30 s |

## Download

**[Download iron-protocol.apk](https://github.com/rentschlerm/iron_protocol/releases/latest/download/iron-protocol.apk)**

Every push to `main` rebuilds the APK with GitHub Actions and replaces the file at that link. New builds install over old ones and keep your history.

## Features

- Animated HUD demo of every exercise, with form cues
- Set logger: weight and reps per set, undo, skip
- 2:00 rest timer with countdown beeps and vibration
- Shows last session's numbers and tells you when to add weight
- Food tab: bulk and cut meals for a full day, plus a whole-food list by nutrient
- Workout history with time, sets and volume; kg or lb

## Project layout

- `app/src/main/assets/index.html`: the whole app (HTML/JS, animated SVG figures)
- `app/src/main/java/.../MainActivity.java`: full-screen WebView host with vibration and back-button support
- `app/ironprotocol.keystore`: signs the APK so updates install cleanly (fine for sideloading; use a private key for the Play Store)
