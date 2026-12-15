# Fees and prices

| What | Price | Paid to |
| :--- | :--- | :--- |
| Agent verification | 5 USDG | Aphrodel treasury |
| Payer checks | First 1,000 each month included; then 2 credits each, 1 credit beyond 100,000 a month | |
| Credit pack | 500 credits for 1 USDG | Aphrodel treasury |
| Monthly plan | 49,500 credits over 30 days for 99 USDG, 1,200 checks a minute | Aphrodel treasury |
| Merchant payments | 0.2% of each forward | Aphrodel treasury |
| Data call pack | 1,000 calls for 1 USDG | Aphrodel treasury |
| Data provider payments | 1% of each forward | Aphrodel treasury |
| Policy template sale | 20% of each sale; 80% goes to the creator | Aphrodel treasury |
| Shield deposit | 0.5% of the deposit | Aphrodel treasury |
| Shield withdrawal | 0.5% of the amount taken out | Aphrodel treasury |
| Gas | Robinhood Chain gas in ETH, paid by whoever sends the transaction | |

All USDG prices are read live from `GET https://api.aphrodel.me/v1/pricing`, `/v1/x402/supported`,
`/v1/data/x402/supported`, `/v1/community/config` and the contracts (`AphrodelAttestor.fee()`, each factory's fee, `AphrodelShield.depositFeeBps()` and `withdrawFeeBps()`).
