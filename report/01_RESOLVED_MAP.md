# 01 — The Resolved Dependency Graph

Target: **`OpportunityOVault` ("Agua Global Carry Vault", `aguaUSDCgc`)**
`0xa98b4a70e17e55045cde4972b95bc2e8cec22a0f` — Ethereum mainnet (chainid 1)

- Verified source, compiler `v0.8.24+commit.e11b9ed9`, optimizer runs=1, **viaIR**, EVM `cancun`.
- **Not** a proxy — non-upgradeable. Code at this address is the code that runs.
- Base composition: `OFT` (LayerZero V2 omnichain token) + `IERC4626` (interface shape only) +
  `AccessControl` + `ReentrancyGuard`. The **share token is itself the OFT** (18 decimals).
- Deployed at block **25324362** (ts 1781544083 ≈ 2026-06-15) by
  `0xf23d535a88ebf8faf018b64cdeb1d27c8414dc69`.
- Prior audit evidence in-code: comments cite **Halborn** findings **HAL-03** (destination-chain
  `setRate` no longer force-broadcasts) and **HAL-06** (per-parameter nonces + replay protection),
  both remediated. The unrestricted `adminWithdraw` drain is **documented intentional design**, not
  a missed finding.

```
                         ┌──────────────────────────────────────────────┐
      UPSTREAM (power)   │        TARGET: Agua / OpportunityOVault       │   DOWNSTREAM (leans on)
                         │        0xa98b…a0f  (Ethereum, OFT)            │
 0xf23d…dc69  (EOA) ─────┤  owner + LZ delegate + DEFAULT_ADMIN_ROLE     ├──► USDC 0xa0b8…eb48 (proxy→FiatTokenV2_2)
   setPeer/setDelegate   │                                              │
   LZ lib+DVN config     │                                              ├──► LZ EndpointV2 0x1a44…728c (eid 30101)
   grant/revoke roles    │                                              │      ├─ SendUln302 0xbb2e…dce1
                         │                                              │      ├─ ReceiveUln302 0xc02a…24c2
 0x086e…e327  (EOA) ─────┤  ADMIN_ROLE:                                 │      ├─ Executor 0x1732…3059
   adminWithdraw (DRAIN) │   setRate/Cap/Lockup/Fee, addPeerEndpoint    │      └─ 4 required DVNs (4-of-4)
   → swept $14.77M       │                                              │
                         │                                              ├──► Monad peer 0x2abc…3ecc  (eid 30390)
 Monad peer 0x2abc… ─────┤  cross-chain OFT _credit → _mint shares      │      = OpportunityOVault on Monad
   (via 4 DVNs)          │  (mintable → redeemable for USDC)            │      (byte-identical source)
                         └──────────────────────────────────────────────┘
```

Full numeric snapshot: `data/state.json`. Flat registry: `data/registry.csv`.

---

## A. DOWNSTREAM — everything the target leans on

Resolved outward until the graph stopped growing. Every proxy is followed to the implementation
that actually runs.

### A1. Underlying asset — USDC (known-good)
- **`asset()` = `0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48`** — Circle **USDC**.
- Proxy: `FiatTokenProxy` → **implementation `0x43506849d7c04f9138d1a2050bbf3a0c054402dd`
  (`FiatTokenV2_2`)**. This is the canonical mainnet USDC; matches the well-known original.
- The vault moves USDC only via `SafeERC20.safeTransferFrom` (deposit in) and `safeTransfer`
  (redemptions out, and `adminWithdraw` out). 6 decimals; the vault normalizes to 18-decimal shares
  via `_decimalOffset = 1e12`.

### A2. LayerZero V2 messaging stack (canonical, but explicitly configured)
- **`endpoint()` = `0x1a44076050125825900e736c501f859c50fe728c`** — canonical **EndpointV2**,
  `eid() = 30101` (Ethereum). Known-good.
- **Send library** `getSendLibrary(vault,30390)` = `0xbb2ea70c9e858123480642cf96acbcce1372dce1`
  → verified **`SendUln302`** (canonical). `isDefaultSendLibrary = false` → **explicitly set** by the delegate.
- **Receive library** `getReceiveLibrary(vault,30390)` = `0xc02ab410f0734efa3f14628780e6e695156024c2`
  → verified **`ReceiveUln302`** (canonical). `isDefault = false` → **explicitly set**.
