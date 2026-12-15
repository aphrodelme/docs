# Shield

Shield keeps a USDG balance out of public view on Robinhood Chain. Deposit USDG into a private balance, pass it to
another Shield account, or take it out to any address. Every move after the deposit is a zero-knowledge proof built in
your browser and signed by your wallet, and the pool checks that proof on chain before any USDG moves.

## Use it from the app

1. Open [aphrodel.me/shield](https://aphrodel.me/shield) and connect a wallet on Robinhood Chain.
2. **Open Shield.** One wallet signature derives your Shield keys; it moves no funds. The first time, your wallet also
   registers your account on the pool, so other Shield accounts can send to you.
3. **Deposit.** Approve USDG for the pool, then deposit. Your private balance shows the amount after the 0.5% deposit
   fee.
4. **Send.** Enter the address of another registered account and an amount. The proof takes a few seconds in the
   browser; the receiver sees the note the next time they open Shield.
5. **Withdraw.** Enter any address and an amount, or take everything out. The withdrawal fee is 0.5% of the amount
   taken out.

## How it holds

- A balance is a set of notes. Each note is a Poseidon2 commitment in the pool's Merkle tree (depth 20). Its amount and
  owner are encrypted to the owner's viewing key; only the commitment is public.
- Spending a note publishes its nullifier, so a note is spent once.
- The `transact` circuit proves that the spent notes are in the tree and belong to the signer, that inputs equal the
  new notes plus the amount withdrawn and the fees, and that the owner's wallet signed this exact action with EIP-712
  (domain "Aphrodel Shield"). The signature is checked inside the proof, so a note moves only on its owner's signature,
  and the same proof cannot be used for another amount or recipient.
- Proofs are UltraHonk, checked on chain by `HonkVerifier`, which Barretenberg generates from the circuit. The circuit
  (Noir) is in [Aphrodelme/contracts](https://github.com/Aphrodelme/contracts) under `src/markets/r2/shield/circuit`.
- The pool has no owner and no setter. Its fees are fixed in the contract: 0.5% on deposits and 0.5% on withdrawals.
  They collect in the pool, and anyone can call `flushFees()` to pay them to the Aphrodel treasury.

## Read it

```bash
curl https://api.aphrodel.me/v1/r2/shield          # pool, asset, fees, notes and deposits so far
curl https://api.aphrodel.me/v1/r2/shield/events   # the pool's events, to rebuild your notes
```

| Contract | Address |
| :--- | :--- |
| AphrodelShield | [`0x414685B04C13a06Bb36dbec2010B4B7105EDbe4f`](https://robinhoodchain.blockscout.com/address/0x414685B04C13a06Bb36dbec2010B4B7105EDbe4f) |
| HonkVerifier | [`0x79d61ee5d41cbd383e3a44713c857a02e099906e`](https://robinhoodchain.blockscout.com/address/0x79d61ee5d41cbd383e3a44713c857a02e099906e) |

Both are verified on Sourcify and rebuild byte for byte with `node script/reproduce.mjs` in
[Aphrodelme/contracts](https://github.com/Aphrodelme/contracts).
