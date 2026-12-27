<p align="center">
  <img src="assets/rino.svg" alt="Rino icon, an angular rhino head" width="120">
</p>

<h1 align="center">Rino Validator</h1>

**Rino is a Solana validator from Retsina Software.** Operators can choose a strategy for maximal extractable value (MEV) and change it without restarting the validator.

`mev-runner` runs alongside the validator on the same host. It loads one strategy module and passes it the updates it subscribes to.

<p align="center">
  <b>Rino Jito v4.5.2</b> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/releases/tag/v4.5.2">Release</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/blob/v4.5.2/docs/mev/OPERATOR.md">Operator guide</a>
</p>

<p align="center">
  <b>Rino Agave v4.5.2</b> ·
  <a href="https://github.com/RetsinaSoftware/rino-agave/releases/tag/v4.5.2">Release</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-agave/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-agave/blob/v4.5.2/docs/mev/OPERATOR.md">Operator guide</a>
</p>

<p align="center">
  <b>Then the Retsina MEV module v1.0.0</b> ·
  <a href="https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/mev-runner/blob/main/OPTIONS.md">All options</a> ·
  <a href="https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0">Archive on the MEV Runner v1.0.0 release</a>
</p>

## Arbitrage after a swap

A swap can leave a token cheaper in one pool than in another. Once the swap commits to the block being built, the module can try to buy in one pool and sell in the other. For a single triggering transaction, the module compares the eligible routes by estimated net profit and selects at most one to build. Separate triggers stay independent. The validator must be leading the slot and have transaction submission enabled. Inclusion, position in the block and a profit are not guaranteed.

Install the validator first, then the runner and the module. The installation guide starts the module under an account of its own that cannot log in, without a key and with sending switched off.

## How it works

<p align="center">
  <img src="assets/architecture.svg" alt="Two processes on one host. The Rino validator sends a feed over shared memory to mev-runner, which loads the strategy module. Account queries and opt-in pre-signed transactions go back to the validator. A Unix socket carries control." width="560">
</p>

- The feed carries committed transactions, account updates and bank status over shared memory. It stays off unless you enable it with `--mev-socket`.
- `--mev-inject` separately enables pre-signed transactions from the module for the operator's own leader slots, within per-slot limits. The validator holds no module keys.
- On Rino Jito the feed and BAM are mutually exclusive. Rino Agave has no BAM.

## Why operators use it

- **Choice.** Bring your own strategy or use a third party's. A module is a shared library built to the open, versioned [C ABI](https://github.com/RetsinaSoftware/rino-jito/blob/main/docs/mev/module-abi.md), and a [C example](https://github.com/RetsinaSoftware/rino-jito/blob/main/docs/mev/examples/README.md) shows a minimal one. Load only modules you trust. They can see transactions before the block is public and can access anything the runner’s user can.
- **Isolation.** The validator limits how much time it spends on the feed. A watchdog is designed to disconnect a stalled runner so the validator can keep processing transactions.
- **Updates.** Replace the module file and restart only the runner.

## Repositories

| Repository | Status |
| --- | --- |
| [rino-jito](https://github.com/RetsinaSoftware/rino-jito) | Source release based on Jito-Solana. [v4.5.2](https://github.com/RetsinaSoftware/rino-jito/releases/tag/v4.5.2). Includes the [`mev-runner` source](https://github.com/RetsinaSoftware/rino-jito/tree/v4.5.2/mev-runner). |
| [rino-agave](https://github.com/RetsinaSoftware/rino-agave) | Source release based on Anza Agave. [v4.5.2](https://github.com/RetsinaSoftware/rino-agave/releases/tag/v4.5.2). Includes the [`mev-runner` source](https://github.com/RetsinaSoftware/rino-agave/tree/v4.5.2/mev-runner). |
| [mev-runner](https://github.com/RetsinaSoftware/mev-runner) | Standalone runner source for both validators. [v1.0.0](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0). The release also carries the first-install archive, which holds the runner source and the module binary. [Installation guide](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md). |
| [retsina-mev-module](https://github.com/RetsinaSoftware/retsina-mev-module) | Optional proprietary module, binary only, with terms provided separately. [v1.0.0](https://github.com/RetsinaSoftware/retsina-mev-module/releases/tag/v1.0.0) |
