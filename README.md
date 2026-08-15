# Contract Dependency Map — Agua Global Carry Vault (`aguaUSDCgc`)

**Target:** `0xa98b4a70e17e55045cde4972b95bc2e8cec22a0f` — `OpportunityOVault`, Ethereum mainnet
**Purpose:** Pre-audit surface mapping. Expand the single handed-over address into the full
graph an auditor must look at — everything the target leans on (downstream) **and** everything
that holds power over it (upstream) — resolved through proxies to real code, with live on-chain
state recorded beside the code. **This package does not assess exploitability.** It exists so the
audit that follows cannot be blindsided by a contract it never opened.

> Scope note: this repository was empty. It is now the delivery vehicle for the map itself.

---

## What this is (and how to read it)

| File | Contents |
|---|---|
| **`report/01_RESOLVED_MAP.md`** | The whole resolved graph: target, downstream, upstream, every proxy followed through to the code that runs, who controls each. Start here. |
| **`report/02_LIVE_STATE_REALITY.md`** | Chain-truth: real reserves vs. claimed assets, role/peer/ownership history, the `adminWithdraw` sweep trace, and where the money went next. |
| **`report/03_UNRESOLVED_GAPS.md`** | Explicit blind-spot list — every reference not fully followed, every authority not pinned down, with what each gap might be hiding. |
| **`report/04_SIBLINGS_CONTEXT.md`** | Related-protocol contracts (RollingBond, PSM, AssetAdapters, …) sharing the same admin keys/treasury. **Not** live edges of the target; leads for scope decisions. |
| **`report/05_ADVERSARIAL_AUDIT.md`** | The adversarial audit that followed the map: system model, invariants, and the hunt for unprivileged value extraction / authority seizure. **Result: 0 findings clear the disproportionality gate**, with a full coverage map of what was dismissed and why. |
| `data/registry.csv` | Flat address registry (chain, address, name, role, proxy-impl, status). |
| `data/graph.json` | Machine-readable nodes + directed edges. |
| `data/state.json` | Full consolidated live-state snapshot (single source of truth for every number in the reports). |
| `source/ethereum/OpportunityOVault.sol` | The only custom/project contract (the target; Monad peer is byte-identical). |
| `source/ethereum/Rebalance.sol` (+ interfaces) | The contract briefly mis-wired as the cross-chain peer. |
| `source/MANIFEST.md` | All 55 verified source files with origin (custom vs. OpenZeppelin/LayerZero). |

## Provenance of the data

All on-chain facts were read via the **Etherscan V2 API** (`getsourcecode`, `eth_call`,
`getLogs`, `getcontractcreation`, `eth_getStorageAt`) against **Ethereum (chainid 1)** and
**Monad (chainid 143)**, as of **2026-08-15**. Live values (balances, `totalAssets`, cumulative
rate factor) drift block-to-block; the reserve-vs-claim gap is structural, not a snapshot artifact.

## The one-paragraph picture

Agua is a genuine LayerZero V2 **OFT** whose share token *is* the omnichain token, paired with an
ERC-4626 façade (standard `mint/withdraw/redeem` are disabled; only `deposit()` and the custom
redemption flow work). Its downstream graph is small and almost entirely **known-good**: Circle
**USDC** as the asset, the **canonical LayerZero V2** messaging stack (EndpointV2 → SendUln302 /
ReceiveUln302 → Executor), a **4-of-4 required-DVN** config (hardened, not weakened), and one
cross-chain peer — a byte-identical `OpportunityOVault` on **Monad**. The risk is entirely
**upstream and in live state**: two plain **EOAs** (no multisig, no timelock) hold total power —
one is owner + LayerZero delegate + `DEFAULT_ADMIN_ROLE`, the other holds `ADMIN_ROLE` whose
`adminWithdraw` grants *"unrestricted access to ALL tokens… including user deposits… no timelock
or withdrawal cap"* (the contract's own words). On-chain, that power has already been fully
exercised: the vault holds **$9.66 of real USDC against a $12.86M claim**, ~**$14.77M** having been
swept to the admin EOA and redeployed across Enso / Morpho / Maple / CCTP / CoW / Paraswap and a
large unlabeled EOA. Full detail, addresses, and the blind-spot list are in `report/`.
