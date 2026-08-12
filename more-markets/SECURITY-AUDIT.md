# MORE Markets — Adversarial Security Audit (low-capital value-extraction focus)

**Target:** the contract set in `more-markets/` (Aave-V3 fork on Flow EVM, chain 747), block ~75,163,945 (2026‑08‑12).
**Method:** byte-level diff of every provided `.sol` against upstream (`aave-v3-core` master and `safe-smart-account` v1.4.1), adversarial read of every deviation, on-chain fetch+analysis of the off-set trust edges (oracle wrappers, reserve tokens), and on-chain wiring/price verification with `cast`. Foundry installed and used for on-chain verification.

---

## VERDICT

**ZERO qualifying findings.** Every value-custody and authority contract in the set was analyzed and is **byte-identical to audited upstream** (Aave `aave-v3-core` master + Gnosis Safe v1.4.1), except two admin-only hardening tweaks that are not attacker-reachable. No low-capital/unprivileged path to disproportionate value or control was found in the visible code.

Coverage of TVL: the upstream inventory (README) enumerated **≈100% of protocol TVL** — Market 1 ≈ $4.21M across the 12 provided contracts, Market 2 ≈ $101. **~100% of protocol TVL was enumerated upstream; this verdict covers that visible remainder in full for value custody.** The verdict is therefore NOT capped at INCONCLUSIVE by an enumeration gap for custody.

Residual risk is confined to items **outside on-chain source scope or outside the provided set**, none of which are value-custody and none of which yield an attacker-reachable disproportionate gain (detailed below as contingencies, not findings):
- Admin/governance is a real, in-the-money target (5-of-9 Safe controls the $4.2M market) but only via **key/signer compromise or insider action — explicitly out of scope** (not analyzable from source; the Safe code itself is canonical).
- External oracle integrity (Pyth signing, Ankr ratio feed) — external, out of scope; the MORE-deployed wrapper code that consumes them is correct and not attacker-manipulable (verified).
- Absent-from-set dependencies (current `RewardsController` impl, full oracle-source set, interest-rate strategies) — contingent, but non-custodial or pure-math; the live ones fetched were clean.

---

## FUNDED + INCONCLUSIVE

**None.** No contract holding ≥ $10k came back INCONCLUSIVE. All 12 funded contracts (the six aToken custodians + Pool/Configurator/ACL/Oracle/Provider/Safe controllers) are verified source and were analyzed to DEEP tier via byte-diff against audited upstream. Nothing funded was left unanalyzed or reasoned-from-raw-bytecode.

---

## FINDINGS

**No CONFIRMED findings. No UNVERIFIED HYPOTHESES that clear the disproportionality + reachability + scope gate.**

The full modification surface of the fork (the only non-canonical code an attacker could target) is three items, all analyzed and none exploitable:

1. **`Pool.setReserveInterestRateStrategyAddress`** (`shared-implementations/pool-implementation/.../Pool.sol:634-640`) adds `reserve.updateState` + `reserve.updateInterestRates(...,0,0)` around the strategy swap. Guarded `onlyPoolConfigurator` (admin). Correct interest accrual before the swap; benign. **Not attacker-reachable.**
2. **`ConfiguratorLogic._initReserve`** adds `require(input.underlyingAssetDecimals >= ReserveConfiguration.DEBT_CEILING_DECIMALS, INVALID_RESERVE_PARAMS)`. Guarded `onlyAssetListingOrPoolAdmins` (admin). Strictly a hardening check. **Not attacker-reachable.**
3. Everything else across Pool, all logic libraries, AToken + all token base classes, PoolConfigurator, ACLManager, AaveOracle, PoolAddressesProvider, the immutable-admin proxies, and SafeL2/Safe is **0-line diff** vs upstream.

---

## COVERAGE

**Depth tiers (all contracts in the provided set):**

DEEP (every function; here achieved by byte-diff vs audited upstream + adversarial read of each deviation and each value path):
- Pool impl `0x91eB147463a84112a57DAd27a180cDfDd628806B` — DEEP (4-line admin-only diff)
- AToken impl `0x035021EbF71626E1DFcabDf180fCE5AF6e078a89` — DEEP (0-diff; the $4.2M custody logic)
- PoolConfigurator impl `0x5bF5eF4a7bE7BB19fC388DAcF90D7c3cf9950B0B` — DEEP (0-diff)
- ConfiguratorLogic — DEEP (5-line admin-only diff)
- SupplyLogic, BorrowLogic, LiquidationLogic, FlashLoanLogic, ValidationLogic, GenericLogic, ReserveLogic — DEEP (all 0-diff)
- ACLManager `0x5729Bd11…B1A5D` — DEEP (0-diff; role authority)
- AaveOracle `0x7287f12c…41cB1` — DEEP (0-diff; pricing authority)
- PoolAddressesProvider `0x1830a964…Cfd9A` — DEEP (0-diff; registry authority)
- SafeProxy `0x02362E52…46447` + SafeL2 impl `0x29fcB43b…0C762` — DEEP (0-diff vs Safe v1.4.1; the 5-of-9 admin)
- 6 aToken proxies (WFLOW/ankrFLOW/USDF/stgUSDC/WETH/PYUSD0) — DEEP (immutable-admin proxy, 0-diff; resolve to the shared AToken impl)

SURVEY (full read / invariant / diff, byte-identical to upstream):
- EModeLogic, BridgeLogic, IsolationModeLogic, PoolLogic, WadRayMath, PercentageMath, MathUtils, ReserveConfiguration, UserConfiguration, DataTypes, PoolStorage, all interfaces — 0-diff vs upstream.
- Immutable-admin proxy contracts (Base/InitializableImmutableAdminUpgradeabilityProxy) — 0-diff.

