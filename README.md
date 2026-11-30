# Woolworths-Sales-Dashboard
This project is a Power BI report built for marketing and store-operations stakeholders of a retail loyalty program. It models customers and transactions in a relational data model and tracks member growth, points earned and redeemed, redemption rate, outstanding points liability and store performance. To make the report easy to explore without Power BI, I also built a single-file interactive HTML version of the dashboard that anyone can open in a browser.

<img width="1211" height="681" alt="Screenshot 2026-11-30 114629" src="https://github.com/user-attachments/assets/9716bf2f-937d-4a8a-a394-07d7d315f16d" />

## Business Problem
Loyalty programs only pay back if members earn and redeem points. The questions this dashboard answers:

- How large is the member base, and how did it grow?
- Are members engaging (transactions, spend, redemption), and is that changing year on year?
- How much points liability is outstanding?
- Which stores, redemption options and members drive activity?
- Does membership status actually predict customer behaviour?

## Dataset
Two related tables, joined on `customer_id`:

| Table | Rows | Key fields |
|---|---|---|
| Customers | 10,000 | `customer_id`, `full_name`, `registration_date`, `membership_status` |
| Transactions | 105,508 | `transaction_id`, `customer_id`, `transaction_date`, `transaction_amount`, `points_earned`, `points_redeemed`, `redemption_type`, `store_location` |

**Coverage (Checked before any work):**

| Data | Period | Complete? |
|---|---|---|
| Customer registrations | Jan to Nov 2023 | No, December 2023 is missing |
| Transactions | Jan 2024 to Dec 2025 | Yes |

Registrations and transactions do not overlap. Because of this, **Year wise comparison is only for 2025 vs 2024**.

## Dashboard features
- **Year slicer** (All / 2024 / 2025) filters the page.
- **7 KPI cards:** Customers, Transactions, Points earned, Points redeemed, Transaction amount, Redemption rate, Outstanding points liability. On 2025 each card shows the change vs 2024.
- **Trend row:** Registrations by month, points earned vs redeemed, redemption rate by month, transactions per customer by month.
- **Breakdown row:** Top 5 stores by points earned (Treemap), Points redeemed by types, Customers by membership status, Average transaction value by status.
- **Detail row:** Top 10 customers by points redeemed, Store locations scatter (points earned vs redeemed).

| KPI | Definition |
|---|---|
| No. of Customers | All: all 10,000 registered customers. 2024 / 2025: Distinct customers who transacted that year |
| No. of Transactions | Sum of transactions |
| Points Earned / Redeemed | Sum of `points_earned` / `points_redeemed` |
| Transaction Amount | Sum of `transaction_amount` |
| Redemption Rate | Points redeemed ÷ points earned |
| Outstanding Points Liability | Cumulative points earned − Cumulative points redeemed as at the end of the selected period. Dollar estimate uses $1.004 per point, derived from `redemption_value` ÷ `points_redeemed` |
| Transactions per customer | Monthly transactions ÷ distinct customers transacting that month |

## Key insights
**Headline numbers (Jan 2024 to Dec 2025):** 10,000 customers, 105,508 transactions, $31.19M spend, 31.14M points earned, 0.77M redeemed.

