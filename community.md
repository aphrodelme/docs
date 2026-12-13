# Community

Two parts of Aphrodel are open to every wallet: the Achievement Board, which pays a fixed USDG reward from the Reward
Pool, and the policy template market, where operators sell ready-made agent policies for USDG. Both run on Robinhood
Chain; the contracts are listed in [Contracts](contracts.md).

## Achievements

Open [Community, Rewards](https://aphrodel.me/community/rewards). Each achievement pays the same USDG amount to each
wallet that completes it, in the order the wallets get there, straight from the Reward Pool to the claiming address.

| Achievement | Reward | Runs until | Claim |
| :--- | :--- | :--- | :--- |
| Verify your agent | 1 USDG per agent | 2027-02-28 10:14 UTC | Verify an ERC-8004 agent you own ([Agents and operators](agents.md), step 7), then claim with its agent ID |

`VerifiedAgentVerifier` confirms on chain that the agent is verified by `AphrodelAttestor` and that the claiming wallet
owns it. Each agent collects once. The live list, the pool and the recipients are at `GET /v1/community/rewards` and
`GET /v1/community/achievements/:id/recipients`.

## Policy templates

Open [Community, Templates](https://aphrodel.me/community/templates). A template is a JSON file with an agent's caps,
allowed targets, expiry and increase delay:

```json
{
  "format": "aphrodel-policy-template/1",
  "name": "Paid API caller",
  "chainId": 4663,
  "module": "0x3F496403EDa144Bc6506cbf95c763F2cc6FE577A",
  "policy": {
    "caps": [{ "token": "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168", "symbol": "USDG", "decimals": 6,
               "perTx": "500000", "perDay": "20000000", "floatMax": "5000000" }],
    "targets": [],
    "validDays": 30,
    "increaseDelay": 21600
  }
}
```

- **List.** Set a price between 1 and 1,000 USDG, paste the exact contents of the hosted file and give its https
  address. The listing stores the file's keccak256 hash.
- **Buy.** Pay in USDG from your wallet: 80% goes to the creator, 20% to the Aphrodel treasury, and the licence stays
  with the buying wallet.
- **Apply.** Check the hosted file against its listing hash before you apply the policy. The site shows a template's
  name only when its file matches the hash.

Aphrodel lists three to start, at 1 USDG each: [Paid API caller](https://aphrodel.me/templates/api-caller.json),
[Checkout agent](https://aphrodel.me/templates/checkout-agent.json) and
[Data pack buyer](https://aphrodel.me/templates/data-pack-buyer.json). Listings are at `GET /v1/community/templates`.
