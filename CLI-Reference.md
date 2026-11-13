# CLI Reference

All flags are from the code (`src/evm/mod.rs::EvmArgs`, argparse in the Python scripts, `forksploit.sh`).

---

## `forksploit evm` (Rust core)

```
target/release/forksploit evm [FLAGS] [build_command...]
```

### Target and chain

| Flag | Short | Default | Description |
|---|---|---|---|
| `--target` | `-t` | `none` | Glob pattern or `0x` target address (comma-separated) |
| `--target-type` | — | derived | `glob`/`address`/`anvil_fork`/`config`/`setup` |
| `--chain-type` | `-c` | — | Chain (see **[Chains and RPC](Chains-and-RPC)**) |
| `--onchain-block-number` | `-b` | latest | Block |
| `--onchain-url` | `-u` | derived | RPC override |
| `--onchain-chain-id` | `-i` | — | Chain id |
| `--onchain-explorer-url` | `-e` | — | Explorer |
| `--onchain-chain-name` | `-n` | — | Name |
| `--onchain-etherscan-api-key` | `-k` | — | API key (for ABI/source) |
| `--onchain-storage-fetching` | — | `onebyone` | `dump`/`onebyone` |
| `--fetch-tx-data` | — | `false` | Load txs from `--proxy-address` (no short form) |
| `--proxy-address` | — | `http://localhost:5001/data` | Tx data source |
| `--constructor-args` | — | `""` | `K:v1,v2;K2:v3` |
| `--only-fuzz` | — | `""` | Restrict fuzzing to addresses |

### Concolic

| Flag | Default | Description |
|---|---|---|
| `--concolic` | `false` | Enable Z3 |
| `--concolic-caller` | `false` | Symbolic caller |
| `--concolic-timeout` | `1000` | ms per solution (0 = unlimited) |
| `--concolic-memory-mb` | `2048` | Z3 memory limit (0 = unlimited) |
| `--concolic-num-threads` | `0` | 0 = cap `min(2, cores)`; more is clamped |

### Oracles and detectors

| Flag | Short | Default | Description |
|---|---|---|---|
| `--detectors` | `-d` | `all` | `all`, `high_confidence`, or a comma-separated list |
| `--invariants` | — | — | Path to JSON with invariants |
| `--state-comp-file` | — | — | State JSON for `state_comparison` |
| `--state-comp-matching` | — | `Exact` | `Exact`/`DesiredContain`/`StateContain` |
| `--auto-setup` | — | `false` | Derive `setX(address)` links |

### Execution and corpus

| Flag | Short | Default | Description |
|---|---|---|---|
| `--work-dir` | `-w` | `work_dir` | Output directory |
| `--run-forever` | — | `false` | Continue after the first finding |
| `--seed` | — | `1667840158231589000` | Seed |
| `--jobs` | — | `1` | Number of processes (clamped to the core count) |
| `--fuzz-seconds` | — | `0` | Budget (0 = unlimited) |
| `--max-call-depth` | — | `32` | Analysis depth |
| `--sha3-bypass` | — | `false` | Bypass SHA3 comparisons |
| `--flashloan` | `-f` | `false` | Flashloan support |
| `--panic-on-bug` | — | `false` | Panic on `typed_bug()` |
| `--replay-file` | `-r` | — | Replay from a file |
| `--load-corpus` | — | `""` | Load a corpus |
| `--write-relationship` | — | `false` | Write relationships to files |
| `--spec-id` | — | `Latest` | `Frontier`…`Cancun`/`Latest` (use `Shanghai` for ETC) |

Full list: `./target/release/forksploit evm --help`.

---

## `auto_pipeline.py` (one target)

| Flag | Required | Default | Description |
|---|---|---|---|
| `--target` | **yes** | — | Path to `.sol`/`.bin` (fresh deploy) or a `0x` address |
| `--key` | **yes** | — | Private-key file of the funding wallet |
| `--recovery-wallet` | **yes** | — | Where all funds are extracted |
| `--chain` | no | `sepolia` | Chain (from `known_chains()`) |
| `--confirm-mainnet` | no | false | Required for every chain that is not a testnet |
| `--fund-eth` | no | `0.0` | Fund the target if it has zero balance |
| `--fuzz-seconds` | no | `300` | Fuzzing time |
| `--detectors` | no | `all` | Oracles |
| `--no-preflight` | no | false | Disable the pre-flight profitability gate (both layers) |
| `--no-gas-oracle` | no | false | Disable the gas-price oracle |

---

## `batch_pipeline.py` (many targets)

Same as `auto_pipeline.py`, except it takes `--targets <FILE>` instead of `--target` (one target per line; blank lines and `#` are ignored), with **one** `--key` and **one** `--recovery-wallet` for the whole series.

---

## `monitor.py`

```
python3 monitor.py (--address 0x… --chain <chain> | --config targets.json) \
    [--poll-interval 20] [--balance-drop-pct 10] [--large-tx-eth 0] \
    [--rescan-interval 600] [--rescan-seconds 60] [--rescan-detectors all] \
    [--key <path>] [--safe-wallet 0x…] [--confirm-mainnet]
```

Automatic rescue requires `--key` **and** `--safe-wallet`; otherwise monitoring is read-only.

---

## `wallet_policy.py`

```
python3 wallet_policy.py register --chain <chain> --confirm-chain <chain> \
    --funding-wallet 0x… --recovery-wallet 0x… --confirm [--force] [--client-note "…"]
python3 wallet_policy.py show [--chain <chain>]
python3 wallet_policy.py contracts [--chain <chain>]
```

---

## `gas_oracle.py`

```
python3 gas_oracle.py [--verify] [--fee-fields CHAIN] [--selftest] \
    [--chains eth etc] [--api-key …]
```

---

## Other helper tools

```
python3 triage_findings.py <work_dir…> [--json]
python3 materialize_plan.py <work_dir…> [--json] [--lookup]
python3 gen_chain_fixture.py <N> <dir>
python3 dashboard_server.py [--port 4114]
onchain_scripts/server_run.sh [preferred_port]
```

`dashboard_server.py` binds `127.0.0.1` only (never outward); `server_run.sh` defaults to port **4114**, finds a free port if it is taken by a foreign service, and reuses an existing dashboard if one already runs.

---

## `forksploit.sh`

```
./forksploit.sh [--doctor] [--dry-run] [--no-install] [-h|--help]
```

| Flag | Meaning |
|---|---|
| `--doctor` | Run the preflight and exit |
| `--dry-run` | Print the final command, do not run it |
| `--no-install` | Never install, only report |
| `-h`, `--help` | Help |

Main menu: `1) New run`, `2) Settings`, `3) Check environment`, `4) Help`, `5) Advanced settings`, `6) Tools`, `exit/q`. Navigation is by word: `nazaj`/`0` (previous), `glavni meni`/`MM`, `izhod`/`q`; numbers select entries only.

---

## How the final command is built

```mermaid
flowchart TD
    U[User] --> SH[forksploit.sh]
    SH --> W[wizard: 7 steps]
    W --> F[build_advanced_flags]
    F --> CMD[RUN_CMD]
    CMD -->|exec| AP[auto_pipeline.py]
    CMD -->|exec| BP[batch_pipeline.py]
    AP -->|Popen| R[forksploit evm -t … -c … -f -d … -w … --run-forever --concolic]

    style CMD fill:#3b2f63,stroke:#8b5cf6,color:#fff
```
