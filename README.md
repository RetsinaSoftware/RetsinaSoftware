<p align="center">
  <img src="assets/rino.svg" alt="Rino icon, an angular rhino head" width="120">
</p>

<h1 align="center">Rino Validator</h1>

**Rino is a Solana validator from Retsina Software with an optional feed for maximal extractable value (MEV).** Once the feed is enabled, a strategy runs in a separate process and can change without a validator restart.

## Choose one validator

Build your chosen fork from source and install it by hand. Both produce `agave-validator`. Either runs on its own, and the feed stays off by default.

<p align="center">
  <b>Rino Jito v4.5.2</b>, based on Jito-Solana <code>v4.5.2-jito</code> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/releases/tag/v4.5.2">Release</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-jito/blob/v4.5.2/docs/mev/OPERATOR.md">Operator guide</a>
</p>

<p align="center">
  <b>Rino Agave v4.5.2</b>, based on Anza Agave <code>v4.5.2</code> ·
  <a href="https://github.com/RetsinaSoftware/rino-agave/releases/tag/v4.5.2">Release</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-agave/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/rino-agave/blob/v4.5.2/docs/mev/OPERATOR.md">Operator guide</a>
</p>

## Optional mev-runner

The same independently versioned runner works with both forks. It runs on the validator's host, loads one strategy module and passes it the updates it subscribes to.

<p align="center">
  <b>mev-runner v1.0.0</b> ·
  <a href="https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0">Release</a> ·
  <a href="https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md">Installation guide</a> ·
  <a href="https://github.com/RetsinaSoftware/mev-runner/blob/main/OPTIONS.md">All options</a> ·
  <a href="https://github.com/RetsinaSoftware/retsina-mev-module/releases/tag/v1.0.1">Retsina MEV module v1.0.1</a>
</p>

- **Install.** On a host whose validator runs as a systemd service under a non-root user, one command in the installation guide builds the runner from source and installs the optional Retsina MEV module `v1.0.1`. The module is a `.so` file inside the first-install archive, so it needs no separate download.
- **Account and start.** The runner gets an account of its own that cannot log in, and the archive ships the module without a key and with sending and injection off. The installer never edits or restarts the validator, and it starts the runner only with your separate approval.
- **Two stages.** Stage 1 is feed only, with the shipped runner that sends nothing. Stage 2 is optional. After stage 1 is verified, [Active execution](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md#active-execution) gives the module a dedicated funded wallet and turns on sending. The module then signs and sends transactions, also to other leaders outside your own leader slots. This can spend real funds.
- **Order.** Keep the primary voting. Prepare a caught-up backup under its own unstaked identity, test there, and hand voting over only after the checks, as in [Voting handoff](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md#voting-handoff).
- **Validator options.** Add the same `--mev-socket` and `--mev-runner-uid` options on either fork, with `--mev-inject` and the loopback RPC options for both stages, in one restart. On Rino Jito, first save and remove `--bam-url` and `--bam-direct` if present, because the feed and BAM exclude each other. Rino Agave has no BAM. Then restart the validator yourself, once, as the install guide of your fork describes. [Step 3 of the runner guide](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md#3-verify-validator) checks the running validator.

## Arbitrage after a swap

A swap can leave a token cheaper in one pool than in another. While the validator leads a slot, the Retsina MEV module compares the eligible routes for a single triggering transaction by estimated net profit and selects at most one to build. Stage 1 sends nothing. In stage 2 the module signs and sends that transaction from a dedicated wallet, and each can cost [fees](https://solana.com/docs/core/fees). Inclusion, position in the block and a profit are not guaranteed.

## How it works

<p align="center">
  <img src="assets/architecture.svg" alt="Two processes on one host. The Rino validator sends a feed over shared memory to mev-runner, which loads the strategy module. Account queries and opt-in pre-signed transactions go back to the validator. A Unix socket carries control." width="560">
</p>

- The feed carries committed transactions, account updates and bank status over shared memory. It stays off until the validator starts with `--mev-socket`.
- `--mev-inject` is a separate, optional validator capability. It accepts pre-signed transactions from the module for the operator's own leader slots, within per-slot limits. It is off by default, the guide adds it at the validator's one restart, and the validator holds no module keys.

## Why operators use it

- **Choice.** Bring your own strategy or use a third party's. A module is a shared library built to the open, versioned [C ABI](https://github.com/RetsinaSoftware/mev-runner/blob/main/docs/mev/module-abi.md), and a [C example](https://github.com/RetsinaSoftware/mev-runner/blob/main/docs/mev/examples/README.md) shows a minimal one. Load only modules you trust. They can see transactions before the block is public and can access anything the runner’s user can.
- **Isolation.** The validator limits how much time it spends on the feed. A watchdog is designed to disconnect a stalled runner so the validator can keep processing transactions.
- **Updates.** For a later compatible module, verify its SHA-256, install it under a new versioned filename, change `MEV_MODULE` and `MEV_MODULE_SHA256` together and restart only the runner. Never overwrite a module file in place. See [Update the module](https://github.com/RetsinaSoftware/mev-runner/blob/main/OPTIONS.md#12-update-the-module).

## Repositories

| Repository | Status |
| --- | --- |
| [rino-jito](https://github.com/RetsinaSoftware/rino-jito) | Validator source release based on Jito-Solana. [v4.5.2](https://github.com/RetsinaSoftware/rino-jito/releases/tag/v4.5.2). Includes the [`mev-runner` source](https://github.com/RetsinaSoftware/rino-jito/tree/v4.5.2/mev-runner). |
| [rino-agave](https://github.com/RetsinaSoftware/rino-agave) | Validator source release based on Anza Agave. [v4.5.2](https://github.com/RetsinaSoftware/rino-agave/releases/tag/v4.5.2). Includes the [`mev-runner` source](https://github.com/RetsinaSoftware/rino-agave/tree/v4.5.2/mev-runner). |
| [mev-runner](https://github.com/RetsinaSoftware/mev-runner) | Standalone runner source for both validators. [v1.0.0](https://github.com/RetsinaSoftware/mev-runner/releases/tag/v1.0.0). The release also carries the first-install archive, which holds the runner source and the module binary. [Installation guide](https://github.com/RetsinaSoftware/mev-runner/blob/main/INSTALL.md). |
| [retsina-mev-module](https://github.com/RetsinaSoftware/retsina-mev-module) | Optional proprietary module, binary only, free to download, run and redistribute unchanged. [v1.0.1](https://github.com/RetsinaSoftware/retsina-mev-module/releases/tag/v1.0.1) |