1. **Redemption is very low: 2.48% of earned points were redeemed** - Only 5.2% of all transactions include a redemption, and just **41.5% of customers have redeemed at least once**. Roughly 6 in 10 members have never used their points.
2. **Points liability is large: about 30.4M points, roughly $30.5M** at the observed redemption value. That is close to the entire two-year spend of $31.2M, so the valuation assumption matters a lot (see data notes).
3. **2025 was flat against 2024 on every engagement measure** - Active customers 9,931 vs 9,937, transactions +0.1%, spend −0.1%, points earned −0.1%. Redeemed points fell **2.4%** and the redemption rate slipped from 2.51% to 2.45%.
4. **Redemption rate is stable but has a seasonal range** - Monthly rates sit between 1.99% (Mar 2024) and 2.87% (Nov 2024), with a pre-Christmas lift in November 2024.
5. **Redemption demand is concentrated in one reward type** - Shopping Discount is 70% of redeemed points, Fuel Discount 20%, Qantas Points 6% and Donation 4%.
6. **Membership growth came in one burst** - Registrations ran at about 165 per month from Jan to Jun 2023, then jumped to roughly 1,700 to 1,900 per month from Jul to Nov 2023. About 90% of the member base joined in those five months, which points to a launch or campaign event.
7. **Membership status does not predict behaviour** - Average transaction value is $295.74 (Active), $294.79 (Suspended) and $293.87 (Inactive), within 0.6% of each other. Inactive and Suspended members also transact about 10.4 to 10.8 times each over the period, the same as Active members. Either status is not being kept up to date or the labels do not reflect real activity.
8. **Stores perform almost identically** - Points earned per store range only from 2.81M to 2.86M. Redemption rate varies a little more, from 2.31% (Hornsby) to 2.60% (Sydney).
9. **The program is not reliant on a few big members** - The top 10% of customers account for 17% of spend, and the top 10 redeemers hold just 1.2% of redeemed points.
10. **Disparity between Store Locations in Points Earned & Redeemed** - Certain places like Sydney have high points redemption but low points earned, whereas certain places like Chatswood & Liverpool have high points earned but low redemption. However, there are exception to this since Blacktown & Manly has both high points earned & redeemed and Hornsby have both low points earned & redeemed. 

## Business recommendations

| Priority | Recommendation | Evidence | Suggested success metric |
|---|---|---|---|
| 1 | **Run a redemption activation campaign** aimed at the 5,850 customers who have never redeemed through reminders, "you have $X points waiting" messaging, easy first-redemption offers | 58.5% never redeemed & 2.48% redemption rate | Reduce Non-redeemers who redeem within 90 days; redemption rate toward a target agreed with Finance |
| 2 | **Agree a liability management plan with Finance** - Confirm point value, expiry rules and breakage assumptions, and report liability monthly | ~30.4M points outstanding, up from 15.2M at end of 2024 | Liability growth rate vs spend growth |
| 3 | **Diversify the reward catalogue** - Test bonus-value or limited-time offers on Fuel, Qantas and Donation to balance the 70% Shopping Discount skew | Reward mix 70/20/6/4 | Share of redemptions outside Shopping Discount |
| 4 | **Time promotions around the seasonal peak** - Build on the November lift with pre-Christmas redemption pushes and trial a quieter-period campaign (the low was March) | Monthly redemption rate 1.99% to 2.87% | Redemption rate in off-peak months |
| 5 | **Fix membership status governance** - Re-define Active / Inactive / Suspended using recent transaction behaviour, then re-segment them | Inactive and Suspended members seems to spend and transact like Active ones
| 6 | **Re-open acquisition with a plan** - The base has been flat since the 2023, hence testing a second acquisition push and track cohort quality
| 7 | **Share store best practice** - Study Sydney, Blacktown and Parramatta (Highest redemption rates) and Hornsby and Liverpool (Lowest Redmption Rate) before rolling out in-store prompts | Store redemption rate 2.31% to 2.60%

## Data quality notes and Assumptions
- **Missing December 2023 registrations**, and no transactions before Jan 2024.
- **Point value** is inferred from the `redemption_value` column (about $1.004 per point, effectively 1 point per $1 spent and 1 point = $1). This implies a very generous reward rate, so confirm the real valuation.
- **Membership status** is a single snapshot with no history, so it cannot be tied to the status at the time of each transaction.
- The **Avg transaction value by status** visual is deliberately all-time and does not respond to the Year slicer.
- Findings are **descriptive**. They show what happened, not why, and no causal claims are made.

## Disclaimer
This is an independent portfolio project. It is not affiliated with, endorsed by or produced for Woolworths Group or Everyday Rewards. Woolworths and Everyday Rewards names and logos are trademarks of their respective owners and are used here for illustration only.
