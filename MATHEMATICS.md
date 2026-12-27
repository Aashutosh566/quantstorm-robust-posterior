# Mathematics

The formulas behind `RobustPosterior.py`, what they assume, and which numbers were tuned.

**Author:** Aashutosh Kumar, Netaji Subhas University of Technology (NSUT)

1. [The hidden score](#1-the-hidden-score)
2. [Estimating the score](#2-estimating-the-score)
3. [Expected value of a contract](#3-expected-value-of-a-contract)
4. [The Maker's edge](#4-the-makers-edge)
5. [Bidding in the auction](#5-bidding-in-the-auction)
6. [Accepting or countering](#6-accepting-or-countering)
7. [Using TRANSFORM](#7-using-transform)
8. [What is exact and what is tuned](#8-what-is-exact-and-what-is-tuned)

## 1. The hidden score

```text
S = c1 + c2 + ... + c40,   each c = +1 or -1 with probability 1/2

E[S]   = 0
Var[S] = 40
sd(S)  = sqrt(40) = 6.32
```

In round `r` the bot has seen `4r` of its own coins. Without help from a power, that leaves `40 - 4r` coins it cannot see. The opponent has seen `4r` of theirs, and their quotes are the main clue to those.

## 2. Estimating the score

### From coins alone

Unseen coins average zero, so the best estimate is the sum of the coins in view:

```text
base = k_mine + foresight_sum
```

### Adding the opponent's quote

An honest Maker centres the opening quote on their own revealed sum, so the midpoint is a noisy measure of it. Combining two independent noisy measures of the same quantity normally means weighting each by the inverse of its variance. The noise in an opponent's quote is unknown, so the bot uses a bounded weight in its place:

```text
reliability = 0.78 - 0.045 * (width - final_cap),   kept between 0.50 and 0.78
mean        = base + reliability * residual_anchor
sd          = sqrt(unseen) * (1 - 0.18 * reliability)
```

A wider quote gets less weight, and the upper limit keeps the bot from fully trusting an opponent who may be bluffing.

### Avoiding double counting

In round 5, FORESIGHT shows 16 of the opponent's 20 revealed coins, so the quote and the leak share information. The bot removes the expected overlap:

```text
overlap         = min(anchor_round, r) / r
residual_anchor = quote_midpoint - overlap * foresight_sum
```

In rounds 1 to 4, FORESIGHT shows every coin the opponent has revealed. The quote then adds nothing, and the bot uses `base` alone.

## 3. Expected value of a contract

With `U` unseen coins, the number that land on `+1` is binomial:

```text
P(plus = k) = C(U, k) / 2^U
score(k)    = mean + 2k - U

EV(buy at p)  = sum over k of P(k) * (score(k) - p)
EV(sell at p) = sum over k of P(k) * (p - score(k))
```

With SUBSTITUTE, each outcome becomes `max(pnl, -2)` before averaging. That works like a put option on the position.

**Why use the sum.** Without SUBSTITUTE, the EV is simply `mean - p` for a buyer. The full distribution matters once losses are capped, because the value of the cap depends on the tails.

**Limit.** The sum is exact for this model, but the model is an approximation. The opponent's quote shifts the centre of the distribution without narrowing it.

## 4. The Maker's edge

The Maker's opening quote is scored against `S`. For opening width `w`:

```text
if the quote contains S:  Taker pays Maker  3.0 * (1 - p(w))
otherwise:                Maker pays Taker  3.0 * p(w)
always:                   Maker pays Taker  0.22 * (w - final_cap)
```

Here `p(w)` is the chance that an honestly centred quote contains `S`, assuming the Maker has seen only their own coins. If the true chance is `q(w)`, the expected payment to the Maker is:

```text
edge(w) = 3.0 * (q(w) - p(w)) - 0.22 * (w - final_cap)
```

**Without FORESIGHT**, the bot takes `q = p`. Only the width cost is left, so the narrowest quote is best.

**With FORESIGHT**, fewer coins are unseen and `q` is higher than `p`. The bot checks every allowed width. These are the best choices, calculated with the game's own `straddle_prob`:

| Round | Unseen, assumed | Unseen, actual | Best width | p | q | Edge (ticks) |
|---|---|---|---|---|---|---|
| 1 | 36 | 32 | 4 | 0.382 | 0.403 | 0.06 |
| 2 | 32 | 24 | 4 | 0.403 | 0.459 | 0.17 |
| 3 | 28 | 16 | 3 | 0.289 | 0.371 | 0.25 |
| 4 | 24 | 8 | 3 | 0.310 | 0.492 | 0.55 |
| 5 | 20 | 4 | 4 | 0.497 | 0.875 | 0.70 |

The edge grows each round because the leak removes a larger share of what is unknown. In round 5 it is worth paying for extra width: the minimum is 2, but 4 is best.

## 5. Bidding in the auction

The highest bidder wins and pays their own bid. Bidding full value therefore leaves no profit even when it wins, so the bot bids less than its estimate.

```text
fair_te = power_value / 0.08
shaded  = floor(0.60 * fair_te)
```

Unspent energy is worth 0.08 ticks per point at the end of the deal, so dividing by 0.08 turns ticks into energy.

The bot also estimates what the opponent will bid, by blending an even split of their remaining energy with the average they have paid so far:

```text
neutral         = te_theirs / max(2, rounds_left)
opponent_anchor = 0.55 * neutral + 0.45 * average_paid
contest         = floor(opponent_anchor) + 1

if contest <= 0.72 * fair_te:  bid = max(shaded, contest)
otherwise:                     bid = shaded
```

Before the opponent has won anything, `opponent_anchor` is just `neutral`. The final bid is limited to the energy available, after holding back 2 points in rounds 1 and 2, and to one point more than the opponent has left.

**Limit.** The 0.08 rate is what energy is worth if it is never spent. It ignores the chance to buy a better power later. The 2-point reserve is a simple guard against that, not a full opportunity cost.

## 6. Accepting or countering

Before the last turn, the bot accepts the better side if:

```text
EV > 0.12 + 0.04 * sd
```

The bar is higher when the score is less certain. This is a rule of thumb for a stopping problem, not a solution to it.

If the last turn is countered, the trade happens at the midpoint. The bot would then be the seller and pay a 2-tick fee, so it compares:

```text
buy   = EV(buy at ask)
sell  = EV(sell at bid)
force = EV(sell at midpoint + shift) - 2.0
```

`shift` is the net effect of TRICK_ROOM and STEALTH_ROCK. The bot takes the largest of the three.

## 7. Using TRANSFORM

TRANSFORM lets the winner swap hands with the opponent. `S` stays the same, but a hand further from zero tells its owner more. The bot swaps only if:

```text
|opponent_estimate| > |k_mine| + 1.25
```

The margin allows for error in the opponent estimate.

When bidding, TRANSFORM is worth most if the bot's own hand is between -1 and 1. Otherwise the bot gives it 18% of base value if the opponent's hand looks flat, to stop them from swapping, and nothing if it doesn't.

## 8. What is exact and what is tuned

| Part | Status |
|---|---|
| Binomial probabilities and the EV sum | Exact, given the estimated mean |
| Maker's edge and best width | Exact, for a quote centred on an honest estimate |
| Weight on the opponent's quote (0.50 to 0.78, 0.045, 0.18) | Tuned |
| Base value of each power | Tuned |
| Bid levels (0.60, 0.72) and the opponent blend (0.55, 0.45) | Tuned |
| Acceptance bar (0.12, 0.04) and TRANSFORM margin (1.25) | Tuned |

The exact parts remove pricing error. The tuned parts worked well in testing, but they are not proven to be optimal.
