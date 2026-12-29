# EX1iOS – Card War Game

An interactive landscape iOS card game built with **Swift** and **UIKit (Storyboard)**. The app personalizes each match using the player's saved name and real-time location, runs an automated 10-round card battle against the computer (`PC`), and displays the final results on a dedicated end screen.

## Demo Video

[Watch Gameplay Demo Video (Google Drive)](https://drive.google.com/file/d/12L3TJVeCwyaG353VFNv4NLTL59mPmklW/view?usp=drive_link)

## Features

- **Persistent Player Profile:** Saves the player's name locally using `UserDefaults` so it is remembered across launches.
- **Location-Based Side Assignment:** Uses `CoreLocation` (via a protocol-based `LocationHelper`) to determine whether the player starts on the **West** (left) or **East** (right) side of the board.
- **Automated 10-Round Gameplay:** Deals and flips custom playing cards (`2` through `Ace`) with smooth flip animations and a live countdown timer.
- **Lifecycle-Safe Timer:** Managed through a protocol-based `TimerHelper` that automatically stops when leaving the game screen or moving the app to the background.
- **Responsive Landscape UI:** Built with Auto Layout in Storyboard, featuring uniform card sizing and automatic image margin trimming.
- **Clean Navigation Flow:** Passes game state between screens using Storyboard segues (`goToGame`, `goToEnd`) and returns cleanly to the start menu via `dismiss`.

## Game Rules

1. Enter your name and allow location access on the start screen to be assigned to the West or East side.
2. Press **START** to begin a 10-round match against **PC**.
3. In each round, both sides flip a card (`2`–`10`, `J`, `Q`, `K`, `A`):
   - The higher card wins **2 points**.
   - A tie awards **0 points** to both sides.
4. After 10 rounds, the player with the higher score wins. If the final score is tied, the house (**PC**) wins.

## App Flow

1. **Start Screen (`ViewController`)** – Name input, `UserDefaults` persistence, East/West location indicator, and `START` button (`goToGame` segue).
2. **Game Screen (`GameViewController`)** – Live scores, player/PC labels, countdown timer, animated card flips, and automatic transition upon game completion (`goToEnd` segue).
3. **End Screen (`EndViewController`)** – Displays the winner and final score, with a **Back To Menu** button that dismisses back to the root screen.

## Project Structure

```text
EX1iOS/
├── ViewController.swift       # Start screen (name input, UserDefaults, location display)
├── GameViewController.swift   # 10-round card game logic, animations, and scoring
├── EndViewController.swift    # Winner & score summary screen with dismiss navigation
├── LocationHelper.swift       # Protocol & extension for CoreLocation East/West detection
├── TimerHelper.swift          # Protocol & extension for round timer management
├── Main.storyboard            # Landscape UI layouts, Auto Layout constraints, and segues
└── Assets.xcassets            # Playing card graphics (2–Ace, card back) and East/West icons
