> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# DepegShield

DepegShield is an unaudited Uniswap v4 hook for stablecoin and other pegged pairs. It charges trades that move the pool further from its peg a higher swap fee, and trades that move it back a lower fee. The size of the adjustment scales with how far off peg the pool already is.

- **Site:** https://depeg-shield.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/DepegShieldHook.sol`](src/hooks/DepegShieldHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap` (2 of 14, address mask `0x1080`) |
| Fee | Dynamic LP fee, so the pool must be created with `LPFeeLibrary.DYNAMIC_FEE_FLAG` |
| Widening swap | `baseFee + maxSurcharge * deviation / (deviation + halfDeviationTicks)`, capped at 100% |
| Restoring swap | `baseFee - (baseFee - minFee) * deviation / (deviation + halfDeviationTicks)`, never below `minFee` |
| Deviation | Ticks between the pool's current tick and `pegTick`, read before the swap. One tick is about one basis point |
| Peg | A tick set per pool in `configure`, not an oracle. `0` is a one-to-one pool |
| Where value goes | The fee is an LP fee paid to in-range liquidity. The hook has no payable function and takes no balance delta, so it holds no funds |
| Pools served | Any number of pools, each with its own `pegTick`, `baseFee`, `minFee`, `maxSurcharge` and `halfDeviationTicks` |
| Admin | None. No owner, no pause, no upgrade path. Anyone may call `configure` for a pool that is not initialized yet |
| Constructor | `DepegShieldHook(IPoolManager poolManager)` |

## How it works

A pegged pool has a particular failure mode. Something spooks the market, the first sellers cross, price slips, and that slip itself signals the next sellers to come in. Liquidity providers get filled all the way down at a fee set for a pool at par. By the time anyone reacts, the pool is one-sided and the providers are holding the asset that broke.

This hook makes the fee depend on two things: how far the pool is from the peg, and which direction the swap pushes it.

```
widening:  fee = baseFee + maxSurcharge * deviation / (deviation + halfDeviationTicks)
restoring: fee = baseFee - (baseFee - minFee) * deviation / (deviation + halfDeviationTicks)
```

A swap that widens the gap pays `baseFee` plus a surcharge that increases with the existing deviation. A swap that closes the gap pays less than `baseFee`, down to `minFee`, with the discount increasing in the same way. At `halfDeviationTicks` off par, half of the surcharge or half of the discount applies. Exactly at the peg, both directions pay `baseFee`.

Both are LP fees, so the surcharge goes to liquidity and the discount is given up by liquidity. For a provider, the trade-off is that paying for flow that repairs the pool is cheaper than being filled on the way out.

The peg is a tick, not an oracle. `pegTick = 0` is a one-to-one pool; a pair whose par is not one-to-one sets the tick that corresponds to par. Once the pool is initialized, the peg cannot change, so there is no feed to go stale, and a pool whose peg genuinely re-bases has to be re-created. Deviation is measured against the pool's own tick, so it can only be moved by trading in this pool. One tick is one basis point to within rounding, so `halfDeviationTicks = 50` means half the surcharge applies once the pool is fifty basis points off par.

Three things follow from the code and are worth knowing before you pick parameters:
- **The fee is set from the tick before the swap.** A swap that starts at par pays the par fee for its whole size, however far it carries the pool. The surcharge bites on the next swap (a test pins this).
- **The hook does not remember who moved the pool.** The fee depends only on the tick, so a trader who pushed the pool off par at roughly `baseFee` can come back at the discounted fee.
- **Nothing checks the starting price.** The hook never compares the initial price with `pegTick`. A pool initialized away from its peg starts with that deviation already priced in.

## Prior art

Stable-swap curves flatten price impact near par, and dynamic-fee hooks keyed on volatility exist. Neither is directional: a curve prices a swap toward the peg and one away from it identically, and a volatility fee charges the repairing flow exactly as much as the flow that broke the pool. Charging asymmetrically by direction of travel is what is new.

## Where it does not help

The peg is fixed at initialization, so a pair whose par genuinely re-bases has to be re-created. For a pegged pair that is the honest outcome, but it does mean this is the wrong hook for a drifting reference such as a yield-bearing wrapper.

## Using it

Deploy the hook with the chain's v4 `PoolManager` as its only constructor argument (see [Deploy](#deploy); the address needs the `0x1080` bits, so the deploy script mines a CREATE2 salt). Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band: call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists its parameters can no longer change, and a pool initialized without a configuration reverts with `PoolNotConfigured`.

