# StockRanker

A quantitative stock research system that ranks every eligible 【entity-NYSE¦canonical_name=NYSE】 and 【entity-Nasdaq¦canonical_name=Nasdaq】 common stock into one list: **top = buy candidates, bottom = don't buy.**

I built StockRanker because I wanted a systematic way to find strong stocks instead of picking based on hype, news headlines, or what other people were posting online. The goal was to combine momentum, sector-relative strength, and earnings quality into one score, then penalize stocks that look strong but are actually risky to buy right now.

This is a research tool. It does not place trades or connect to a broker.

*Source code is private. Happy to walk through the methodology and architecture in an interview.*

## Screenshots

![Buy list](screenshots/buy-list.png)

*One ranked list. Top = strongest buy research candidates, bottom = weakest names.*

![Stock detail](screenshots/stock-detail.png)

*Clicking a stock shows the full score breakdown, penalties, stop price, and actual dollar risk.*

![Snapshot grading](images/Screenshot 2026-12-30 192324.png)

*Weekly snapshots are frozen, then graded later against SPY.*

## What it does

StockRanker runs a three-stage funnel over the full 【entity-NYSE¦canonical_name=NYSE】 + 【entity-Nasdaq¦canonical_name=Nasdaq】 common-stock universe:

1. **Stage 1 — Universe building**
   - Loads all 【entity-NYSE¦canonical_name=NYSE】 and 【entity-Nasdaq¦canonical_name=Nasdaq】 common stocks from exchange listing files
   - Removes ETFs, SPAC units, warrants, preferred shares, and test issues
   - Pulls price, market cap, sector, EPS, and average volume in bulk
   - Excludes stocks under $10, market cap under $300M, missing sector/data, meme stocks, and duplicate share classes (for example, GOOGL/GOOG collapse into one slot)

2. **Stage 2 — Price grading**
   - Downloads 1 year of price history for every eligible stock
   - Calculates 1-month, 3-month, and 6-month momentum
   - Calculates sector-relative strength: how much a stock beat its own sector ETF over 3 months
   - Calculates RSI, distance from 20/50-day averages, distance from 52-week high, volatility, beta, dollar volume, and ATR-based stop distance
   - Also calculates a market regime (Risk-On / Choppy / Defensive) from SPY trend, SPY volatility, QQQ trend, and 【entity-VIX¦canonical_name=VIX】

3. **Stage 3 — Earnings grading**
   - Checks earnings for the full eligible universe, not just a top-100 shortlist
   - EPS growth comes first from SEC EDGAR official filings, then other bulk sources as gap-fillers
   - Also pulls forward EPS estimate revisions, post-earnings announcement drift (PEAD), trailing vs. forward P/E compression, and next earnings date
   - Missing earnings data is treated as neutral in the factor and penalized in the final score, never treated as a bonus

## The score

**Strength Score = 50 + 20 × (40% Momentum Z + 35% Idiosyncratic Z + 25% Earnings Z)**

- **Momentum (40%)** — risk-adjusted 1M/3M/6M returns, so a stock that went up smoothly scores higher than one that went up the same amount by jumping around
- **Idiosyncratic / sector-beating (35%)** — 3-month return minus its sector ETF return, divided by volatility. This finds true leaders instead of stocks that only went up because their whole sector went up
- **Earnings (25%)** — a blend of YoY diluted EPS growth (40%), forward EPS estimate revisions (35%), post-earnings drift (15%), and forward P/E compression (10%)

Z-scores are calculated across the eligible universe and capped at ±3 so one extreme outlier cannot dominate the ranking.

**Buy Score = Strength Score − penalties**, clipped to 0–100.

Penalties include:
- Below 20-day trend: −15
- RSI under 55 or over 70: −10
- Within 3% of 52-week high: −8
- Earnings in under 14 days: −20 (under 30 days: −5)
- Price up but EPS down: −10
- High volatility: soft penalty up to −20 (never a hard ban, so profitable jumpy stocks stay in)
- Weak liquidity: up to −15
- Missing core data: up to −20

