# Quick Start

> **Before anything real:** ForkSploit signs and sends **real transactions** that can move real value. Use it only on contracts you own or have written permission for, or on test networks. See **[Security Model](Security-Model)**.

---

## The interactive path (recommended)

`forksploit.sh` is the one interactive entry point: a logo, then a pre-flight "doctor", then a persistent **main menu**.

```bash
./forksploit.sh              # wizard + pre-flight environment check
./forksploit.sh --doctor     # only check the environment and print status
./forksploit.sh --dry-run    # build the command but do NOT run it
./forksploit.sh --no-install # pre-flight only REPORTS, installs nothing
```

Main menu:

```
1) New run          -> the 7-step wizard
2) Settings         -> default key file / per-chain RPC override
3) Check environment-> the full doctor report
4) Help             -> what the tool does and what the steps mean
5) Advanced settings-> persistent run settings
6) Tools            -> monitor, triage, materialize, dashboard, DEX scanner, fixture
exit / q            -> quit
```

The wizard requires exactly **three roles** before it signs anything:

```mermaid
flowchart LR
    W["7-step wizard"] --> S1["1 · chain"]
    S1 --> S2["2 · RPC"]
    S2 --> S3["3 · key file<br/>(who funds)"]
    S3 --> S4["4 · targets<br/>(what is reviewed)"]
    S4 --> S5["5 · recovery wallet<br/>(where funds go)"]
    S5 --> S6["6 · wallet policy lock"]
    S6 --> S7["7 · mainnet confirmation"]
    S7 --> SUM["summary → you confirm"]
    SUM --> RUN["exec auto_pipeline.py / batch_pipeline.py"]

    style S3 fill:#3a3a1f,stroke:#eab308,color:#fff
    style S5 fill:#1f4d33,stroke:#2ea043,color:#fff
    style RUN fill:#3b2f63,stroke:#8b5cf6,color:#fff
```

---

## The direct path — `auto_pipeline.py` (one target)

```bash
python3 onchain_scripts/auto_pipeline.py \
    --target 0xAlreadyDeployedContract \
    --key onchain_scripts/key.txt \
    --recovery-wallet 0xYourRecoveryWallet \
    --chain sepolia \
    --confirm-mainnet \
    --fuzz-seconds 300
```

Or with a local `.sol`/`.bin` (fresh deploy):

```bash
python3 onchain_scripts/auto_pipeline.py \
    --target /path/to/MyContract.bin \
    --key onchain_scripts/key.txt \
    --recovery-wallet 0xYourRecoveryWallet \
    --chain sepolia \
    --confirm-mainnet \
    --fund-eth 0.01 \
    --fuzz-seconds 300
```

---

## The batch path — `batch_pipeline.py` (many targets)

One funding and one recovery wallet for a **whole** series (never a different wallet between targets):

```bash
python3 onchain_scripts/batch_pipeline.py \
    --targets targets.txt \
    --key onchain_scripts/key.txt \
    --recovery-wallet 0xYourRecoveryWallet \
    --chain sepolia \
    --confirm-mainnet \
    --fuzz-seconds 300
```

`targets.txt`: one target per line (a path to `.sol`/`.bin` or a `0x` address).

---

## The direct Rust binary

```bash
# Local contract from bytecode (no chain)
./target/release/forksploit evm -t 'tests/evm/erc4626/*' -f -d all

# Live deployed contract (black-box, no source code)
./target/release/forksploit evm -t 0xContractAddress -c etc \
    -f -d all --run-forever -w work_dir

# Declarative invariants (your own economic rules)
./target/release/forksploit evm -t 'tests/evm/two_step/*' -f \
    -d invariant --invariants tests/evm/two_step/invariants.json

# Automatic precondition derivation + flashloan + concolic
./target/release/forksploit evm -t 'tests/evm/erc4626/*' -f \
    --auto-setup --concolic --concolic-caller --jobs 3
```

---

## Minimal configuration

### Private-key file (`--key`)

One line — the private key of the funding wallet (hex). This wallet pays **all** gas. **Never commit this file** (`.gitignore` already excludes `onchain_scripts/*.key`, `key.txt`, `keys/`).

```bash
printf '%s\n' '0xYOUR_PRIVATE_KEY' > onchain_scripts/key.txt
chmod 600 onchain_scripts/key.txt
```

### Wallet policy (`onchain_scripts/wallets.json`)

Lock the funding and recovery roles for a chain **once**, before you sign anything:

```bash
python3 onchain_scripts/wallet_policy.py register \
    --chain sepolia \
    --confirm-chain sepolia \
    --funding-wallet 0xWalletThatPaysGas \
    --recovery-wallet 0xWalletWhereFundsGo \
    --confirm
```

`--confirm-chain` is mandatory and you must **manually type** the same chain name as in `--chain` — an anti-typo measure, because `eth` and `etc` are one letter apart and both are real mainnet chains.

---

## What a run does, step by step

```mermaid
sequenceDiagram
    autonumber
    participant U as You
    participant AP as auto_pipeline.py
    participant R as forksploit (Rust)
    participant FS as work_dir
    participant CH as Chain

    U->>AP: --target … --recovery-wallet … --key … --chain …
    AP->>CH: verify_rpc_identity (eth_chainId)
    AP->>AP: enforce_wallet_policy
    AP->>CH: deploy / reuse AttackWallet
    AP->>R: Popen(evm -t … -c … -f -d … -w … --run-forever --concolic)
    R->>CH: eth_getCode / eth_getStorageAt
    R->>R: fuzz + concolic + oracles
    R->>FS: vulnerabilities/*.plan.json, *.t.sol, vuln_info.jsonl
    R-->>AP: process end
    AP->>FS: strategy_layer.load_findings
    AP->>CH: pre-flight fork + estimate_plan_gas_on_fork
    AP->>AP: preflight_skip_reason
    AP->>CH: execute_plan (AttackWallet.execute/executeBatch/sweep)
    AP->>AP: recovery delta measurement → status
    AP-->>U: report + log
```

Every step is visible in the terminal **and** in a time-stamped file under `onchain_scripts/logs/`.

---

## Reading the result

Each plan gets one status, and **only `CONFIRMED` is a proven attack**:

| Status | Meaning |
|---|---|
| `CONFIRMED` | A real, on-chain reproduced execution — the recovery wallet **measurably** received funds (`recovery_delta_wei`) |
| `EXECUTED, NO PROFIT` | All steps succeeded, but the recovery wallet balance did not rise — **not** a confirmed attack |
| `NOT CONFIRMED` | Revert against real state — likely a false positive |
| `INCONCLUSIVE` | Not actually attempted (e.g. an unrealistic amount) |
| `SKIPPED, UNPROFITABLE` | The free pre-flight already proved a revert or unprofitability — **no** transaction was signed |
| `SKIPPED, NOT EXTRACTABLE` | Found, but no executable extraction step (Review-tier / non-replayable / multi-caller) |
| `OVERSIZED GAS` | Measured gas exceeds the block gas limit — not includable in one block |

See **[The Proof Path](The-Proof-Path)** for the full detail and **[CLI Reference](CLI-Reference)** for every flag.
