# 04 — Sibling / Related-Protocol Context

These contracts were **deployed by the same owner/deployer EOA `0xf23d…dc69`** as the Agua vault.
They are **NOT live dependencies or authorities of the target** — verified: they hold no role, no
approval, no share balance, and no peer link to `0xa98b…a0f` (the one exception is a transient
mis-wire, below). They are provided as **leads**, because they share Agua's admin keys and treasury
(`0x086e…`) and therefore its blast radius, and because the swept USDC plausibly settles through
this machinery. Whether to pull them into audit scope is a scoping decision (gap G8).

## The `Rebalance` transient mis-wire (the one on-chain touch)
- `0x95326f35e6fdc87956c1d0445e03f6ec5811cfe7` — verified **`Rebalance`** on Ethereum.
- It was set as the target's `peers[30390]` at block 25324382 and **replaced 6 blocks later**
  (25324388) by the real Monad peer `0x2abc…`. For ~1 minute the OFT peer slot pointed at an
  Ethereum contract's address — a config quirk (same-address deployment or a corrected mistake),
  now disconnected.
- What it actually is (`source/ethereum/Rebalance.sol`): an `AccessControl`-gated manager that moves
  underlying between **Peg Stability Modules** (`IPegStabilityModule`) and **Asset Adapters**
  (`IAssetAdapter`) — `rebalance()` (CONTROLLER role) pulls from a PSM and deposits to an adapter;
  `refill()` redeems adapter shares to cover a PSM shortfall. **It never references the Agua vault,
  USDC, or `OpportunityOVault`** (0 textual hits). Different subsystem.
- Live check: `hasRole(ADMIN)/(DEFAULT_ADMIN)` on the Agua vault = false; USDC allowance from vault
  = 0; holds 0 Agua shares and 0 USDC. **No live power over the target.**

## Full sibling catalogue (deployed by `0xf23d…`, Ethereum)
| Address | Name | Note |
|---|---|---|
| `0x6ba949c39c2ef9748c8e3eac58f7099f0543c19f` | **RollingBond** | Referenced in `OpportunityOVault` comments (shared `MAX_RATE`/compounding math). |
| `0xfd36896c28f168bff79c9e7d57307e4a2645da4f` | **RollingBond** | Second instance. |
| `0xeae91b4c84e1edfa5d78dcae40962c7655a549b9` | **PSM** | Peg Stability Module. |
| `0x813b0857e016b7ae5fb57f464dfad8ee7b74232e` | **PSM** | Second PSM. |
| `0xd3fd63209fa2d55b07a0f6db36c2f43900be3094` | **Savingcoin** | Yield-bearing coin. |
| `0xb95289df7857b27509151a10612ada745c9934ed` | **VaultSharesOracle** | Share-price oracle. |
| `0x2adf038b67a8a29cda82f0eceb1ff0dba704b98d` | AssetAdapter | |
| `0xb82749f316cb9c06f38587abecf3eb1bc842cc93` | AssetAdapter | |
| `0xc5dea68cce26c014bec516cda70c107c534a73c4` | AssetAdapter | |
| `0x86ac8e29be5ad83c611fe054df20970d3b4f9be0` | AssetAdapter | |
| `0xa100a910a30b745064d7174863b730ad6d92fe64` | AssetAdapter | |
| `0xa296f074cd80e86731a2b12c132ebea155a42203` | MorphoUnderlyingAdapter | Ties to Morpho (matches the $6.95M flow to Morpho's adapter in report 02). |
| `0xb595ba80d38b8e4c9894a6734a1b9a7b198870a2` | MorphoUnderlyingAdapter | |
| `0xa8c37368…` +6 more | **AssetRegistry** ×7 | |
| `0xe7b9d18af42b80bba370dfdd9c4d7b6f0b820cef` | **MockUSD** | ⚠️ test token deployed on **mainnet**. |
| `0x331ae83c9ef83f1a2e408eedca49a68bb1ec5954` | **MockUSD** | ⚠️ paired with a RollingBond instance. |
| `0x14e31c26e099a0a7489237345f9a469eddbec0f8` | (unverified) | Unverified bytecode. |
| `0xf3fce677743350629dd1ec0820fbe6f72c5871c3` | Rebalance | Earlier Rebalance instance. |

Observations for the auditor (not conclusions):
- **Shared-key blast radius:** these share Agua's `0xf23d…` deployer/admin and the `0x086e…`
  treasury. One key compromise is common-mode across the whole suite.
- **MockUSD on mainnet:** at least two `MockUSD` tokens and RollingBond instances wired to them are
  live on mainnet — worth confirming no production contract references a mock asset.
- **Treasury ↔ adapters:** the `MorphoUnderlyingAdapter` sibling and the $6.95M Morpho flow (report
  02) suggest the swept USDC is (partly) deployed through this same adapter machinery — a possible
  bridge between the "where's the backing" question (G1) and this suite.
