# Workflow Status Template

Use this file as a private template for your own records. Do not publish personal
testnet data — no wallet addresses, DIDs, balances, voucher totals, nonces, or
scores.

## Cycle checklist

- [ ] Faucet claim / refill available (cooldown respected)
- [ ] Miner selected
- [ ] Opening fee checked against your fee gate
- [ ] Exactly one channel open (anti-double-spend guard)
- [ ] Session settled, or expired channel reclaimed
- [ ] Voucher and balance recorded privately
- [ ] Next cycle scheduled

## Notes

- Only settled inference counts toward vouchers.
- Reclaim stuck channels after expiry before opening a new one.
- Keep escrow matched to real compute, not dust requests.
