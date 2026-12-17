---
name: sports-card-pricing
description: Evaluate sports trading card prices, bid risk, and collection positioning using recent comps, card hierarchy, player context, and benchmark cards. Use when the user asks what a card is worth, what price is acceptable, whether to bid/buy, or how a card ranks within a player/set.
---

# Sports Card Pricing

Use this skill to help the user make sports card buying, bidding, selling, and collection-positioning decisions. Default to baseball-card hobby logic when the sport is not explicit and the context is Bowman/Topps/MLB.

## Core Approach

Treat the answer as a pricing judgment, not a single price lookup.

1. Identify the exact card: year, product, player, card number, variation/insert, autograph type, parallel, serial number, grade, grading company, whether it is a rookie card or 1st Bowman, and whether the autograph is on-card or sticker.
2. Separate confirmed sold comps from active asking prices. Use active listings only as supply/ceiling context, and label them as asking prices.
3. Compare against the correct hierarchy: same card first, same parallel/set second, same player but more core versions third, and similar players in the same insert/set fourth.
4. State the card's role in a collection: core, secondary, entry-level, speculative, PC-only, liquid flip, or avoid.
5. Give actionable price bands rather than one number: good buy, fair, stretch, stop, and overpay.

When the user is bidding, include bid-risk logic: current bid is not the danger by itself; the hidden max bid and auction end behavior create tail risk.

## Evidence Priority

Prefer sources in this order:

- Completed sale data from eBay sold/130point/Fanatics/Goldin/PWCC/Card Ladder/Alt or other real marketplaces.
- Aggregators such as SportsCardsPro/PriceCharting/Sports Card Investor when they show underlying sale titles and dates.
- PSA/SGC/BGS population data, only to discuss supply, not as standalone value.
- Active eBay/BIN listings and seller-provided "recent sales price" only as ask-side context.
- Forum or Reddit posts only as sentiment or anecdotal context, clearly labeled.

For time-sensitive card values, browse current data before giving price advice unless the user explicitly asks for conceptual guidance only.

## Card Hierarchy

For Bowman baseball prospects, use this rough hierarchy unless current comps show otherwise:

1. 1st Bowman Chrome auto, especially numbered color.
2. 1st Bowman Chrome numbered color non-auto.
3. 1st Bowman Sapphire or Mega/Mojo numbered parallels.
4. 1st Bowman non-numbered parallels in high grade.
5. Later-year prospect/rookie autos and numbered inserts.
6. Non-numbered inserts, base slabs, and sticker autos without core set demand.

Apply meaningful discounts for:

- Not 1st Bowman when the player has an established 1st Bowman.
- Sticker autograph instead of on-card.
- Insert auto rather than core Chrome Prospect Auto / Rookie Auto.
- Non-licensed product.
- Non-numbered parallel.
- Weak or uncertain autograph quality, condition, centering, surface, or seller description.

Apply premiums for:

- Low serial numbering, especially /25 or lower.
- On-card auto.
- PSA/BGS/SGC gem grade with low pop and strong demand.
- True color, color match, jersey number, first/last print, or iconic image.
- Player news that materially changed demand, such as call-up, debut, award, or major ranking change.

## Benchmarking

When asked to benchmark a card within a set or series:

- Identify the checklist and the player list.
- Compare the target to top-tier, same-tier, and lower-tier subjects.
- Distinguish sold prices from BIN listings.
- Use the benchmark to classify the player/card tier, not to force exact equality.
- Explain where the target sits in the set's demand ladder.

For newly released products, say when data is thin. Acknowledge that early sales and active listings can be noisy, especially with low-numbered cards.

## Sold Benchmarks for Card Scans

Every buy/bid scan must include sold-price evidence for each candidate. Do not call a listing cheap from hierarchy, scarcity, an asking price, or an invented grade multiplier alone.

### Comparable Sales and Sample

- Match year, product, card number, factory autograph, parallel, and card grade. Keep Topps Chrome and Chrome Update separate, even when card numbers overlap. Keep true color separate from Shimmer/Wave/Lava, and raw, PSA 9, and PSA 10 separate. Auto 10 is not a card grade of 10; aftermarket signatures are not factory autos.
- Use the latest up to 10 valid exact-match sales within six months. If fewer than three are available, extend to 12 months and identify older sales. Fix this sample before comparing the candidate's price; report the period, count, and whether coverage is partial. Flag major market changes rather than silently combining incompatible periods.
- Show each comp's date, realized price, and source link. Distinguish directly verified sale records from aggregator-only evidence. For accepted offers, use the actual accepted price when available, not the crossed-out asking price.
- Deduplicate transactions repeated across sources. Flag repeated resales of the same physical card. Exclude only demonstrable mismatches, damaged/incomplete examples, or erroneous records, explaining exclusions. Do not discard a sale merely because it is cheap; mark questionable records pending verification.
- A single recent sale may be the user's own bargain purchase, not the market. User-reported approximate ranges remain contextual until the exact amount is confirmed; do not turn them into precise inputs.

