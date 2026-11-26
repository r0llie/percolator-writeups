# Round 3 is a capital game, not a code bug

*Draining the insurance pool of a formally-verified perp DEX, and why we walked away with our principal and nothing else.*

---

## TL;DR

- The round-3 exploit path works. We built it, armed it end-to-end on mainnet, and verified every step against sim + on-chain state.
- It is **not** a code bug. It's an allowed composition of permissionless primitives: a market you control the oracle for, a decoy market, cross-margin portfolios, and the `shortfall > 0 && cap == 0` insurance draw.
- The thing that stops you is arithmetic, not cleverness:

  > `25% of remaining insurance` per event × `one fresh zeroed victim per event` × `~$96 of locked capital per victim` × `an operator-gated oracle that moves ≤1% per crank`

  That is a **capital × patience** problem. We had enough of the first and ran out of the second.
- We took nothing. All positions closed bilaterally, all 12 accounts (4 markets + 8 portfolios) closed, rent reclaimed, prizes untouched, principal intact.
- This post is the write-up for the people who have both the money and the time.

---

## 1. The primitive

The program is a risk core, not a venue. Markets are 400-byte accounts anyone can create (`createMarket`), each with its own parameters and its own `oracleAuth`. A portfolio (912 bytes, up to 8 legs) holds positions across *any* markets sharing the same quote mint, and all of them are cross-margined against one `capital` number.

Two details matter:

**a) The insurance draw.** Liquidation closes a leg and settles it against the portfolio's *full* capital. If the loss exceeds capital, the remainder is a `shortfall`, and:

```
if shortfall > 0 && cap == 0:
    draw = min(shortfall, insurance * maxInsDrawBps / 10_000)
    insurance -= draw
    realizedPool += draw          # R_m, which pays the winners
```

For the prize market, `maxInsDrawBps = 2500` → **25% of the remaining insurance per event.**

**b) A leg's losses are priced off cumulative indices**, `kLong` / `kShort`, not off the current mark. A leg's loss is `raw * |entryK - kSide| / 1e6`, and `entryK` is pinned to `kSide` on every refresh. So the loss you can create is a function of **where you opened**, not of when you liquidate.

---

## 2. Setup

A victim portfolio holds three legs:

| leg | market | role |
|---|---|---|
| **H** | the prize market (operator oracle) | the leg that will go insolvent |
| **A** | a market we create ourselves | where the victim's capital is drained |
| **D** | a decoy market, `maxStaleness = 1` | blocks third-party liquidation |

**A — the hostile market.** We create it with our own `oracleAuth`, `maxMoveBps = 100` (1% per update), `maxInsDrawBps = 0`, zero fees. Notional `N_A = 6 × IM_H`, so its margin is `0.1 × N_A = 0.6 × IM_H`.

**D — the decoy.** `maxStaleness = 1` means any external liquidator must refresh *every* leg of the victim in the same slot, including a leg whose oracle is stale by construction. `handleLiquidate` enforces `checkAllLegsFreshLoop`, so a naive keeper fails. (It is a speed bump, not a wall — `refreshLeg` itself is permissionless, so a determined liquidator can refresh all legs in one tx and then liquidate. See §6.)

**Drain.** We walk A's oracle down 1% per slot, refreshing the victim each slot. The victim's A loss grows until `capital` hits zero:

```
loss_A = 0.275 × N_A = 1.65 × IM_H   ≥   capital = IM_H + 0.6 × IM_H + dust
```

At the end: `capital = 0`, `totalMm > 0`, H leg untouched. The victim is now a zero-capital portfolio holding a live position.

The drained capital is not gone — it is credited to the counterparty leg of market A, which is also ours. We close that pair and withdraw. Net cost of the drain: fees and rent.

**The counterparty.** The H leg needs a counterparty that will hold the winning side. We open `victim short 8000` vs `winner long 8000` in the same trade, so `OI` is balanced and the winner's `posPnl` is exactly the victim's loss.

---

## 3. The trigger

The prize market's oracle is not ours. It moves only when the operator cranks it, ≤1% per update. When it does:

1. move the mark against the victim's H leg → the leg has an unrealized loss;
2. `liquidate(victim)`, refreshing D and A in the same tx so the freshness check passes;
3. `shortfall > 0 && cap == 0` → insurance draw into `R_m`;
4. `refresh(winner, forceHaircut = true)` → realize `posPnl` into the winner's capital;
5. `withdraw` the excess.

Step 4 has a catch worth writing down: with `maxFrontBps = 0` there is no insurance fronting, so the payout is

```
pay = posPnl × min(R_m, totalPosPnl) / totalPosPnl
```

i.e. **pro-rata against every outstanding positive PnL in the market.** Your own other legs — and every bystander's long — dilute your claim. The draw is not your take; the draw divided by the market's total unrealized winners is your take.

