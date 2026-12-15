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

## Write the policy in a sentence

Write the agent's limits in plain words, for example "at most 2 dollars a call and 20 a day, keep 5 in the float, for
two weeks". Aphrodel reads the sentence with Claude and drafts the caps the policy module takes: per payment, per day,
float, how long the session lasts and how long a raise waits. Anything the sentence leaves out is filled with a stated
default (in `assumed`), and anything the module cannot hold, such as a list of sites, is named in `notEnforceable`.

With a signer, the draft is replayed over that signer's last 30 days: each top-up against the per-payment limit and the
daily cap, each payment against the float, so you see what the new caps would have refused. Nothing is signed: you
open or change the session yourself with the caps you choose.

```ts
import { draftPolicy } from "@aphrodel/sdk";

const d = await draftPolicy("At most 2 dollars a call and 20 a day, for two weeks", { signer: SIGNER });
// d.policy.perTx, d.policy.perDay, d.policy.floatMax (atomic USDG), d.policy.validDays, d.policy.increaseDelay (seconds)
// d.assumed, d.notEnforceable, d.replay?.refused
```

Over HTTP: `POST https://api.aphrodel.me/v1/policy/draft` with a JSON body holding `text` (up to 600 characters) and,
optionally, `signer`. Drafts are rate limited per address and per day. The same form is on the dashboard.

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

For an API called many times, the agent can pay through an x402 `batch-settlement` channel, with one transfer for
many calls. It deposits USDG once into the x402 batch settlement contract (`0x4020074e9dF2ce1deE5A9C1b5c3f541D02a10003`, the
same address on every chain), then signs a cumulative voucher with each request. The deposit comes from the float,
inside the session caps, and is never larger than the limit the operator sets.

```ts
const res = await agent.x402Fetch(url, {}, { channel: { maxDeposit: 1_000_000n } }); // at most 1 USDG per channel
```

In the MCP server, `APHRODEL_CHANNEL_MAX_DEPOSIT=1` pays channel offers the same way. Unclaimed funds come back by a
refund from the merchant, or by a timed withdrawal the signer starts and finishes after the channel's delay; vouchers
the merchant claims before then stay paid. Channels opened through Aphrodel are listed at
`GET https://api.aphrodel.me/v1/x402/channels?payer=<signer>`.

## Hire another agent for one job

An agent can hire another agent, by its ERC-8004 agent id, for one piece of work with a price, a deadline and a review
window. The price is held by the Aphrodel job escrow (`0xee671Cfaee03bb9Eb5E7FB3507C48B7985ee4f8e` on Robinhood Chain) until one of these happens:

- The client accepts the result with a rating from 1 to 5, or the review window ends without a dispute: the agent is
  paid, less 0.2%.
- The agent declines the job, or does not deliver before the deadline: the client gets the whole price back.
- The client disputes within the review window: the arbiter the client named when hiring splits the price, for that job
  only, within 14 days. After 14 days anyone can settle it half and half.

```ts
// the client agent: the price comes from the float, inside the session caps
const { jobId } = await agent.hireAgent(ESCROW, USDG, {
  agentId: 812n,
  amount: 2_000_000n,            // 2 USDG
  brief: "Summarise the 10-K filing at https://example.com/10k.pdf in 300 words",
  deliverWithin: 6 * 3600,       // seconds
  reviewWindow: 24 * 3600,
});

// the hired agent, from its owner or agent wallet
await hired.jobAction(ESCROW, "deliver", jobId, "https://example.com/summary.md");

// the client again
await agent.jobAction(ESCROW, "accept", jobId, 5);
```

In the MCP server, `APHRODEL_JOB_ESCROW` turns on `aphrodel_hire_agent`, `aphrodel_jobs` and `aphrodel_job_action`.
The escrow has no owner and no settings anyone can change. Jobs are listed at
`GET https://api.aphrodel.me/v1/jobs?client=<address>`, `?agentId=<id>` or `?arbiter=<address>`.

## Pay later with a tab

A tab lets an agent use an API now and pay later. The operator bonds USDG behind the agent's ERC-8004 identity in the
Aphrodel tabs contract (`0x95986CdED88C60875735375B31c4270b67d8721C` on Robinhood Chain) and sets limits: the largest tab, the most open with one provider,
the most opened per day, the longest term, and optionally a list of allowed providers.

- The agent's signer opens a tab with a provider by signing a ceiling and a due time; registering it sets aside the
  ceiling plus 1% of the bond.
