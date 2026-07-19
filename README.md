# Thru Alphanet Setup Guide (Ubuntu VPS)

A real, error-first walkthrough of getting the Thru CLI running on a
fresh Ubuntu server, creating a funded on-chain account, and
registering a name. This documents the actual walls you hit and how to
get past them, not just the happy path.

Tested July 2026 on a 1GB DigitalOcean droplet, Ubuntu 24.04 LTS,
against Thru alphanet (thru-node 0.3.0-dev, CLI 0.2.39).

> Honest status note: as of July 2026 the RISC-V toolchain and C SDK
> install (`thru dev toolchain install`) does NOT work. The toolchain
> asset is not published in release v0.2.39. So you can set up a funded
> account and register names, but you cannot yet deploy C programs.
> This guide gets you as far as the network currently allows.

---

## 0. Before you start: a warning about small servers

Thru's CLI has a source-build path that compiles hundreds of Rust
crates. On a 1GB RAM box this will freeze without swap. Add swap first.

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

You should see `Swap: 2.0Gi`. This is the difference between a build
that finishes and a server that hangs.

---

## 1. Install the CLI (use npm, not cargo)

There are two install paths. The source build (`cargo install thru`)
fails on a fresh box because it needs extra proto tooling (`buf`,
`protoc`) that isn't installed. The npm package ships a prebuilt binary
and just works.

Install Node/npm, then the CLI:

```bash
sudo apt update
sudo apt install -y nodejs npm
npm i -g thru
thru --version
```

You should see something like `thru 0.2.39`.

(If you insist on the cargo path, you also need
`sudo apt install -y build-essential pkg-config libssl-dev` for the
`cc` linker, plus `buf` and `protoc`. The npm path avoids all of this.)

---

## 2. Point the CLI at alphanet

The first run creates a config at `~/.thru/cli/config.yaml`. It ships
with the alphanet RPC already set:rpc_base_url: https://rpc.alphanet.thru.orgVerify you can reach the network:

```bash
thru getversion
```

If it returns a node version (e.g. `thru-node: 0.3.0-dev`), your CLI is
connected to alphanet.

> SECURITY: `config.yaml` contains your private key in plaintext. Never
> paste this file anywhere, never commit it, never share it. If it is
> ever exposed, generate a new key immediately and abandon the old one.

---

## 3. Create a dedicated key

Don't use the auto-generated `default` key for real activity. Make a
named key you control:

```bash
thru keys generate main
```

---

## 4. Create your account ON-CHAIN (this is the step people miss)

A key existing locally is NOT an account on the network. If you skip
this, the faucet will reject you. Register the account first:

```bash
thru account create main
```

Success prints your account public key and a transaction signature.

---

## 5. Fund it from the faucet

Only works AFTER the account exists on-chain (step 4). The fee payer
defaults to the empty `default` key, so pass `--fee-payer main`:

```bash
thru faucet withdraw main 10000
thru getbalance main
```

`10000` is the max per transaction. You should now see a balance.

### The faucet gotcha (why it reverts)

If you run the faucet BEFORE creating the account, you get:and `getbalance` shows `Account not found`. This is not a bug. You must
run `thru account create main` first. Create, then fund.

---

## 6. Register a name

Names live under a root registrar. You can create your own root, then
register subdomains under it.

Create a root (note: fee payer must be your funded key):

```bash
thru nameservice init-root myroot --fee-payer main
```

This prints a `Registrar account` address. Save it, it's the parent for
your subdomains.

Register a subdomain under it:

```bash
thru nameservice register-subdomain myname <REGISTRAR_ACCOUNT> --fee-payer main
```

### The name format gotcha

Names reject capital letters and the string `0x`. Attempting a name
like `MyName0x` returns:Use lowercase letters only, no `0x`. `myname` works; `MyName0x` does
not. This applies to both roots and subdomains.

---

## What works today vs what doesn't

| Step | Status |
|---|---|
| CLI install (npm) | Works |
| Connect to alphanet | Works |
| Create + fund account | Works |
| Register root + subdomain | Works (lowercase, no `0x`) |
| RISC-V toolchain install | BROKEN — asset not in v0.2.39 |
| C SDK install | Blocked (needs toolchain) |
| Deploy C program | Blocked (needs toolchain) |

Check back for a release after v0.2.39 that publishes the toolchain
asset, then the C deployment path should open up.

---

## Quick reference

```bash
thru --version                         # check CLI
thru getversion                        # check alphanet connection
thru keys generate <name>              # new key
thru account create <name>             # register account on-chain
thru faucet withdraw <name> 10000 --fee-payer <name>
thru getbalance <name>                 # check balance
thru nameservice init-root <root> --fee-payer <name>
thru nameservice register-subdomain <name> <parent> --fee-payer <name>
```

---

*Not affiliated with Unto Labs / Thru. Community setup notes, shared to
save the next person a few hours. Corrections welcome.*
