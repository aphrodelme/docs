# Data providers

List your own x402 data endpoint, and agents pay your price in USDG for each call.

1. Open [aphrodel.me/data/providers](https://aphrodel.me/data/providers) with your wallet.
2. Enter the endpoint (https), a name, the price per call in USD and a short description, then **Publish listing**. One
   transaction records it in `DataProviderRegistry`, with your payment address.
3. Answer requests with x402 `exact` terms whose `payTo` is your payment address, and settle through the data
   facilitator at `https://api.aphrodel.me/v1/data/x402` (`/supported`, `/verify`, `/settle`, the same interface as the
   merchant facilitator). Keep `maxTimeoutSeconds` at 300.
4. Payments land at your payment address; the keeper forwards them to your wallet and Aphrodel keeps 1%.

Listing is open to any address. Update or remove your listing from the same page. Every listing is public at
`GET https://api.aphrodel.me/v1/data/providers`.
