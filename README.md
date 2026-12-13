**English** | [Bahasa Indonesia](README.id.md)

# Cocok Rumus

Cocok Rumus ("Match the Formula") is a desktop memory card game written in Java with Swing. The player flips two cards at a time and tries to pair a card showing the name of a math concept with the card showing its formula, for example "Pythagorean theorem" with a squared plus b squared equals c squared. The pairs come from a built-in list of 20 formulas that is also shown in the in-game Dictionary menu.

The game is meant for students who want to memorize common geometry, algebra, and combinatorics formulas in a more enjoyable way than reading a list. It was built by a team of three as an exercise in building GUI applications with object-oriented Java.

## Screenshots

### Main menu
![Menu](screenshots/menu.png)

### Easy mode
![Game Easy](screenshots/game-easy.png)

### Hard mode
![Game Hard](screenshots/game-hard.png)

### Dictionary
![Kamus](screenshots/kamus.png)

## Features

- Card matching: each round shuffles the 20 name and formula pairs, and the player flips two cards at a time. A matching pair stays revealed.
- Two difficulty levels: Easy with 16 cards and Hard with 36 cards.
- A timer for the duration of a round, with a play and pause button, and a counter of attempts.
- A score at the end of a round, calculated from the number of cards for the level, the time taken, and the number of attempts (fewer attempts and less time give a higher score).
- A high score table that keeps the top 10 scores, saved to `high_scores.txt` in the user's home folder.
- Dialogs for winning, quitting, and returning to the main menu.
- Extra screens: Dictionary (the 20 formulas), Game Rules, and About Us (the team members).

## Tech stack

- Java (compiles with a current JDK; the original README states Java 8 or newer)
- Java Swing for the GUI
- Object-oriented design, with a separate class for the game engine, cards, timer, and each dialog

## How it works

- `GameEngine` creates the pairs by shuffling the numbers 1 to 20 and mapping card `Nama(i)` to card `Rumus(i)`. A background thread watches the active cards. When two cards are clicked it opens both, waits half a second, then keeps them open if they are a pair or flips them back if not.
- `CardsPanel` and `Card` draw the cards and handle clicks, using the images in `src/images`.
- `PapanPermainan` is the game board with the side panel (timer, attempts, high scores). `Timer` counts the elapsed time.
- `CocokRumus` is the entry point. It opens the main menu through `menu.UkuranFrame`.

## Project structure

```
CocokRumus.jar         prebuilt executable JAR
screenshots/           images used in this README
src/
  CocokRumus.java      entry point
  game/                game engine, cards, board, timer, dialogs, levels
  menu/                main menu and frame
  aboutus/             About Us panel
  rules/               Game Rules panel
  kamus/               Dictionary of formulas
  images/              card faces, backgrounds, and icons
```

## Getting started

### Prerequisites

A Java Runtime Environment (to run the JAR) or a JDK (to compile from source).

### Run the JAR

```bash
java -jar CocokRumus.jar
```

### Compile from source

The code loads its images from the class path, so `src` has to be on the class path next to the compiled classes.

```bash
javac -encoding UTF-8 -d bin $(find src -name "*.java")
java -cp bin:src CocokRumus
```

On Windows, use `;` instead of `:` in the class path (`-cp bin;src`).

## Team

Built by:

- [@dimxdev](https://github.com/dimxdev)
- [@Alfe1n](https://github.com/Alfe1n)
- [@Jrew14](https://github.com/Jrew14)

## Context

A team project made while learning to build GUI-based Java applications.

## License

Made for educational purposes. Resale without permission is not allowed.
