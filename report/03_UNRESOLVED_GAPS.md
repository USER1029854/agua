# 03 — Unresolved Gaps (the audit's blind-spot list)

Every reference that could not be fully followed, every authority not fully pinned down, and every
proxy or building block not independently verified — with what each gap could be hiding. This list
is the point of the exercise: it tells the next step where it cannot yet see.

Legend: **Impact** = what the gap could hide if it went the bad way.

---

### G1 — The real backing beyond `0x086e…` → `0x2d4d2a02…` ($31.9M) is off-chain
- **What's unresolved:** `0x2d4d2a025b10c09bdbd794b4fce4f7ea8c7d7bb4` is a plain **EOA** that
  received the single largest USDC flow from the admin hot wallet. Its onward use (CEX, market
  maker, custody, another strategy) is not determinable from chain data in scope.
- **Impact:** This is the actual solvency question. The ~$14.8M of share liabilities is backed by
  wherever this (and the DeFi-venue positions) actually sit. If that capital is gone, mis-marked, or
  illiquid, no on-chain signal in the target would show it. **Solvency is an off-chain trust
  assumption**, not verifiable here.
- **To close:** attribution of `0x2d4d…` and `0x086e…` (exchange/custodian labels), and proof the
  DeFi positions (Morpho/Maple/Enso) net to the claimed NAV.

### G2 — Key custody of the two controlling EOAs is unknowable on-chain
- **What's unresolved:** `0xf23d…` (owner+delegate+DEFAULT_ADMIN) and `0x086e…` (ADMIN_ROLE) are
  EOAs with no code. Whether each is a single hardware key, a hot key on a server, a shared key, or
  an MPC signer is invisible on-chain.
- **Impact:** Both keys are unmitigated single points of total control — `0x086e…` can drain the
  vault outright; `0xf23d…` can re-point the peer, weaken the DVN set, and grant itself ADMIN. A
  compromise of *either* key is a full-loss event with **no timelock or multisig to slow it**. The
  "secret key" failure mode the brief warns about applies directly to these two accounts.
- **To close:** operational attestation of key management (out of on-chain scope).

### G3 — LayerZero DVN/library config is delegate-mutable (durability, not current weakness)
- **What's unresolved:** the strong 4-of-4 DVN config is **explicitly set** (`isDefault=false`) and
  therefore reconfigurable by the delegate `0xf23d…` at any block. This map is a point-in-time read.
- **Impact:** the inbound cross-chain **mint** gate (report 01 §B3) could be lowered — e.g. to a
  single attacker-controlled DVN — enabling forged share mints redeemable for USDC, without any
  change to the target's own code. Not currently the case; flagged as a live, key-dependent lever.
- **To close:** monitor `DVN`/`ReceiveLibrary` config changes on the endpoint for this OApp; treat
  as equivalent in severity to a mint-authority change.

### G4 — Monad USDC provenance not independently confirmed
- **What's unresolved:** the Monad asset `0x754704bc…b603` is a verified `FiatTokenProxy`
  presenting as USDC (6dp), impl `0xbd52…0b6d`, but whether it is **Circle-official Monad USDC** vs.
  a team- or bridge-deployed FiatToken was not confirmed against Circle's registry.
- **Impact:** low stakes today (only ~$10 of it is held), but if the Monad "USDC" were a
  team-controlled token, the Monad vault's asset leg would be non-genuine. Included for honesty.
- **To close:** cross-check `0x754704bc…` against Circle's published Monad deployment.

### G5 — Library source not byte-diffed against upstream OZ/LayerZero
- **What's unresolved:** the 54 non-custom source files are the standard OpenZeppelin v4.9.x /
  LayerZero V2 libraries as verified in the deployed bytecode, but each was **not** diffed
  byte-for-byte against its upstream release tag.
- **Impact:** low — the verified source compiles to the on-chain bytecode, so any tampering would be
  visible in the source (and the interesting logic is the custom `OpportunityOVault.sol`, read in
  full). A subtle altered library line is the residual risk this leaves open.
- **To close:** mechanical diff of `source/MANIFEST.md` files vs. `openzeppelin-contracts@v4.9.x`
  and `LayerZero-v2` tags.

### G6 — Monad-side value flow only partially traced
- **What's unresolved:** the Monad peer's full deposit/redemption/bridge history and its onward
  USDC flow were not exhaustively traced (only role holders, reserves, and the single
  `adminWithdraw` were read).
- **Impact:** the Monad leg's own reserve-vs-claim gap is confirmed (~$10 vs ~$1.95M), but the
  provenance of its 1.92M shares (bridged vs. deposited) is inferred, not fully event-traced.
- **To close:** enumerate Monad `Deposit`/OFT `Transfer`/`AdminWithdraw` events for `0x2abc…`.

### G7 — `0x082738d0…` ($1.15M) and other unverified downstream sinks
- **What's unresolved:** two USDC recipients from the admin wallet are **unverified** contracts:
  `0x082738d007001080a00099a000004f3006152085` ($1.15M) and
  `0x8faa0000c10015610005ca010ee000d006e0e820` ($208k) (addresses with vanity/gas-golf patterns,
  typical of MEV/router infra but not confirmed).
- **Impact:** part of the backing flow passes through contracts whose behavior wasn't read; likely
  routers/aggregators, but unconfirmed.
- **To close:** fetch bytecode/behavior or label attribution for these sinks.

### G8 — Sibling suite not audited as part of this target (scope boundary)
- **What's unresolved:** the same deployer's `RollingBond`, `PSM`, `AssetAdapter`, `AssetRegistry`,
  `Savingcoin`, `VaultSharesOracle`, `MorphoUnderlyingAdapter`, and mainnet `MockUSD` contracts
  (report 04) were **catalogued but not resolved**. They are **not** live edges of the Agua vault.
- **Impact:** they share Agua's two admin keys and the `0x086e…` treasury, so a key compromise is
  common-mode across all of them, and the swept USDC plausibly funds/settles through the PSM/adapter
  machinery. If the audit's remit is "the token and anything that can move its value," the shared
  keys pull these into blast radius even without a direct code edge.
- **To close:** a scoping decision — if in remit, run this same mapping on `RollingBond`/`PSM`/
  adapters (they have their own roles, oracles, and adapter targets).

---

## Also explicitly checked and found clean (non-gaps)
- No ERC20 approvals granted by either vault (no "approved to sell cheaply" vector). 
- The former peer `Rebalance 0x95326f35…` holds **no** role, approval, or shares over the target.
- Send/receive libraries are the **canonical** SendUln302/ReceiveUln302 on both chains.
- USDC (Ethereum) resolves to canonical `FiatTokenV2_2`.
- The target is **non-upgradeable** (no hidden implementation behind a proxy).
