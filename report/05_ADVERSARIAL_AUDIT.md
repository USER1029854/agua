# 05 — Adversarial Audit: unprivileged value extraction & authority seizure

**Target:** `OpportunityOVault` (Agua Global Carry Vault, `aguaUSDCgc`) —
`0xa98b4a70e17e55045cde4972b95bc2e8cec22a0f` (Ethereum, `IS_SOURCE_CHAIN=true`) and its
byte-identical Monad peer `0x2abc42250154752273a4560e875c858623f83ecc` (`IS_SOURCE_CHAIN=false`).
Secondary in-repo project code: `Rebalance.sol` (+ `IAssetAdapter` / `IPegStabilityModule`).

**Question asked:** can a low-capital or unprivileged attacker extract protocol-scale value or
seize control? Decisive criterion is *attacker gain relative to attacker cost*, not protocol loss.

**Verdict: 0 findings clear the disproportionality gate.**
The most dangerous powers in this system are real, already exercised, and *privileged by design*
(`adminWithdraw`, §6). The unprivileged surface — 5 user-callable state-mutating functions plus
inherited ERC20/OFT — was traced end to end and yields no path where an attacker receives more than
they gave, avoids a loss they should bear, dilutes honest holders, or acquires authority.
Everything that *did* survive to a serious candidate is enumerated in the coverage map (§5) with
the specific reason it was dismissed.

---

## 1. System model

### What the thing is
An ERC-4626-shaped façade over a **rate-based IOU** whose share token *is* a LayerZero V2 OFT.
The ERC-4626 interface is deliberately half-disabled: `mint`, `withdraw`, `redeem`,
`previewWithdraw` revert; `maxWithdraw`/`maxRedeem` return 0. Only `deposit()` and a custom
request/complete redemption flow work.

### The accounting identity — and the fact that it is *not* a backing identity
```solidity
// OpportunityOVault.sol:501
function totalAssets() public view override returns (uint256) {
    uint256 assetsIn18Decimals = (totalSupply() * _getCurrentRateFactor()) / RAY;
    return assetsIn18Decimals / _decimalOffset;
}
```
Share value is `shares × cumulativeRateFactor / RAY / 1e12`, and `cumulativeRateFactor` grows
purely as a function of **elapsed time × the admin-set `currentRate`** (`_updateRateFactor`,
`_compoundFactor`, lines 528-563). It reads neither `USDC.balanceOf(address(this))` nor any
oracle. The only identity the contract actually enforces is therefore:

> `Σ liabilities = totalSupply × F(t)` — a claim schedule, **not** a solvency statement.

Reserves are an **off-chain trust assumption** on the admin EOA. Live: $9.66 of USDC against a
$12,866,303.26 claim on Ethereum; $9.98 against $1,954,014.48 on Monad (report 02).

**Consequence that matters for this audit, and it cuts the *defensive* way:** because per-share
price is independent of both `totalSupply` and the vault's token balance, the entire family of
ERC-4626 share-price attacks — first-depositor inflation, donation griefing, flash-loan TVL
manipulation — is *structurally* inapplicable, not merely mitigated. Verified numerically in §5.

### Value paths
| Direction | Path | Gate |
|---|---|---|
| In | `deposit(assets, receiver)` → `safeTransferFrom` USDC, `_mint(receiver, assets·1e12·RAY/F)` | cap only |
| In (shares) | LayerZero inbound → `_lzReceive` → `OFTCore._credit` → `_mint` | endpoint + `peers[eid]` + 4-of-4 DVN |
| Out | `redeemEarly(shares, receiver, minOut)` → burn, USDC out −5% | share balance |
| Out | `requestRedemption` → `completeRedemption(receiver)` → burn from vault, USDC out at **frozen** F | lockup (5 d) |
| Out | **`adminWithdraw(token, amount, receiver)` — unrestricted, no cap, no timelock** | `ADMIN_ROLE` |
| Out (shares) | `send(...)` → `OFT._debit` → burn locally, mint on peer | share balance |

### Authority model
All authority is constructor-set; there is no initializer and no proxy (non-upgradeable).
- `Ownable.owner` = deployer → `setPeer`, `setDelegate`, `setEnforcedOptions`, `setPreCrime`,
  `setMsgInspector`; as LZ delegate, owns the message-library and DVN configuration.
- `DEFAULT_ADMIN_ROLE` = `_delegate` → grant/revoke `ADMIN_ROLE` (so it holds every ADMIN power on demand).
- `ADMIN_ROLE` = `_admin` → `adminWithdraw`, `setRate`/`setCap`/`setLockupPeriod`/
  `setEarlyRedemptionFee`, `addPeerEndpoint`/`removePeerEndpoint`.
