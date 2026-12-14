# Payer checks

When an agent pays you, its paying address is the signer of an Aphrodel session. You can read what stands behind it.

## Free: the reading on chain

`AphrodelLens.checkBySigner(payer)` on Robinhood Chain, or `GET https://api.aphrodel.me/v1/signers/<payer>`, or
[aphrodel.me/signer](https://aphrodel.me/signer) in a browser. It shows the account and agent, the session status, the
caps per token with what was spent today, the allowed calls, whether the account is a recognised Safe and whether
anything else has access to it, the pending cap increase if any, and verification.

## Signed: a payer check

With an API key (one wallet signature in [Dashboard, Credits](https://aphrodel.me/dashboard/credits)):

```bash
curl -H "authorization: Bearer $APHRODEL_API_KEY" https://api.aphrodel.me/v1/check/by-signer/0xPAYING_ADDRESS
```

or with the SDK, which also verifies the signature against the check signer `AphrodelAttestor` names on chain:

```ts
import { checkPayment } from "@aphrodel/sdk";

const v = await checkPayment(payer, process.env.APHRODEL_API_KEY);
if (v.ok) {
  // v.result.caps, v.result.status, v.result.verified, v.result.validUntil
}
```

A check adds the agent's latest endpoint probe and is signed with EIP-712 (domain `Aphrodel Check`, verifying contract
the attestor), so you can keep it as a record of what you saw when you served the request.

## Gate a payment before it settles

`payerGate` in the SDK reads the payer of an x402 payment with one free AphrodelLens read and returns `allow`, or the
reasons it refuses: not an agent signer, a session that is not active, a signer that also owns its account, or no cap for
the token being paid.

```ts
import { payerGate, payerGateMiddleware } from "@aphrodel/sdk";

const d = await payerGate(req.headers["payment-signature"]);
if (!d.allow) return res.status(403).json({ reasons: d.reasons });

// Express or Connect, before the x402 middleware that settles
app.use("/paid", payerGateMiddleware({ rules: { requireVerified: true } }));
```

Optional rules: `requireWithinFloat`, `requireVerified`, `requireEndpointsLive`, `requireDomainVerified`. Pass
`check: { apiKey }` to decide from a signed check instead and keep that check as your record.

## Verify a check

Paste a check at [aphrodel.me/verify](https://aphrodel.me/verify), or run it on your own machine:

```bash
npx github:Aphrodelme/verify ./check.json     # exit code 0 when it passes
npx github:Aphrodelme/verify 0xPAYING_ADDRESS  # the free on-chain reading
```

Both recover the signer under the `Aphrodel Check` domain on chain 4663 and the attestor (never the domain written in
the file), confirm `AphrodelAttestor` lists it as a check signer, and check the validity window.

## Fields

| Field | Meaning |
| :--- | :--- |
| `signer`, `account`, `agentId` | Who the reading is about |
| `status` | 0 none · 1 active · 2 paused · 3 revoked · 4 expired |
| `caps` | Per token: per payment and daily ceilings, float ceiling, spent today |
| `targetsHash` | A hash over the allowed calls, which the JSON also lists |
| `validFor` | The earliest moment the signer's authority could rise |
| `accountKind`, `otherAccountModules` | Whether the account is a recognised Safe, and whether anything else has access |
| `verified`, `endpointsLive`, `registrationValid`, `domainVerified` | Verification and the latest probe |
| `issuedAt`, `validUntil` | When the check was signed and how long it holds |

The caps count what this signer moves out of the account, in the listed tokens and in native ETH.

## Price

The first 1,000 checks each month are included. After that a check costs 2 credits (1 credit beyond 100,000 checks in a
month); a pack is 500 credits for 1 USDG, and the monthly plan is 49,500 credits over 30 days for 99 USDG.
