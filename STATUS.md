# Workflow Status Template

Use this file as a private template for your own records. Do not publish personal
testnet data — no wallet addresses, DIDs, balances, voucher totals, nonces, or
scores.

## Cycle checklist

- [ ] Faucet claim / refill available (cooldown respected; busy faucet retried ~every 60s, `429` retry-after honored)
- [ ] Ready miner selected (`waiting = 0` in the picker)
- [ ] Exact picker model name used (e.g. `qwen/qwen3-32b-fp8`)
- [ ] Opening fee checked against your fee gate
- [ ] Exactly one channel open (anti-double-spend guard)
- [ ] Session settled, or timed-out channel reclaimed after expiry
- [ ] Voucher and balance recorded privately
- [ ] Next cycle scheduled

## Notes

- Only settled inference counts toward vouchers.
- Reclaim stuck or timed-out channels after expiry before opening a new one.
- Keep escrow matched to real compute, not dust requests — one large session can settle in full with a ready miner.
