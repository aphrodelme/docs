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
