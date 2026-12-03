<h1 align="center">Casino Simulations</h1>

<p align="center"><strong>Try a betting system on paper before you try it with money.</strong></p>

<p align="center">A set of Python Monte Carlo simulations that compare betting strategies (Martingale, Fibonacci, D'Alembert, Labouchere, Oscar's Grind) on a coin toss and a three-dice color game, and count how often losing streaks of 1 to 15 games occur.</p>

<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.9%2B-3776ab.svg?logo=python&logoColor=white" alt="Python 3.9 or newer"></a>
  <a href="https://python-poetry.org"><img src="https://img.shields.io/badge/Poetry-managed-60a5fa.svg?logo=poetry&logoColor=white" alt="Dependencies managed with Poetry"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/built%20with-NumPy%20%C2%B7%20pandas-013243.svg" alt="Built with NumPy and pandas"></a>
</p>

<p align="center">
  <a href="#strategies"><img src="https://img.shields.io/badge/strategies-8-6f42c1.svg" alt="8 betting strategies"></a>
  <a href="#games"><img src="https://img.shields.io/badge/games-coin%20toss%20%C2%B7%20three%20dice-6f42c1.svg" alt="Games: coin toss and three dice"></a>
</p>

<p align="center">
  <a href="#setup"><strong>Setup</strong></a> ·
  <a href="#features">Features</a> ·
  <a href="#contents">Contents</a> ·
  <a href="#run">Run</a> ·
  <a href="#faq">FAQ</a>
</p>

## Features

- **Strategy comparison.** Each strategy plays the same number of games from the same bankroll, over 10 or 100 runs. The script prints the final bankroll of every run and a `describe()` summary (mean, spread, min, max).
- **Losing-streak odds.** For streak lengths 1 to 15, a script counts how many games end a run of at least that many losses in a row, and divides by the number of games.
- **Two games.** A fair coin toss, and a three-dice color game: you pick a color, each die shows it with a chance of 1 in 6, and the payout grows with the number of matching dice.
- **Two-bet variants.** Bet both sides of the coin at once (half the bankroll on each side), or two colors at once in the dice game.
- **Easy to tune.** The bet, bankroll, number of games and number of runs are plain constants in each script.

## Games

| Game                        | Win chance per game                                                         | Scripts                                                                                |
| --------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Coin toss                   | 1 in 2                                                                      | `playground-toss-coin*.py`                                                             |
| Three-dice game, one color  | At least one of 3 dice shows your color: 1 − (5/6)³ ≈ 0.42                  | `playground.py`, `playground-multiple-strategy.py`                                     |
| Three-dice game, two colors | ≈ 0.70 with dice rolls (1 − (4/6)³); ≈ 0.82 from the normalized odds table | `playground-multiple-strategy-2-bets-2.py`, `playground-multiple-strategy-2-bets.py` |

## Strategies

| Strategy                 | Bet after a loss              | Bet after a win                 | Scripts                                                     |
| ------------------------ | ----------------------------- | ------------------------------- | ----------------------------------------------------------- |
| Flat betting             | Same                          | Same                            | All strategy scripts                                        |
| Martingale               | Double                        | Back to the base bet            | All strategy scripts                                        |
| Martingale with cut loss | Double, reset after 10 losses | Back to the base bet            | All strategy scripts                                        |
| Fibonacci                | Next Fibonacci step           | Back to the first step          | `playground-toss-coin.py`                                   |
| Oscar's Grind            | Back to the base bet          | Base bet × (wins in a row + 1)  | `playground-toss-coin.py`                                   |
| Labouchere               | Add first + last to the list  | Remove first and last           | `playground-toss-coin.py`                                   |
| Reverse Martingale       | Back to the base bet          | Double                          | `playground-multiple-strategy.py`                           |
| D'Alembert               | Add one base bet              | Remove one base bet             | `playground-multiple-strategy.py`                           |

## Contents

| File                                       | Purpose                                                                      |
| ------------------------------------------ | ---------------------------------------------------------------------------- |
| `playground.py`                            | Losing-streak odds for the three-dice game (1,000 games, 10 runs).           |
| `playground-toss-coin.py`                  | Compares 6 coin-toss strategies (1,000 games, 10 runs).                      |
| `playground-toss-coin-2-bets.py`           | Coin-toss strategies that bet heads and tails at once.                       |
| `playground-toss-coin-probability.py`      | Losing-streak odds for a coin toss (1,440 games, 100 runs).                  |
| `playground-multiple-strategy.py`          | Compares 5 strategies on the three-dice game (20 games, 10 runs).            |
| `playground-multiple-strategy-2-bets.py`   | Three-dice strategies that bet two colors, from a table of outcome odds.     |
| `playground-multiple-strategy-2-bets-2.py` | Three-dice strategies that bet two colors, with simulated dice rolls.        |
| `playground-tracker.py`                    | Small PyQt5 window with a button that saves a full-screen screenshot as PNG. |
| `consecutive_losses_simulations.csv`       | Example streak counts for lengths 1 to 15. No current script writes it, and its numbers come from other settings. |

## Setup

This project uses Poetry and Python 3.9 or newer.

```bash
poetry install
```

`playground-tracker.py` needs PyQt5 to find its Qt plugins. With a pyenv Python 3.9 on Linux (Wayland), set the paths in your shell first:

```bash
source setup_env.sh
```

For a virtual display on a headless Ubuntu machine, `setup_xvfb.sh` installs Xvfb with `apt`, runs it as a systemd service on display `:99` (needs `sudo`), and adds `export DISPLAY=:99` to `~/.zshrc`:

```bash
./setup_xvfb.sh
```

## Run

Run scripts directly from the repository root:

```bash
poetry run python playground.py
poetry run python playground-toss-coin.py
poetry run python playground-multiple-strategy.py
```

Most scripts print pandas tables or summaries to stdout.

## FAQ

### Does the Martingale strategy beat the house?

No. In `playground-toss-coin.py`, most Martingale runs end with a profit, but one long losing streak wipes out a run. The scripts let a bet grow past the money that is left, so a run can end below zero. Run the script a few times and compare the `min` row with the `mean` row.

### How likely is a losing streak of 10 in a row?

Run `playground-toss-coin-probability.py` for a coin toss or `playground.py` for the three-dice game. One table counts, per run, the games that end a run of at least N losses. A later table divides those counts by the number of games: the second table in `playground.py`, the third in `playground-toss-coin-probability.py`. Read column `10` of that table.

### How do I change the bet size, bankroll or number of games?

Edit the constants in the script. Strategy scripts set `initial_bet`, `initial_capital`, `num_games` and `num_simulations` above the main loop. Streak scripts set `NUM_SIMULATIONS`, `TOTAL_GAMES` and `LOSS_PROBABILITY` at the top.

## Development Notes

- Simulation parameters are defined near the top or bottom of each script.
- Dependencies are managed in `pyproject.toml` and pinned in `poetry.lock`.
- No automated test suite is configured yet; validate changes by running the affected script.
- These scripts are for study. They do not place real bets.

## License

MIT. See [LICENSE](LICENSE).
