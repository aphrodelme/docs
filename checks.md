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
