# Contracts

All on Robinhood Chain (chain ID 4663). Sources, tests and a byte-for-byte rebuild are in
[Aphrodelme/contracts](https://github.com/Aphrodelme/contracts); ABIs in [Aphrodelme/interfaces](https://github.com/Aphrodelme/interfaces).

| Contract | Address | Does |
| :--- | :--- | :--- |
| AphrodelPolicyModule | [`0x3f496403eda144bc6506cbf95c763f2cc6fe577a`](https://robinhoodchain.blockscout.com/address/0x3f496403eda144bc6506cbf95c763f2cc6fe577a) | Sessions, caps and allowed calls for agent signers on a Safe |
| AphrodelAttestor | [`0x96fa1422b5f03ca038b71a4320a8f821f00af97d`](https://robinhoodchain.blockscout.com/address/0x96fa1422b5f03ca038b71a4320a8f821f00af97d) | Verification fee, attestations, the check signer |
| AphrodelLens | [`0xe76aec51f2e5f8a9919d7b2bd11fdb2aba71f752`](https://robinhoodchain.blockscout.com/address/0xe76aec51f2e5f8a9919d7b2bd11fdb2aba71f752) | The reading of a paying address |
| AphrodelTreasury | [`0x809a953a20332375661b0fd9afdeb2de200a899e`](https://robinhoodchain.blockscout.com/address/0x809a953a20332375661b0fd9afdeb2de200a899e) | Receives fees and packs in USDG |
| MerchantSplitterFactory | [`0x1b695dAf73e2102F491E4F00E5E4D77230Cfaf3d`](https://robinhoodchain.blockscout.com/address/0x1b695dAf73e2102F491E4F00E5E4D77230Cfaf3d) | Merchant payment addresses, 0.2% |
| X402Permit2Proxy | [`0x13e8808574dEd21359F9587fFf5E0Aa0376E5Ce6`](https://robinhoodchain.blockscout.com/address/0x13e8808574dEd21359F9587fFf5E0Aa0376E5Ce6) | x402 over Permit2 |
| DataProviderRegistry | [`0x79169053E1126882e40cebe79EAF39520A50fC99`](https://robinhoodchain.blockscout.com/address/0x79169053E1126882e40cebe79EAF39520A50fC99) | Data provider listings |
| MerchantSplitterFactory (data) | [`0xc2610c4BEDc910BB4724E7fB907b805f14b3d669`](https://robinhoodchain.blockscout.com/address/0xc2610c4BEDc910BB4724E7fB907b805f14b3d669) | Data provider payment addresses, 1% |
| RewardPool | [`0x183c3688ef988Eb3d189eEb6206D0713600Fb9C5`](https://robinhoodchain.blockscout.com/address/0x183c3688ef988Eb3d189eEb6206D0713600Fb9C5) | Holds the USDG that achievements pay out |
| AphAchievements | [`0x67Cf2a78F714dDe5ec7184A71770883bd4F68A1c`](https://robinhoodchain.blockscout.com/address/0x67Cf2a78F714dDe5ec7184A71770883bd4F68A1c) | The Achievement Board: achievements, claims, recipients |
| VerifiedAgentVerifier | [`0x4f8324571128977f089e75be0b262bb394c25867`](https://robinhoodchain.blockscout.com/address/0x4f8324571128977f089e75be0b262bb394c25867) | Confirms a claimant owns an agent Aphrodel verified |
| JobAchievementVerifier (hire) | [`0x1d78c4B8D51b5C203DC282DbFA24635ed620369E`](https://robinhoodchain.blockscout.com/address/0x1d78c4B8D51b5C203DC282DbFA24635ed620369E) | Confirms a claimant hired and paid a verified agent through the job escrow |
| JobAchievementVerifier (review) | [`0xb3d6d5eA793FAFdFE124929B37c6FcD62adaB9fe`](https://robinhoodchain.blockscout.com/address/0xb3d6d5eA793FAFdFE124929B37c6FcD62adaB9fe) | The same check, plus a review of that agent from the claimant |
| TemplateMarketUsdg | [`0xD1Dc4d984a0A2E81E8FdF7C2420f00594615eea8`](https://robinhoodchain.blockscout.com/address/0xD1Dc4d984a0A2E81E8FdF7C2420f00594615eea8) | Policy template listings and USDG sales, 20% to the treasury |
| AphrodelJobEscrow | [`0xee671Cfaee03bb9Eb5E7FB3507C48B7985ee4f8e`](https://robinhoodchain.blockscout.com/address/0xee671Cfaee03bb9Eb5E7FB3507C48B7985ee4f8e) | One job between agents: funded price, delivery, accept or dispute, refund after the deadline; 0.2% fee |
| AphrodelTabs | [`0x95986CdED88C60875735375B31c4270b67d8721C`](https://robinhoodchain.blockscout.com/address/0x95986CdED88C60875735375B31c4270b67d8721C) | Pay-later tabs backed by an operator's USDG bond; 0.2% fee |
| AphrodelSlhDsaVerifier | [`0xcCb1Aeda3349153f62e3Fc0B70748E72378D443d`](https://robinhoodchain.blockscout.com/address/0xcCb1Aeda3349153f62e3Fc0B70748E72378D443d) | SLH-DSA-SHA2-128s signature verifier |
| AphrodelQuantumCanary | [`0x7b51f6e9CA836A1CCB36FcFc86B50824A99309D6`](https://robinhoodchain.blockscout.com/address/0x7b51f6e9CA836A1CCB36FcFc86B50824A99309D6) | Trips for good on any sign a keyless address's ECDSA key was used |
| AphrodelPqCosigner | [`0xAb39f581C125Cb1CD5dAf49288E33664FC511049`](https://robinhoodchain.blockscout.com/address/0xAb39f581C125Cb1CD5dAf49288E33664FC511049) | Quantum-safe second owner of a Safe, signing with SLH-DSA |
| AphrodelShield | [`0x414685B04C13a06Bb36dbec2010B4B7105EDbe4f`](https://robinhoodchain.blockscout.com/address/0x414685B04C13a06Bb36dbec2010B4B7105EDbe4f) | Shield: a private USDG balance, 0.5% deposit and 0.5% withdrawal fee |
| HonkVerifier (Shield) | [`0x79d61ee5d41cbd383e3a44713c857a02e099906e`](https://robinhoodchain.blockscout.com/address/0x79d61ee5d41cbd383e3a44713c857a02e099906e) | Checks Shield's zero-knowledge proofs |

## Check them yourself

```bash
git clone --recurse-submodules https://github.com/Aphrodelme/contracts && cd contracts
node script/reproduce.mjs        # rebuilds every deployed contract and compares it with the chain
```

[Aphrodelme/verify](https://github.com/Aphrodelme/verify) also checks the live parameters and the API against the chain.
