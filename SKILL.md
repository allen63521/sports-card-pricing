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
