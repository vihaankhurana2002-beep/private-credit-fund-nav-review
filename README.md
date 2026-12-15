# Private credit fund: monthly NAV review

**The question:** does the fund administrator's NAV hold up, and is every investment paying on time?

**The setup:** a made-up US$20m Singapore private credit fund with three investments, tracked from September to November 2026:
- the coal trade from my [deal analysis](https://github.com/vihaankhurana2002-beep/coal-trade-finance-deal-analysis), US$4m;
- a Singapore property loan, US$6m, paying US$45k a month;
- a Malaysian trade-finance deal, US$5m, due 20 Nov.

I kept a full ledger, worked out the NAV each month myself, and checked it against the administrator's figure.

## What I found
- **The administrator's NAV was US$25,000 too high** (US$20,275,000 vs my US$20,250,000). The November management fee was owed but had been left out.
- **US$5.1m from the Malaysian deal was 10 days overdue.** That's a quarter of the fund. The NAV still counts it at full value, so it should stay provisional until recovery is confirmed.
- The coal trade repaid on time: US$4.15m on 14 Nov, US$120k profit after costs.
- **Three-month net profit:** US$250k, 1.25% on the US$20m.
- **US$9.2m, about 45% of the fund, sits idle in cash** at month end. That drags on returns, so the next question is where to put it to work.

| Month end | Closing NAV | Net profit | Return |
|---|---|---|---|
| Sep | 20,053,750 | 53,750 | 0.27% |
| Oct | 20,180,000 | 126,250 | 0.63% |
| Nov | 20,250,000 | 70,000 | 0.35% |

## Files
- [`fund-nav-model.xlsx`](fund-nav-model.xlsx), five tabs:
  - **Review:** the NAV check and each investment's payment status.
  - **Investments:** the register of the three deals.
  - **Transactions:** a 27-entry ledger, each entry split into cash, principal, receivable and fee effects.
  - **NAV:** monthly balances with a roll-forward check.
  - **Compliance:** a starter checklist for a Singapore VCC, with ACRA and MAS sources.
- [`monthly-fund-review.pdf`](monthly-fund-review.pdf): the one-page report, with the corrective actions.

## Limits
Everything is simulated. The NAV assumes full recovery, with no impairment, tax or FX. It's not audited and doesn't follow any official valuation standard.

## Related projects
- [coal-trade-finance-deal-analysis](https://github.com/vihaankhurana2002-beep/coal-trade-finance-deal-analysis): how the coal deal was assessed before funding.
- [bank-reconciliation-tool](https://github.com/vihaankhurana2002-beep/bank-reconciliation-tool): Python tool that matches the bank statement to the fund's ledger.

---
*Case study by Vihaan Khurana, NTU Mechanical Engineering with a Second Major in Entrepreneurship. All fund records are simulated.*
