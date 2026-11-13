# Architecture

ForkSploit is a **two-layer system**. The split is strict and deliberate:

> **Rust never signs. Python never decides whether a pattern is a vulnerability.**

| Layer | Responsibility | Language | Key output |
|---|---|---|---|
| **Rust core** (`src/`) | Discovery + plan synthesis | Rust (revm, LibAFL, Z3) | `*.plan.json`, `*.t.sol`, `*.s.sol`, `vuln_info.jsonl`, `coverage.txt` |
| **Python execution layer** (`onchain_scripts/`) | Execution + proof + extraction | Python (web3, eth-account) | On-chain status + measured `recovery_delta_wei` |

---

## The big picture

```mermaid
flowchart TB
    U["USER<br/>./forksploit.sh  OR  python3 auto_pipeline.py"]
    U -->|"(1) wizard / CLI args"| PY

    subgraph PY["PYTHON EXECUTION LAYER (onchain_scripts/)"]
        direction TB
        CH["chains.py — chains, RPC, network identity"]
        WP["wallet_policy.py — lock funding/recovery wallets"]
        AP["auto_pipeline.py — orchestration"]
        AP --> RF["run_fuzzer() → launches Rust binary"]
        AP --> SL["strategy_layer — reads/merges *.plan.json"]
        AP --> GU["gas_utils.py — gas limits, budget"]
        AP --> GO["gas_oracle.py — official gas-price oracle"]
        AP --> PR["proxy_resolver — EIP-1967/1822/1167/7702"]
        AP --> FB["flashbots_bundle — atomic bundle (ETH mainnet)"]
        AP --> AW["contracts/AttackWallet.sol — the only on-chain primitive"]
    end

    PY -->|"(2) subprocess, ETH_RPC_URL"| RC

    subgraph RC["RUST CORE (target/release/forksploit evm …)"]
        direction TB
        M["src/main.rs — clap CLI: the evm subcommand"]
        M --> MOD["src/evm/mod.rs — EvmArgs, OracleType, concolic cap"]
        MOD --> CU["contract_utils — target loading + proxy expansion"]
        MOD --> EF["fuzzers/evm_fuzzer.rs — campaign assembly"]
        EF --> HOST["host.rs — FuzzHost: calls, control leak, harvest"]
        EF --> VM["vm.rs — EVMExecutor over revm (no gas metering)"]
        EF --> ORC["oracles/* — ~47 detectors → EVMBugResult"]
        EF --> CON["concolic/* — Z3 solving (bounded pool)"]
        EF --> FZ["fuzzer.rs — ForkSploitFuzzer: loop, dump"]
        FZ --> SOL["solution/* — plan.json + .t.sol/.s.sol templates"]
    end

    RC -->|"(3) file contract"| FS["work_dir/vulnerabilities/<br/>*.plan.json · *.t.sol · *.s.sol<br/>vuln_info.jsonl · coverage.txt · traces/"]

    FS --> EX["PYTHON: read plans → pre-flight gate → execute → extract<br/>execute_plan() / gated_execute_plan()"]
    EX --> CHAIN["AttackWallet.execute / executeBatch / flashloan / sweep<br/>→ recovery wallet (locked in AttackWallet.safeWallet)"]

    style U fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style RC fill:#2f3b63,stroke:#60a5fa,color:#fff
    style PY fill:#3a3a1f,stroke:#eab308,color:#fff
    style CHAIN fill:#1f4d33,stroke:#2ea043,color:#fff
```

---

## The boundary between the layers

The boundary is **file-based** and **process-based**, not in-process:

| Direction | Mechanism | Where in the code |
|---|---|---|
| Python → Rust | `subprocess.Popen` with argv, `ETH_RPC_URL` in the environment | `auto_pipeline.py::run_fuzzer` |
| Rust → Python | files in `work_dir/vulnerabilities/` | `fuzzer.rs::ForkSploitFuzzer::evaluate_input_events`, `script_generator.rs::write_plan` |
| Python → chain | `AttackWallet` via signed transactions | `auto_pipeline.py::execute_plan` |

**The key separation-of-responsibility rule:**

- **Rust = discovery + plan synthesis.** Rust never signs and never sends. Its only output is files and log output.
- **Python = execution + proof + extraction.** Python never decides whether a pattern is a vulnerability. That decision (the `sim-confirmed`/`sim-review` confidence level) is made by Rust in `oracle.rs::classify_confidence`; Python only reads the label and uses it as a filter.

**Proof of the separation:** searching the Rust code finds no signing. Transactions are assembled exclusively in Python (`eth_account.Account.from_key`, `acct.sign_transaction` in `auto_pipeline.py::send_call`).

---

## Responsibilities by layer

### Rust core