- **Executor** = `0x173272739bd7aa6e4e214714048a9fe699453059` (canonical), `maxMessageSize = 10000`.
- **DVN security config (this is the inbound-mint gate):**
  - Receive (Monad→Eth): `confirmations=4`, **requiredDVNCount=4, optionalDVNCount=0**.
  - Send (Eth→Monad): `confirmations=15`, requiredDVNCount=4, optionalDVNCount=0.
  - Required DVNs (all verified `DVN` contracts):
    `0x373a6e5c0c4e89e24819f00aa37ea370917aaff4`, `0x380275805876ff19055ea900cdb2b46a94ecf20d`,
    **`0x589dedbd617e0cbcb916a9223f4d1300c294236b` (LayerZero Labs canonical DVN)**,
    `0xc9ca319f6da263910fd9b037ec3d817a814ef3d8`.
  - **Assessment for the map:** requiring **4 independent DVNs with 0 optional** is *stronger* than
    the LayerZero default — the opposite of a quietly-weakened bridge. The libraries are the
    canonical 302 libs. This is captured because "explicitly set (non-default)" means the delegate
    actively owns this config and can change it (see Upstream B1).

### A3. Cross-chain peer — Monad `OpportunityOVault`
- **`peers(30390)` = `0x2abc42250154752273a4560e875c858623f83ecc`** — resolved on **Monad
  (chainid 143)**: verified `OpportunityOVault`, **byte-identical source** to the target, compiler
  `v0.8.24`, `IS_SOURCE_CHAIN = false`.
- Its `peers(30101)` points **back** to the Ethereum target `0xa98b…a0f` — bidirectional peering
  confirmed. Its `endpoint()` = `0x6f475642a6e85809b1c36fa62763669b1b48dd5b`, `eid()=30390`.
- Monad-side asset `0x754704bc059f8c67012fed69bc8a327a5aafb603` — a `FiatTokenProxy` presenting as
  **USDC** (6 dp), impl `0xbd520ea8cbb4f81b62aff3c3ffe7affd69800b6d`.
- Monad-side messaging is also **4-of-4 required DVNs**, canonical `SendUln302`/`ReceiveUln302`
  (`0xc391…2de7` / `0xe184…1043`).
- **Why this peer is in BOTH directions of the graph:** downstream, the target holds and trusts its
  address; upstream, this peer (through the 4 DVNs) is an *authority that can mint the token* —
  an inbound OFT message credits/`_mint`s shares on Ethereum, which are then redeemable for USDC.
  See B3.

### A4. Message routing inside the target (for the audit's model)
- `_lzReceive` branches on message length: `≤64 bytes` → OFT token transfer (mint/burn via
  `OFTCore`); longer → custom `_handleStateSync`. On this chain `IS_SOURCE_CHAIN=true`, so inbound
  state-sync is **rejected** (`OnlyDestinationChain`); only OFT credit/mint is reachable inbound.
- Standard OZ v4.9.x + LayerZero V2 libraries make up the remaining 54 source files (see
  `source/MANIFEST.md`); none introduce external addresses beyond the endpoint.

---

## B. UPSTREAM — everything that holds power over the target

This is where the surface actually lives. Two externally-owned accounts, plus one cross-chain
mint path, can move the token's value or change its rules.

### B1. `0xf23d535a88ebf8faf018b64cdeb1d27c8414dc69` — owner + delegate + DEFAULT_ADMIN + deployer
- **Type: EOA** (`eth_getCode` = `0x`). No multisig, no timelock, no contract mediation.
- Simultaneously: `Ownable.owner` (confirmed via `OwnershipTransferred 0x0→0xf23d`), the LayerZero
  **delegate** (`endpoint.delegates(vault)=0xf23d`), holder of **`DEFAULT_ADMIN_ROLE`**, and the
  contract **deployer**. Same address holds all four roles on the Monad peer too.
- Powers this single key confers:
  - `setPeer(eid, peer)` — **redefine the cross-chain peer** (i.e., authorize a different remote
    minter). Only-owner.
  - `setDelegate`, `setEnforcedOptions`.
  - As delegate, **reconfigure the LayerZero send/receive libraries and the DVN set** on the
    endpoint — the 4-of-4 DVN config in A2 is only as durable as this key; it can be lowered.
  - As `DEFAULT_ADMIN_ROLE`, **grant/revoke `ADMIN_ROLE`** to any address (including re-granting
    itself), so it indirectly holds every ADMIN power in B2 on demand.
- **Mitigation: none on-chain.**

