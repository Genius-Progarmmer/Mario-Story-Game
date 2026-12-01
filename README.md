# Mario Story Game

**[Play the game online](https://genius-progarmmer.github.io/Mario-Story-Game/)**

Mario Story Game is a 50-level platform game made by **Mehrsam**. Play it in your web browser, or download the project to run the separate Python desktop version.

Your goal is to make it through five chapters, help Mario and his friends, collect powers, and defeat the bosses.

## Features

- **50 levels** across 5 chapters, with a boss at the end of each chapter
- **4 playable characters:** Mario, Luigi, Princess and Yoshi
- AI companions that follow you and help you through the levels
- Lucky Block powers: Fly, Crush and Super Jump
- Double jump, dash, punch and checkpoints
- Story scenes between chapters and an ending
- Keyboard controls on desktop and touch controls on phones and tablets
- Progress saving, so you can continue later

## Screenshots and Gameplay

### Web
### Normal Level
![normal level](gameplay\normal_level_web.gif)
### Boss Fight
![normal level](gameplay\boss_fight_web.gif)

### Python
### Normal Level
![normal level](gameplay\normal_level_python.gif)
### Boss Fight
![normal level](gameplay\boss_fight_python.gif)



## Play in Your Browser

No installation is needed. Just open:

**https://genius-progarmmer.github.io/Mario-Story-Game/**

The game works in modern desktop and mobile browsers. On a phone or tablet, turn your device to **landscape** to play. Your browser stores your progress on that device.

## Run the Python Version

The Python version is a separate desktop game. Follow these steps even if you have never used Python before.

### 1. Download the Project

1. Open the [project page on GitHub](https://github.com/Genius-Progarmmer/Mario-Story-Game).
2. Click the green **Code** button.
3. Choose **Download ZIP**.
4. When it finishes downloading, extract the ZIP file.
5. Open the extracted **Mario-Story-Game** folder.

### 2. Install Python

Python is the program that runs the desktop version of this game.

1. Go to [python.org/downloads](https://www.python.org/downloads/).
2. Download Python 3 for your operating system.
3. Open the downloaded installer and follow the installation steps.
4. On Windows, select **Add Python to PATH** before clicking **Install Now**.
5. After installation, open a terminal (or Command Prompt on Windows) and type `python --version` or `python3 --version`. If a version number appears, Python is installed.

### 3. Install the Game Library and Start the Game

Choose the instructions for your operating system.

#### Windows

1. Open the extracted **Mario-Story-Game** folder in File Explorer.
2. Click the folder's address bar, type `cmd`, and press Enter.
3. Run these commands one at a time:

```bat
py -3 -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python mario_game\main.py
```

If the `py` command is not found, try using `python` instead of `py -3` in the first command.

#### macOS

1. Open the extracted **Mario-Story-Game** folder.
2. Open Terminal. Type `cd ` (with a space after it), drag the project folder into Terminal, and press Enter.
3. Run these commands one at a time:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 mario_game/main.py
```

#### Linux

1. Open the extracted **Mario-Story-Game** folder.
2. Open a terminal in that folder.
3. Run these commands one at a time:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 mario_game/main.py
```

The first setup installs Pygame, the library used by the Python game. You only need to create the virtual environment and install the library once. Next time, open a terminal in the project folder, activate the environment, and run the final start command.

## Controls

### Keyboard

| Key | Action |
| --- | --- |
| `A` / `D` or `←` / `→` | Move |
| `Space`, `W` or `↑` | Jump; press again in the air to double jump |
| Double-tap a movement key | Dash |
| `Z` | Punch |
| `T` | Switch character |
| `Esc` | Pause |

The browser version also has touch controls for phones and tablets.

## How the Game Works

- Reach the flag at the end of each level.
- Jump on enemies or punch them to defeat them.
- Each level starts with 3 lives. Checkpoints help you continue after losing a life.
- Lucky Blocks give you a temporary power when you touch them.
- The five chapter bosses are at levels **10, 20, 30, 40 and 50**.
- Your progress is saved as you move through the game. Starting a New Game replaces your previous save.

## Tests

The project includes automated tests for both the Python and browser versions.

**Main test coverage:**
- Game rules, player movement, enemies, bosses and saving
- Level layout and whether the levels can be completed
- Automated playthroughs across all 50 levels
- Browser controls and mobile-sized browser testing
- Checks that make sure tests can detect selected bugs

These tests check many important parts of the game, but they cannot guarantee that every possible bug has been found.

### Run the Tests

From the main project folder, install the Python requirements first. You also need **Node.js** for the browser tests. For the real-browser phone test, install its extra dependencies:

```bash
cd tests
npm install
cd ..
```

Then run the full test suite:

```bash
bash tests/run_all.sh
```

To skip the longer full-playthrough tests:

```bash
bash tests/run_all.sh quick
```

### What Each Test Checks

| Test | What it checks |
| --- | --- |
| `scenarios.py` | Python gameplay situations, including movement, enemies, bosses and saving |
| `static_levels.py` | The layout and placement of objects across all 50 levels and checkpoints |
| `bot_levels.py` | Whether an automated player can cross the terrain in every level |
| `full_playthrough.py` | A continuous automated playthrough from the beginning to the ending |
| `web_tests.js` | Browser game logic and related features without opening a visible browser |
| `web_bot.js` | Automated browser-version playthroughs of the levels |
| `web_browser_test.js` | The game in a real Chromium browser with a phone-sized screen |
| `py_mutation_check.py` and `web_mutation_check.py` | Whether selected tests detect known, deliberately reintroduced bugs |

The full test runner also reports whether each test passed, failed or was not run. A test that was not run should not be counted as a pass.

## Project Structure

```text
index.html          Browser version of the game
mario_game/         Python desktop version
  main.py           Starts the Python game
  game.py           Main game logic and screens
  player.py         Player movement and actions
  enemies.py        Enemies and bosses
  companions.py     AI companions
  level.py          Level generation
  world_objects.py  Pipes, Lucky Blocks and checkpoints
  save_system.py    Saving and loading progress
  settings.py       Game settings
  sprites.py        Character drawings
  camera.py         Camera movement
  effects.py        Visual effects
  utils.py          Shared helper functions
  debug_mode.py     Developer debug mode
tests/              Automated tests for both versions
requirements.txt    Python library requirements
gameplay/           gifs and screenshots of the game
```

## Developer Debug Mode

The project has an optional password-protected debug mode for testing individual levels. It is disabled unless you create a local `.env` file using `.env.example`. Do not publish a browser `env.js` file: a password included in a public web page can be viewed by visitors.

## Credits

Made by **Mehrsam**.