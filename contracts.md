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

## Check them yourself

```bash
git clone --recurse-submodules https://github.com/Aphrodelme/contracts && cd contracts
node script/reproduce.mjs        # rebuilds every deployed contract and compares it with the chain
```

[Aphrodelme/verify](https://github.com/Aphrodelme/verify) also checks the live parameters and the API against the chain.