### B2. `0x086eb9c2b14dd657ae77d07df9115a2f946ce327` — `ADMIN_ROLE`
- **Type: EOA.** `hasRole(ADMIN_ROLE, 0x086e…) = true` (confirmed live). Sole current ADMIN_ROLE
  holder. Same address holds `ADMIN_ROLE` on the Monad peer.
- Powers (from the target's own code):
  - **`adminWithdraw(token, amount, receiver)`** — the drain. In-code comment:
    *"grants the admin unrestricted access to ALL tokens and ETH held by this contract, including
    user deposits… There is no timelock or withdrawal cap."* **Already exercised — see report 02.**
  - `setRate` (share price is a pure function of this admin-set rate — see below), `setCap`,
    `setLockupPeriod`, `setEarlyRedemptionFee`, `addPeerEndpoint`/`removePeerEndpoint`.
- **The share price has no market check.** `previewDeposit`, `convertToAssets`, `totalAssets`, and
  the redemption math are all driven by `cumulativeRateFactor`, which grows purely from the
  admin-set `currentRate` (Taylor-series compounding). It is **not** a function of the vault's
  actual USDC balance — so on-chain solvency and the quoted share value are decoupled by design.

### B3. Cross-chain mint authority (the "separate contract with power" case)
- An inbound OFT message from the **Monad peer `0x2abc…`**, once attested by the **4 required
  DVNs**, reaches `_lzReceive → super._lzReceive (OFTCore) → _credit → _mint`, minting Agua shares
  on Ethereum to an arbitrary receiver. Those shares are redeemable for USDC via
  `redeemEarly`/`completeRedemption`.
- So the set {`peers[30390]` (owner-controlled), the 4 DVNs (delegate-controlled)} is a standing
  authority that can **create the token out of a cross-chain message** — power over the target that
  the token's *own* balance-of logic never names. Currently well-gated (4-of-4, canonical peer),
  but it belongs on the map as an upstream edge, and its gating is only as strong as key B1.

### B4. Standing approvals / exemptions — checked, none found
- **USDC allowance from the vault to any spender = 0** for the owner, admin, current peer, and the
  former "Rebalance" peer. The target grants no ERC20 allowances in code, and none exist on-chain.
- No fee-exemption / blacklist-bypass / secondary-minter role exists in the token beyond the OFT
  credit path (B3). The "token flawless, drained via a separate approved contract" pattern has
  **no ERC20-approval instance here** — the analogous power is instead concentrated in the two EOAs
  and the mint path above.

---

## C. Proxy resolutions (each followed to the code that runs)

| Address | Proxy? | Resolves to | Status |
|---|---|---|---|
| Target `0xa98b…a0f` | No | itself (non-upgradeable) | verified |
| USDC `0xa0b8…eb48` | Yes (`FiatTokenProxy`) | `0x4350…02dd` `FiatTokenV2_2` | canonical USDC |
| Monad USDC `0x7547…b603` | Yes (`FiatTokenProxy`) | `0xbd52…0b6d` | verified; provenance not independently confirmed (gap G4) |
| LZ EndpointV2 / SendUln302 / ReceiveUln302 / Executor | No | themselves | canonical LayerZero V2 |
| Monad peer `0x2abc…3ecc` | No | itself | verified, byte-identical to target |

---

## D. Role, ownership & peer history (events, not just current reads)

- **Ownership:** `OwnershipTransferred(0x0 → 0xf23d…)` at deploy; never transferred since.
- **Roles (net current):** `DEFAULT_ADMIN_ROLE → {0xf23d…}`; `ADMIN_ROLE → {0x086e…}`.
  History shows `0xf23d` granted itself `ADMIN_ROLE` and revoked it twice (blocks 25324362/382/383)
  — noise; it retains `DEFAULT_ADMIN_ROLE` and can re-grant at will. `RoleAdminChanged`: none
  (ADMIN_ROLE's admin is DEFAULT_ADMIN_ROLE).
- **Peer:** `peers[30390]` was set to `0x95326f35…` (block 25324382) then **changed** to the
  current `0x2abc…` (block 25324388, ~1 min later). The first value is an **Ethereum** contract
  named `Rebalance` — a transient mis-wire, now disconnected (holds no role/approval/shares over
  the vault). Documented in `report/04_SIBLINGS_CONTEXT.md`.
- The custom state-sync array `getPeerEndpoints()` is **empty**, so `setRate`/`setCap`/etc. do
  **not** currently broadcast cross-chain; the rate is maintained manually per chain (both chains
  read the same `currentRate`).
