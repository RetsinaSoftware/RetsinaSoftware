<p align="center">
  <img src="assets/rino.svg" alt="Rino icon, an angular rhino head" width="120">
</p>

<h1 align="center">Rino Validator</h1>

**Rino is a Solana validator from Retsina Software.** Operators can choose a strategy for maximal extractable value (MEV) and change it without restarting the validator.

`mev-runner` runs alongside the validator on the same host. It loads one strategy module and passes it the updates it subscribes to.

<p align="center">
  <a href="https://github.com/RetsinaSoftware/rino-jito/releases/latest">Latest release</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/blob/main/docs/mev/OPERATOR.md">Operator guide</a>
</p>

## Arbitrage after a swap

A swap can leave a token cheaper in one pool than in another. Once the swap commits to the block being built, the module can try to buy in one pool and sell in the other. The validator must be leading the slot and have transaction submission enabled. Inclusion and position in the block are not guaranteed.

## How it works

<p align="center">
  <img src="assets/architecture.svg" alt="Two processes on one host. The Rino validator sends a feed over shared memory to mev-runner, which loads the strategy module. Account queries and opt-in pre-signed transactions go back to the validator. A Unix socket carries control." width="560">
</p>

- The feed carries committed transactions, account updates and bank status over shared memory. It stays off unless you enable it with `--mev-socket`.
- `--mev-inject` separately enables pre-signed transactions from the module for the operator's own leader slots, within per-slot limits. The validator holds no module keys.
- On Rino Jito the feed and BAM are mutually exclusive.

## Why operators use it

- **Choice.** Bring your own strategy or use a third party's. A module is a shared library built to the open, versioned [C ABI](https://github.com/RetsinaSoftware/rino-jito/blob/main/docs/mev/module-abi.md), and a [C example](https://github.com/RetsinaSoftware/rino-jito/blob/main/docs/mev/examples/README.md) shows a minimal one. Load only modules you trust. They can see transactions before the block is public and can access anything the runner’s user can.
- **Isolation.** The validator limits how much time it spends on the feed. A watchdog is designed to disconnect a stalled runner so the validator can keep processing transactions.
- **Updates.** Replace the module file and restart only the runner.

## Repositories

| Repository | Status |
| --- | --- |
| [rino-jito](https://github.com/RetsinaSoftware/rino-jito) | Source release based on Jito-Solana. Includes the [`mev-runner` source](https://github.com/RetsinaSoftware/rino-jito/tree/main/mev-runner). |
| [rino-agave](https://github.com/RetsinaSoftware/rino-agave) | Based on Agave. No public release. |
| [mev-runner](https://github.com/RetsinaSoftware/mev-runner) | Standalone runner source. [v1.0.0](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0) |
| [retsina-mev-module](https://github.com/RetsinaSoftware/retsina-mev-module) | Optional binary-only module. No public release. |
