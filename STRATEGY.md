# Strategy

How `RobustPosterior.py` makes each decision. The formulas are in [MATHEMATICS.md](MATHEMATICS.md), and the full rules are in [RULEBOOK.md](RULEBOOK.md).

**Author:** Aashutosh Kumar, Netaji Subhas University of Technology (NSUT)

**Result:** global rank 137, best score +77, beat all 10 benchmark bots

## 1. Estimate the score

The bot starts from the coins it can see: its own, plus any the FORESIGHT power reveals. The middle of the opponent's opening quote hints at the coins they hold, so the bot adds part of that hint.

```python
mean = k_mine + foresight_sum + reliability * residual_anchor
sd   = sqrt(unseen) * (1 - 0.18 * reliability)
```

- **Wide quotes count for less.** `reliability` starts at 0.78 and falls as the quote gets wider.
- **Only opening quotes count.** Later quotes partly reflect the bot's own moves, so using them would count its own actions as evidence.
- **Nothing is counted twice.** When FORESIGHT has already shown some of the opponent's coins, their expected share is taken out of the hint. In rounds 1 to 4 FORESIGHT shows all of the opponent's revealed coins, so the quote is ignored completely.

## 2. Price a contract

The bot adds up profit or loss over every possible total of the unseen coins, weighted by its binomial probability.

```python
EV = sum(comb(unseen, plus) * pnl(plus) for plus in range(unseen + 1)) / 2**unseen
```

If the bot holds SUBSTITUTE, each loss is capped at 2 ticks before averaging.

## 3. Choose the opening quote

The bot centres its quote on its estimate of `S`. Without FORESIGHT it uses the narrowest allowed width, because extra width costs money.

With FORESIGHT it knows more than the game assumes when setting the Maker's reward, so its quote contains `S` more often than it is charged for. It checks every allowed width and picks the one with the largest edge after the cost of quoting wider.

## 4. Bid for powers

Each power has a base value for each round, adjusted to the current position:

| Power | Adjustment |
|---|---|
| FORESIGHT | Worth more as Maker, by the quoting edge above |
| TRICK_ROOM, STEALTH_ROCK | Worth more when trades have often been forced |
| SUBSTITUTE | Worth more when the score is less certain |
| TRANSFORM | Worth most when the bot's own hand is close to zero |

The bot turns that value into energy at a fixed rate, the 0.08 ticks each unspent point is worth, and bids 60% of it. It bids more only to beat what the opponent tends to pay, and only up to 72% of the value. It holds back 2 points in rounds 1 and 2, and never bids more than one point above the opponent's remaining energy.

## 5. Negotiate

Before the last turn, the bot accepts if the expected profit is above `0.12 + 0.04 * sd`. Otherwise it counters around its estimate.

On the last turn it compares three choices and takes the best: buy, sell, or force a trade at the midpoint and pay the 2-tick fee.

## 6. Use TRANSFORM

If the bot wins TRANSFORM, it swaps hands only when the opponent's hand looks clearly stronger:

```python
abs(opponent_estimate) > abs(k_mine) + 1.25
```

## What I would test next

- **Price energy by scarcity.** The fixed rate ignores how many rounds are left. A rate that rises when future powers are likely to be worth buying could spend the budget better. I worked through this idea, but it is not in the submitted bot.
- **Narrow the pricing distribution.** The opponent's quote moves the centre of the bot's estimate, but contracts are still priced with the full spread of the unseen coins.
