# Agents and operators

An **operator** owns a Safe account and decides what an agent may spend. The **agent** holds its own signer key and
pays from a small float that the policy refills. Everything below is on Robinhood Chain.

## Set up from the dashboard

Open [Dashboard, Agents](https://aphrodel.me/dashboard/agents) with your wallet.

1. **Create a Safe.** Two confirmations: the Safe (1-of-1, your wallet as owner) and its preparation for Aphrodel, which
   installs the Safe7579 adapter and `AphrodelPolicyModule`.
2. **Register an identity.** One confirmation registers an ERC-8004 agent ID owned by your wallet.
3. **Bind identity.** Ties the agent ID to the Safe, so payments from this account count for this agent.
4. **Generate a signer.** The key is made in your browser. Save the key file before you go on: it holds the signer key,
   the account, the agent ID, the module and an RPC.
5. **Pick caps and open the session.** Presets, per token:

   | Preset | Per payment | Per day | Float ceiling |
   | :--- | ---: | ---: | ---: |
   | Small | 1 USDG | 10 USDG | 5 USDG |
   | Standard | 10 USDG | 50 USDG | 20 USDG |
   | Large | 100 USDG | 500 USDG | 200 USDG |

   You also set the policy expiry, the calls the signer may make (none by default: the float then only funds x402
   payments) and the increase delay (1 hour minimum, up to 30 days).
6. **Fund it.** Add USDG to the account and send the signer a little ETH for gas. 0.0002 ETH covers about 60 float
   top-ups at today's gas price.
7. **Verify the agent** (optional, 5 USDG). Payer checks then report the agent as verified, and Aphrodel's attesters
   probe its registration and endpoints every week.

## How the policy holds

- The signer moves funds only through the module. `topUp` refills its float up to the float ceiling, within the per
  payment and daily caps; days are UTC.
- `execute` reaches only the targets and function selectors you allowed. Approvals, permits, transfers of the account's
  tokens, Safe modules and grants that would let anyone pull funds later are refused, whatever the policy says.
- Lowering a cap, pausing, resuming and revoking take effect in the same block. Raising a cap is proposed first and
  applies after the increase delay, so anyone reading the agent sees the change coming.
- Up to 8 tokens and 32 allowed targets per session. One signer belongs to one session.

## Pay from the agent

Put the key file's values in the agent's environment and use the SDK:

```ts
import { agentFromEnv } from "@aphrodel/sdk";

const agent = agentFromEnv();                       // APHRODEL_SIGNER_KEY, APHRODEL_ACCOUNT, APHRODEL_AGENT_ID, ...
const res = await agent.x402Fetch("https://api.example.com/forecast");
```

`x402Fetch` reads the 402 terms, refills the float through the module if it is short, signs the EIP-3009 authorization
and repeats the request. A payment above the caps is refused before anything is sent.

## Prefer a script

```ts
import { signSessionConsent, operatorCalls, type Policy } from "@aphrodel/sdk";

const policy: Policy = {
  caps: [{ token: USDG, perTx: 1_000_000n, perDay: 10_000_000n, floatMax: 5_000_000n }],
  targets: [],
  validUntil: expiry,
  increaseDelay: 3600,
};
const consent = await signSessionConsent(signer, { chainId: 4663, module, account, agentId, policy });
const data = operatorCalls.openSession(agentId, signer.address, policy, consent);
// submit `data` to the module from the Safe (execTransaction)
```

## Check a payment before it is signed

`preflight()` runs what an agent is about to do against its session at the current block: 1 to 10 steps (a top up, an
allowed call, an x402 payment), simulated together from the session signer, so a top up counts toward the day's cap
before the payment that follows it. Each step comes back with the rule that would refuse it, in a sentence. Nothing is
signed or sent and no key is needed, so a merchant can preflight a payer's signer too.

```ts
import { preflight } from "@aphrodel/sdk";

const p = await preflight(publicClient, module, signer, [
  { kind: "pay", token: USDG, amount: 500_000n, payTo: merchant },
]);
if (!p.ok) console.log(p.results.find((r) => !r.ok)?.sentence);
```

The same run is under "Test a payment" in [Dashboard, Agents](https://aphrodel.me/dashboard/agents), and in the MCP
tool `aphrodel_preflight`.

## Check the payee before paying

Before paying an x402 resource, the agent can read the payee's public security card: the resource's site, or a
contract address. The answer carries the card's overall security score and word, and its open critical and high
findings. A payee that fails the rule is refused before anything is signed or topped up.

```ts
import { checkPayee } from "@aphrodel/sdk";

const card = await checkPayee("https://api.example.com/v1/report");
// card.found, card.score, card.word, card.critical, card.high

// or let the agent refuse by itself (throws PayeeRefused)
await agent.x402Fetch(url, {}, { payee: { rule: { minScore: 60, maxCritical: 0, maxHigh: 0 } } });
```

| Rule | Refuses |
| :--- | :--- |
| `maxCritical` (default 0) | A payee with more open critical findings |
| `maxHigh` | A payee with more open high findings |
| `minScore` | A payee scored under this number |
| `requireCard` | A payee with no card |

Over HTTP: `GET https://api.aphrodel.me/v1/payee/check?input=https://api.example.com`. In the MCP server,
`aphrodel_check_payee` reads a card, and `APHRODEL_PAYEE_CHECK=1` makes `aphrodel_pay_x402` apply the rule set by
`APHRODEL_PAYEE_MIN_SCORE`, `APHRODEL_PAYEE_MAX_CRITICAL`, `APHRODEL_PAYEE_MAX_HIGH` and `APHRODEL_PAYEE_REQUIRE_CARD`.
The same check is under "Test a payment" in [Dashboard, Agents](https://aphrodel.me/dashboard/agents).

## Pay per use through a channel

For an API called many times, the agent can pay through an x402 `batch-settlement` channel instead of one transfer per
call. It deposits USDG once into the x402 batch settlement contract (`0x4020074e9dF2ce1deE5A9C1b5c3f541D02a10003`, the
same address on every chain), then signs a cumulative voucher with each request. The deposit comes from the float,
inside the session caps, and is never larger than the limit the operator sets.

```ts
const res = await agent.x402Fetch(url, {}, { channel: { maxDeposit: 1_000_000n } }); // at most 1 USDG per channel
```

In the MCP server, `APHRODEL_CHANNEL_MAX_DEPOSIT=1` pays channel offers the same way. Unclaimed funds come back by a
refund from the merchant, or by a timed withdrawal the signer starts and finishes after the channel's delay; vouchers
the merchant claims before then stay paid. Channels opened through Aphrodel are listed at
`GET https://api.aphrodel.me/v1/x402/channels?payer=<signer>`.

## Ask the owner for more room

When a payment would pass the caps, the agent asks its owner instead of retrying:

```ts
import { requestApproval } from "@aphrodel/sdk";

const { path } = await requestApproval(agent.wallet, { apiUrl: "https://api.aphrodel.me", chainId: 4663 }, {
  kind: "increase",                                  // or "topup" (with amount) or "resume"
  token: USDG,
  perTx: 5_000_000n, perDay: 50_000_000n, floatMax: 20_000_000n,
});
// send `https://aphrodel.me${path}` to the owner
```

| Kind | What the owner approves |
| :--- | :--- |
| `increase` | Higher caps for one token; the raise then waits the policy's increase delay |
| `topup` | Sending an amount of a capped token from the owner's wallet into the account |
| `resume` | Resuming a paused session |

The session signer signs the request (EIP-712, numbers and addresses only). The API checks the signer's session, builds
the owner's call itself and keeps the request for 24 hours under a short link. The approval page shows the change in
sentences with a fresh simulation, and offers the transaction only to the wallet that owns the account. MCP clients use
`aphrodel_request_increase`, `aphrodel_request_topup` and `aphrodel_request_resume`, or the `ask_for_more_room` prompt.

## Alerts

The owner of an account can hear about its agents the moment something happens. In
[Dashboard, Agents](https://aphrodel.me/dashboard/agents), under Alerts, enter the account, sign one message from the
owner's wallet (the sign-in lasts 24 hours) and add a webhook with the events it should receive:

| Event | When |
| :--- | :--- |
| `approval-requested` | An agent asks its owner for more room |
| `raise-proposed` | A raise of the caps is proposed on chain |
| `raise-applied` | A proposed raise is applied |
| `session-paused` | A session is paused |
| `session-revoked` | A session, or every session of the account, is revoked |
| `daily-80` | An agent reaches 80% of a token's daily cap |
| `endpoint-down` | An agent's registered endpoints stop answering |

An account holds up to five channels, and Test sends a sample alert that arrives within a few seconds. Each delivery is a JSON `POST` signed with
the channel's secret, which is shown once when the channel is made. The `x-aphrodel-signature` header is
`t=<unix time>,v1=<HMAC-SHA256 of "<t>.<raw body>">`; a retry keeps the same `id`, so a receiver can drop repeats.

```ts
import { verifyAlertSignature } from "@aphrodel/sdk";

const ok = await verifyAlertSignature(process.env.ALERT_SECRET!, req.headers["x-aphrodel-signature"], rawBody);
// false for a wrong secret, a changed body, or a timestamp older than five minutes
```

## Share an agent card

Every active agent has a card at `https://aphrodel.me/card/<account>/<agentId>`: its status, whether it is verified,
and its caps per payment, per day and in float, read from the lens when the page is opened. The link carries a share
image drawn from the same read, and the agent page has a Share on X button.

