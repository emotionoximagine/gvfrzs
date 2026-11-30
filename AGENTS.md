# AGENTS.md

Notes for AI coding agents working in this repository. Everything here comes from the files in the tree.

## What this repository is

DepegShield is a Uniswap v4 hook (Solidity 0.8.26, Foundry, EVM `cancun`). It claims `afterInitialize` and `beforeSwap` (address mask `0x1080`) and overrides the LP fee from the distance between the pool's tick and a per-pool `pegTick`: widening swaps pay a surcharge, restoring swaps get a discount down to `minFee`. It has no owner and holds no funds. It is unaudited.

## Layout

- `src/hooks/DepegShieldHook.sol`: the hook. The NatSpec holds the summary, prior art and limitation that feed `hook.json` and the site.
- `src/base/`: `ForgeFeeHook` (OpenZeppelin `BaseOverrideFee` plus metadata), `PoolConfigurable` (permissionless per-pool configuration, locked by pool initialization), `ForgeMetadata`.
- `src/libraries/`: `FeeMath` (saturating curve, fee validation), `Chains` (v4 `PoolManager` address per chain id).
- `src/demo/` and `script/DeployLocal.s.sol`: faucet tokens, a router and a local-chain deploy for the site's demo.
- `test/DepegShieldHook.t.sol`: unit and fuzz tests against a real `PoolManager`. `test/utils/ForgeTest.sol` is the shared harness.
- `script/Deploy.s.sol`: mines a CREATE2 salt and deploys.
- `hook.json`: generated manifest (permissions, errors, deployments). `specURI()` points at its published copy.
- `web/`: static site. `web/src/index.html` is the source, `web/build.mjs` writes `web/dist` (gitignored).
- `docs/`: `deploying.md`, `integrating.md`. `lib/`: git submodules.

## Commands

```bash
git clone --recurse-submodules https://github.com/nirholas/depeg-shield
forge build
forge test            # 12 tests, fuzz runs 512 by default
node web/build.mjs    # builds web/dist, no npm install needed
```

There is no npm install step: `package.json` only names scripts that call `forge` and `node`.

## Rules

- A change to a permission flag changes the required address bits (`0x1080`). Update `Deploy.s.sol` `FLAGS`, the test's `deployHookTo` flags, `hook.json` and the README together.
- `configure` is locked by pool initialization only, so a second call before `initialize` overwrites the first. Do not describe it as one-shot.
- The fee is read from the tick before the swap in `beforeSwap`. Do not describe it as pricing the swap's end price.
- The hook never checks that the starting price matches `pegTick`.
- Do not describe the hook as deployed, audited or production-ready. The addresses in `hook.json` marked `deterministic` have no code at them.
- Never commit `.env` or a private key. `PRIVATE_KEY` and `RPC_URL` come from the environment.
- Do not add GitHub Actions workflows.
- Commit messages follow `type(scope): what changed and why`.

## Where to raise things

- Bugs and ideas: https://github.com/nirholas/depeg-shield/issues
- Security issues: https://github.com/nirholas/depeg-shield/security/advisories/new, never a public issue.


---

📡 free trading signals — daily picks → [https://194-242-56-10.sslip.io/m/gh](https://194-242-56-10.sslip.io/m/gh)
