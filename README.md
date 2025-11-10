# Flappy-Bird-automation
 A PyGame implementation of the Flappy Bird game combined with NEAT (NeuroEvolution of Augmenting Topologies) to evolve neural networks that learn to play the game automatically.

 This repository contains two main entry points:
 - `components.py` — the NEAT-enabled training/runner that evolves neural networks to control the bird.
 - `main.py` — a small, manual/demo PyGame loop (may need slight edits to run as a player-controlled demo).

 ## Features

 - Full Flappy Bird mechanics (gravity, pipes, scrolling base, collision detection).
 - Uses the `neat-python` library to evolve controllers that operate the bird automatically.
 - Simple codebase and asset folder (`imgs/`) for sprites used by the game.

 ## Requirements

 - Python 3.8 or newer
 - pip
 - Libraries: `pygame`, `neat-python`

 ## Quick setup (macOS / zsh)

 1. Create and activate a virtual environment (recommended):

 ```bash
 cd /path/to/Flappy-Bird-automation
 python3 -m venv venv
 source venv/bin/activate
 pip install --upgrade pip
 ```

 2. Install dependencies:

 ```bash
 pip install pygame neat-python
 ```

 Optional: pin dependencies by creating a `requirements.txt`:

 ```text
 pygame
 neat-python
 ```

 ## How to run

 - Train / Run the NEAT evolution (this will run the evolutionary loop defined in `components.py` and use `config-feedforward.txt`):

 ```bash
 python3 components.py
 ```

 This script loads `config-feedforward.txt` from the repository root and starts a NEAT population that runs the `main` function in `components.py`.

 - Manual/demo run:

 ```bash
 python3 main.py
 ```

 Note: `main.py` is a brief demo loop — it imports `Background` from `components` but the `components.py` file in this repo presently defines `Bird`, `Pipe`, `Base`, and the NEAT runner. If `main.py` errors, run the NEAT trainer or adapt `main.py` to use the classes in `components.py`.

 ## File structure

 - `components.py` — Game entities (Bird, Pipe, Base), drawing utilities and NEAT runner.
 - `main.py` — Simple demo/game loop (manual play) — may need small edits.
 - `config-feedforward.txt` — NEAT configuration used by `components.py`.
 - `imgs/` — sprite assets used by the game (bird frames, pipe, background, base).

 ## Troubleshooting

 - "pygame.error: Couldn't open" → ensure you run the scripts from the repository root so the `imgs/` directory is found.
 - "Permission denied (publickey)" or push errors → unrelated to running the game, but if you push to GitHub see instructions for configuring SSH/PAT.
 - If NEAT produces poor results, try increasing the population or generations in `components.py` (`p.run(main, 50)` runs for 50 generations by default).

 ## Contributing

 Feel free to open issues or PRs. Suggested improvements:
 - Add a proper playable `main_player.py` that allows keyboard control.
 - Add CLI flags to `components.py` to toggle between training and watching the best genome.
 - Add a `requirements.txt` and a small test harness for the core game logic.

 ## License

 This repository is provided as-is. Add a license file (e.g., `LICENSE` with MIT) if you want to open-source under an explicit license.

 ---

 If you want, I can also:
 - create a `requirements.txt` for you,
 - fix `main.py` so it runs as a playable demo, or
 - commit and push this README to your GitHub repo for you (tell me whether you use SSH or HTTPS/PAT for pushing).