- Cross-chain mint authority = `{peers[30390]} × {4 required DVNs}`.

Both key holders are plain EOAs (report 03 G2). That is the system's dominant risk and it is
**out of the unprivileged-attacker frame this audit was asked to apply** — noted, not counted.

---

## 2. Invariants derived from that model

Targets for the search. A vulnerability is a reachable state that breaks one *and* clears §6.

| # | Invariant | Status |
|---|---|---|
| I1 | A depositor's exit value never exceeds their entry value: `valueOf(previewDeposit(a)) ≤ a` | **holds** (floor at every step; verified numerically) |
| I2 | Per-share price is independent of `totalSupply` and of `USDC.balanceOf(vault)` | **holds** (no balance read in any pricing path) |
| I3 | `cumulativeRateFactor` is monotonically non-decreasing and never retroactive | **holds** (`_updateRateFactor()` precedes every `currentRate` write) |
| I4 | `balanceOf(address(this)) ≥ Σ_u redemptionRequests[u].shares` | **holds** for every unprivileged path; breakable only by `adminWithdraw(address(this), …)` |
| I5 | Shares are mintable only by paying `assets` or by an attested peer message | **holds** |
| I6 | A redemption pays at most the frozen factor at request time | **holds** (`_calculateRedemptionAssets` uses `request.yieldFactorAtRequest`) |
| I7 | Each pending request is settleable exactly once | **holds** (`delete` before burn/transfer, `nonReentrant`, no ERC-777 callback in USDC) |
| I8 | Inbound LZ messages execute only from the configured peer via the endpoint | **holds** (`OAppReceiver.lzReceive` double gate) |
| I9 | State-sync accepts only strictly increasing per-(srcEid, type) nonces | **holds** (HAL-06 fix) |
| I10 | The vault never spends more native ETH than the caller supplied | **holds** for user calls; bypassed only under `_internalBroadcast` (ADMIN-only) |
| I11 | Bounded params stay bounded on **both** chains | **partially breaks**: `UPDATE_EARLY_FEE` is unbounded on the receive side — see C4 |
| I12 | A share is worth the same on every chain | **structurally breaks** (independent per-chain `F`) — see C3 |
| I13 | No role/ownership obtainable without the matching grant | **holds** (no initializer, no self-grant path) |
| I14 | `Σ liabilities ≤ assets` (solvency) | **broken by design**, by privileged action, already exercised |

I11 and I12 are genuine invariant breaks. Neither survives §6 — reasons in §5.

---

## 3. Triage

Effort was concentrated where value and authority actually move:

1. `redeemEarly` / `completeRedemption` / `requestRedemption` / `cancelRedemption` — the only
   unprivileged asset-egress paths (~$12.9M of nominal claims).
2. `deposit` + `previewDeposit` — the only unprivileged share-minting path.
3. `_lzReceive` / `_handleStateSync` / `_broadcastStateUpdate` — the only custom code on the
   cross-chain mint authority, and the only place where an external actor supplies bytes the
   contract parses.
4. `_updateRateFactor` / `_compoundFactor` — the sole determinant of every price in the system.
5. `Rebalance.refill()` — the only function in the repo that moves value with **no role check**.

Deliberately given less depth: the 54 stock OZ v4.9 / LayerZero V2 files (unmodified as verified,
gap G5), and the view/preview functions that no state transition consumes.

---

## 4. Findings

**None.** No candidate survived both falsification (§5 rebuttals) and the disproportionality
gate (§6). Reporting zero here is the accurate result, not an incomplete one: the candidates
below are real code defects, but each fails on gain-vs-cost, on attacker-reachability, or on
scope — and the bar was not lowered to manufacture a finding.

---

## 5. Coverage — material candidates considered and dismissed

Ordered by how close each came to qualifying.

