# QuantStorm RobustPosterior

My trading bot for **Divided Oracle**, the QuantStorm 2026 competition. I built it in 36 hours. It finished at **global rank 137** and beat all 10 benchmark bots.

| Result | Value |
|---|---|
| Final rank | 137 |
| Best score | +77 |
| Benchmark bots beaten | 10 of 10 |
| Time | 36 hours (24 + 12 extension) |

## The game

Two bots trade contracts on a hidden score `S`, the sum of 40 coins worth `+1` or `-1`. Each bot holds 20 coins and sees four more of its own each round, for five rounds. Every round, both bots bid Tactical Energy (TE) in a blind auction for one special power, then negotiate one contract on `S`. The game is zero-sum.

## How the bot works

- **Estimate:** combines its own coins with the opponent's opening quote, trusting wide quotes less.
- **Price:** adds up profit or loss over every possible total of the unseen coins, with no normal approximation.
- **Quote:** when it holds FORESIGHT, picks the width that gains most from knowing more than the game assumes.
- **Bid:** starts at 60% of a power's estimated value and adjusts to what the opponent has been paying.
- **Negotiate:** accepts only when expected profit clears a bar that rises with uncertainty.

[STRATEGY.md](STRATEGY.md) explains each decision. [MATHEMATICS.md](MATHEMATICS.md) has the formulas and their limits.

## Results against the baselines

Average profit in ticks per 20-deal match, measured over 4,000 mirrored deals against each baseline (seed 7):

| Opponent | Average profit | Standard error |
|---|---|---|
| `naive_ev.py` | +117.2 | 3.3 |
| `rational.py` | +91.7 | 2.2 |
| `adaptive_bidder.py` | +72.3 | 3.4 |

These are local runs, separate from the tournament score. A single 20-deal match varies a lot, so use many deals when comparing bots.

## Run it

You need Python 3. There is nothing to install.

```bash
# Play one match against a baseline
python backtester.py --bot1 RobustPosterior.py --bot2 rational.py

# Repeat a row of the table above
python backtester.py --bot1 RobustPosterior.py --bot2 rational.py --quiet --n_deals 2000 --seed 7

# Play under tournament conditions
python backtester.py --bot1 RobustPosterior.py --bot2 rational.py --isolate

# Check that the file would be accepted
python backtester.py --validate RobustPosterior.py
```

## Files

| File | What it is |
|---|---|
| `RobustPosterior.py` | My bot |
| `STRATEGY.md` | How the bot makes each decision |
| `MATHEMATICS.md` | The formulas behind it |
| `RULEBOOK.md` | Official rules |
| `naive_ev.py`, `rational.py`, `adaptive_bidder.py` | Baseline bots from the organisers |
| `starter_bot.py` | Starter template from the organisers |
| `backtester.py`, `engine.py` and the other Python files | The organisers' game engine and tools |

## Try to beat it

Write a bot from `starter_bot.py` and run it against mine:

```bash
python backtester.py --bot1 your_bot.py --bot2 RobustPosterior.py --quiet --n_deals 2000
```

If you win, open an issue. I'd like to see how you did it.