Off-set trust edges (not in the set; fetched on-chain and analyzed — SURVEY):
- `PythAggregatorV3` wrappers (WFLOW/USDC.e/stgUSDC/WETH/USDF/PYUSD0 sources) — ZeroLend port; `getPriceUnsafe`; Pyth-signed prices; decimals align to 1e8. Not attacker-manipulable.
- `AnkrFlowToUsdFeed` (ankrFLOW source, prices the $2.48M reserve) — decimals correct (verified live: $0.0388), ratio capped ≤1e18, ratio from permissioned Ankr feed. Not attacker-settable.
- Reserve tokens ≥$10k — WFLOW (WETH9), ankrFLOW (CertificateToken), USDF (LZ OFT), stgUSDC (Circle FiatTokenV2_2), PYUSD0, WETH (OFTTokenERC20): all standard ERC20 local transfers — **none fee-on-transfer, none with reentrancy hooks, none rebasing-balanceOf.**

**DEGRADED (analyzed below SURVEY): none.** Every contract in the provided set received full byte-diff coverage.

**Material candidates dismissed (one line each):**
- First-depositor / aToken index inflation → *mitigated by design* (fixed `liquidityIndex=1e27`, scaled balances, donations don't move index; no attacker-listable fresh reserve).
- Fee-on-transfer desync on a live reserve → *unreachable* (no listed ≥$10k token is FoT) and would not profit the attacker anyway.
- Reentrancy via a hooked collateral token → *unreachable* (no listed token has ERC777/transfer-callback hooks; ankrFLOW/WETH/USDF/stgUSDC/PYUSD0 verified hook-free).
- Rebasing-balanceOf desync → *unreachable* (ankrFLOW is fixed-balance certificate; others standard).
- Oracle price manipulation → borrow vs inflated collateral / cheap liquidation → *out of scope* (Pyth prices are signed, not forgeable; Ankr ratio permissioned; not attacker-inducible) and decimals verified correct.
- `AnkrFlowToUsdFeed` missing ratio lower-bound / staleness → *contingent — unverified (external)*; only detonates if Ankr's feed itself returns a bad value, which the attacker cannot set.
- Pyth `getPriceUnsafe` staleness → *out of scope* (requires real price to move = market movement, not attacker-induced).
- `setReserveInterestRateStrategyAddress` / `ConfiguratorLogic` decimals check (the 2 fork diffs) → *unreachable* (admin-only).
- flashLoan premium / liquidation bonus / interest rounding → *mitigated (canonical)* / *profit proportional to attacker's own stake*.
- `RewardsController` current impl (recently upgraded 5× Apr-2025; absent from set) → *contingent — unverified*, but holds $0 and is non-custodial (cannot move pool collateral; can only DoS reward accrual, not steal).
- WETH/USDF/stgUSDC bridge-mint authority (LayerZero/Stargate/Circle) → *out of scope* (external integration; would depeg the token globally, not a MORE-code low-capital bug).
- Market 2 single-EOA admin (`0x1a638Eda…43499`) → *out of scope* (key/insider) and trivial value ($101).

---

## ASSUMPTIONS & LIMITATIONS

- **On-chain source only.** Key compromise, signer leakage, insider/operator action, and phishing are out of scope and are the most likely real path to the $4.2M (via the 5-of-9 Safe or Market-2 EOA). A clean code verdict is not a statement that the protocol is unlosable.
- **Upstream provenance assumption:** I treated `aave-v3-core` master and `safe-smart-account` v1.4.1 as the trusted baselines; every provided contract matched them byte-for-byte (whitespace-normalized), so soundness inherits from those audited codebases. If a hidden deviation existed only in deployed bytecode (not the verified source), it would not be visible here — but Blockscout verification ties source to bytecode, and I independently confirmed the live proxy→implementation slots match the analyzed implementations.
- **Contingent / absent components (stated plainly, not asserted safe):**
  - *Oracle price-source contracts* are MORE-deployed but outside the provided set. I fetched and analyzed the live sources for all six funded reserves and found them correct and non-manipulable; I did **not** exhaustively analyze the frozen-reserve sources (cbBTC `0x792be9af…`, WBTC `0xa406284c…`) or the underlying Pyth core / Ankr ratio-feed contracts. Findings depending on oracle integrity are contingent on those external components.
  - *`RewardsController` current implementation* (`0x8048d5e7…`, the RECENT-UPGRADES item) is absent from the set. It holds $0 and is non-custodial; a bug there could grief reward accrual or DoS aToken mint/burn but cannot extract pool collateral. Marked contingent-but-non-value-bearing.
  - *Interest-rate strategy contracts* are canonical Aave pure-math with no custody; not byte-verified here. Contingent, low impact.
  - *ACL role holders beyond the Market-1 Safe* were not enumerated (per README's own COULD-NOT-ENUMERATE); if a non-Safe address secretly holds RiskAdmin/AssetListingAdmin, that is an authority-concentration risk realized only through that key — out of scope (key/insider).

---

## CALIBRATION

- **Severity:** n/a — zero findings. The two fork modifications are admin-only and benign; no disproportionate-gain path exists in the visible code.
- **Confidence in the zero:** HIGH for the visible value-custody + authority code, grounded in *execution evidence* — byte-level diff against audited upstream (0 deviations except 2 admin-only tweaks), plus live on-chain confirmation that the analyzed implementations are the deployed ones and that oracle decimals/prices are correct. This is a well-defended zero, not an "I couldn't see it" zero.
- **Honesty boundary:** the zero applies to the analyzed code (≈100% of TVL). It does **not** extend to key/signer security, the external Pyth/Ankr oracle inputs, or the non-custodial absent components listed above, which remain contingent by construction.
