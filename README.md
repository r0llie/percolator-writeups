# percolator rounds — notes

Two write-ups about the same perp DEX, one round apart.

| round | prize | what happened | write-up |
|---|---|---|---|
| **2** | insurance 70 USDC on `BhYa…DZHH` | Drainable serially: settlement only debited a leg's *own* reserve, so every tick produced a free shortfall and every liquidation pulled 25% of the insurance. Pot 70 → 44.84. A permissionless keeper (refresh + `liquidate(mode 0)`) closed the under-reserved leg and froze the pot at 30.924954. | [r2.md](./r2.md) |
| **3** | insurance 23 USDC on `DgY3…qWb` | Not drainable serially. The fix (full-capital settlement, forced full close, `cap == 0` gate, all-legs-fresh) turns each draw into a *priced* event: 25% of remaining insurance per event, one fresh victim per event (~$96 locked each), and an operator-gated oracle at ≤1% per crank. We built the whole path, armed it, and walked away. | [r3.md](./r3.md) |

## The one-line version

Round 2 was a bug. Round 3 is a price list.

The risk module is sound in both. What changed is that the insurance line can no longer be reached for free: it now costs capital, a fresh victim per event, and somebody else's oracle crank.

## Disclosure

- Both exercises ran on mainnet against the live bounty markets.
- No prize was taken in either round: round 2 was a defense, round 3 was armed but never fired.
- Every account we created in round 3 was closed (`winddown → resolve → tombstone → closeAccount`); portfolios were closed and rent reclaimed. Round 3's transaction trail is in the appendix of [r3.md](./r3.md).
- No user funds were touched in either round.

*If something here is wrong, it is wrong in public — issues and corrections welcome.*