### Cheap-Price Calculation

Use the arithmetic mean of the lowest few valid sales in the sample, with no additional arbitrary discount:

| Valid sales (n) | Cheap-price benchmark |
| --- | --- |
| 10 | Mean of lowest 3 |
| 5–9 | Mean of lowest 2 |
| 3–4 | Mean of lowest 2; low confidence |
| 1–2 | Reference sales only; insufficient for a firm threshold |
| 0 | No exact-match sold benchmark available |

Show the prices used and the calculation. This is an attainable low-end benchmark, not a market-average valuation or guaranteed resale price. When exact comps are insufficient, label any nearby-parallel comparison or subjective bid budget separately; never present an inferred estimate as a confirmed sold benchmark. Do not reverse-engineer a benchmark from the seller's ask or change the sample to make a listing qualify.

### Required Scan Output

Provide a candidate table with these fields (a linked comp table may hold the sale-level detail):

| Exact card and listing link | Current ask/bid | Dated sold comps and sources | Benchmark calculation and confidence | Cheap-price threshold / max bid | Recommendation /10 and reason | Verdict |
| --- | --- | --- | --- | --- | --- | --- |

- Distinguish fixed-price opportunities from auctions. For auctions, show time remaining and a maximum bid; a low current bid is not a final purchase price.
- Recheck that each listing is active and matches the card immediately before reporting. Redirected, ended, or generic product pages are not live opportunities. State scan coverage; a partial search cannot establish that no bargains exist anywhere.
- This user's default is USD card price only, ignoring shipping because they have a US warehouse. Include US-only delivery listings where accessible. Honor later instructions that change this basis.
- Report benchmarks even when no candidate qualifies. Do not place bids, buy, or send offers without explicit authorization for that action.

### Auction Discovery and Tracking

For every card scan, search auctions separately from fixed-price listings and maintain a distinct auction tracking pool, including promising listings whose benchmark is still pending. Read [the auction scan workflow](references/auction-scanning.md) for search coverage, identity checks, tracking fields, and bid-score rules.

### Recommendation Strength (1–10)

Give each scan candidate an integer recommendation score at its current asking price or proposed auction maximum, plus one short reason. This is a subjective buying-priority judgment, not a return forecast, probability, or mechanical discount score. Consider price versus sold benchmarks, evidence quality, core-card demand and liquidity, condition/autograph quality, seller risk, and this user's collection preferences. Keep confidence separate from the score. Do not inflate a score because an auction's current bid is low or a thin benchmark is high; explain when a different offer price would change the recommendation.

- 9–10: exceptional opportunity with strong exact-match evidence and no material unresolved issues; 10 is rare, not risk-free.
- 7–8: recommended at the stated price, with clear value and manageable limitations.
- 5–6: reasonable PC purchase or conditional opportunity; limited price advantage or evidence.
- 3–4: wait or negotiate; current price or uncertainty weakens the case.
- 1–2: pass at the stated price; severe overpricing, condition issues, or material mismatch.

## Saved Personal Watchlist and Benchmarks

For this user’s scans, read [the personal watchlist](references/personal-scan-watchlist.json), including Cole Young’s 2022 Bowman Draft 1st Auto and 2026 Topps Chrome RC Auto. Benchmark status is explicit; inclusion does not imply completed pricing research. Cole Young’s partial dated evidence is in [the 2026-12-17 pricing snapshot](references/cole-young-pricing-20261217.json). For Merrill GPK / 2024 Lightboard, read [the dated insert benchmarks](references/merrill-insert-benchmarks.md) and its linked evidence. These are personal watchlist data, not universal pricing rules. Refresh current evidence; do not treat a saved snapshot as current market value.

## Output Shape

Keep answers concise and decision-oriented. A useful answer usually includes:

- A one-sentence verdict.
- Price bands in USD.
- The card's collection/investment role.
- The main reasons to buy and the main reasons to stop.
- A final suggested max bid or offer range.

Example price-band language:

```text
Good buy: $90-110
Fair: $110-130
Stretch: $130-150
Stop: $150+
```

For auctions, add a risk read:

```text
At the current bid it is fine; the risk is your hidden max. If it clears under $X, I would be comfortable. Above $Y, I would let it go.
```

## Important Boundaries

Do not present this as financial advice or guaranteed resale value. Sports-card prices are illiquid and sentiment-driven.

Do not treat a single outlier comp as the market. Mention if a price is based on thin data.

Do not automatically recommend buying just because the user likes the player. If the card is not the best use of budget, say what the money would better target, such as a 1st Bowman auto or numbered core parallel.

When the user is already emotionally involved in an auction, be practical and calm: define acceptable damage, stop lines, and what outcome is still okay.
