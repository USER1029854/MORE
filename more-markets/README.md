# MORE Markets — Contract Inventory (Defensive Review)

**Protocol:** MORE Markets (Aave-V3 fork, permissionless lending)
**DefiLlama:** https://defillama.com/protocol/more-markets
**Website:** https://www.more.markets
**Chain:** Flow EVM mainnet (chain id `747`) — **the only chain the protocol runs on.** Flow EVM is a fully EVM-equivalent execution environment, so standard EVM tooling (Etherscan-style APIs, `eth_call`, `eth_getStorageAt`) works against it. This is **not** a non-EVM chain and no special access beyond an EVM archive/indexer was required.
**Explorer used:** [evm.flow.com](https://evm.flow.com) (Blockscout instance for Flow EVM; `evm.flowscan.io` redirects here). **Etherscan V2 does not support Flow EVM** (chain id 747 is absent from `https://api.etherscan.io/v2/chainlist` as of this review), so all verified-source/ABI/log/proxy lookups were done against Blockscout's `/api/v2` and legacy `/api` (Etherscan-compatible) endpoints, plus raw `eth_call`/`eth_getStorageAt`/`eth_getLogs` JSON-RPC via `evm.flow.com/api/eth-rpc`.
**Read as of:** block **75,157,267** on Flow EVM, **2026-08-12** (all balances/prices/roles below are point-in-time as of this block; re-verify before acting on this document).

MORE Markets runs **two independent Aave-V3-style lending markets**, each with its own full pool stack (`PoolAddressesProvider`, `Pool`, `PoolConfigurator`, `ACLManager`, `AaveOracle`, `AaveProtocolDataProvider`), registered under one shared `PoolAddressesProviderRegistry`:

| Market | `PoolAddressesProvider` | `getMarketId()` | On-chain TVL (aToken balances × oracle price, this read) |
|---|---|---|---|
| Market 1 | `0x1830a96466d1d108935865c75B0a9548681Cfd9A` | "More Flow Market" | **≈ $4,207,573** |
| Market 2 | `0xC75401A18Cd8a4A36b2F3F5945ee99223745b568` | "More Degen Market Flow" | **≈ $101** |

DefiLlama's adapter (`projects/more-markets/index.js` in `DefiLlama-Adapters`) tracks both markets by their `AaveProtocolDataProvider` addresses (`0x79e71e3c0EDF2B88b0aB38E9A1eF0F6a230e56bf` and `0xF580F6F3A2223Db22294c2241c7e0Cc401d20659`), summing `balanceOf(aToken)` on each underlying — i.e. only ever the *currently listed, currently live* reserve set. It cannot see frozen/deprecated reserves that still hold dust, orphaned/legacy implementation contracts, superseded proxy implementations, or the wider admin/registry/treasury/incentives graph — this document fills those gaps.

## Biggest funded contract

**`mFlowANKRFLOW` aToken — `0xD10cd10260e87eFdf36618621458eeAA996B8267`** (Market 1 / "More Flow Market")
Holds **63,457,173 ankrFLOWEVM** (`0x1b97100eA1D7126C4d60027e231EA4CB25314bdb`), ≈ **$2,486,120.69** at the on-chain oracle price read (`0x0327...` FLOW-denominated Pyth price, $0.039178/ankrFLOWEVM). This single reserve is larger than the rest of the protocol's on-chain holdings combined.

---

## Included contracts (hold or control ≥ $10k)

All 12 contracts below are on **Flow EVM**, **all fully verified** on Blockscout (no decompilation was necessary for any included contract — see DECOMPILATION STATUS). Each has its own subfolder under `contracts/` with `source/` (full multi-file verified source tree), `abi.json`, `metadata.json` (compiler version/settings, EVM version, optimization, license, constructor args raw+decoded, linked libraries, proxy/implementation info), and bytecode. Shared implementation contracts (the same logic contract reused by multiple proxies) are stored once under `shared-implementations/` and referenced from each proxy's folder to avoid duplication.

| # | Contract | Address | Role | Balance / Controls | Proxy? |
|---|---|---|---|---|---|
| 1 | PoolAddressesProvider (Market 1) | `0x1830a96466d1d108935865c75B0a9548681Cfd9A` | admin/governance, registry | controls $4.2M market | no (plain owned contract) |
| 2 | Pool (Market 1) | `0xbC92aaC2DBBF42215248B5688eB3D3d2b32F2c8d` | pool/vault orchestrator, user-callable | controls $4.2M market | **yes**, EIP-1967 |
| 3 | PoolConfigurator (Market 1) | `0x8385Ed74A1A49ebd08044b17e17153cb9d0F0AD9` | admin/governance | controls $4.2M market | **yes**, EIP-1967 |
| 4 | ACLManager (Market 1) | `0x5729Bd11b09fA80487221C32F47d22fC255B1A5D` | admin/governance (role registry) | controls $4.2M market | no |
| 5 | AaveOracle (Market 1) | `0x7287f12c268d7Dff22AAa5c2AA242D7640041cB1` | oracle/registry | controls pricing for $4.2M market | no |
| 6 | Safe multisig (Market 1 owner/ACLAdmin) | `0x02362E5221B1D6045781975E5e9b3a9507A46447` | admin/governance | controls entire $4.2M market (upgrade/pause/role/oracle-source authority) | **yes**, Gnosis `SafeProxy`→`SafeL2` |
| 7 | aToken mFlowWFLOW | `0x02BF4bd075c1b7C8D85F54777eaAA3638135c059` | pool/vault | **$504,346.97** | **yes**, EIP-1967 |
| 8 | aToken mFlowANKRFLOW | `0xD10cd10260e87eFdf36618621458eeAA996B8267` | pool/vault | **$2,486,120.69** (biggest) | **yes**, EIP-1967 |
| 9 | aToken mFlowUSDF | `0xe43fe00AEA059f3A756CF556655B5A27FAf9bEC5` | pool/vault | **$645,861.01** | **yes**, EIP-1967 |
| 10 | aToken mFlowStgUSDC | `0x49c6b2799aF2Db7404b930F24471dD961CFE18b7` | pool/vault | **$314,992.03** | **yes**, EIP-1967 |
| 11 | aToken mFlowWETH | `0xaD412305cF8aD9545759466F3d889438598F773F` | pool/vault | **$124,644.54** | **yes**, EIP-1967 |
| 12 | aToken mFlowPYUSD0 | `0x8Dc4cD78A28D83dc5B564E6b9Fb611DF6Dca3b3C` | pool/vault | **$131,544.58** | **yes**, EIP-1967 |

**Sum of directly-held funds (aTokens 7–12): $4,207,509.82.** The remaining ≈ $63.51 of Market 1's on-chain total sits in the frozen WBTC reserve (see Dropped Contracts).

### 1. PoolAddressesProvider (Market 1) — `contracts/01-pool-addresses-provider/`
- **Role:** admin/governance + registry. The single source of truth the rest of the market's contracts trust for each other's addresses; owner can repoint `Pool`, `PoolConfigurator`, `ACLManager`, `PriceOracle`, `PriceOracleSentinel`, `PoolDataProvider` at will (`setPoolImpl`, `setPoolConfiguratorImpl`, `setACLManager`, `setPriceOracle`, `setACLAdmin`, generic `setAddress(id, addr)`).
- **Owner / ACLAdmin:** `0x02362E5221B1D6045781975E5e9b3a9507A46447` (Gnosis Safe, 5-of-9 — contract #6).
- **Key admin functions:** `setPoolImpl(address)`, `setPoolConfiguratorImpl(address)`, `setPriceOracle(address)`, `setACLManager(address)`, `setACLAdmin(address)`, `setAddress(bytes32,address)`, `transferOwnership(address)`.
- **No user-callable functions** (pure config/registry contract).
- **Constructor args:** `marketId = "More Flow Market"`, `owner = Safe`.
- **Dependencies:** registered in `PoolAddressesProviderRegistry` (`0x62Ca0121B1a851a51467BBeefB5D8Ab730cE4c7C`, id `40`) — dropped, see below.

### 2. Pool (proxy) — `contracts/02-pool-proxy/`, implementation → `shared-implementations/pool-implementation/`
- **Proxy:** `InitializableImmutableAdminUpgradeabilityProxy`, EIP-1967 implementation slot resolves on-chain to **`0x91eB147463a84112a57DAd27a180cDfDd628806B`** (`Pool.sol`). Admin is an **immutable constructor value, not the EIP-1967 admin storage slot** (that slot reads `0x0`, as expected for Aave's immutable-admin proxy pattern) — confirmed by calling `admin()` with `msg.sender` spoofed to the PoolAddressesProvider via `eth_call{from:...}`, which returned `0x1830a96466d1d108935865c75B0a9548681Cfd9A` (the PoolAddressesProvider, contract #1).
- **Role:** pool/vault orchestrator — the main **user-callable** entry point. Underlying funds physically sit in the aToken contracts (7–12), but `Pool` is what moves them.
- **Key user-callable functions:** `supply(asset,amount,onBehalfOf,referralCode)`, `withdraw(asset,amount,to)`, `borrow(asset,amount,interestRateMode,referralCode,onBehalfOf)`, `repay(...)`, `liquidationCall(collateralAsset,debtAsset,user,debtToCover,receiveAToken)` (keeper/liquidator-callable), `flashLoan(...)`, `setUserUseReserveAsCollateral`, `setUserEMode`.
- **Key admin-only functions:** `initReserve`, `dropReserve`, `setReserveInterestRateStrategyAddress`, `resetIsolationModeTotalDebt` (all `onlyPoolConfigurator`, i.e. only contract #3 can call).
- **External/library dependencies (linked at compile time, DELEGATECALL, not separately privileged):** `SupplyLogic` `0x7f2b61478aAB35b2412A98481b74f87F329f3Ca3`, `BorrowLogic` `0xB8e587F477655Fd29D6C14548ce29fD8E8851Caf`, `LiquidationLogic` `0x8240493C804A96E992d28bBEA96C3A1a4AD034cd`, `EModeLogic` `0xb08A68238EdF1251f82FA2C82494Faaac58A4DEC`, `BridgeLogic` `0x76Af77a51244BfBB17e5f78318709dD9619409e3`, `FlashLoanLogic` `0xbeA39a60a6265D3Fd2E0C0C222f6cc27909Cd17b`, `PoolLogic` `0x29166f43aA95911CbffBB394f0C05B5c48836796` (all $0 balance, not independently callable as fund-holding contracts — dropped, see below).
- **Balance:** $0 native / $0 tokens (by design — Aave v3 Pool never custodies funds itself).

### 3. PoolConfigurator (proxy) — `contracts/03-pool-configurator-proxy/`, implementation → `shared-implementations/pool-configurator-implementation/`
- **Proxy → implementation:** **`0x5bF5eF4a7bE7BB19fC388DAcF90D7c3cf9950B0B`** (`PoolConfigurator.sol`) — same implementation contract is shared by **both** markets' PoolConfigurator proxies (verified: Market 2's PoolConfigurator proxy `0x543E39DF1015A5D1D23285d59EC1C2622d2DC85B` resolves to the identical implementation address).
- **Admin:** confirmed on-chain via spoofed `admin()` call = PoolConfigurator's own proxy is admin-of the aToken/debtToken proxies it deploys (see #7–12); PoolConfigurator's own admin is the PoolAddressesProvider (#1).
- **Role:** admin/governance — risk/param management.
- **Key admin-only functions:** `initReserves`, `updateAToken`, `updateStableDebtToken`, `updateVariableDebtToken`, `setReserveBorrowing`, `setReserveFreeze`, `setReservePause`, `setReserveFactor`, `setPoolPause`, `configureReserveAsCollateral`, `setSiloedBorrowing`, `updateBridgeProtocolFee`, `setDebtCeiling`. **These functions directly control whether reserves 7–12 are frozen/paused and where treasury proceeds go.**
- **Balance:** $0.

### 4. ACLManager (Market 1) — `contracts/04-acl-manager/`
- **Role:** admin/governance — central `AccessControl` role registry for the whole market (PoolAdmin, EmergencyAdmin, RiskAdmin, AssetListingAdmin, FlashBorrower, Bridge).
- **On-chain role check performed:** the Market-1 Safe (`0x02362e...`) holds `isPoolAdmin = true`; `isEmergencyAdmin`, `isRiskAdmin`, `isAssetListingAdmin` all read `false` for that address at read time (those roles were not found granted to any address probed in this review — see COULD-NOT-ENUMERATE).
- **Key admin functions:** `addPoolAdmin`, `addEmergencyAdmin`, `addRiskAdmin`, `addAssetListingAdmin`, `grantRole`/`revokeRole` (inherited OZ `AccessControl`), `setRoleAdmin`.
- **Balance:** $0. Included because it gate-keeps every privileged function across #2/#3/#5.

### 5. AaveOracle (Market 1) — `contracts/05-aave-oracle/`
- **Role:** oracle/registry. `BASE_CURRENCY = address(0)` (USD-denominated), `BASE_CURRENCY_UNIT = 1e8`.
- **Key admin function:** `setAssetSources(address[] assets, address[] sources)` — **a compromised admin here can redirect any reserve's price feed and enable under-collateralized borrowing/drain-by-bad-liquidation** against the $4.2M pool; this is why it is included despite $0 own balance.
- **Per-asset price sources read on-chain (`getSourceOfAsset`)**, external dependencies:
  - WFLOW → `0xA0f0D87c10A5DedBD79c2EE116bea1339bF5525D`
  - ankrFLOWEVM → `0xb9C94fC69Bf20fab29C146b1Efa1B2671328D5Dc`
  - USDC.e → `0xA03738Db9b78Ee011a1607B4726C11862EaB1f40`
  - cbBTC → `0x792be9af3e07e9C27B7575Af31C678Fe4BF2a0Ab`
  - USDF → `0x69427cDe8c085c3cB44F2666784ecE8721298A7C` (MORE-deployed `PythAggregatorV3` wrapper)
  - stgUSDC → `0xA03738Db9b78Ee011a1607B4726C11862EaB1f40` (same source as USDC.e)
  - WETH → `0x0156381a3eEA2552034821FE5CeEfD3c2D8a1D6C` (MORE-deployed `PythAggregatorV3` wrapper)
  - WBTC → `0xa406284cEeE3a3d5fdBf728ef6b56A8788a6dAB9`
  - PYUSD0 → `0x69427cDe8c085c3cB44F2666784ecE8721298A7C` (shared with USDF)
  - None of these price-source contracts hold protocol funds themselves; they are read-only feeds and are not included as separate inventory entries, but are documented here as the oracle's external-call dependencies. They were **not individually verified/decompiled** (out of scope — they are third-party feeds, not MORE Markets contracts); see COULD-NOT-ENUMERATE.
- **Balance:** $0.

### 6. Safe multisig (Market 1 admin) — `contracts/06-safe-admin-multisig/`, implementation → `shared-implementations/safel2-implementation/`
- **Address:** `0x02362E5221B1D6045781975E5e9b3a9507A46447` — Gnosis `SafeProxy` → implementation `SafeL2` `0x29fcB43b46531BcA003ddC8FCB67FFE91900C762`.
- **On-chain read:** `getOwners()` → 9 owners, `getThreshold()` → **5**. Owner addresses: `0xDf5D39d3D5fb69c2FA3BFAD12B1eeCFa7764F279`, `0xDAFe8210b136d48d3e6828b6602a2fB63e4ebA3c`, `0xa8daE664252fC80463791AE6aC29269b2c2DB7dD`, `0x78ec02fE7b51d97aFa7D13e5748514fC10CC6ea2`, `0x4406d8E9CD882800887541f9108D385116E062Eb`, `0xe8c7C520426746141D0921034bEc0F0315ccb88e`, `0x007077Bf333c69673a13a897039DcAF99b505C1a`, `0x87Bb72aCbE36C1DB588DBf995cCE8EaE5bCbC59B`, `0x9B4E845b3b0151A84dc11D4734E4FA61A4B934DB`.
- **Role:** admin/governance — owner of #1 and `PoolAddressesProviderRegistry`, `isPoolAdmin` on #4. Effectively **the ultimate controller of the entire $4.2M Market-1 pool**: can retarget Pool/PoolConfigurator implementations, add/remove ACL roles, and change price-oracle sources, all via 5-of-9 multisig execution (`execTransaction`).
- **Balance:** $0 native / no token holdings found. Included purely on **"controls ≥ $10k"**, not on direct custody.

### 7–12. aTokens (Market 1 reserves) — `contracts/07…12/`, implementation → `shared-implementations/atoken-implementation/`
All six are `InitializableImmutableAdminUpgradeabilityProxy` → the **same shared** `AToken` implementation `0x035021EbF71626E1DFcabDf180fCE5AF6e078a89`. Admin (confirmed via spoofed `admin()` call on one representative, `mFlowWFLOW`) = PoolConfigurator proxy (#3), matching the standard Aave-v3 `_initTokenWithProxy` pattern.
- **Role:** pool/vault — each aToken is the actual custodian of its reserve's supplied liquidity (`balanceOf(underlying, aToken)` = what's really held); "shares" are minted 1:1-scaled to depositors.
- **Key user-callable functions (via Pool, `onlyPool`-gated at the token level for mint/burn):** `transfer`, `approve`, `permit`; deposit/withdraw happen through `Pool.supply`/`Pool.withdraw`, which call the token's `mint`/`burn`.
- **Key admin-only functions:** `mint`/`burn`/`transferOnLiquidation`/`transferUnderlyingTo` (all `onlyPool`), `setIncentivesController` (via `updateAToken` on PoolConfigurator), `RESERVE_TREASURY_ADDRESS()` — all six read the **same shared treasury**, `0x386ADC21013d47785c6A180Fe3c5DFdE8649CFDA` (see Dropped Contracts — currently holds only ≈ $5.85 in accrued reserve-factor aTokens across all 9 Market-1 reserves, itself below the $10k bar).
- **Incentives controller (all six, live, on-chain read via `getIncentivesController()`):** `0xEdcF3F193831F41fe193D3508a984189e20ac3Da` (proxy; current implementation `0x8048d5e79a8469a146d017084EDa4E8102944C30` — see "Recent implementation changes" below). Holds $0 currently.
- **Underlying balances / USD value (oracle price × balance, this read):**
  | Reserve | aToken | Underlying balance | USD |
  |---|---|---|---|
  | WFLOW | `0x02BF4bd075c1b7C8D85F54777eaAA3638135c059` | 15,326,438.92 WFLOW | $504,346.97 |
  | ankrFLOWEVM | `0xD10cd10260e87eFdf36618621458eeAA996B8267` | 63,457,173.19 ankrFLOWEVM | $2,486,120.69 |
  | USDF | `0xe43fe00AEA059f3A756CF556655B5A27FAf9bEC5` | 645,828.59 USDF | $645,861.01 |
  | stgUSDC | `0x49c6b2799aF2Db7404b930F24471dD961CFE18b7` | 315,032.71 stgUSDC | $314,992.03 |
  | WETH | `0xaD412305cF8aD9545759466F3d889438598F773F` | 66.19 WETH | $124,644.54 |
  | PYUSD0 | `0x8Dc4cD78A28D83dc5B564E6b9Fb611DF6Dca3b3C` | 131,537.97 PYUSD0 | $131,544.58 |

---

## Discovery methodology (how every contract was found)

1. **DefiLlama protocol API** (`https://api.llama.fi/protocol/more-markets`) → confirmed chain (`Flow`), category, `tvlCodePath`.
2. **DefiLlama-Adapters source** (`projects/more-markets/index.js`, `projects/helper/aave.js` on GitHub) → revealed the two seed addresses are `AaveProtocolDataProvider` instances passed into the shared `aaveExports`/Aave-v3 helper, one per market.
3. **On each `AaveProtocolDataProvider`:** called `ADDRESSES_PROVIDER()` → got both `PoolAddressesProvider` addresses.
4. **On each `PoolAddressesProvider`:** called `getPool()`, `getPoolConfigurator()`, `getPriceOracle()`, `getACLManager()`, `getACLAdmin()`, `getPoolDataProvider()`, `owner()`, `getMarketId()` → got the full per-market core contract set and identified the admin (Safe for Market 1, EOA for Market 2).
5. **On each `Pool`:** called `getReservesList()` → got every underlying reserve address (9 for Market 1, 3 for Market 2 — this is the *live* set; see COULD-NOT-ENUMERATE for what this can miss).
6. **On the `AaveProtocolDataProvider`:** called `getReserveTokensAddresses(asset)` for every reserve → got every `aToken`/`stableDebtToken`/`variableDebtToken` address (36 token contracts total).
7. **Balance sweep:** for every aToken, called `underlying.balanceOf(aToken)`; for every debt token, called `underlying.balanceOf(debtToken)` (confirmed $0 for all — debt tokens are non-transferable accounting tokens, they never hold the underlying). Converted to USD using the market's own on-chain `AaveOracle.getAssetPrice(asset)` (not DefiLlama's off-chain price service, which lacks price data for cbBTC/USDC.e/TRUMP on Flow) — this is the authoritative $ figure used throughout this document.
8. **Legacy/deprecated contract sweep (catches what DefiLlama's live-reserve-only method misses):** pulled the **full transaction history of the deployer EOA** `0x1a638EdA3f63f7a311e2C83f51201EBB42B43499` (`txlist` via Blockscout's Etherscan-compatible API) — 239 transactions, **64 direct contract-creation transactions**, spanning Jan 2025 → Nov 2025. Every created address was resolved via Blockscout's `/api/v2/addresses/{addr}` (`name`, `is_contract`, `coin_balance`, `has_tokens`) and, for token holdings, `/api/v2/addresses/{addr}/tokens`. This surfaced: the `PoolAddressesProviderRegistry`, 8 Aave logic libraries, 8 `DefaultReserveInterestRateStrategy` deployments, 2 `WrappedTokenGatewayV3`, `WalletBalanceProvider`, `UiPoolDataProviderV3`, `UiIncentiveDataProviderV3`, 2 `ReservesSetupHelper`, 3 `PythAggregatorV3` oracle wrappers, **6 separate `RewardsController` deployments** and **2 separate `EmissionManager` deployments** (evidence of iterative redeployment — see below), a custom `FlashLoanLiquidation` keeper/liquidator bot, a mock `TRUMP` token (self-described "OFFICIAL TRUMP Mock", `totalSupply()==0`), the shared `AaveEcosystemReserveV2` treasury proxy + its `AaveEcosystemReserveController`, an **orphaned/unused `AToken` implementation** and an **orphaned/unused `DelegationAwareAToken` implementation** per market, and **2 unverified contracts**. Every one of these was balance-checked; only the treasury (`0x386ADc...`) had any nonzero holding, and it is below $10k (~$5.85).
9. **Registry cross-check:** called `PoolAddressesProviderRegistry.getAddressesProvidersList()` → returned **exactly** the two known `PoolAddressesProvider`s (ids 40, 41) — confirms no third market was ever registered. Pulled `AddressesProviderRegistered`/`AddressesProviderUnregistered` event logs from genesis → 2 `Registered` events, **zero** `Unregistered` events — confirms neither market was ever de-registered (no hidden deregistered legacy market).
10. **Proxy resolution:** for every proxy-shaped address, read the EIP-1967 implementation slot directly via `eth_getStorageAt(addr, 0x360894a13ba1a3210667c828492db98dca3e2076cc3735a920a3ca505d382bb)` (verified against Blockscout's own `implementations[]` field — exact match every time). Because Aave v3 uses `InitializableImmutableAdminUpgradeabilityProxy`, **admin is an immutable constructor value, not the EIP-1967 admin storage slot** (that slot reads `0x0` on every Aave proxy checked). Admin was instead determined by calling the proxy's `admin()` function via `eth_call` with `msg.sender` **spoofed to the suspected admin** (`from` field) — confirmed Pool/PoolConfigurator proxies' admin = their market's `PoolAddressesProvider`, and aToken/debtToken proxies' admin = their market's `PoolConfigurator` proxy.
11. **Upgrade history:** read `Upgraded(address)` event logs (topic `0xbc7cd75a20ee27fd9adebab32041f755214dbc6bffa90cc0225b39da2e5c2d3b`) from genesis on both markets' live `RewardsController` proxies to reconstruct implementation history (see below).
12. **Reserve configuration:** called `AaveProtocolDataProvider.getReserveConfigurationData(asset)` for every Market-1 reserve to confirm active/frozen/paused/borrowing-enabled flags — this explains *why* USDC.e, cbBTC and WBTC hold ~$0: **they are frozen reserves** (`isFrozen = true`).
13. **ACL role check:** called `ACLManager.isPoolAdmin/isEmergencyAdmin/isRiskAdmin/isAssetListingAdmin(safe)` to confirm the Safe's actual on-chain authority rather than assuming from `owner()`/`getACLAdmin()` alone.
14. **Ownership checks** (`owner()`, `getFundsAdmin()`) on the treasury/controller/registry/liquidator-bot chain to trace a **second, distinct Gnosis Safe** (`0x003c9e6b44950A84dDc8f0Fd4b652AdA20134523`) that owns the `AaveEcosystemReserveController` — separate signer set from the Market-1 pool-admin Safe.

---

## Dropped contracts (found, evaluated, excluded — with exact reason)

All addresses below were discovered via the methodology above and their balances/authority were explicitly checked on-chain; none reached the $10k bar.

**Market 2 ("More Degen Market Flow") — entire tree, ~$101 aggregate on-chain value, every contract in it controls/holds < $10k:**
- `PoolAddressesProvider` `0xC75401A18Cd8a4A36b2F3F5945ee99223745b568`
- `Pool` proxy `0x23946E2fa751F0aecf655a59613beF86e20881B5` (impl `0x51b72e1C2a4afd63Bdc073261a4e8e00A0F29948`)
- `PoolConfigurator` proxy `0x543E39DF1015A5D1D23285d59EC1C2622d2DC85B` (impl — same shared `0x5bF5eF4a7bE7BB19fC388DAcF90D7c3cf9950B0B` as Market 1)
- `ACLManager` `0xc894162561228F95813aA79b92109B45F948Fe6d`
- `AaveOracle` `0xB84736f2864139F4e78760bD2Fa54b2de960BF5D`
- `AaveProtocolDataProvider` `0xF580F6F3A2223Db22294c2241c7e0Cc401d20659`
- 3 aTokens: WFLOW `0xC8e45Da45a48c9e176D69B50f3Eb04B18277522F` ($0.03), TRUMP `0x4793149797abFE7Ef4fcD7F11DAA7827929Ce782` ($100.77 — and the underlying is a **self-labeled mock token**, `owner()`-mintable, not the real TRUMP), stgUSDC `0x3402985b48d390125070361467832c9fd8a91265` ($0.38); their 6 stable/variable debt tokens (all $0, non-transferable accounting tokens)
- Live `RewardsController` proxy `0x0afAf3E4c0A1b17506821af3284175de4F7dE549` ($0, never upgraded — impl still original `0xA64a0B58c63CBacA5f7e6Dc622C209DcAcFF935c`)
- Market-2 admin/`ACLAdmin`/`owner()` is the plain **EOA** `0x1a638EdA3f63f7a311e2C83f51201EBB42B43499` — not a deployed contract, so it is not itself an inventory entry, but note it as a governance-concentration finding: Market 2 has **no multisig**, a single private key can freeze/reconfigure it (moot at ~$101 today, but relevant if TVL grows).
- **Reason for all of the above:** on-chain balance/control < $10,000 at read time.

**Market 1 frozen/near-zero reserves — reason: < $10k, and independently confirmed `isFrozen = true` (deprecated-in-practice) via `getReserveConfigurationData`:**
- aToken USDC.e `0x9069AB13a398F1B57670857FcCF95Fc74Fba6c82` — $0.00, frozen, borrowing/collateral disabled
- aToken cbBTC `0x72756F76630DfFea4Db019960b00139aa123c2bE` — $0.00, frozen
- aToken WBTC `0x43658f281Ac6D4eC98b5d1a438b38B9113E6C5CB` — $63.51, frozen
- Their corresponding 6 stable/variable debt tokens — $0, non-transferable accounting tokens, hold no underlying regardless of reserve state.

**All other Market-1 stable/variable debt tokens (WFLOW, ankrFLOWEVM, USDF, stgUSDC, WETH, PYUSD0 — 12 contracts):** confirmed **$0** via direct `underlying.balanceOf(debtToken)` on-chain read. Debt tokens are pure ERC-20 accounting instruments (mint/burn only by `Pool`); they never custody the underlying asset by design. **Reason: holds < $10k (in fact exactly $0).**

**Shared treasury / ecosystem-reserve stack — reason: holds/controls < $10k at read time:**
- `AaveEcosystemReserveV2` proxy (a.k.a. the reserve-factor `Collector`, `RESERVE_TREASURY_ADDRESS()` returned by every aToken in both markets) `0x386ADC21013d47785c6A180Fe3c5DFdE8649CFDA` — full token list pulled from Blockscout: 6 nonzero aToken balances, **total ≈ $5.85**. Below threshold, but flagged for periodic re-check since it is the fee sink for a $4.2M+ pool and its balance will grow.
- `AaveEcosystemReserveController` `0xCB8FB75444E7B32B57c4199F73213E123bfDFfC2` — the only address authorized to move funds out of the above (`getFundsAdmin()` on the Collector resolves here); itself holds $0; owned by a **second Gnosis Safe** `0x003c9e6b44950A84dDc8f0Fd4b652AdA20134523` (implementation `SafeL2`, owners/threshold not separately enumerated — out of scope since the controlled treasury is < $10k; see COULD-NOT-ENUMERATE).

**Top-level registry — reason: read-only discovery function, $0 balance, no fund-moving authority (owner can only register/unregister a provider address, which does not itself move or freeze funds):**
- `PoolAddressesProviderRegistry` `0x62Ca0121B1a851a51467BBeefB5D8Ab730cE4c7C` (owner: the Market-1 Safe). Central to *this review's own methodology* (step 9) but does not hold or control funds.

**Read-only data/UI helper contracts — reason: $0 balance, no privileged/fund-moving functions (pure `view` aggregators):**
- `AaveProtocolDataProvider` × 2 (`0x79e71e3c0EDF2B88b0aB38E9A1eF0F6a230e56bf`, `0xF580F6F3A2223Db22294c2241c7e0Cc401d20659`) — these are the very addresses DefiLlama tracks, and were this review's entry point (step 1–3), but they are pure view aggregators with no state-changing functions.
- `UiPoolDataProviderV3` `0x2148e6253b23122Ee78B3fa6DcdDbefae426EB78`, `UiIncentiveDataProviderV3` `0x7b589494de15C30FBBA49B2b478cBEcC561f5A87`, `WalletBalanceProvider` `0xC66DFBE13F0ED9EFE4cA2113a0c26C6a2008bBD0`

**Periphery convenience contracts — reason: $0 standing balance by design (stateless pass-through, never custodies funds outside a single atomic tx):**
- `WrappedTokenGatewayV3` × 2 (`0xe847D70a35bbb9DA4133EdC1Cc9cCfFe0C379b4f` original, `0x10F793F76189c66Ec57B7E525CbD7D18A40fa166` redeployed)

**One-time setup admin helper — reason: $0, only callable once during initial reserve batch-configuration:**
- `ReservesSetupHelper` × 2 (`0x667F84b59a83842fEEAD631A84205418d0140f65` original, `0x80bEa47B711947cBFE46272944F8F008A3281cc1` redeployed alongside the Nov-2025 asset-listing prep — see below)

**Solidity `library` contracts (external, DELEGATECALL-linked into `Pool`/`PoolConfigurator`; not separately callable as fund custodians) — reason: $0, library code, no independent storage of funds:**
`SupplyLogic` `0x7f2b61478aAB35b2412A98481b74f87F329f3Ca3`, `BorrowLogic` `0xB8e587F477655Fd29D6C14548ce29fD8E8851Caf`, `LiquidationLogic` `0x8240493C804A96E992d28bBEA96C3A1a4AD034cd`, `EModeLogic` `0xb08A68238EdF1251f82FA2C82494Faaac58A4DEC`, `BridgeLogic` `0x76Af77a51244BfBB17e5f78318709dD9619409e3`, `ConfiguratorLogic` `0xb98c3575592d285ce829eDf0127319978d36F375`, `FlashLoanLogic` `0xbeA39a60a6265D3Fd2E0C0C222f6cc27909Cd17b`, `PoolLogic` `0x29166f43aA95911CbffBB394f0C05B5c48836796`

**Interest-rate model contracts — reason: $0, pure math/view, no fund custody:**
`DefaultReserveInterestRateStrategy` × 8 across both markets' setup + one extra deployed Nov 2025 (`0x2B94Bb209dda3A67A8D32154CC22539FA8030693`, `0x39B5664E7050146fC5d29738eea6510C68DAFF40`, `0xBE9d3ED24F9FD408650Bb27484aF9614D6593B04`, `0xE3568679d8f2819E07c4282c91C9dD1c4A134C31`, `0xd51514f9456b5bA298bc512313f0b22A5e76b970`, `0x4c760e0b31f4152D1a591977419Ab4F8810Fd1Fa`, `0x2C4d50446Ea4e85385C196b02b05442f5602Af88`, `0xE59490c0BEd919B66d4FDb91EC1365cae4f65B73`)

**Oracle price-feed wrapper contracts (Pyth adapters deployed by MORE) — reason: $0, read-only feed, no fund custody (documented as a dependency of AaveOracle #5, not as a standalone inventory entry):**
`PythAggregatorV3` × 3: `0x69427cDe8c085c3cB44F2666784ecE8721298A7C`, `0x126C64E08885e04D29c89673e6EEa462122Ce4B2`, `0x0156381a3eEA2552034821FE5CeEfD3c2D8a1D6C`

**Incentives / emissions stack — reason: $0 at read time (see "Recent implementation changes" for why there are 6 of these):**
- `RewardsController` live proxies: `0xEdcF3F193831F41fe193D3508a984189e20ac3Da` (Market 1), `0x0afAf3E4c0A1b17506821af3284175de4F7dE549` (Market 2) — both $0 native/token balance.
- `RewardsController` orphaned/superseded implementations (never called directly, no proxy in this review points at any of these anymore except the two current ones already listed): `0xA64a0B58c63CBacA5f7e6Dc622C209DcAcFF935c`, `0xA1F667e14e5D001F313e876BBded76cBCbbE21cF`, `0x61f973D42177E86d071B2126C093Ec4B871C250d`, `0x939FC229d2bB6a2C50A7CA3095F271c49C504493`, `0x055e2884463E886756688B78d001585040bD2647`, `0x8048d5e79a8469a146d017084EDa4E8102944C30`
- `EmissionManager` × 2: `0xd72688AA6bdE548476D411b7cCF3E8B32ea53c52` (original), `0x78B2597C009537373a4c753513E23297D8F56DB5` (redeployed alongside the April-2025 RewardsController churn)

**Keeper/liquidator bot — reason: $0 balance (flash-loan-funded liquidator, holds no standing capital by design):**
- `FlashLoanLiquidation` `0xd0D01ea1e1B570E36926591910c573A8548d8a61` — owned by the deployer EOA `0x1a638EdA3f63f7a311e2C83f51201EBB42B43499`. Role would be **keeper/liquidator** if included; discovered via deployer-tx sweep, not via DefiLlama.

**Orphaned/unused implementation contracts — reason: $0, and confirmed via live EIP-1967 slot reads that *no current proxy in either market points at these*:**
- `AToken` (unused) `0x4AB48d76B93356cF82088224CdAA238f11885cB7` — deployed Nov 2025 alongside a new `DefaultReserveInterestRateStrategy` and a new `ReservesSetupHelper`; **this cluster looks like prep for a new reserve listing or an AToken implementation upgrade that was never actually wired up to a live proxy as of this read** — worth re-checking periodically (see COULD-NOT-ENUMERATE).
- `DelegationAwareAToken` × 2 (one per market): `0x9B170432b18074e2623E45B61a6e7271d76414f9` (Market 1), `0xcAb8Ceeb316a68f3a0375269579bd0D2481B7aCd` (Market 2) — deployed as part of initial setup but no current reserve's aToken proxy points at either.

**Unverified, $0-balance contracts found via the deployer-tx sweep — reason: < $10k (in fact $0); NOT decompiled because they are excluded from the funded-contract inventory (decompilation is performed only for included-but-unverified contracts, per scope; see DECOMPILATION STATUS):**
- `0xd3356C39C77A5Fb34D0F1c10b7F0425E836a93F1` — 8,277 bytes deployed bytecode, unverified, $0. Created in the same April-2025 window as the ReservesSetupHelper/AToken-impl redeployment batch.
- `0xBBB47981650b1ba5BB76bbd9C972cBD0496BEf4e` — 16,399 bytes deployed bytecode, unverified, $0. Created in the same April-2025 batch.
- `MyToken` / mock `TRUMP` `0x468a2A0a4FC3Cc9E09A55187346b782Dfd469C0D` — verified, `name()="OFFICIAL TRUMP Mock"`, `symbol()="TRUMP"`, `totalSupply()==0`, `owner()` = deployer EOA. This is the underlying asset wired into Market 2's TRUMP reserve (already covered above under Market 2). Listed again here because it is independently discoverable from the deployer-tx sweep, not just from `getReservesList()`.

---

## COULD-NOT-ENUMERATE (places this search may still be incomplete)

- **Off-chain/multisig-internal state:** Safe owner lists and thresholds were read on-chain for the Market-1 Pool-Admin Safe (9-of-9 owners, 5 threshold) but **not** for the second Safe (`0x003c9e6b44950A84dDc8f0Fd4b652AdA20134523`, owner of the ecosystem-reserve controller) — its balance-controlled scope (< $10k) meant it fell outside the inclusion bar, so its owners/threshold were not pulled. If the ecosystem reserve grows past $10k, that Safe's composition should be enumerated too.
- **ACLManager role holders beyond the Market-1 Safe:** only the Safe was checked for `isPoolAdmin/isEmergencyAdmin/isRiskAdmin/isAssetListingAdmin`. `EmergencyAdmin`, `RiskAdmin`, and `AssetListingAdmin` all read `false` for the Safe — **some other address may hold these roles** (or they may be genuinely unassigned); a full `RoleGranted`/`RoleRevoked` event-log sweep on the ACLManager was not performed. Same gap applies to Market 2's ACLManager (not enumerated at all, since Market 2 is below the funding threshold).
- **Deployer-EOA assumption:** the legacy-contract sweep (discovery step 8) is keyed off a **single deployer EOA** (`0x1a638EdA3f63f7a311e2C83f51201EBB42B43499`). If any MORE Markets contract was ever deployed by a *different* address (a second deployer key, a factory contract, a Safe-executed deployment, or a Create2 deployer), it would not appear in that sweep. The registry cross-check (discovery step 9) mitigates this specifically for `PoolAddressesProvider`s (confirmed complete — only 2, ever), but does **not** mitigate it for peripheral/legacy contracts outside the registry (rewards infrastructure, helpers, mocks, etc.) — those are only as complete as the one EOA's 239-transaction history.
- **Non-EIP1967 proxy patterns:** all proxy resolution assumed the standard EIP-1967 implementation slot. This was verified correct for every proxy actually found (Pool, PoolConfigurator, aTokens, debt tokens, RewardsController, Safe/GnosisSafeProxyFactory pattern) — but a proxy using a nonstandard/custom slot elsewhere in the deployer's history would not have been detected as a proxy at all by this method; it would just look like a normal contract with delegatecall in its logic.
- **Third-party oracle feed contracts:** the 6 non-MORE-deployed price sources feeding `AaveOracle` (`0xa0F0D87C...`, `0xB9c94fC6...`, `0xa03738DB...` ×2 asset, `0x792bE9AF...`, `0xA406284C...`) were identified and addressed but **not independently verified, decompiled, or attributed to a specific named oracle provider** (they were treated as out-of-scope third-party infrastructure, not MORE Markets-deployed contracts). If one of these is itself a proxy with recent/suspicious implementation changes, that would not be caught here.
- **Historical balance point-in-time only:** every $ figure in this document is a single on-chain read at block 75,157,267 (2026-08-12). Contracts currently below $10k (frozen reserves, the treasury, all rewards infrastructure) could cross the threshold at any later block; this document does not track history/trend, only the current snapshot, except where explicit event-log history was pulled (`Upgraded`, `AddressesProviderRegistered/Unregistered`).
- **The two unverified $0 contracts** (`0xd3356C39...`, `0xbBB47981...`) were sized (bytecode length) but not decompiled or functionally characterized, since they fall below the funding threshold — see the explicit scope note in DECOMPILATION STATUS.
- **Off-Flow activity:** this review did not check whether any MORE Markets-branded contract exists on another chain under a different DefiLlama listing/parent-protocol id; DefiLlama's `parentProtocol: "parent#more-markets"` field was not expanded to check for sibling listings, since the protocol page and adapter both scope MORE Markets to Flow only.

---

## DECOMPILATION STATUS

**No included (≥ $10k) contract required decompilation.** All 12 included contracts — and both shared-implementation-holding proxy chains they resolve to — are **fully verified** on Blockscout (evm.flow.com), confirmed via `is_verified: true` on `/api/v2/smart-contracts/{address}` for every one of: `PoolAddressesProvider`, `Pool` (proxy + `Pool` impl), `PoolConfigurator` (proxy + `PoolConfigurator` impl), `ACLManager`, `AaveOracle`, `SafeProxy` (+ `SafeL2` impl), and all 6 aToken proxies (+ shared `AToken` impl). Full multi-file Solidity source, ABI, compiler settings (solc `v0.8.10+commit.fc410830`, `berlin` EVM target, optimizer on / 100,000 runs), and decoded constructor arguments were pulled directly from the explorer for every one and are saved under each contract's `source/`, `abi.json`, and `metadata.json`.

Two **unverified** contracts were discovered (`0xd3356C39C77A5Fb34D0F1c10b7F0425E836a93F1`, `0xBBB47981650b1ba5BB76bbd9C972cBD0496BEf4e`), but both hold **$0** and were therefore **dropped** from the funded-contract inventory before the decompile step — per the task's inclusion rule, decompilation is performed for contracts that are *included* in the inventory (i.e., those meeting the ≥ $10k bar) and unverified; these two never reached that bar. Their bytecode length was recorded (8,277 and 16,399 bytes respectively) for the dropped-reasons record, but **no pseudocode or decompiled representation was produced or is presented here** — do not mistake the bytecode-length note above for a decompilation. If either of these addresses is later found to hold ≥ $10k, they must be decompiled (e.g. with a proper EVM decompiler) before being added to the inventory.

---

## Recent implementation changes (proxy upgrades)

**`RewardsController` proxy, Market 1 — `0xEdcF3F193831F41fe193D3508a984189e20ac3Da`** — upgraded **5 times**, reconstructed from `Upgraded(address)` event logs from genesis:

| Block | Date (UTC) | New implementation |
|---|---|---|
| 24,130,328 | 2025-04-17 14:09:51 | `0xA1F667e14e5D001F313e876BBded76cBCbbE21cF` |
| 24,643,125 | 2025-04-22 08:12:03 | `0x61f973D42177E86d071B2126C093Ec4B871C250d` |
| 24,646,811 | 2025-04-22 09:01:12 | `0x939FC229d2bB6a2C50A7CA3095F271c49C504493` |
| 24,647,210 | 2025-04-22 09:06:32 | `0x055e2884463E886756688B78d001585040bD2647` |
| 24,650,610 | **2025-04-22 09:51:52** | **`0x8048d5e79a8469a146d017084EDa4E8102944C30`** ← **current** |

(Implementation prior to the first captured `Upgraded` event was `0xA64a0B58c63CBacA5f7e6Dc622C209DcAcFF935c`, the address deployed alongside the rest of Market 1's initial Jan-2025 setup — this is also the implementation Market 2's controller still uses today, suggesting Market 1's controller was set to this same implementation at deploy, then upgraded 5 times in a single week, April 17–22 2025.)

**Old → new (most recent, the one that matters today):** `0x055e2884463E886756688B78d001585040bD2647` → **`0x8048d5e79a8469a146d017084EDa4E8102944C30`**, block 24,650,610 (2025-04-22).

**`RewardsController` proxy, Market 2 — `0x0afAf3E4c0A1b17506821af3284175de4F7dE549`** — **zero** `Upgraded` events found from genesis to current block. Implementation has never changed: still `0xA64a0B58c63CBacA5f7e6Dc622C209DcAcFF935c` (the original, Jan-2025 deployment).

**All other proxies checked (`Pool` ×2, `PoolConfigurator` ×2, all 12 aToken proxies, all 12 debt-token proxies, the `AaveEcosystemReserveV2`/Collector proxy):** current EIP-1967 implementation slot matches the **only** implementation of that type ever created by the deployer for that market (cross-checked against the full 64-contract creation list) — **no evidence of any upgrade** for these. The Nov-2025 orphaned `AToken` implementation (`0x4AB48d76B93356cF82088224CdAA238f11885cB7`, see Dropped Contracts) is **not** currently referenced by any proxy, so it does not represent a completed upgrade — it is either a prepared-but-unexecuted upgrade or an abandoned deployment; this document cannot distinguish between those two possibilities from on-chain state alone (see COULD-NOT-ENUMERATE).

---

## Repository layout

```
more-markets/
├── README.md                                   (this file)
├── contracts/                                   12 included, funded/controlling contracts
│   ├── 01-pool-addresses-provider/
│   ├── 02-pool-proxy/
│   ├── 03-pool-configurator-proxy/
│   ├── 04-acl-manager/
│   ├── 05-aave-oracle/
│   ├── 06-safe-admin-multisig/
│   ├── 07-atoken-wflow/
│   ├── 08-atoken-ankrflowevm/                   (biggest funded contract)
│   ├── 09-atoken-usdf/
│   ├── 10-atoken-stgusdc/
│   ├── 11-atoken-weth/
│   └── 12-atoken-pyusd0/
│       each: source/ (full verified multi-file Solidity), abi.json, metadata.json
│       (compiler version/settings, EVM version, optimizer, license, constructor
│       args raw+decoded, linked libraries, proxy/implementation pointer),
│       creation_bytecode.txt, deployed_bytecode.txt
└── shared-implementations/                      logic contracts reused by >1 proxy above
    ├── pool-implementation/                     (Pool.sol — used by contracts/02)
    ├── pool-configurator-implementation/         (PoolConfigurator.sol — used by contracts/03,
    │                                               and by Market 2's PoolConfigurator, dropped)
    ├── atoken-implementation/                    (AToken.sol — used by contracts/07-12)
    └── safel2-implementation/                    (SafeL2.sol — used by contracts/06)
```

All addresses in this document are Flow-EVM (chain id 747) checksummed addresses as returned by Blockscout. No off-chain claims are made anywhere in this document that are not backed by either a DefiLlama API/adapter response, a Blockscout explorer response, or a direct `eth_call`/`eth_getStorageAt`/`eth_getLogs` JSON-RPC read against `evm.flow.com`.
