# Customer segments and what to do with them

**For:** the marketing lead. **Data:** every purchase by 4,324 identifiable customers of an online gift wholesaler-retailer, 1 December 2010 to 9 December 2011, after removing cancellations, postage and fees. **"Today"** is 10 December 2011.

Every number below comes from the segment profile table in segmentation.ipynb (section 5). Figures are medians per customer unless they are shares.

## The five segments

| Segment | Customers | Share of customers | Share of revenue | Last order (days ago) | Orders | Spend | Customer for (days) |
|---|---|---|---|---|---|---|---|
| Loyal regulars | 607 | 14.0% | 62.1% | 9 | 11 | £4,018 | 362 |
| Steady occasional buyers | 1,126 | 26.0% | 20.6% | 52 | 4 | £1,178 | 302 |
| Promising newcomers | 515 | 11.9% | 8.0% | 10 | 3 | £1,007 | 120 |
| New one-time buyers | 998 | 23.1% | 4.7% | 52 | 1 | £307 | 62 |
| Lapsed one-time buyers | 1,078 | 24.9% | 4.6% | 241 | 1 | £291 | 273 |

## One action per segment

- **Loyal regulars: protect them, don't discount them.** Give the 43 customers in this group who are among the shop's top 1% by spend a named account contact, and offer the whole group early access to new ranges. They already buy without incentives: 11 orders in a year, the last only 9 days ago. A discount would mostly give away margin on orders they would place anyway. With 62.1% of revenue here, losing even a few costs more than anything else on this page.
- **Steady occasional buyers: ask them back sooner.** Send reorder reminders and seasonal catalogues timed to their buying gap. They have stayed with the shop for most of the year (302 days) but have ordered only 4 times, the last 52 days ago. Their 20.6% of revenue would grow most from one more order each, not from a bigger basket.
- **Promising newcomers: make them regulars now.** Invite them into the trade or loyalty programme with a personal welcome. They arrived only 120 days ago and have already ordered 3 times and spent £1,007, the last order 10 days ago. That pattern looks like the loyal regulars' early months. They are also the least settled group, so this is the moment to win or lose them.
- **New one-time buyers: get the second order.** Send a time-limited offer on their next order in the coming weeks. They bought once, for £307, 52 days ago. A second order is the step that separates this group from the newcomers who stayed.
- **Lapsed one-time buyers: one cheap try, then stop spending.** Send one win-back email, and remove anyone who does not respond from paid campaigns. They bought once, for £291, 241 days ago. They are a quarter of all customers (24.9%) but 4.6% of revenue, so their share of the budget should match that.

## Recommendation, in one paragraph

Most of the business rests on a small group. **607 loyal regulars, 14.0% of customers, bring 62.1% of revenue**, and the 43 of them who are among the shop's top 1% by spend deserve personal attention rather than discounts. The best growth opportunity is the **515 promising newcomers (11.9%)**, who have placed 3 orders and spent £1,007 in their first 120 days: bring them into the loyalty programme now, while they are still forming the habit. Next come the **1,126 steady occasional buyers**, who bring 20.6% of revenue from only 4 orders each, and the **998 new one-time buyers** (one order of £307, 52 days ago), for whom a well-timed second-order offer is the single most useful message. Finally, stop spending paid marketing on the **1,078 lapsed one-time buyers**: they are 24.9% of customers, haven't bought for 241 days, and bring in 4.6% of revenue.

## When to re-segment

- **Re-assign customers monthly.** Recompute each customer's recency, orders, spend and tenure at the new "today", and place them in segments with the fitted model, so newcomers who reorder move up and regulars who go quiet are spotted early.
- **Refit the segments quarterly, and immediately if:**
  - any segment's share of customers moves by five percentage points or more between quarters;
  - the segments stop being stable when the data is resampled (the bootstrap check in the notebook);
  - the business changes how it sells: new product lines, a pricing change, or a change in how wholesale customers are handled.
- **Compare like with like:** this data ends just after the Christmas peak, when recency looks unusually good, so compare each refit with the same season of the previous year.
