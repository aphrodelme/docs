# Merchants

Sell API calls, data or tools to agents and take x402 payments in USDG.

## Your payment address

Each merchant wallet has exactly one payment address, made by `MerchantSplitterFactory` and known before it exists.
Open [Dashboard, Merchant](https://aphrodel.me/dashboard/merchant) to see it and create it (one transaction), or read it
from `GET https://api.aphrodel.me/v1/merchants/<your wallet>`.

## Charge with x402

Point your x402 middleware at the Aphrodel facilitator, `https://api.aphrodel.me/v1/x402`, and set `payTo` to your
payment address:

```json
{
  "scheme": "exact",
  "network": "eip155:4663",
  "asset": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168",
  "amount": "10000",
  "payTo": "0xYOUR_PAYMENT_ADDRESS",
  "maxTimeoutSeconds": 300,
  "extra": { "assetTransferMethod": "eip3009", "name": "Global Dollar", "version": "1" }
}
```

Your server calls `POST /v1/x402/verify` before it serves the request and `POST /v1/x402/settle` to collect, both with
`{ x402Version: 2, paymentPayload, paymentRequirements }`. The facilitator settles an authorization that is still valid
for at least 120 seconds; with `maxTimeoutSeconds: 300` there is room for the request in between.

To know who paid, read the payer: see [Payer checks](checks.md).

## Forwarding

Payments collect at your payment address. Aphrodel's keeper forwards the balance to your wallet once it reaches 10 USDG
or a day has passed, and any wallet, yours included, can call `forward(token)` whenever it likes; the dashboard's
**Send USDG to wallet** does it in one click. Each forward keeps 0.2% for Aphrodel.

## Profile

A public name, link and short description for your merchant record, saved with a wallet signature (no transaction, no
gas) from the dashboard or `POST /v1/merchants/profile`.