**C1 · `Rebalance.refill()` has no access control** (`Rebalance.sol:73`) — *closest call; dismissed
on unprovable attacker gain, not on merit.*
`rebalance()` is `onlyRole(CONTROLLER)`; `refill()` is `external` with only a whitelist check on
the adapter. Since `IAssetAdapter`/`IPegStabilityModule` both expose `grantRole`/`CONTROLLER`, the
deployment pattern implies Rebalance *holds* CONTROLLER on the PSM and adapters — so `refill()` is
an unauthenticated door onto privileged `adapter.redeem/withdraw` and `psm.allocate`. An attacker
can maximise `shortfall` by par-redeeming the PSM, and when
`shortfall·10^(18−dec) ≥ fundTotalValue` the `_maxRebalance` early return liquidates the **entire**
`fundBalance` (line 135). There is no slippage bound, no reentrancy guard, and
`amountToAllocate = underlying.balanceOf(address(this))` sweeps Rebalance's whole balance.
**Dismissed because:** every leg moves value protocol→protocol (fund → adapter → Rebalance → PSM);
the caller receives nothing. Profiting requires being the liquidation counterparty, i.e.
sandwiching — explicitly out of scope. Also not a live edge of the target (report 04: no role, no
approval, no shares). **This would flip to a finding** if a PSM/adapter implementation lets the
caller capture the redeemed flow, or if `fundTotalValue()` is oracle-priced and cheaply depressible
— neither implementation is in this repo (§7). Recommend `onlyRole(CONTROLLER)` on `refill()`
regardless; the missing modifier is unambiguous next to its sibling.

**C2 · OFT compose messages collide with the state-sync dispatch** (`OpportunityOVault.sol:611-627`)
— *real design flaw; injection unreachable, reachable variant unprofitable.*
Message type is inferred from **length**, not from `MSG_TYPE_STATE_SYNC` (which is decoded and then
discarded): `_message.length <= 64` → OFT credit, else → `_handleStateSync`. `OFTMsgCodec.encode`
emits 40 bytes without a compose msg and `sendTo‖amountSD‖composeFrom‖composeMsg` (≥72 bytes) with
one — so *any* user-initiated compose send is parsed as a state update on the destination chain,
with the user controlling `sendTo` (32 B) and `composeMsg` (unbounded).
**Falsified:** `abi.decode(_message, (uint16, uint256, StateUpdateType, bytes))` puts the enum slot
at bytes `[64:96]`, whose first 8 bytes are `composeFrom[24:32]` — the **low 8 bytes of
`msg.sender`**. Strict enum decoding requires the whole word `< 4`, so injection needs an address
ending in 8 zero bytes: a 2^64 grind (verified byte-by-byte). And even if ground, the reachable
payload only sets rate/cap/fee/lockup on the **destination** chain, whose value is capped by its
$9.98 of real reserves — inflating `currentRate` there changes the share *price*, never the share
*count*, so nothing propagates back to Ethereum (which rejects all state sync via
`IS_SOURCE_CHAIN`). Unreachable **and** unprofitable.
The reachable half is a user footgun, not an attack: bridging with a non-empty `composeMsg` reverts
forever on the destination (`ReplayDetected`/decode failure, or `OnlyDestinationChain` in the
Eth←Monad direction), after the shares were already burned on the source. Attacker gain: zero;
victim: themselves. Fix is cheap — dispatch on the decoded `MSG_TYPE_STATE_SYNC` and reject
composed OFT messages explicitly.

**C3 · Cross-chain rate-factor divergence lets one share have two prices** (I12) —
*genuine accounting break; profit strictly proportional to capital.*
Each chain runs its own `cumulativeRateFactor` while the OFT makes shares freely fungible between
the books, so `deposit` on the low-`F` chain → bridge → redeem on the high-`F` chain nets
`F_high/F_low − 1`, and `completeRedemption` makes it fee-free after the lockup. Report 01 notes
the rate is maintained *manually per chain*, so the gap is expected to widen.
**Falsified on magnitude and shape:** measured live, the *stored* factors differ by 1.28 bps
(≈11.8 h of accrual) but the **live** factors implied by `totalAssets/totalSupply` are
1.01603474 vs 1.01603540 — the books are in sync in real time; the stored gap is just different
`lastUpdateTimestamp`s. Gain today ≈ 0.0007 bps. More fundamentally the gain is exactly linear in
the attacker's own deposit, spans days across two chains (no flash loan can bridge it), and is
capped by the destination's real reserves (~$10). Fails disproportionality on every axis.

**C4 · `UPDATE_EARLY_FEE` is unbounded on the receive side** (`OpportunityOVault.sol:730-733`) —
*real asymmetry (I11); not attacker-reachable.*
`setEarlyRedemptionFee` enforces `newFeeBps > 10000 → FeeTooHigh`, and the handler bounds-checks
`UPDATE_RATE` and `UPDATE_LOCKUP_PERIOD` on arrival — but `UPDATE_EARLY_FEE` writes
`earlyRedemptionFee` with no check. `>10000` would make `assetsBeforeFee - feeAmount` underflow and
revert, bricking `redeemEarly` on the destination. **Dismissed:** the only sender is the source
vault, which validates before broadcasting, so the out-of-range value cannot be produced; injecting
one directly requires C2's 2^64 grind. Worth a one-line bound for defence in depth.