---

## 4. Why round 2 could be drained serially, and round 3 can't

Round 2's settlement used a per-leg containment envelope:

```lean
otherRes := totalReservedMm - leg.reservedMm
availCap := capital - otherRes                    -- could be 0 while capital > 0
capDeb   := min(rem1, availCap)
...
let rawClose := reqQty                            -- partial liquidation allowed
...
if shortfall > 0 then ... draw ...                -- no cap == 0 requirement
```

So: park the capital behind another leg's reservation, and **every tick produces a fresh shortfall without touching your money.** Partial liquidation means the same leg can be liquidated again and again. One position, tick after tick, free. That's why round 2 went 70 → 44.84 → 30.92 with no re-arm cost.

Round 3 closes exactly those three doors:

| round 2 | round 3 |
|---|---|
| `availCap = capital - otherRes` | `capDeb = min(rem1, capital)` — full-capital settlement |
| `rawClose = reqQty` | full close forced when `shortfall > 0 \|\| cap == 0` |
| `if shortfall > 0` | `if shortfall > 0 && cap == 0` |
| per-leg liquidation | `checkAllLegsFreshLoop` on all legs |

Consequence: **one draw per victim, and every victim costs real capital.**

---

## 5. The arithmetic

Prize market: insurance 23.00, `maxInsDrawBps = 2500`.

| event | draw cap | remaining |
|---|---|---|
| 1 | 5.75 | 17.25 |
| 2 | 4.31 | 12.94 |
| 3 | 3.23 | 9.70 |
| 4 | 2.43 | 7.28 |
| … | … | … |

It is geometric: `ins × (1 - 0.75^n)`. To take 90% you need **~9 events**.

Cost per event:

| | 5000 units (0.005 BTC) | 8000 units (0.008 BTC) |
|---|---|---|
| H IM (victim) | ~$30.2 | ~$48.4 |
| H IM (winner) | ~$30.2 | ~$48.4 |
| A counterparty | ~$17.3 | ~$27.6 |
| **capital locked per armed victim** | **~$78–96** | **~$124–155** |
| move needed to saturate the draw | ~1.9% | ~1.19% |

So a "full" drain is roughly **8–10 fresh victims ≈ $800–1000 of capital**, plus 8–10 favorable oracle moves, plus a keeper that wins every race. The insurance does not have to be funded by you to be taken by you — but the victims do.

And that is the whole point of the design: the bug is priced.

---

## 6. What actually kills it

1. **Capital ceiling.** Each armed victim locks ~2× the position's initial margin. Our two arms (~$157 locked) were already the maximum our bankroll would support.
2. **The trigger is someone else's.** The prize market's oracle authority decides when the mark moves, and moves it ≤1% per update. You are not racing the code; you are waiting on a crank.
3. **The race.** `refreshLeg` is permissionless. Anyone can refresh your zero-capital victim after a move, settle the loss against `capital = 0`, write it off, and pin `entryK` to the new index — the shortfall disappears and the draw never happens. Likewise, a zero-loss, `cap == 0` liquidation **closes the leg and draws nothing.** Your armed victim is a public object with a sell-by date.
4. **Pro-rata dilution.** The draw is capped at 25%, and the payout is `posPnl × R / totalPosPnl`. Every other winner in the market — including your own opposite arm — takes a bite out of your claim.
5. **The winners' margin stays locked.** A liquidated victim leaves the winner leg open. You cannot close it without an opposite leg, and every new opposite leg is a new victim with new margin. There is no "close" instruction; there is only "match", "liquidate", or "resolve".

---

## 7. What we did

We built the full path, armed two victims (one long, one short, both at exactly zero loss on the current mark), ran the watchers with a hard trigger and a trailing trigger, and then did the honest thing when the arithmetic didn't clear:

- closed every H leg **bilaterally** (`mode 1`, both owners signing) — no liquidation, no fees, no draws;
- withdrew all collateral;
- closed the decoy legs;
- closed 8 portfolios and 4 markets (`winddown → resolve → tombstone → closeAccount`) and reclaimed the rent;
- left the prizes alone: insurance 23.00, vault portfolio 23.00, user long 22.96.

Principal came back whole — 170.00 USDC in, 169.70 out, the $0.30 difference being fees and rounding. Total spend for the whole exercise: **~$10**, of which ~$3 is rent on accounts whose keys we had already deleted (our mistake, and the only real loss).

---

## 8. Open questions

