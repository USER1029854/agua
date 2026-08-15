# 02 — Live State: what is actually true on-chain right now

Code describes intent; the chain describes reality. This file records the reality the audit needs.
All values read via Etherscan V2 `eth_call` / `getLogs` on 2026-08-15 (chainid 1 & 143). Numbers
that accrue (e.g. `totalAssets`, the rate factor) move each block; the **reserve-vs-claim gap is
structural**, not a snapshot quirk.

## 1. Reserves vs. claims — the headline reality

| | Ethereum target | Monad peer | Combined |
|---|---:|---:|---:|
| Shares outstanding (`totalSupply`, 18dp) | 12,663,251.31 | 1,923,175.60 | 14,586,426.91 |
| **Claimed assets** (`totalAssets()`, USDC) | **$12,866,303.26** | **$1,954,014.48** | **~$14,820,317** |
| **Real USDC held** (`USDC.balanceOf(vault)`) | **$9.66** | **$9.98** | **~$19.64** |
| DeFiLlama-listed TVL (context) | ~$12.86M | — | — |

The vault's advertised value is **~$14.8M**; the USDC actually sitting in the two contracts is
**~$20 total**. This is a direct consequence of the design in report 01 §B2: `totalAssets()` =
`totalSupply × cumulativeRateFactor`, a pure function of the admin-set rate, **not** of real
balances. On-chain the token is essentially **unbacked**; redemptions (`redeemEarly`,
`completeRedemption`) pay out of the vault's USDC balance, which is ~$0 unless the admin refills it.

Supporting live reads (Ethereum): `currentRate = 3.02226599e18` RAY/s (≈ **10% APY**),
`cumulativeRateFactor = 1.015382e27`, `cap = $15,000,000`, `lockupPeriod = 432000 s (5 days)`,
`earlyRedemptionFee = 500 bps (5%)`, `IS_SOURCE_CHAIN = true`, vault ETH = 0.004989 ETH (LZ fees).

## 2. Where the USDC went — the `adminWithdraw` sweep

`AdminWithdraw` event history on the target (Ethereum):

- **32 calls**, **100% to the ADMIN_ROLE EOA `0x086eb9c2b14dd657ae77d07df9115a2f946ce327`**,
  cumulative **$14,773,778.41 USDC**. Individual amounts range from $9,012 to a single **$4,999,810**
  withdrawal (block 25739914) and **$1,985,824** (block 25626084).
- The only other USDC out-transfers from the vault are **$1.53** and **$0.95** to two addresses —
  ordinary user early-redemptions, not authorities.
- Monad peer: **1** `adminWithdraw` of **$100** to the same `0x086e…` EOA.

So every dollar of deposits has been routed to the admin EOA. The vault is the front door; the
custody is off the contract.

## 3. Where it went next — the real backing location (best-effort)

`0x086e…` is not a cold vault — it is a **shared protocol hot wallet** (its total USDC outflow far
exceeds Agua's own sweeps, because it also services the sibling products in report 04). Aggregated
USDC transfers **out of `0x086e…`**, top destinations:

| Destination | USDC (cumulative) | Type | What it is |
|---|---:|---|---|
| `0x2d4d2a025b10c09bdbd794b4fce4f7ea8c7d7bb4` | $31,863,022 | **EOA** | **Unlabeled** — treasury / CEX deposit / trading wallet (unresolved, gap G1) |
| `0x4fe93ebc4ce6ae4f81601cc7ce7139023919e003` | $20,021,015 | contract | **Enso** `EnsoShortcuts` (DeFi routing) |
| `0x4a6c312ec70e8747a587ee860a0353cd42be0ae0` | $6,952,953 | contract | **Morpho** `EthereumGeneralAdapter1` |
| `0x134ccaaa4f1e4552ec8aecb9e4a2360ddcf8df76` | $5,221,659 | contract | **Maple/Syrup** `SyrupRouter` (institutional lending) |
| `0xfd78ee919681417d192449715b2594ab58f5d002` | $2,030,515 | contract | `TokenMinterV2` (Circle **CCTP** cross-chain USDC) |
| `0x9008d19f58aabd9ed0d60971565aa8510560ab41` | $110,200 | contract | **CoW Protocol** `GPv2Settlement` |
| `0x6a000f20005980200259b80c5102003040001068` | $103,001 | contract | **Paraswap** `AugustusV6` |

Reading: the "Global Carry Vault" strategy sweeps deposits into a hot wallet and deploys them across
mainstream DeFi lending/trading venues (Morpho, Maple, Enso, CoW, Paraswap) and bridges some via
CCTP. **The single largest flow ($31.9M) goes to an unlabeled EOA** — the actual backing beyond
that point is off-chain / unverifiable here (gap G1). The audit should treat solvency as an
**off-chain trust assumption on `0x086e…` (and `0x2d4d…`)**, not an on-chain property.

## 4. Cross-chain accounting note

Monad shows ~1.92M shares but almost no USDC ever deposited there (1 tiny `adminWithdraw`). Those
shares most plausibly arrived by **OFT bridging of shares** (burn on Ethereum → mint on Monad),
not fresh Monad deposits — consistent with the USDC backing having been collected on Ethereum and
swept. Either way, both chains independently show ~$10 of real reserves against millions in claims.

## 5. Confirmations captured (so the audit can re-verify quickly)

- `hasRole(ADMIN_ROLE, 0x086e…) = true`; `hasRole(ADMIN_ROLE, 0xf23d…) = false`;
  `hasRole(DEFAULT_ADMIN_ROLE, 0xf23d…) = true`.
- `peers(30390) = 0x2abc…3ecc`; Monad `peers(30101) = 0xa98b…a0f`.
- `getReceiveLibrary(vault,30390) = ReceiveUln302 (isDefault=false)`; required DVN count = 4.
- `USDC.allowance(vault, {owner,admin,peer,Rebalance}) = 0`.
- Deploy tx `0x4ea8263b…3585`, block 25324362, deployer `0xf23d…`.