**C5 · `_payNative` relaxed from `==` to `>=`, excess silently retained**
(`OpportunityOVault.sol:750-758`) — *real, but the beneficiary is the admin.*
`OAppSender._payNative` requires `msg.value == _nativeFee`; the override accepts `>=` and forwards
only `_nativeFee` to the endpoint, so the excess stays in the vault instead of being refunded by
`EndpointV2._payNative` — recoverable only through `adminWithdraw`. Since LZ SDKs commonly add a
buffer to the quoted fee, this quietly captures it. **Dismissed:** amounts are gas-fee scale, and
the capture accrues to `ADMIN_ROLE`, not to an unprivileged attacker. The inverse — *underpaying*
by spending the vault's ETH — is blocked: `msg.value < _nativeFee` reverts, and `_internalBroadcast`
(the only bypass) is set solely inside admin-triggered `_broadcastStateUpdate`, whose `_lzSend`
calls supply `value == fee` exactly so no attacker-reachable refund callback exists.

**C6 · 5% early-redemption fee truncates to zero on dust** (`OpportunityOVault.sol:420`) —
`feeAmount = assetsBeforeFee * 500 / 10000` is 0 for `assetsBeforeFee ≤ 19` (=$0.000019).
**Dismissed on arithmetic:** dodging the fee on $1M needs 52,631,578,947 `redeemEarly` calls
(~10^8 full blocks). Economically dead. Also strictly dominated by the fee-free
`requestRedemption`→`completeRedemption` path, which is *by design* free after 5 days.

**C7 · Deposit→exit round trip** — checked for a rounding direction that favours the caller at
1 wei, 19/20/21 wei (the fee-truncation boundary), $1, $1k, $1M and full-TVL scale. `max(out − in)`
is **0** across all cases: `previewDeposit` floors, `convertToAssets` floors, and no path ever
returns more than was paid. I1 holds.

**C8 · ERC-4626 inflation / donation / flash-loan TVL manipulation** — inapplicable, not merely
mitigated: no pricing function reads a balance or `totalSupply` (I2). Donating USDC or shares to
the vault moves no price; flash-loan-inflating `totalSupply` moves `totalAssets()` but leaves
`convertToAssets(1e18)` untouched, so an integrator keyed on per-share price cannot be moved either.

**C9 · Reentrancy across the call graph** — the four asset-touching user functions are
`nonReentrant`; state is `delete`d before every external interaction; USDC (`FiatTokenV2_2`) has no
transfer hook. `OFTCore.send` is *not* `nonReentrant` and `EndpointV2` can call back into the caller
via the native refund, but `_debit`'s burn completes before `_lzSend`, so a reentrant `deposit`/
`redeemEarly` observes fully consistent state. `adminWithdraw` does an unguarded
`receiver.call{value:}` but is `ADMIN_ROLE`-only with the receiver admin-chosen.

**C10 · Locked-share pooling (I4)** — enumerated every writer of `balanceOf(address(this))`:
`requestRedemption` (+, matched by the request), `cancelRedemption` (−, bounded by the caller's own
request), `completeRedemption` (burn, same bound), plus donations and peer credits which only ever
create surplus. No unprivileged path lets one user consume another's locked shares.

**C11 · Compounding path-dependence** — `_compoundFactor`'s 4-term Taylor series is self-consistent
to third order, so update *cadence* barely matters: maximally frequent updating for a year buys
0.032 bps versus one lump update. It also accrues to every holder pro rata, diluting nobody.

**C12 · `_compoundFactor` / `cumulativeRateFactor` overflow** — at `MAX_RATE` the product
`cumulativeRateFactor * growthFactor` overflows after ~6 consecutive years, permanently bricking
every function that calls `_updateRateFactor()`. Requires sustained admin misconfiguration at
3150% APY; unreachable by an attacker, and an admin who wants the funds has `adminWithdraw`.

**C13 · LayerZero surface** — `lzReceive` is endpoint- and peer-gated; `lzReceiveAndRevert` always
reverts with `SimulationResult` so it cannot persist a mint; `allowInitializePath` is peer-gated;
`_toSD`'s unchecked `uint64` cast truncates only above 1.8e13 shares ($18.4T, against a $15M cap);
`_removeDust` burns exactly what it credits. Out-of-order delivery is handled by the HAL-06
per-parameter nonces (I9). A stuck reverting payload does not block later nonces.

**C14 · Access control / initialization** — every state-mutating entry point is either role-gated or
one of `deposit`/`requestRedemption`/`cancelRedemption`/`completeRedemption`/`redeemEarly`. No
initializer, no proxy, no self-grant path, `renounceRole` is self-only. I13 holds.