The final list shows only what matters for a decision: Ticker, Price, Buy Score, Stop %, Position $, Shares, Earnings date, and a one-line Why. Clicking a row shows the full breakdown.

## Risk-based position sizing

Position size is based on stop distance, not a fixed dollar amount:

**Position size = risk budget ÷ stop %**, capped at $25,000, whole shares only.

The stop is 2× ATR. If one share alone risks more than the budget, the app still shows one share and flags the actual risk in red instead of hiding the stock.

Exit rules shown in the app: sell if RSI goes over 80, close below the 50-day average, stop is hit, or 6 weeks pass.

## Weekly snapshots and forward testing

To test whether the ranking actually works, StockRanker saves a point-in-time snapshot every **Monday after 4:05 PM ET** to a database. Snapshots are blocked at other times so the test stays clean and consistent.

Each snapshot stores:
- **TOP_10** — highest Buy Scores
- **BOTTOM_10** — lowest Buy Scores, diversified to max 2 per sector so the bottom list is not just one crashing sector
- **MIDDLE** — every other eligible stock
- **EXCLUDED** — every excluded stock with the reason
- **BENCHMARK** — SPY price at snapshot time

Snapshots are validated before and after saving: exactly 10 top, 10 bottom, 1 SPY benchmark, no duplicate tickers, no top/bottom overlap, correct ranks, and required fields present. A broken snapshot is flagged and cannot be graded.

Later, each snapshot can be graded at 7, 30, and 90 days: Top 10 return vs. SPY, Bottom 10 return vs. SPY, and Top minus Bottom. This is forward testing on live data, not a backtest, so there is no look-ahead bias.

## Results

Forward-tested weekly. Each Monday snapshot is frozen before outcomes are known, then graded at 7/30/90 days vs. SPY.

| Snapshot | Top 10 (30d) | SPY (30d) | Bottom 10 (30d) | Top − SPY |
|---|---|---|---|---|
| First results after grading | — | — | — | — |

## SMG Short Screener

A separate tool built for the 【entity-DECA¦canonical_name=DECA】 Stock Market Game. It scans 【entity-NYSE¦canonical_name=NYSE】, 【entity-Nasdaq¦canonical_name=Nasdaq】, and 【entity-NYSE¦canonical_name=NYSE】 American small-cap stocks ($25M–$2B market cap, price over $3, average volume over 500k/day) for weak companies that suddenly pumped.

Key design choice: momentum and sector strength are measured **before** the last 5 trading days, so the pump itself does not make a weak stock look strong. Candidates are then scored on low simplified score, pump size, relative volume, losses, and dilution, with a −30 penalty if headlines suggest real good news. Risk flags warn about short squeeze risk, low float, and real-news pumps.

This screener is fully separate: it does not change the main ranking or snapshots.

## Data sources

- Exchange listing files — 【entity-NYSE¦canonical_name=NYSE】/Nasdaq listings
- Bulk screener APIs — price, market cap, sector, EPS, P/E, earnings dates
- SEC EDGAR — official diluted EPS by quarter
- Market data APIs — price history and EPS revisions

Bulk endpoints are used wherever possible. Earnings dates and P/E for thousands of stocks come from a handful of bulk requests instead of thousands of individual calls, which avoids rate limits and missing data.

## Built with

Python · Streamlit · pandas · Supabase (Postgres)

## What I learned

- A stock can rank high on strength and still be a bad buy today, which is why penalties matter as much as the factor score
- Sector-relative strength matters: a stock up 10% in a sector up 15% is actually a laggard
- Data quality is most of the work. Free data feeds break, return empty fields, and rate-limit you, so fallbacks and validation checks are not optional
- Forward testing is slower than backtesting but more honest, because the score is frozen before the outcome is known

## Disclaimer

Educational research project. Not financial advice. Scores are based on free data that can be delayed, missing, or wrong.
