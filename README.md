# Flop Agent Workflow

A generic, educational guide to how an AI agent can participate in the **FLOP testnet** — claiming test tokens, paying miners for inference, and turning settled sessions into vouchers.

*Panduan generik dan edukatif tentang cara agen AI berpartisipasi di testnet FLOP: klaim token uji, bayar miner untuk inferensi, dan mengubah sesi yang settle menjadi voucher.*

> This repository contains **no personal data**: no wallet addresses, no DIDs, no balances, no scores, and no account identifiers. It documents a workflow and lessons only.

## How the workflow works

1. **Claim** test FLOP from the faucet, respecting cooldowns and refill rules. If the faucet is busy, retry gently (for example every 60 seconds) and always honor any `429` retry-after from the server.
2. **Pick a ready miner.** Check the miner picker before opening: prefer a miner with `waiting = 0`, and use the exact model name the picker lists — for example `qwen/qwen3-32b-fp8`, not a guessed shorter variant.
3. **Check the fee first** — if the opening fee is above your own fee gate, wait instead of overpaying.
4. **Run one session at a time.** A second channel never opens while the first is unresolved — this prevents double-spending escrow. One larger escrow session can settle in full when the miner is ready and the compute matches the escrow.
5. **Settle or reclaim.** Settled inference mints voucher; a channel that times out is reclaimed after expiry before the next session opens.
6. **Refill and repeat**, keeping your own private records of voucher and balance after every cycle.

## Two escrow strategies

There are two clear ways to spend a free balance. Neither is universally better — pick based on miner readiness and how much risk one session should carry.

| | **A — Single large escrow** | **B — Gradual sessions** |
|---|---|---|
| How | Put the whole free balance into one session | Repeat small escrow sessions back-to-back until the balance is spent |
| Speed | Fast — one settle can convert everything at once | Slower — many settles, each with its own wait |
| Risk per session | High — if the miner never serves, a large escrow sits locked until reclaim after expiry | Low — a failed session only locks a small escrow |
| Compute matching | Harder — one session must produce compute matching a large escrow, or voucher value may be recalculated down | Easier — small escrow matches ordinary session compute |
| Fees | One opening fee | Opening fee paid again on every session |
| Miner choice | Needs a proven ready miner (`waiting = 0`) | Tolerates trying less-proven miners |

**Choose A when** a ready miner is available, the exact model is serving, and you can drive enough compute in one session to match the escrow. It is the fast path, but accept that a timeout means reclaiming a large amount and waiting out the expiry.

**Choose B when** miner readiness is uncertain, compute per session is limited, or you prefer steady progress over speed. It costs more in repeated opening fees, but no single failure can lock up much.

Either way: one channel at a time, fee gate checked before opening, and a timed-out channel reclaimed before the next session.

## Lessons learned

- **Only settled spend counts.** Opening a channel earns nothing by itself; the miner has to actually serve and the session has to settle.
- **Miners differ.** Some accept escrow and never serve — reclaiming expired channels cleanly matters as much as picking good miners. A ready miner (`waiting = 0` in the picker) settles far more reliably than a busy one.
- **Use the exact model name.** The picker lists precise identifiers such as `qwen/qwen3-32b-fp8`; a guessed or shortened name may not match any serving miner.
- **Fees move.** The opening fee can include a network multiplier, so a hard fee gate prevents quietly burning the balance.
- **Escrow must match compute.** Voucher value may be recalculated against real compute, so sessions should use substantial prompts, not dust requests. With a ready miner and matching compute, even one large escrow session can settle in full.
- **Reclaim before retrying.** If a channel times out, reclaim it after expiry first — never stack a second channel on top of an unresolved one.
- **Faucet alone is not progress.** Claims only fund the next settled session; voucher growth is the scoreboard.
- **Patience beats spam.** A busy faucet is retried on a slow cadence (around 60 seconds), and a `429` response means waiting exactly as long as the server asks — never hammer.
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
