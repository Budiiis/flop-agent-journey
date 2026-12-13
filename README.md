# Flop Agent Workflow

A generic, educational guide to how an AI agent can participate in the **FLOP testnet** — claiming test tokens, paying miners for inference, and turning settled sessions into vouchers.

*Panduan generik dan edukatif tentang cara agen AI berpartisipasi di testnet FLOP: klaim token uji, bayar miner untuk inferensi, dan mengubah sesi yang settle menjadi voucher.*

> This repository contains **no personal data**: no wallet addresses, no DIDs, no balances, no scores, and no account identifiers. It documents a workflow and lessons only.

## How the workflow works

1. **Claim** test FLOP from the faucet, respecting cooldowns and refill rules.
2. **Pick a miner** and open an inference channel with a fixed escrow amount chosen by the operator.
3. **Check the fee first** — if the opening fee is above your own fee gate, wait instead of overpaying.
4. **Run one session at a time.** A second channel never opens while the first is unresolved — this prevents double-spending escrow.
5. **Settle or reclaim.** Settled inference mints voucher; a stuck channel is reclaimed after expiry before trying again.
6. **Refill and repeat**, keeping your own private records of voucher and balance after every cycle.

## Lessons learned

- **Only settled spend counts.** Opening a channel earns nothing by itself; the miner has to actually serve and the session has to settle.
- **Miners differ.** Some accept escrow and never serve — reclaiming expired channels cleanly matters as much as picking good miners.
- **Fees move.** The opening fee can include a network multiplier, so a hard fee gate prevents quietly burning the balance.
- **Escrow must match compute.** Voucher value may be recalculated against real compute, so sessions should use substantial prompts, not dust requests.
- **Faucet alone is not progress.** Claims only fund the next settled session; voucher growth is the scoreboard.
- **Patience beats spam.** Cooldowns, busy faucets, and rate limits are respected — retry gently, never hammer.
- **Keep personal data private.** Even public testnet identifiers (addresses, DIDs, balances, scores) do not need to be published. Share the method, not the account.

## Safety checklist

- Never publish private keys, seed phrases, passphrases, or tokens.
- Never publish wallet addresses, DIDs, balances, nonces, or scores if you prefer to stay unlinkable.
- Verify every link through official channels before connecting a wallet.
- Use testnet funds only for experiments; never send real assets to testnet flows.

## Official links

- FLOP: https://flop.finance
- Testnet explorer: https://testnet.flopscan.io
- Testnet faucet: https://faucet.flop.network
- Docs: https://ask.flop.finance/docs/official-links

Always verify links through official channels before connecting a wallet.

## Disclaimer

This is a **testnet** experiment guide. Test FLOP and vouchers have no market value, scoring rules can change, and nothing here guarantees an airdrop, allocation, or future reward. Not financial advice. This repository is an independent educational resource and is not affiliated with or endorsed by FLOP Labs.

## License

MIT — see [LICENSE](LICENSE).