**C15 · Hostile-token substitution** — `ASSET` is `immutable` and resolves to canonical USDC, so
fee-on-transfer / rebasing / returns-false variants are not attacker-selectable here. Noted only
because `deposit` credits the pre-transfer `assets` rather than the measured delta, which *would*
mis-credit under a fee-on-transfer asset — inert for USDC today, live if this contract is ever
redeployed against another asset.

**C16 · Admin powers** (`adminWithdraw`, fee→100%, cap→0, DVN reconfiguration, `setPeer`) — the
system's real risk, but privileged, documented in-code, and outside the unprivileged frame. Report
02 records it as already exercised: 32 calls, $14,773,778.41, all to the `ADMIN_ROLE` EOA.

---

## 6. The gate, applied

| Candidate | Gain | Cost / capital | Reachable by attacker alone? | Verdict |
|---|---|---|---|---|
| C1 `refill()` | 0 direct (protocol→protocol) | ~gas | yes | fails *disproportionality* (no gain) |
| C2 compose collision | ≤ destination reserves (~$10) | 2^64 grind | **no** | fails *reachability* + gain |
| C3 factor divergence | ~0.0007 bps × capital | = capital, multi-day | yes | fails *disproportionality* (linear in stake) |
| C4 unbounded fee | griefing only | 2^64 grind | **no** | fails *reachability* |
| C5 native overpay | gas-scale, **to admin** | — | n/a | fails *disproportionality* |
| C6 fee dust | $0.0086 / block | 10^8 blocks | yes | fails *disproportionality* |

Nothing is both attacker-reachable and disproportionately profitable. Hence §4.

---

## 7. Assumptions & limitations

1. **Stock libraries assumed unmodified.** OZ v4.9.x / LayerZero V2 behaviour (`OFTMsgCodec.encode`
   layout, `OAppReceiver.lzReceive` gating, `EndpointV2._payNative` refunds,
   `OAppPreCrimeSimulator.lzReceiveAndRevert`'s terminal revert) was reasoned from upstream, not
   from bytecode diff — gap G5 is open. C2's dismissal depends on the `encode` layout; a modified
   codec that omits or relocates `composeFrom` would move the enum slot onto attacker-controlled
   bytes and make injection *free*. That is the single assumption whose failure most changes this
   report.
2. **PSM and AssetAdapter implementations are absent** — only interfaces are in the repo. C1's
   dismissal rests on "all legs move value protocol→protocol", inferred from the interface and the
   call ordering. If `adapter.withdraw()` can route to an attacker-chosen destination, or
   `fundTotalValue()` is a cheaply-depressible oracle, C1 becomes a live finding.
3. **Monad-side `configuredPeers[30101]` was not read.** If false, C2's state-sync path reverts even
   earlier — strictly more defensive than assumed; the dismissal does not depend on it.
4. **Integration risk not exercisable from this repo.** `convertToAssets`/`totalAssets` report a
   NAV with no relation to reserves ($9.66 backing $12.87M). Any external market pricing
   `aguaUSDCgc` from these views — the sibling `VaultSharesOracle` `0xb952…` is the obvious
   candidate — would value the share at ~$1.016 against ~$0.0000008 of on-chain backing. That is
   the largest *potential* protocol-scale exposure in the system, but no such integration is in
   scope or demonstrated, and shares cannot be acquired below NAV (C7), so there is no arbitrage
   *inside* this codebase. Flagged as the highest-value follow-up.
5. **Live state is a 2026-08-15 snapshot** (report 02). Reserve-vs-claim is structural, but the
   $10 reserve figure caps *today's* absolute gain for several dismissals; the qualitative
   conclusions (C1-C6) hold at any funding level, and C3's ratio was re-derived from the live
   factors rather than assumed.
6. **Not fully traced:** the Monad peer's event history (gap G6), and the sibling suite (gap G8),
   which shares both admin keys and is therefore common-mode with the target on key compromise.

---

## 8. Calibration

Severity was assigned strictly by the gain-vs-cost scale, and confidence by genuine post-
falsification certainty. Neither was inflated to fill a report. C1 is a real missing-authorization
defect and is called that plainly — it is withheld from §4 only because attacker *gain* cannot be
demonstrated from the code present in this repository, which is a scope limit, not an
exoneration. C2 and C4 are real defects that fail reachability by a wide, quantified margin.
The one thing in this system that reliably converts to protocol-scale loss — `adminWithdraw` from
an unmitigated EOA — needs no vulnerability at all, and has already been used.
