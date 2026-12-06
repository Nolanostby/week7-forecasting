# Week 7 — Forecasting: beat the stupid baseline

**Name:** Nolan Ostby

Forecasting 65 days of daily order volume from a synthetic series (trend + weekly cycle + noise),
and checking each model against simple baselines before trusting it.

- `forecasting.ipynb`: all code, plots and answers (already run, outputs included)
- `figures/`: the plots saved by the notebook
- `ai_use.md`: how AI was used

To re-run it: `pip install numpy matplotlib jupyter`, then open the notebook and choose *Run All*.

## Results (test MAE, last 65 days)

| Model | Test MAE |
|---|---:|
| Average (predict training mean) | 28.59 |
| Naive (tomorrow = today) | 14.25 |
| Seasonal naive (tomorrow = same weekday last week) | **8.99** ← best baseline |
| Linear regression on time | 14.58 |
| Regression + day of week | **6.59** ← best overall |

For reference, the theoretical noise floor is 8·√(2/π) ≈ 6.38, and a model that knew the exact
formula behind the data would score 6.54 on this test window.

![first 30 days](figures/first_30_days.png)

## 1.2 What does the 30-day plot show that the yearly plot hides?

A **repeating weekly cycle**: volume rises to a peak and falls to a trough every 7 days, swinging
about ±20 orders around the trend (four clear waves in 30 days).

The yearly plot hides it because it squeezes about 52 full cycles into the same width. Each
cycle is only a few pixels wide, so the ups and downs blur into a fuzzy band that looks like
noise around a rising line. The year's trend (about +55 orders) also stretches the y-axis, which
makes the ±20 wiggle look small. At 30 days each point has room and the pattern is obvious.

## 2.3 Which baseline won, and why?

**Seasonal naive won (8.99)**, ahead of naive (14.25) and the average (28.59).

It is the only baseline with the weekly cycle built in. Copying last Wednesday to predict this
Wednesday gets the ±20 swing right for free, so what's left is mostly noise (two days' worth,
today's and last week's) plus about 1 order of trend drift per week.
Naive gets the *level* right but is always one day out of phase with the cycle, and neighbouring
weekdays differ by up to about 17 orders. The average misses both the cycle and the trend:
the training mean is about 122, but the test period averages about 151, so it under-predicts by
nearly 30 orders every day.

## 3.2 Why did the regression lose?

My numbers match the reference: **regression 14.58 vs naive 14.25**. The one-line baseline won.

A straight line through time knows only one thing: *the overall level rises about 0.15 orders a
day*. It learned that almost exactly (slope 0.147, intercept 100.1). What it cannot possibly see is the
weekly cycle from the 30-day plot. To the line, day 301 and day 302 are just "slightly later",
even if one is a midweek peak and the other a weekend trough. So it predicts the middle of the
wave every day and misses by the full swing on peaks and troughs (about 2/π × 20 ≈ 13 orders on
average before noise). Naive copies a real recent value, so it has the right level and partly
follows the wave, which is enough to tie or slightly beat the line. The model wasn't badly
fitted; it simply never had the information it needed.

## 4.2 How close to the ceiling?

The weekday model scored **6.59**, only about **0.2 above the theoretical floor of 6.38** (≈ 6.0 as
the brief rounds it, 0.6 above that). The sharper comparison: a perfect model that knew the true
formula would score **6.54** on these exact 65 days, so we are about **0.05 orders** from perfect.

There is essentially **no room left to improve**. The rest of the error is noise, which is
unpredictable by construction. Any tweak that pushed the score well below ~6.5 here would be
fitting noise and would not hold up on new data.