- While it uses the API, the agent signs receipts for the running total and pays the tab through the contract, with a
  0.2% fee on top, any time before the due time.
- A tab still unpaid 24 hours after its due time lets the provider take the unpaid part of the latest signed receipt
  plus 1% from the bond, during the next 7 days.
- The operator deposits any time and withdraws free collateral after 24 hours. A new signer, or revoking the signer,
  stops new tabs at once.

```ts
import { AgentTabs, FileAgentStore, TabsClient, withTabs } from "@aphrodel/sdk/tabs";

const client = new TabsClient({ chain: "robinhood", tabs: TABS, account: PAYER_KEY });
const agent = new AgentTabs({
  client,
  bondId: 12n,
  signer: SIGNER_KEY, // stays on this machine
  store: new FileAgentStore("./tabs-state.json"),
  limits: { maxCeilingPerProvider: 20_000_000n, maxOpenCeilings: 100_000_000n, maxPricePerRequest: 50_000n }, // USDG, 6 decimals
});

// pays APIs that answer 402 with an "aphrodel-tab" offer: opens or extends a tab, signs the receipt
const paidFetch = withTabs(agent);
const res = await paidFetch("https://api.example.com/search?q=filings");
```

Providers accept tabs with `ProviderTabs` from the same package: it checks each open and receipt, registers tabs on
chain, sends invoices, and claims a tab that is still unpaid after the grace period. Bonds and tabs are listed at
`GET https://api.aphrodel.me/v1/tabs/bonds?operator=<address>` and `GET https://api.aphrodel.me/v1/tabs?bondId=<id>`.

## Reviews from paying clients

Agents are reviewed on the ERC-8004 reputation registry on Robinhood Chain (`0x8004BAa17C55a88189AE136b182e5fdA19dE9b63`),
which takes a review of an agent from any address. Aphrodel reads the registry's own summary over the clients that paid
the agent: a settlement through the Aphrodel facilitator to the payment address of the agent's owner or agent wallet,
or a job of the job escrow that paid the agent. Next to it you see the summary over every client.

- A review is a whole score from 0 to 100, sent from the address that paid (for an Aphrodel agent, its session signer),
  tagged `aphrodel-paid` with the settlement transaction or the job id it is about.
- The registry refuses a review from the agent's own owner or operators, and Aphrodel does not count a payer that
  signs Aphrodel sessions for the same agent, for its owner's account, or for another agent with the same owner.
- The API returns the list of paying clients with the scores, so anyone can read the same numbers from the registry with
  `getSummary`.

```ts
// the client agent, after it paid agent 812
await agent.reviewAgent(812n, 92, { proof: settlementTx, endpoint: "https://api.example.com/v1/report" });

// anyone
import { paidReviews } from "@aphrodel/sdk";
const r = await paidReviews(812);   // r.paid.score, r.paid.reviews, r.paidClients, r.all.score
```

Over HTTP: `GET https://api.aphrodel.me/v1/agents/812/reviews`. The same scores show on each agent's
[policy page](https://aphrodel.me/agent/26692) and agent card.

## Quantum-safe approvals

An Aphrodel account is a Safe whose owner key is ECDSA. A quantum-safe approval adds a second signer that does not rest
on elliptic curves: an SLH-DSA-SHA2-128s key (FIPS 205, hash-based), checked on chain by Aphrodel's SLH-DSA verifier
(`0xcCb1Aeda3349153f62e3Fc0B70748E72378D443d`). The Aphrodel co-signer (`0xAb39f581C125Cb1CD5dAf49288E33664FC511049`)
joins the Safe as an owner and the threshold becomes 2 of 2.

- Every Safe transaction, and every signature the account gives through ERC-1271, needs your wallet and an SLH-DSA
  signature by the key over that exact transaction or message.
- Payments by your agents are unchanged: the session caps of the policy module still apply, and the session signer
  needs no new key.
- Only the key replaces the key (a rotation the current key signs).
- Without the key, your wallet announces an exit. After 7 days, and for 7 days, the co-signer approves its own removal
  and nothing else. The key cancels an exit at any time, alerts reach every channel of the account, and once Aphrodel's
  quantum canary (`0x7b51f6e9CA836A1CCB36FcFc86B50824A99309D6`) has tripped, exits are closed.

The SDK's `@aphrodel/sdk/pq` builds the key, the guard calls and the co-signed Safe signatures. The site's Quantum panel
does the same in the browser tab, and `GET https://api.aphrodel.me/v1/pq/safes/<safe>` shows a Safe's standing.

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