- **Is a bigger bankroll actually enough?** With $1k and 8–10 armed victims the capital problem goes away. The race and the oracle problem do not. A single keeper refresh between your crank-watch and your liquidation still zeroes an arm.
- **Can the dilution be avoided?** Only by having no other positive PnL in the market when you claim — i.e. by being the only winner. That is not compatible with holding the opposite arm.
- **Is `refreshLeg` being permissionless intended?** It is what makes the insurance draw a race instead of a settlement. Refreshing a zero-capital leg with an unbacked loss is economically identical to liquidating it, except it avoids the draw entirely.
- **Should `maxInsDrawBps = 2500` be read as a safety parameter or a pricing parameter?** At 25% per event, the pool is drainable in principle and never in one shot. That looks deliberate.

---

## Appendix — public objects

| object | address |
|---|---|
| program | `6NeT5VYzF2DAj8RcUJtLfgv21CR8WiehNpABFV1t4M3Q` |
| DEX | `HqEbFccTn82RgLwD6NBLhtGmwX84XfYcgrqBEVnaTUFB` |
| prize market (H) | `DgY3EytkRP93usRPCnW65dsp7ZL4UW2CEL9JneJjoqWb` |
| insurance prize | same as H — `insurance = 23.000000` |
| vault prize | `DdJ7fuDLLcnvsMMBaiz2bFH2okkPATkwj45wuX39n88b` — `capital = 23.000000` |
| user-long prize | `8zJmB4Qc5HThhDp884iGrP2zymBhVU2vJ2vAPankLXzg` — `capital = 22.963479` |

Market parameters of H: `imBps = 1000`, `mmBps = 500`, `liqFeeBps = 50`, `tradeFeeBps = 2`, `maxMoveBps = 100`, `maxInsDrawBps = 2500`, `maxStaleness = 9000`.

## Appendix B — transaction trail (mainnet)

Every row below is a confirmed mainnet transaction from the exercise, verified with `getTransaction`. Append the signature to `https://solscan.io/tx/` to inspect it.

| step | slot | signature |
|---|---|---|
| create hostile market A | 474,312,921 | `2AtHufJkWdu6iDWVC9sEJYPZX9FqKy47ytUfefoLt72JD51MhrjxfxVB5gagBGYVPzxwXBn64w7obU1FdGN7Wci9` |
| create decoy market D | 474,312,936 | `4WLToMDxqLVJy8xTB8PppxMicYdkEehS8WeAFtRdHiP4VPo2xLZ6HqUMuUgxBHSfASdhyXNtnGREwM8jqzGrpaZY` |
| drain step 0 (`capital` begins to fall) | 474,313,209 | `25orseZUZv512FN8CeajiCbS26yTpFcEfZVXy53VPgh84J2tffVdG7mfkmyJkmiwma7TjWMwonPrDcJrmQWN6bZC` |
| drain step 4 | 474,313,396 | `223B4smLAYvpjkXoCrMwn11sGMxqjJ8GFapPRAmxjPM59tn8cKuHTzLPUjEBmgJ7FpQEdJb5CECt78pvF2Twza8D` |
| bilateral close #1 (8000 long ↔ 5000 short) | 474,321,437 | `33Ao49VDB5zgFRJLdWjoiKsDSWtCEojLKiiAtSoBAEZ7KQ13Qqefs395uRLujWmnhFj7q5BCNZnCKCp7aNyda9Wk` |
| bilateral close #2 | 474,321,441 | `23nzUkXeFT3gLW3Zg2JPkq91CnPR5cTF68dnsivdNznqY1Zf7KcqbmRsnt1BXrco9NrWXXtWnJuoDpxFjUazD6a8` |
| bilateral close #3 (both sides flat) | 474,321,452 | `5AzMdunw5LSXuNv7aB3AgRi7LVgBoZnjggF2rNK3Rz6ELNHheuESYUBP2fQLuZGbFsXHf5E4MdK78pUcfyxHGAze` |
| decoy leg close (`maxStaleness = 1` market) | 474,321,542 | `87HJfS9yQbwiLQ3oowiwHWDXEpTxjHuZy7TfRKf3mRez6ZemtTmjpQYoKHocspXnLUu5YMxzzPPZpKsuD24APMo` |
| market close A (rent reclaimed) | 474,322,056 | `3n39LVfXfpPh8NXU7suwynLChHujdmUnkQ79de9rco1awCScnZjEK4X6XR4bXUFDvsguTT6VBG3Nyv6SSGk8TbMS` |
| market close D (rent reclaimed) | 474,322,122 | `4zz4rDBar3iCQks1a5jxgH4EZmyT3ZyZJHEpDDAdPmXE84VytqdvxwUq78akovzLSyYdn898ZXCECRCeWuxKdmYm` |

The fee payer of every transaction above is a burner created for this exercise and used for nothing else. All of its positions were closed; the only thing it still holds is the principal it withdrew from those closed accounts. The full ~60-transaction trail (setup, 28-step drain, withdrawals, 8 portfolio closes, 4 market closes) is available on request.

*No funds were taken from any prize. No user funds were touched. All accounts created for this exercise were closed.*