| Module | Responsibility | Key symbol |
|-------|-------------|----------------|
| `src/main.rs` | CLI entry, the `evm` subcommand | `main`, `Cli` |
| `src/const.rs` | Global constants, concolic cap | `MAX_CONCOLIC_THREADS` |
| `src/evm/mod.rs` | `EvmArgs` (all flags), oracle selection | `EvmArgs`, `OracleType::from_strs` |
| `src/evm/contract_utils.rs` | Target loading + proxy expansion | `ContractLoader::from_*`, `expand_proxy_targets` |
| `src/evm/vm.rs` | Executor over `revm` | `EVMExecutor`, `EVMState` |
| `src/evm/host.rs` | Calls, control leak, address harvest | `FuzzHost`, `control_leak_bypassed` |
| `src/evm/oracle.rs` | Finding confidence level | `classify_confidence`, `EVMBugResult` |
| `src/evm/oracles/*` | Vulnerability detectors | `Oracle` trait, ~47 modules |
| `src/evm/concolic/*` | Z3 solving | `ConcolicStage`, `threaded_solve` |
| `src/fuzzer.rs` | Fuzz loop, finding dump | `ForkSploitFuzzer`, `vuln_file_base` |
| `src/evm/solution/*` | plan.json + Solidity synthesis | `generate_test_with_full_trace`, `write_plan` |

### Python execution layer

| Module | Responsibility | Key symbol |
|-------|-------------|----------------|
| `auto_pipeline.py` | Orchestration of one target | `main`, `run_fuzzer`, `execute_plan`, `preflight_skip_reason` |
| `batch_pipeline.py` | The same flow for many targets | `main`, `run_one_target` |
| `strategy_layer.py` | Reading + merging plans | `load_findings`, `compose_plan` |
| `chains.py` | Chains, RPC, identity | `verify_rpc_identity`, `require_mainnet_confirmation` |
| `wallet_policy.py` | Wallet locking | `enforce_wallet_policy`, `register_policy` |
| `gas_utils.py` | Gas | `MAX_GAS_LIMIT`, `GasBudget`, `gas_fit` |
| `gas_oracle.py` | Official gas-price oracle | `resolve_fee_fields`, `fetch_official_gas_quote` |
| `proxy_resolver.py` | Python mirror of proxy expansion | `resolve_proxy_chain`, `discover_implementations` |
| `flashbots_bundle.py` | Atomic bundle | `call_bundle`, `submit_bundle_and_wait` |
| `contracts/AttackWallet.sol` | On-chain primitive | `execute`, `executeBatch`, `sweep`, `sweepToken` |
| `dashboard_server.py` | GUI server | `api_state`, `api_run`, `/api/state` |
| `monitor.py` | Post-deploy monitoring | `watch_target`, `attempt_rescue` |

---

## Who calls whom

```mermaid
flowchart TD
    SH[forksploit.sh] -->|exec| AP[auto_pipeline.py]
    SH -->|exec| BP[batch_pipeline.py]
    AP --> CH[chains.py]
    AP --> WP[wallet_policy.py]
    AP --> PR[proxy_resolver.py]
    AP --> GU[gas_utils.py]
    GU --> CH
    AP --> GO[gas_oracle.py]
    AP --> FB[flashbots_bundle.py]
    AP --> SL[strategy_layer.py]
    AP -->|Popen| RUST["target/release/forksploit evm …"]
    RUST --> MAIN[src/main.rs]
    MAIN --> MOD[evm/mod.rs::evm_main]
    MOD --> CU[contract_utils — target loading]
    MOD --> AS[auto_setup — --auto-setup]
    MOD --> EF[fuzzers/evm_fuzzer.rs]
    EF --> ORC[oracles]
    EF --> CON[concolic]
    EF --> FZ[fuzzer.rs::ForkSploitFuzzer]
    FZ --> SG[solution/script_generator]
    SG --> PLAN[write_plan → *.plan.json]

    style AP fill:#3a3a1f,stroke:#eab308,color:#fff
    style MOD fill:#2f3b63,stroke:#60a5fa,color:#fff
```

---

## Multi-step (setup → attack) search

`EVMInput` is **one transaction**, but multi-step bugs are still reached:

```mermaid
sequenceDiagram
    participant F as ForkSploitFuzzer
    participant C as Corpus (genealogy)
    participant T as cov_stage / minimizer
    F->>C: execute tx (records TxnTrace::from_idx = parent)
    C->>C: each new testcase descends from a stored VM state
    Note over C: state accumulates across generations
    F->>T: replay root → setup → attack
    T-->>F: the fired trace contains BOTH calls
```

- Every execution records `TxnTrace::from_idx` (parent) + a concise tx record in `fuzzer.rs` (default features `full_trace` + `print_txn_corpus`).
- `cov_stage`/`minimizer` replay the sequence (root → setup → attack).
- Measured depth (chain fixtures from `gen_chain_fixture.py <N> <dir>`, `-d invariant`, 30 s): 2–6 steps 8/8, 8 steps 6/6, 10–16 steps 4/4.

> The sequence is an **evolution by-product, not a planner**; with all oracles it is slower. See **[Limitations](Limitations)**.

---

## What the system is and is not

**It is:**

- An EVM-only bytecode fuzzer with concolic help.
- A tool for discovering and **proving** vulnerabilities on a real chain (a measured increase of funds in the recovery wallet).
- A two-layer system with a clear boundary: Rust discovers, Python executes.

**It is not:**

- It does not support MoveVM/Sui (there is no such module in the code; only `src/generic_vm` for EVM exists).
- It has no telemetry.
- It has no hand-written invariant oracle except the declarative one (`--invariants`).
- It does not decide automatically on the "right" fix for a contract.

More detailed limitations are in **[Limitations](Limitations)**.
