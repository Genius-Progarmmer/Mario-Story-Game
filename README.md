# Mario Story Game

**[Play the game online](https://genius-progarmmer.github.io/Mario-Story-Game/)**

Mario Story Game is a 50-level platform game made by **Mehrsam**. Play it in your web browser, or download the project to run the separate Python desktop version.

Your goal is to make it through five chapters, help Mario and his friends, collect powers, and defeat the bosses.

## Features

- **50 levels in 5 chapters**, with a boss at the end of levels 10, 20, 30, 40 and 50
- **4 playable heroes**: Mario, Luigi, Princess and Yoshi. Switch between them any time
- **AI team**: your friends follow you, jump over pipes and gaps, and climb up to you
- **3 timed powers** from Lucky Blocks: fly, crush and super jump
- Double jump, dash and punch
- Checkpoints and automatic saving, with a **Continue** button
- Story cutscenes between chapters and a final ending
- **Phone and tablet controls** built into the browser version
- Fully tested: both versions are played start to finish by test bots

## Play it

### In your browser (easiest)

Open **https://genius-progarmmer.github.io/Mario-Story-Game/**, or open `main.html` from this
repository in any modern browser. Your progress is saved in the browser (`localStorage`).

On a phone, play in **landscape** (in portrait the game pauses and asks you to rotate).
The ⛶ button goes full screen. On an iPhone, use *Share > Add to Home Screen* and open the
game from that icon.

### With Python

You need Python 3 (tested with Python 3.12 and pygame 2.6.1).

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
python tests/scenarios.py        mario_game   # jump, dash, pipes, enemies, saves, bosses, team AI ...
python tests/static_levels.py    mario_game   # all 50 levels: nothing inside walls or floating
python tests/bot_levels.py       mario_game   # a bot can walk every level to the goal
python tests/full_playthrough.py mario_game   # a bot plays all 50 levels, then one continuous game to the ending
node   tests/web_tests.js        main.html    # browser version: logic, saves, boss, controls (needs Node.js)
node   tests/web_bot.js          main.html    # browser version: a bot plays all 50 levels, then one continuous game
node   tests/web_browser_test.js main.html    # real Chromium with a phone emulated (run `cd tests && npm install` first)
bash   tests/run_all.sh                       # everything, plus the "put the bug back" checks
```

Every test exits with code `0` when all checks pass and non-zero when something fails, so they work in
scripts and CI.

The two `*_mutation_check.py` scripts put each fixed bug back into a copy of the game and check that the
tests notice. A bug only counts as **caught** when the test really ran to its end and a check really
failed. A test that crashed or never ran is reported as **NOT RUN** and makes the check fail.

## Developer debug mode

A password-protected mode to jump to **any level 1–50** and hunt for bugs. It only exists where a
private `.env` file sets a password. Nothing is saved while it is on, so real progress is never touched.

1. Copy `.env.example` to `.env` and set `DEBUG_PASSWORD=your_password` (`.env` is git-ignored).
2. Python: nothing else to do. Browser: run `python make_env_js.py` to create the git-ignored `env.js`.
3. Press the **DEBUG** button in the main menu, enter the password, and pick a level.
4. In a level, press `L` (or `Q` in the pause menu) to go back to the level picker.

> The online version has no `.env` and no `env.js`, so it has no DEBUG button. In the browser version a
> password can always be read by whoever can open the page, so **never upload `env.js` to a public site.**

## Credits

Made by **Mehrsam**.