```solidity
hook.configure(
    key,
    DepegShieldHook.Config({
        pegTick: 0,                 // one-to-one pool
        baseFee: 1_000,             // 0.10% at par
        minFee: 100,                // 0.01% floor for peg-restoring swaps
        maxSurcharge: 4_000,        // up to +0.40% for swaps that leave the peg
        halfDeviationTicks: 50      // half the surcharge or discount at 50 bp off par
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

The pool's `fee` field must be `LPFeeLibrary.DYNAMIC_FEE_FLAG`. The hook rejects a pool initialized without it.

`configure` is not locked by the first call, only by initialization: until the pool exists, anyone can call it again and overwrite the terms. Configure and initialize in the same transaction, from a script or a multicall, so nobody can slip in between. It reverts with `InvalidConfig` if `halfDeviationTicks` is zero or `minFee` is above `baseFee`, with `FeeTooLarge` if `baseFee` is above 100%, and with `SurchargeTooLarge` if `baseFee + maxSurcharge` is above 100%.

`quoteFee(poolId, zeroForOne)` returns the fee a swap would pay right now, `previewFee(config, tick, zeroForOne)` prices a hypothetical tick without touching pool state, and every swap emits `DeviationPriced(id, deviationTicks, restoring, fee)`.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `pegTick` | `int24` | the tick that represents par (`0` for a one-to-one pool) |
| `baseFee` | `uint24` | hundredths of a bip (`3000` = 0.30%), the fee exactly at the peg |
| `minFee` | `uint24` | hundredths of a bip, floor for restoring swaps, at most `baseFee` |
| `maxSurcharge` | `uint24` | hundredths of a bip, added at most to widening swaps |
| `halfDeviationTicks` | `uint24` | ticks, non-zero |

## FAQ

### What is DepegShield?

A Uniswap v4 hook for pegged pools. It makes swaps that move the price away from the peg pay a higher fee, and swaps that move it back pay a lower one, with the gap growing the further the pool is from par.

### How is the fee calculated?

From the pool's tick before the swap. Deviation is the distance in ticks to `pegTick`. A widening swap pays `baseFee` plus `maxSurcharge * deviation / (deviation + halfDeviationTicks)`. A restoring swap pays `baseFee` minus `(baseFee - minFee)` times the same fraction. At the peg both pay `baseFee`.

### Does it need a price oracle?

No. The peg is a tick fixed in `configure` and deviation is measured against the pool's own current tick. The cost of that choice is that the hook cannot know the market price elsewhere.

### What `pegTick` should a pair with different decimals use?

The tick that corresponds to par in the pool's own price terms. `0` means one raw unit of currency0 equals one raw unit of currency1, so a pair whose tokens have different decimals needs a non-zero peg tick. The hook does not compute it for you.

### Who receives the surcharge?

The pool's liquidity providers. The hook returns an LP fee override and never receives tokens. The same mechanism means the discount for restoring swaps comes out of what liquidity providers would otherwise earn.

### Does one big swap pay the surcharge?

Only from where it starts. The fee is read in `beforeSwap`, so a single swap that starts at par pays `baseFee` for its whole size. Once it has moved the pool, the next swap in the same direction pays the surcharge.

### Can the parameters be changed after launch?

No. Once the pool is initialized they are fixed. Before that, anyone can call `configure` for the pool key and the last call wins, so configure and initialize in one transaction.

### Which chains does it work on, and is it audited?

Any chain with a Uniswap v4 `PoolManager`. [`src/libraries/Chains.sol`](src/libraries/Chains.sol) lists the `PoolManager` for 18 chains and the deploy script picks it from `block.chainid`. The `deterministic` addresses in [`hook.json`](hook.json) are mined CREATE2 results with no code at them: nothing here is deployed. No third party has audited the contract. It is built on OpenZeppelin's `BaseOverrideFee` and tested against a real `PoolManager` with unit and fuzz tests, which is not an audit.

## What it reverts with

| Error | Meaning |
| --- | --- |
| `FeeTooLarge(uint24)` | A fee was configured above the protocol maximum of 100%. |
| `InvalidConfig()` | `halfDeviationTicks` was zero, or `minFee` exceeded `baseFee`. |
| `NotDynamicFee()` | The hook was attempted to be initialized with a non-dynamic fee. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `SurchargeTooLarge()` | `baseFee + maxSurcharge` must leave room under the 100% protocol maximum. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 2 of the fourteen:

- `afterInitialize`
- `beforeSwap`

Mask: `0x1080`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # DepegShield
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # risk, stablecoin, dynamic-fee, oracle-free
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/depeg-shield
cd depeg-shield
forge build
forge test
```

Foundry 1.7 or newer, Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage).

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs a funded deployer on the target chain: `PRIVATE_KEY` in the environment, or `--account` / `--ledger`. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Built on OpenZeppelin's hook bases and tested against a real `PoolManager`. No third party has reviewed this code. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

<!-- three.ws:growth -->
## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/depeg-shield` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/depeg-shield/issues) or [start a discussion](https://github.com/nirholas/depeg-shield/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->


---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
