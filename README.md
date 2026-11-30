# Mario Story Game

**▶ Play online:** https://genius-progarmmer.github.io/Mario-Story-Game/

A 50-level Mario-style platformer with a story, made by **Mehrsam**. It comes in two versions
that follow the same rules: a **browser version** (`main.html`, no install needed) and a
**Python version** built with [pygame](https://www.pygame.org/).

Run through the levels, stomp or punch the enemies, grab Lucky Block powers, team up with
Luigi, the Princess and Yoshi, and beat the boss at the end of every chapter.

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
# 1. (optional but recommended) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. install the library
pip install -r requirements.txt

# 3. start the game
python mario_game/main.py
```

Your progress is saved in a `saves/` folder, created in the folder you start the game from.
Start the game from the same folder each time so **Continue** can find your save.

## Controls

### Keyboard

| Key | What it does |
| --- | --- |
| `←` `→` or `A` `D` | Walk left / right |
| Double-tap `←` `→` (or `A` `D`) | **Dash** (short cooldown) |
| `Space`, `↑` or `W` | Jump. Press again in the air for a **double jump**. Hold for a higher jump |
| `Z` | **Punch** the enemy or boss in front of you |
| `T` | Switch to the next hero you have unlocked: Mario → Luigi → Princess → Yoshi → Mario … |
| `Esc` | Pause |

- **Menu:** `↑` `↓` (or `W` `S`) to choose, `Enter` or `Space` to select.
- **Paused:** `Esc` or `Enter` to continue, `Q` to save and go back to the menu.
- **Story scenes:** `Enter`, `Space` or `Esc` skips a cutscene.
- In the browser version every command runs **once per key press**: holding a key does not repeat it
  (no accidental double jump or dash). Walking and flying follow the held keys.

### Phone and tablet (browser version)

| Control | What it does |
| --- | --- |
| Joystick (bottom left) | Push left / right to walk. Push the same way twice quickly to dash |
| ▲ (bottom right) | Jump |
| 👊 | Punch |
| ⚡ | Dash |
| ⇄ | Switch hero |
| ⏸ | Pause (opens RESUME and SAVE & QUIT) |

## How to play

- Reach the flag at the end of each level. Every level is 4800 pixels wide.
- Jump on an enemy's head or punch it to defeat it. Touching it from the side costs a life.
- You get **3 lives on every level**. After a death you restart at the last checkpoint with a
  short moment of invincibility. When all lives are gone, it is GAME OVER.
- **Checkpoints** save your progress. A new level is saved too. **New Game** replaces the old save.

### Lucky Blocks and powers

A Lucky Block is an item, not a wall: walk or jump straight into it. The first touch gives you a
power for **3 seconds**, and the block **disappears**.

| Power | What it does |
| --- | --- |
| **Fly** | No gravity. Hold `↑` / `W` / `Space` to rise, `↓` / `S` to sink, let go to hover |
| **Crush** | Defeats every enemy that is close to you: less than 90 px away sideways **and** less than 60 px up or down |
| **Jump** | Much stronger jumps and double jumps |

### Heroes and chapters

| Chapter | Levels | Who is with you | Boss |
| --- | --- | --- | --- |
| 1 | 1 – 10 | Mario | Level 10 |
| 2 | 11 – 20 | + Luigi and the Princess | Level 20 |
| 3 | 21 – 30 | + Yoshi | Level 30 |
| 4 | 31 – 40 | the whole team | Level 40 |
| 5 | 41 – 50 | the whole team | Level 50, then the ending |

Your friends are AI followers. They walk after you, jump over gaps, walls and **pipes**, and jump
up to you when you are on a higher platform.

### Boss fights

- The boss fight happens in a **fight zone** at the very end of the level. The zone has no pipes,
  platforms, Lucky Blocks or other enemies. The boss never leaves it and cannot walk through anything.
- Stomp its head or punch it. Every hit takes 1 HP, and the goal stays locked until the boss is defeated.
- You have **10 hearts** in a boss fight (the `YOUR HEARTS` row). Every hit by the boss or its
  shells takes one heart and gives you a second of protection. Only the **last heart costs a life**.
  After losing a life you start again with all your hearts.
- A good stomp never costs you a heart.

### Saving

The game only says it saved when the save really worked (the file is read back and checked). If saving
fails you see a clear `SAVE FAILED` message, and **Save & quit** keeps you in the game. A damaged
save file simply makes **Continue** disappear.

## Project layout

```text
main.html            the browser version (one file: game, graphics and sound code)
mario_game/          the Python version
  main.py            entry point
  game.py            the Game class: states, input, game logic and all screens
  player.py          Mario: movement, jumping, dashing, punching, flying
  enemies.py         the Mushroom enemy and the Turtle boss
  companions.py      Luigi, Princess and Yoshi (the AI team)
  level.py           level generation
  world_objects.py   pipes, Lucky Blocks, checkpoints
  save_system.py     saving and loading progress
  settings.py        all game constants (Config) and colors
  sprites.py         character drawings
  camera.py          camera and screen shake
  effects.py         particles and visual effects
  utils.py           drawing helpers and the shared collision code
  debug_mode.py      developer debug mode (see below)
tests/               automatic tests for both versions
```

## Tests

The tests run without a window. Pass the path of the source folder or the HTML file:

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
