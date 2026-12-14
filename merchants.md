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

## Receipts

Every payment the facilitator settles comes back with a signed receipt (the x402 `offer-receipt` extension, EIP-712).
It names the network, the resource, the payer, the time and the settlement transaction, and it is signed by a check
signer that `AphrodelAttestor` lists on chain, so anyone can check who signed it without trusting the API.

```ts
import { FacilitatorApi, receiptOf, verifyReceipt, APHRODEL_MAINNET } from "@aphrodel/sdk";

const facilitator = new FacilitatorApi("https://api.aphrodel.me");
const settled = await facilitator.settle({ x402Version: 2, paymentPayload, paymentRequirements });
const receipt = receiptOf(settled) ?? (await facilitator.receipt(settled.transaction as `0x${string}`)).receipt;

const check = await verifyReceipt(publicClient, APHRODEL_MAINNET.attestor, receipt, { onChain: true });
// { ok: true, signer: "0x..." } once the signer is listed and the transaction succeeded
```

`GET /v1/x402/receipts/<transaction>` returns the same receipt later. Anyone can paste a transaction hash or a receipt
file into [aphrodel.me/verify](https://aphrodel.me/verify) to check it in the browser.

## Get found by agents

Aphrodel's facilitator answers the x402 Bazaar list at `GET https://api.aphrodel.me/v1/x402/discovery/resources` and its
search at `GET https://api.aphrodel.me/v1/x402/discovery/search?query=weather`. To be listed, declare your endpoint with
the Bazaar extension in its 402, next to `accepts`:

```ts
import { declareDiscoveryExtension } from "@x402/extensions";

const extensions = declareDiscoveryExtension({
  method: "GET",
  input: { city: "Lisbon" },
  output: { example: { tempC: 17 } },
});
```

Once a payment to the endpoint settles through Aphrodel, the facilitator fetches your live 402 and lists the endpoint
when that 402 names the same payment address with the Bazaar extension. The listing uses the description and price your
402 gives, and follows it as you change them. An endpoint leaves the list 30 days after its last settled payment.

Merchants with a profile and USDG payments settled in the last 30 days are listed at
`GET https://api.aphrodel.me/v1/merchants/active` and on [aphrodel.me/merchants](https://aphrodel.me/merchants).

## Forwarding

Payments collect at your payment address. Aphrodel's keeper forwards the balance to your wallet once it reaches 10 USDG
or a day has passed, and any wallet, yours included, can call `forward(token)` whenever it likes; the dashboard's
**Send USDG to wallet** does it in one click. Each forward keeps 0.2% for Aphrodel.

## Profile

A public name, link and short description for your merchant record, saved with a wallet signature (no transaction, no
gas) from the dashboard or `POST /v1/merchants/profile`.
