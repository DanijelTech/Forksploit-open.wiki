# Limitations

Rule R3: a limitation is **written down**, not hidden. This page lists what ForkSploit cannot (yet) do, and why. It is derived from the code; anything not measured is labelled **unmeasured**.

---

## Execution model

```mermaid
flowchart TD
    F["fuzzer: 1 tx = 1 EVMInput"] -->|"probabilistic reach"| S["multi-step attack"]
    R["revm without gas metering"] -->|"mitigation"| G["Python gas_fit / oversized_gas"]
    H["address harvest"] -->|"tag"| O["owner_gated → skipped"]
    C["concolic without keccak"] -->|"cannot invert"| K["mapping entry from imported state"]
    A["anvil missing"] -->|"gate skipped"| X["plan is attempted anyway"]

    style R fill:#5a2d2d,stroke:#ef4444,color:#fff
    style F fill:#5a2d2d,stroke:#ef4444,color:#fff
```

### The `revm` fork does not measure gas
`Cargo.toml` uses `revm` with the feature `no_gas_measuring`. The model therefore does not measure gas, so a plan that succeeds in simulation can exceed `block.gasLimit` on-chain.

**Mitigation:** `gas_utils.estimate_gas_limit` + `gas_fit` + `gas_oversized_reason` (status `oversized_gas`). **What is missing:** the measurement is on the Python side and requires a reachable fork; without a fork the field `fits_block_gas_limit` is absent and `gas_oversized_reason` returns `None` (it does not guess).

### No mempool, ordering or front-running
There is no model of a mempool, sandwich/backrun or MEV. The Flashbots bundle is only a mechanism to **deliver** a sequence as one bundle, not a market model.

### Concolic is narrow
`src/evm/concolic/*` supports symbolic calldata, `callvalue`, `caller`, `origin` and memory.

- **Closed:** symbolic storage keyed by contract address, persistent across calls; symbolic return values of `CALL`/`STATICCALL`/`DELEGATECALL` in the same transaction.
- **STILL OPEN:** `keccak256` is not modelled (`concrete_eval!`). A mapping entry that existed **before the transaction** (`require(m[k] == 1)` for an attacker's `k`) remains unreachable — inverting the hash would be needed.
- **STILL OPEN:** the symbolic `CALL` target and symbolic balances.
- **Reliability:** with a large constant the solution needs more than the default `--concolic-timeout 1000` ms.

### The unit of fuzzing is one transaction
`EVMInput` is **one** transaction. Multi-step behaviour arises only across the corpus genealogy (`TxnTrace::from_idx`) and replay in `cov_stage`/`minimizer`. For classes that require an exact sequence, the reach is probabilistic, not planned. There is **no** general symbolic planner in the code.

---

## Attacker vs. privileged party

### The harvest heuristic remains (deliberately)
`src/evm/host.rs` records addresses read from the target's storage. The fuzzer can "become" an address from storage (`require(msg.sender == owner)`), which is not an attack by an external actor.

**Mitigation:** plans are tagged (`owner_impersonation`, `owner_gated`) and Python **skips** them and shows them as blockers. **What is missing:** a more general semantic test of an arbitrary privileged condition, not only "an address from its own storage".

---

## Execution and proof

### `sim-confirmed` is only a simulation
`ConfidenceTier::as_str` returns `"sim-confirmed"` / `"sim-review"`, never a bare `"confirmed"`. Only Python's `PLAN_CONFIRMED` (a measured increase of the recovery wallet) is proof. There is no `severity`/CVSS field in the code.

### No single proof schema for a whole run
`build_proof` returns a `Proof` **per plan**. There is no aggregate across all plans in one structure (the sum is only in the log).

### The pre-flight is "best-effort"
`_start_fork` returns `(None, None)` if anvil is not installed or does not come up; `simulate_plan_on_fork` returns `None` if the simulation cannot be decided. In that case the gate does not block — the plan is attempted. So the pre-flight never stops a run, it only reduces spending.

---

## Code reliability

### `.unwrap()`/`.expect()` on external data
Most boundaries are hardened, but `.unwrap()`/`.expect()` remain outside `#[cfg(test)]` (e.g. `reqwest::blocking::get(...).unwrap()` for `--fetch-tx-data`). **What is missing:** `clippy::unwrap_used` as a CI lint, so the remainder does not grow.

---

## Multi-core and concolic

### Multi-core is process isolation
`src/evm/multicore.rs` uses **processes** (`--jobs N`), not threads, because `EVMFuzzState` is not `Send` and the `RacyCell` maps are sound only under a single-threaded assumption. `--jobs` is clamped to the core count. **Unmeasured:** the speedup factor "N cores → ~N times more cases/s".

### The concolic cap is 2
`MAX_CONCOLIC_THREADS = 2`; `max_concolic_threads()` returns `min(2, cores)`. `--jobs` **shares** the cap. With more jobs than the cap (e.g. `--jobs 4`, cap 2) every worker still has at least one solver, so the total equals the number of jobs, not `N * cap`.

---

## Reporting

### No `severity`/CVSS
There are `confidence`, `net_profit_wei`, `gas_spent_wei`, `recovery_delta_wei` and the `chain-verified` predicate. There is no structured `severity`/CVSS field.

### Unlabeled ABI
If the target has no ABI, Rust uses EVMole decompilation; the quality depends on the decompiler.

---

## Chains and functions not covered

- **Dead testnets:** `goerli`, `mumbai`, `zkevm_testnet` are in the Rust `Chain` enum and Python `CHAIN_IDS`, but **not** in Python `DEFAULT_RPC` — Python tools cannot use these chains without an override.
- **Flashloan covers only `flat`** on chains in both `AAVE_V3_POOLS` and `WETH_ADDRESSES` (`eth`, `sepolia`). ETC/Mordor are deliberately absent.
- **Flashbots only on `eth` and `sepolia`.**

---

## Scientific honesty: what we deliberately do NOT claim

- **We do not claim a contract is free of vulnerabilities** when there are no findings. "Not found" means "not found in this budget with these oracles". Python expresses this with `SCAN_NO_BUG_BOUNDED` / `SCAN_INSUFFICIENT_COVERAGE` and the thresholds (`MIN_COVERAGE_PCT_FOR_NEGATIVE_RESULT = 80.0`, `MIN_FUZZ_SECONDS_FOR_NEGATIVE_RESULT = 300`, `--detectors all`).
- **We do not claim a finding is real until funds move.** `sim-confirmed` is a simulation; only `PLAN_CONFIRMED` is proof.
- **We do not claim a control-leak trace reflects the real chain.** Such a trace is never presented as `sim-confirmed`.

---

## The biggest structural blocker

The unit of fuzzing is **one transaction** (`EVMInput`); multi-step behaviour arises only across the corpus genealogy. For classes that require an exact sequence (set up → fund → attack), the reach is probabilistic. This and the other blockers are analysed in detail (with a fix plan and effort estimates) in `BLOCKERS.md` in the repository.
