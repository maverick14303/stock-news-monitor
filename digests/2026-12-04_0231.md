# Stock digest — 2026-12-04 02:31

## Rescan history (tickers, noise, after-hours)

```
Rescanning 161283 articles against 259 alias patterns...
  ...2000
  ...4000
  ...6000
  ...8000
  ...10000
  ...12000
  ...14000
  ...16000
  ...18000
  ...20000
  ...22000
  ...24000
  ...26000
  ...28000
  ...30000
  ...32000
  ...34000
  ...36000
  ...38000
  ...40000
  ...42000
  ...44000
  ...46000
  ...48000
  ...50000
  ...52000
  ...54000
  ...56000
  ...58000
  ...60000
  ...62000
  ...64000
  ...66000
  ...68000
  ...70000
  ...72000
  ...74000
  ...76000
  ...78000
  ...80000
  ...82000
  ...84000
  ...86000
  ...88000
  ...90000
  ...92000
  ...94000
  ...96000
  ...98000
  ...100000
  ...102000
  ...104000
  ...106000
  ...108000
  ...110000
  ...112000
  ...114000
  ...116000
  ...118000
  ...120000
  ...122000
  ...124000
  ...126000
  ...128000
  ...130000
  ...132000
  ...134000
  ...136000
  ...138000
  ...140000
  ...142000
  ...144000
  ...146000
  ...148000
  ...150000
  ...152000
  ...154000
  ...156000
  ...158000
  ...160000

Done. 161283 articles rescanned.
  ticker-matched articles: 17345
  flagged as noise:        9493
  (article, company) pairs: 14668  — 0 awaiting LLM scoring
```

## News & signals

```
[OK] Economic Times Markets: 50 entries, 2 new
[OK] Economic Times Stocks: 50 entries, 0 new
[OK] Economic Times Economy: 50 entries, 1 new
[OK] Economic Times Industry: 50 entries, 1 new
[OK] LiveMint Markets: 35 entries, 10 new
[OK] LiveMint Companies: 35 entries, 7 new
[OK] LiveMint Money: 35 entries, 5 new
[OK] LiveMint Economy: 35 entries, 0 new
[OK] BusinessLine Markets: 60 entries, 3 new
[OK] BusinessLine Stock Markets: 60 entries, 0 new
[OK] BusinessLine Companies: 60 entries, 6 new
[OK] BusinessLine Economy: 60 entries, 4 new
[WARN] Business Standard Markets: could not fetch (<unknown>:10:2: mismatched tag)
[WARN] Business Standard Companies: could not fetch (<unknown>:10:2: mismatched tag)
[WARN] Business Standard Finance: could not fetch (<unknown>:10:2: mismatched tag)
[WARN] Business Standard Economy: could not fetch (<unknown>:10:2: mismatched tag)
[OK] NDTV Profit Latest: 20 entries, 19 new
[OK] TOI Business: 20 entries, 4 new
[OK] The Hindu Business: 60 entries, 8 new
[OK] The Hindu Economy: 60 entries, 0 new
[WARN] News18 Business: could not fetch (<unknown>:10:2: mismatched tag)
[OK] CNBC TV18 Markets: 200 entries, 5 new
[OK] Investing.com India Stocks: 10 entries, 10 new
[OK] ET International: 50 entries, 28 new
[OK] BBC Business: 57 entries, 6 new
[OK] BBC World: 38 entries, 10 new
[OK] Guardian Business: 40 entries, 9 new
[OK] Al Jazeera: 25 entries, 25 new
[OK] CNBC Top News: 30 entries, 13 new
[OK] CNBC World Markets: 30 entries, 0 new
[OK] MarketWatch Top: 10 entries, 7 new
[OK] NYT Business: 50 entries, 8 new
[WARN] Yahoo Finance: could not fetch (<unknown>:53:4: mismatched tag)
[OK] OilPrice: 15 entries, 12 new
[OK] DW Business: 20 entries, 2 new
[OK] SCMP Business: 50 entries, 0 new

205 new articles stored, 1 matched to tickers (1 flagged as tracker/listicle/index noise).

=== New signals ===
[BULLISH] SBIN.NS  (+0.65) [off-hours] IREDA signs $100 million loan agreement with SBI, facility yet to be drawn  — CNBC TV18 Markets
```

## LLM analyst (per-ticker)

```
LLM analyst: queued 1 pair(s) — 1 newest-first, 0 gradeable backlog (28d..1d, headline mentions).
LLM analyst: scored 1 (headline, company) pair(s) with google/gemini-2.5-flash.
```

## Signal scoreboard (last 30 days)

```
price fetch FAILED for ^NSEI: YFRateLimitError
[FAILED] benchmark ^NSEI unavailable — labels NOT written this run and no hit rates published. Excess-vs-NIFTY cannot be computed, and raw direction is not a substitute for it.
[FAILED exit 1]

```

## Bot account (self-trading)

```
[WARN] no price for held WIPRO.NS (YFRateLimitError: Too Many Requests. Rate limited. Try after a while.) — its stop-loss is NOT checked this run
NSE shut (Fri 04 Dec 02:32 IST) — news gathering only, no trades. Prices below are the last close.

Bot equity: Rs 4,562.31 (-8.75% since start) — cash Rs 3,788.38, 1 position(s)
  WIPRO.NS          4 @ 193.48 -> 193.48 (+0.00%)
Record: 12/37 wins, avg -1.31% per trade
Learned source trust — high: LiveMint Economy 1.40, Business Standard Economy 1.36, LiveMint Companies 1.11
                       low: The Hindu Business 0.94, Business Standard Finance 0.80, LiveMint Money 0.70
Learned sector weights: {"metals": 0.764, "consumer": 0.789, "energy": 0.606, "it": 0.92, "fmcg": 0.932, "financials": 0.831, "pharma": 0.846, "infra": 1.014}
```

## Alert scan

```
Alert written: weekly report
```

## Sentiment export

```
Exported 72 tickers to news_signal.json (window 7d, 552 scored pairs).
  pipeline_ok=False data_through=2026-12-03T21:02:21+00:00 llm-scored 552/552 pairs (100%)
  failed steps: Signal scoreboard (last 30 days) (scoreboard.py exit 1)
  42 of 72 tickers are single-outlet or single-day (not corroborated — must not veto or sell).
  most negative: CROMPTON.NS -0.60, HINDPETRO.NS -0.40, INDIGO.NS -0.34
  most positive: BHARATFORG.NS +0.80, TATACONSUM.NS +0.70, LT.NS +0.61
```
