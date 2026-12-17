# Auction scanning and tracking

Use this workflow when scanning the personal watchlist. A scan must cover both fixed-price opportunities and auctions; an unfinished benchmark must not make an otherwise relevant auction disappear.

## Discovery

- For every watchlist group, explicitly inspect Auction results sorted by ending soonest and newly listed. A broad All Listings search or a few search-engine snippets is not sufficient auction coverage. Where the interface limits coverage, report which groups/sorts/pages were actually checked.
- Start with player + year + auto (or the insert name for non-autographs). Use card numbers and parallel terms to refine, not as mandatory title requirements. Do not silently restrict scans to PSA 10 when raw and PSA 9 are in scope.
- Seller titles, categories, teams, and variant labels can be wrong. Check photos, back/card number, serial numbering, and factory autograph indicators. For example, an ordinary Atomic /100 may be titled Sapphire. Avoid negative keyword filters that discard the card before visual verification.
- Distinguish the intended card from sponsored results, fewer-word matches, digital cards, aftermarket signatures, and other products. Preserve unresolved identity candidates as pending with the reason; do not label them confirmed opportunities.

## Tracking pool

Keep a separate pool from qualifying fixed-price buys. Include relevant, active auctions still below a defensible ceiling, plus potentially relevant auctions pending benchmark or condition review, even when several days remain. Move auctions already over the ceiling to a brief pass list rather than treating them as opportunities.

On subsequent scans, refresh previously tracked item IDs first, then discover additions. Deduplicate by item ID, retain serial/cert identifiers when visible, and record ended/sold/withdrawn status rather than repeating stale current bids. Saved tracking data is not an eBay account watchlist change or an automatic reminder.

Record for each candidate:

| Required field | Meaning |
| --- | --- |
| Identity and link | Player/year/product/card number/parallel/grade, item ID, serial/cert where visible |
| Current state | Bid, bid count, check timestamp, active/ended/pending status |
| Deadline | Absolute end date/time and timezone, plus time remaining; use Asia/Taipei for this user |
| Sold evidence | Dated exact-match comps, links, sample/window, formula and confidence; null if insufficient |
| Bid ceiling | Data-derived ceiling or explicitly subjective budget; null when still unresolved |
| Recommendation | Integer /10 tied to the stated ceiling, with reason and evidence confidence separate |
| Review needs | Condition, identity, seller, duplicate-sale or accepted-offer uncertainty |

Only translate the displayed end time to Asia/Taipei when its timezone is established; otherwise preserve the source time and label timezone uncertainty. Order by urgency: within 24 hours, 1–3 days, then later; include strong later opportunities rather than hiding them.

## Bid limits and scores

- A current bid is not a final sale price and does not predict a cheap finish. Do not estimate the final price from a low start, few bids, or watcher count alone.
- Apply the skill's sold-sample policy separately for each variant and grade. One or two comps remain references, not a firm benchmark. A subjective budget may be offered with its reasoning, clearly separated from the formula.
- Score an auction at a stated maximum purchase price (for example, 7/10 at or below $X), not at today's low bid. If there is no defensible ceiling, label the score as tracking priority only, pending review, not a buy recommendation.
- Keep Excellent or damaged raw listings under review. The condition category alone does not prove the exact defect, but do not apply near-mint benchmark prices unconditionally or promise a grading outcome. Inspect photos/description and explain any condition-adjusted judgment.
- Report confirmed opportunities, pending-review auctions, and passes separately. Always include benchmark evidence or the explicit reason it is unavailable, and the reason for each score.
- Verify active detail pages for actionable candidates immediately before reporting. No bidding, buying, offers, account watchlist changes, or reminder scheduling is implied by a research request.

## Saved state

The [2026-12-17 auction pool](auction-watch-20261217.json) is a dated starting point for this user's next scan, not a live listing feed. Refresh every price, status and deadline before reuse. Its subjective limits and unresolved entries must retain their labels. Saving a pool does not schedule notifications; report whether reminders actually exist.
