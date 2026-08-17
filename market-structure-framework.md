# Market Structure Framework

Reference for classifying swing points on a **4H close-price line chart** (any asset, timeframe fixed to 4H — not the chart's current timeframe). Basis for a future Pine Script indicator — rules below are written so they translate directly into pivot-detection logic.

A line chart plots one value per bar: the **close**. No high/low/open involved — every rule below runs on the 4H close series only.

## 1. Core Concept

Price moves in a series of swings (pivot highs and pivot lows). Each new swing point is classified relative to the *previous swing point of the same type* (high vs high, low vs low). The sequence of classifications tells you the current trend state and flags when it changes.

## 2. Swing Point Detection — Zero-Parameter Method

No lookback length, no ATR, no threshold. A pivot is just a direction change in the **4H close** series:

- **Swing high**: a 4H close higher than the close before it, where the next 4H close is lower. Price stopped rising and turned down.
- **Swing low**: a 4H close lower than the close before it, where the next 4H close is higher. Price stopped falling and turned up.

That's the whole rule — `close[i] > close[i-1] and close[i] > close[i+1]` for a high, mirrored for a low. Every direction reversal on the 4H close is a swing point; nothing gets filtered out or smoothed. This is the same thing you'd do drawing it by hand on the chart.

Fixed to 4H, not "whatever timeframe the chart is on": if the indicator is viewed on a different chart timeframe, it must still compute pivots from 4H closes (Pine: `request.security(syminfo.tickerid, "240", close)`), not the chart's native series. Prevents the same asset showing different structure depending on what timeframe someone happens to be looking at.

## 3. Point Classification

Compare each new swing point to the last confirmed point of the same type:

| Label | Meaning | Condition |
|---|---|---|
| **HH** — Higher High | New swing high above the previous swing high | `close[n] > close[n-1]` (both swing highs) |
| **LH** — Lower High | New swing high below the previous swing high | `close[n] < close[n-1]` (both swing highs) |
| **HL** — Higher Low | New swing low above the previous swing low | `close[n] > close[n-1]` (both swing lows) |
| **LL** — Lower Low | New swing low below the previous swing low | `close[n] < close[n-1]` (both swing lows) |
| **EQH / EH** — Equal High | New swing high visually retests the previous swing high level | manual/visual — not algorithmically detected |
| **EQL / EL** — Equal Low | New swing low visually retests the previous swing low level | manual/visual — not algorithmically detected |

EQH/EQL is a chart-reading label, not a computed output. Real 4H closes essentially never tie to the exact decimal, so a strict `close[n] == close[n-1]` check would almost never fire — that would contradict the worked example below, which reads several near-identical retests as equal by eye. Leave EQH/EQL out of the Pine indicator's automated labels; HH/HL/LH/LL and INDICATION are the only algorithmic outputs.

A point can carry two labels at once, e.g. **HH‑EH**: it's a new higher high, but close enough to a still-earlier high to also mark that level as retested/equal (seen in the chart where the final high breaks a prior LH level and is annotated `HH - EH`).

**Seed rule**: the very first swing high and first swing low in the series have no prior point of the same type to compare against. Label them arbitrarily — first swing high = **HH**, first swing low = **HL** — with no real comparison behind it, just a starting point for bias (Section 4) and everything after it.

## 4. Trend State (Bias)

Bias is simply the direction of the last INDICATION (Section 5):

- Last INDICATION was a **HH** → bias = **Bullish**.
- Last INDICATION was a **LL** → bias = **Bearish**.

No separate ranging state, no reversal-vs-continuation special case — bias just tracks whichever extreme (HH or LL) most recently broke. HL/LH points in between don't change bias, they just retrace within it.

## 5. Structural Break Events

By definition, **every HH breaks above the previous swing high, and every LL breaks below the previous swing low** — HL and LH never do (they're retracements that stay inside the existing range). So every HH and every LL is itself a structural break and must be marked as one on the chart: **INDICATION**. No further split — mark all of them the same way, continuation or not.

## 6. Visual Annotation Conventions (matches the chart)

- **Gray horizontal box** spanning two or more points = an equal-level zone (EL or EH cluster) — same price being retested, i.e. a liquidity/support-resistance zone. Manual annotation (EQH/EQL isn't algorithmically detected, Section 3). A 3rd+ touch at the same level extends the existing box rather than starting a new one.
- **Arc above a peak** = marks a major swing high (distribution/reversal candidate).
- **Arc below a trough** = marks a major swing low (accumulation/reversal candidate).
- **Bubble** (dot marker on the point) = marks an INDICATION — a HH or LL breaking the previous swing extreme (Section 5).
- **Dotted horizontal line** = current price level reference.
- **Dashed horizontal line** = a prior major reference level (e.g. start-of-move low).

## 7. Worked Example (the reference chart)

Left → right, in order:

1. Sharp impulse up → **HH**, pulls back → **HL**. Chop sideways above that HL (small internal swings) while holding the same higher-low zone → range-bound continuation, still bullish bias.
2. Zone prints **HL**, then **HL‑EL** (a later low equal to the zone low) — bullish structure intact (no LL made).
3. Breakout → new **HH**, pull back to **HL**, minor rally, pull back again to **HL‑EL** — bullish structure continues.
4. Strong impulse → major **HH** (arc-marked swing high, the chart's highest point).
5. Pull back to **HL**, weak rally only reaches **LH** (first warning — lower high after a major high).
6. Sharp drop breaks below the prior HL → **LL** — INDICATION.
7. Weak rally to **LH** (bearish structure continues), then drop to **LL‑EL** (arc-marked swing low, equal to prior LL) — potential demand/reversal zone.
8. Rally off that zone → **LH**, pull back → **HL**, rally again — this time breaking the earlier LH level → **HH‑EH** (INDICATION, equal to that earlier LH price) — confirmed bullish shift.
9. Chart ends with a small pullback from that HH‑EH, price still above the last HL (current dot) — bullish structure intact, unconfirmed continuation.

## 8. Open Items for the Pine Script Version

- Zero-parameter detection (Section 2) means no inputs to tune for pivot detection itself — good, keep it that way.
- Plot INDICATION as an arrow from the breakout point (bubble), pointing in the break direction — up-arrow for HH, down-arrow for LL.
- EQH/EQL gray boxes are manual chart annotation, not part of v1 indicator output (Section 3) — skip `box.new()` logic for now; revisit only if a real equal-level definition (e.g. tick/rounding tolerance) gets specified later.
- Decide whether to auto-detect trend state as a single line (plot color bull/bear) alongside the point labels.
- Watch for repainting: the pivot at bar `i` only confirms once bar `i+1` closes lower/higher — the indicator can't know a bar is a swing point until the *next* 4H bar closes. Label placement will always lag by one 4H bar; that's inherent to the method, not a bug to engineer around.
- Pull the 4H series via `request.security(..., "240", close)` regardless of chart timeframe — never read `close`/`high`/`low` directly, they'd follow the chart's timeframe instead of the fixed 4H.

---
*Generated from a manually annotated example 4H close-price line chart (asset unspecified). Terminology kept to plain "market structure" (HH/HL/LH/LL/EH/EL, INDICATION) per request — no ICT/SMC-specific vocabulary.*
