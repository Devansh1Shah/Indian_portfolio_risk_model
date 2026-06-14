# 📘 A Friendly Explainer — How This Portfolio Risk Model Works

*Read this top-to-bottom and you'll understand the whole project, even if you've never touched finance.*
*Assumes you're comfortable with averages, percentages and a normal "bell curve" — nothing deeper.*

---

## 0. The one-sentence goal

> **"If I put ₹1 crore into 15 big Indian stocks, how much could I realistically lose tomorrow on a bad day — and how bad is a *really* bad day?"**

That's it. Everything below is just doing this question *properly*, with real data and honest maths.

---

## 1. The setup (the portfolio)

We hold **₹1,00,00,000 (1 crore)** spread across **15 large Indian companies** — Reliance, TCS, Infosys, HDFC Bank, ICICI, SBI, HUL, ITC, L&T, Airtel, Maruti, M&M, Sun Pharma, Tata Steel, Asian Paints. They span energy, IT, banking, FMCG, auto, pharma and metals so we're **diversified** (not betting everything on one sector).

The money is split **by market-cap weighting** — bigger companies get a bigger share, the same way an index like the Nifty is built. (Reliance gets more rupees than Tata Steel because it's a much bigger company.)

---

## 2. The atom of everything: **returns**

A **return** is just the % change in price from one day to the next.

```
return today = (price today − price yesterday) / price yesterday
```

If a stock goes ₹100 → ₹102, that's a **+2% return**. ₹100 → ₹98 is **−2%**.

We don't care about raw prices — we care about *returns*, because risk is about how much the value **moves**, not what number it sits at. We compute a daily return for the whole portfolio (the weighted blend of all 15 stocks) for **every trading day from 2018 to today** — about **2,000 days** of history.

**Why start in 2018?** So the history includes the **COVID-2020 crash** — the worst day in our data was **−12.5%**. A risk model that has never "seen" a crash is useless.

---

## 3. What is "risk", mathematically?

Risk = **how spread out the returns are.** Two key words:

- **Volatility (σ, "sigma")** = the **standard deviation** of returns. Small σ → returns cluster tightly near zero (calm). Large σ → returns swing wildly (risky). Our portfolio's long-run daily σ is about **1.09%**.
- **The distribution** = the *shape* of the histogram of all those daily returns. Most days are small moves near 0%; rare days are big moves far out in the "tails."

Risk lives in the **left tail** — the bad days. So the whole game is: **model the left tail well.**

---

## 4. The star of the show: **VaR (Value at Risk)**

> **VaR answers: "On a normal bad day, what's the most I'd expect to lose?"**

Formally, **95% 1-day VaR** is the loss that is only exceeded **5% of the time** in one day.

Plain English: *"On 95 days out of 100, I won't lose more than this amount. On the worst ~5 days, I might."*

It's just a **percentile** (a cut-off point) of the loss distribution.

**Our actual number:**
> **1-day 95% VaR ≈ ₹1,50,000** (Historical method)

Meaning: on a typical bad day, losing more than ~₹1.5 lakh on the ₹1cr portfolio happens only about 1 day in 20.

**The two dials you can turn:**
- **Confidence level** — 95% (a bad day, 1-in-20) or **99%** (a *very* bad day, 1-in-100). Higher confidence = bigger number, because you're asking about rarer, worse days.
- **Horizon** — over **1 day** or **1 week** (5 trading days). Longer horizon = bigger number (more time for things to go wrong). Risk roughly scales with **√time** (the "square-root-of-time" rule).

---

## 5. VaR's smarter sibling: **CVaR (Conditional VaR, a.k.a. Expected Shortfall)**

VaR has a blind spot: it tells you the *threshold* of a bad day, but **not how bad things get once you cross it.** A loss of "at least ₹1.5 lakh" could secretly mean ₹1.5 lakh… or ₹15 lakh.

> **CVaR answers: "Given that I'm having one of those bad days, what's my *average* loss?"**

It's the **average of all the losses that are worse than the VaR cut-off.** CVaR is **always ≥ VaR**, and it's the number professionals trust more because it actually looks *into* the tail.

**Our actual number:**
> **1-day 95% CVaR ≈ ₹2,44,000** — i.e. *when* a bad day hits, you lose ~₹2.4 lakh on average, not just ₹1.5 lakh.

| Measure | Question it answers | Our 1-day 95% number |
|---|---|---|
| **VaR** | Where does a bad day *start*? | ₹1.50 lakh |
| **CVaR** | How bad is a bad day *on average*? | ₹2.44 lakh |

---

## 6. Why we can't just assume a "bell curve" — **fat tails**

The easiest model assumes returns follow a perfect **Normal distribution** (the symmetric bell curve). It's clean — but **real markets crash far more often than a bell curve predicts.** Two terms describe how:

- **Skew** = lopsidedness. Our portfolio's skew is **−0.66** (negative) → the tail on the **loss** side is longer. Crashes are sharper than rallies.
- **Kurtosis** = "fat-tailedness." A normal curve has kurtosis 3; we measure **excess kurtosis +17.5** — *enormously* fatter tails. Extreme days happen **way** more than a bell curve would ever guess.

**Why this matters (our headline finding):**
> A naive **Normal** model **under-states the true tail loss (CVaR) by ~38%.**
> It says the 1-week 99% worst-case is ₹6.3 lakh; the real history says **₹10.2 lakh.**

That gap is the whole reason this project uses **six** methods instead of one. Assuming "normal" is *dangerously optimistic.*

---

## 7. The six methods (each explained in one breath)

We estimate VaR/CVaR six different ways and compare them — because no single method is right in every market.

| # | Method | The idea in one line | Strength / weakness |
|---|---|---|---|
| 1 | **Historical Simulation** | "Just replay the last 8 years of actual returns and read off the 5th percentile." No assumptions about shape. | Honest about fat tails; but only knows crashes it has already seen. |
| 2 | **Parametric Normal** | "Assume a bell curve, use mean & σ, read off the cut-off with a formula." | Simple, fast; **underestimates tails** (see §6). |
| 3 | **Student-t** | Like Normal, but uses a distribution with deliberately **fatter tails** to respect crashes. | Better tail than Normal; one extra knob (degrees of freedom). |
| 4 | **Monte Carlo** | "Simulate **100,000** fake-but-realistic future days from the statistics and look at the worst outcomes." | Flexible, powerful; only as good as the assumptions you feed it. |
| 5 | **GARCH-t** | "Today's risk depends on *recent* turbulence — volatility comes in clusters." Forecasts **tomorrow's** σ. | Adapts to the current regime (calm vs stormy); the most "live." |
| 6 | **FHS** (Filtered Historical Simulation) | The hybrid: use GARCH for *current* volatility, but use *real historical shapes* for the tail. Best of #1 and #5. | Usually the most accurate; what banks actually use. |

**Two of these deserve a closer look:**

### GARCH — "volatility clusters"
Markets have **calm weeks and stormy weeks** — turbulence clumps together. GARCH(1,1) is a little formula that says *"tomorrow's volatility = a base level + a bit of yesterday's shock + a bit of yesterday's volatility."* It lets risk **breathe** with the market.

> Right now our GARCH forecast says next-day σ = **0.83%**, *below* the long-run 1.09% → **we're in a calm regime.** The model knows today is quieter than average.

### FHS — the pro's choice
Pure history (#1) treats a sleepy 2024 day and a violent 2020 day as equally likely tomorrow. FHS fixes this: it **rescales** every historical shock to today's volatility level, then samples from those. So it keeps the realistic *shape* of crashes but anchors them to *current* conditions.

---

## 8. Why a portfolio isn't just "sum of its stocks" — **correlation**

If all 15 stocks moved in lockstep, holding 15 would be no safer than holding 1. They don't — and the magic of diversification lives in **correlation**.

- **Correlation** = how much two stocks move together, from **−1** (perfect opposites) to **+1** (perfect lockstep), with **0** = unrelated.
- We store all the pairwise relationships in a **covariance matrix** — a 15×15 grid. (Covariance = correlation scaled by each stock's volatility.)

Because stocks *don't* all crash together, the portfolio's risk is **less than the sum** of the individual risks. That cancellation **is** diversification, and the covariance matrix is how the maths captures it. (See `correlation_heatmap.png` — banks cluster together, IT clusters together, defensives like HUL stand apart.)

---

## 9. How do we know the model is any good? — **Backtesting**

A risk model is a *prediction*, so we test it like one. We **trained on data up to 1 March 2026**, then let it predict each day from **2 March → 6 June 2026** (65 days it had **never seen**) and counted how often reality was worse than the model's VaR. Those are called **exceptions** (or breaches).

The logic: a **95% VaR should be breached ~5% of the time.** Too many breaches = model too optimistic; too few = too conservative (wasting capital). Two statistical referees grade this:

- **Kupiec POF test** — "Is the *number* of breaches about right?" (frequency check)
- **Christoffersen test** — "Are the breaches *spread out*, or do they clump together in a crisis?" (independence check — clustering is bad).

Each gives a **p-value**; roughly, **p > 0.05 = PASS.**

**What we found (the honest result):**
- At **99%**, *every* method passed cleanly — 1 breach vs 0.65 expected. ✅
- At **95%**, the test window happened to deliver more mild down-days than usual, so the fat-tailed methods slightly **over-breached** — a real, documented limitation rather than something swept under the rug.

Reporting the failures honestly is the point — that's what makes it a *credible* model, not a marketing brochure.

---

## 10. The four "decision-maker" add-ons

VaR alone is a number. These turn it into **decisions:**

- **Component VaR (risk decomposition)** — *"Which stocks contribute the most risk?"* Splits the total risk into per-stock shares (they add up to 100%). Often a stock with a small *money* weight carries an outsized *risk* weight. (`risk_decomposition.png`)
- **Stress testing** — *"What if COVID / 2008 happened again tomorrow?"* Re-runs the portfolio through historical crisis scenarios. Doesn't rely on probabilities at all — just "what if." (`stress_test.png`)
- **Markowitz optimisation (efficient frontier)** — *"For the return I want, what's the lowest-risk mix of weights?"* The classic 1952 Nobel-winning trade-off curve between risk and return. (`efficient_frontier.png`)
- **Bootstrap confidence intervals** — *"How sure are we about the VaR number itself?"* We resample the data thousands of times to get an error bar, e.g. *"VaR is ₹1.5 lakh, give or take."* A number without an error bar is overconfident. (`bootstrap_ci.png`)

---

## 11. The headline results (in rupees)

For the ₹1 crore portfolio:

| Confidence | Horizon | VaR (Historical) | CVaR (Historical) |
|---|---|---|---|
| 95% | 1 day | **₹1.50 lakh** | **₹2.44 lakh** |
| 99% | 1 day | **₹2.76 lakh** | **₹4.56 lakh** |
| 99% | 1 week | **₹6.17 lakh** | **₹10.20 lakh** |

**Two findings that pull in opposite directions** (this is the interesting part):

1. **Right now is calm.** The live GARCH forecast (0.83% vs 1.09% average) says near-term risk is *below* its long-run level — a quiet regime.
2. **But the structure is fragile.** The return distribution is heavily fat-tailed (kurtosis +17.5). A naive Normal model under-states the true tail by ~38%. The calm can break violently.

Good risk management means holding **both** truths at once: *"quiet today, but built on a fault line."*

---

## 12. Mini-glossary (for quick reference)

| Term | Plain meaning |
|---|---|
| **Return** | % change in value day-to-day |
| **Volatility (σ)** | Standard deviation of returns = how much it swings |
| **Distribution** | The histogram/shape of all returns |
| **Tail** | The rare, extreme outcomes (left tail = big losses) |
| **VaR** | The loss you only exceed X% of the time (a percentile) |
| **CVaR / Expected Shortfall** | The *average* loss on the days worse than VaR |
| **Confidence level** | How rare a day you're asking about (95% vs 99%) |
| **Horizon** | Over how long (1 day vs 1 week) |
| **Skew** | Lopsidedness of the distribution (we're −0.66, loss-heavy) |
| **Kurtosis** | Fat-tailedness (we're +17.5 → crashes common) |
| **Correlation** | How much two assets move together (−1 to +1) |
| **Covariance matrix** | The grid of all pairwise co-movements |
| **GARCH** | A model where today's volatility depends on recent volatility |
| **Monte Carlo** | Simulating thousands of random futures |
| **FHS** | History rescaled to today's volatility — the pro hybrid |
| **Backtest** | Checking predictions against data the model never saw |
| **Exception / breach** | A day where the real loss beat the VaR |
| **Kupiec / Christoffersen** | Statistical tests grading the backtest |
| **Diversification** | Risk reduction from holding things that don't all crash together |

---

## 13. How to actually run it

```bash
pip install -r requirements.txt        # numpy, pandas, scipy, matplotlib, yfinance, arch

python 01_download_data.py             # fetch prices & build returns (saved to /data)
python 03_run_analysis.py              # core VaR/CVaR for all 6 methods + backtest
python 04_scorecard.py                 # model scorecard
python 06_fhs.py                       # Filtered Historical Simulation
python 07_risk_decomposition.py        # Component VaR
python 08_stress_testing.py            # crisis scenarios
python 09_markowitz.py                 # efficient frontier
python 10_bootstrap_ci.py             # confidence intervals
python 11_plot_stocks.py               # the 15-stock charts
python 12_validation_plots.py          # the big validation dashboard
```

All outputs (CSVs + PNG charts) land in `/outputs`. Numbers are reproducible (fixed random seed = 42).

> **The 30-second version to tell a friend:**
> *"I took ₹1 crore across 15 Indian stocks and built a model that estimates how much I could lose on a bad day — using six methods from a simple bell curve up to what real banks use (GARCH + filtered historical simulation). The headline: a typical bad day risks ~₹1.5 lakh, a once-in-100 week risks ~₹6 lakh, and the everyday 'bell curve' assumption underestimates real crash risk by nearly 40%. Then I back-tested it on data it had never seen to prove it actually works."*

---

*. 2026 · Educational use. Not investment advice.*
