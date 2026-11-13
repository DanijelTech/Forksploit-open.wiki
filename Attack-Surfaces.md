# Attack Surfaces

ForkSploit checks **47 attack surfaces**, implemented as oracles in `src/evm/oracles/`. Each is a **bytecode-level pattern detector** — it does not understand business logic, it recognises a pre-coded pattern and is tagged with a confidence level.

| Tier | Label in output | Meaning |
|---|---|---|
| **Confirmed** | `(sim-confirmed)` | A directly observed violation — **within the simulation** |
| **Review** | `(sim-review)` | A heuristic with a known false-positive risk — needs human judgement |

> **The `sim-` prefix is deliberate and is NOT an abbreviation you can ignore.** `sim-confirmed` means *"the pattern is real in the simulation"*, **not** *"money has actually moved"*. The only word `CONFIRMED` (without `sim-`) allowed in a report is the one returned by `execute_plan()` — it requires a real change of the recovery wallet balance on the real chain. See **[The Proof Path](The-Proof-Path)**.

---

## Coverage by category

```mermaid
flowchart TB
    FS(("47 attack<br/>surfaces"))

    FS --> A["Access and auth"]
    A --> A1["access_control"]
    A --> A2["tx_origin"]
    A --> A3["initializer_front_run"]
    A --> A4["ecrecover"]
    A --> A5["signature_malleability / replay"]
    A --> A6["forged_proof"]
    A --> A7["centralization_risk"]

    FS --> B["Execution and control flow"]
    B --> B1["reentrancy / readonly_reentrancy"]
    B --> B2["arbitrary_storage_write"]
    B --> B3["storage_collision / proxy_integrity"]
    B --> B4["proxy_upgrade_hijack"]
    B --> B5["delegatecall / delegatecall_target"]
    B --> B6["arb_call / arb_transfer"]
    B --> B7["unchecked_call / selfdestruct"]
    B --> B8["gas_stipend / transient_guard"]
    B --> B9["assert_violation / uninitialized_memory"]

    FS --> C["Arithmetic and economics"]
    C --> C1["overflow / precision_loss / preview_rounding"]
    C --> C2["token_accounting_mismatch / unbacked_mint"]
    C --> C3["forced_eth_accounting / eth_backing"]
    C --> C4["erc20 / nft_transfer / erc4626"]
    C --> C5["curve_virtual_price / twap_manipulation"]
    C --> C6["price_feed_staleness / imbalanced_pair"]

    FS --> D["Logic and reliability"]
    D --> D1["unbounded_loop / revert_in_loop"]
    D --> D2["stale_guard / self_referral"]
    D --> D3["zero_address_setter / weak_randomness"]
    D --> D4["invariant"]

    style FS fill:#3b2f63,stroke:#8b5cf6,color:#fff
```

---

## The full catalogue

### Access and authorization

| Oracle | Detects |
|---|---|
| `access_control` | Unauthorized ownership change, pause toggle, proxy upgrade |
| `tx_origin` | `tx.origin` phishing bypass |
| `initializer_front_run` | Initializer front-running |
| `centralization_risk` | Central points of failure (**Review**) |
| `ecrecover` | Unchecked `ecrecover(0)` |
| `signature_malleability`, `signature_replay` | Signature malleability and replay |
| `forged_proof` | Forged Merkle/proof (caller-supplied root accepted) |

### Execution and control flow

| Oracle | Detects |
|---|---|
| `reentrancy`, `readonly_reentrancy` | Classic and read-only reentrancy |
| `arbitrary_storage_write` | Write to an arbitrary storage slot (SWC-124) |
| `storage_collision`, `proxy_integrity` | Storage collisions and proxy integrity |
| `proxy_upgrade_hijack` | Unprotected UUPS proxy upgrade |
| `delegatecall`, `delegatecall_target` | Delegatecall injection and arbitrary target |
| `arb_call`, `arb_transfer` | Arbitrary calls and transfers |
| `unchecked_call` | Unchecked low-level calls |
| `selfdestruct` | Self-destruct |
| `gas_stipend` | Hard-coded gas limit (SWC-134) |
| `assert_violation`, `uninitialized_memory` | `assert` violation and reading uninitialized memory |
| `transient_guard` | Bugs in EIP-1153 transient storage guards |

### Arithmetic and economics

| Oracle | Detects |
|---|---|
| `overflow` | Integer overflow |
| `precision_loss`, `preview_rounding` | Precision loss and rounding in the user's favour |
| `token_accounting_mismatch` | `transferFrom` + SSTORE with an unverified amount |
| `unbacked_mint` | Supply grows without backing |
| `forced_eth_accounting` | Forced native-value accounting (SWC-132) |
| `eth_backing` | Promised native value exceeds the real balance |
| `erc20`, `nft_transfer`, `erc4626` | Bugs in ERC20/721/1155 and ERC4626 (share inflation) |
| `curve_virtual_price`, `twap_manipulation` | Price manipulation with proven caller profit |
| `price_feed_staleness` | Stale price-feed data |
| `imbalanced_pair` (v2_pair) | Imbalanced Uniswap pair |

### Logic and reliability

| Oracle | Detects |
|---|---|
| `unbounded_loop`, `revert_in_loop` | Unbounded loops and revert inside a loop (DoS) |
| `stale_guard` | Stale guard counter (**Review**) |
| `self_referral` | Payment regardless of validation (observed two-way — Confirmed) |
| `zero_address_setter` | Setting to the zero address |
| `weak_randomness` | Weak/predictable randomness (SWC-120) |
| `invariant` | **User-declared economic invariants** (`--invariants file.json`) |

---

## How an oracle becomes a finding

```mermaid
flowchart LR
    A["evm_main:<br/>OracleType::from_strs"] --> B["Config::oracle"]
    B --> C["evm_fuzzer: oracles"]
    C --> D["OracleFeedback after every tx"]
    D --> E{"oracle returns a bug_idx?"}
    E -->|no| D
    E -->|yes| F["EVMBugResult::push_to_output"]
    F --> G["ORACLE_OUTPUT"]
    G --> H["evaluate_input_events → Solution"]
    H --> I["generate_test_with_full_trace"]
    I --> J["*.plan.json + *.t.sol"]
    I --> K["*.s.sol, if Confirmed + replayable + 1 caller"]

    style E fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style J fill:#1f4d33,stroke:#2ea043,color:#fff
```

---

## The two `--detectors` presets

`OracleType::from_strs` supports:

- **`all`** (the default) — all 47 types (including `Invariant`). ForkSploit deliberately runs with `--detectors all` by default: an early version defaulted to `high_confidence`, which caused users to read "nothing found" as "no vulnerability" on a contract whose only real finding was excluded. Silently narrowing the search is a worse mistake than an occasional false positive.
- **`high_confidence`** — a narrower list without Review-tier oracles: ERC20, Pair, Reentrancy, ArbitraryCall, TypedBug, SelfDestruct, Erc4626, AccessControl, SignatureReplay, SignatureMalleability, NftTransfer, ProxyIntegrity, ProxyUpgradeHijack, ArbTransfer, DelegatecallInjection, EcrecoverZero, ArbitraryStorageWrite, StorageCollision, DelegatecallTarget, TxOrigin, InitializerFrontRun, PreviewRounding, EthBacking, SelfReferral.
- A **comma-separated list** of oracle names (e.g. `--detectors reentrancy,access_control`).

---

## Which findings get an actual exploit script

Only `(sim-confirmed)` findings get `*Exploit.s.sol` — with three exceptions:

1. **Reentrancy** has its own generator (`generate_reentrancy_script`) because the attack shape (`attack()` fires once, `receive()` repeats) differs.
2. **Multi-caller traces are never turned into an exploit script** — `has_multiple_distinct_callers()` prevents it, because a script that tries to "align" multiple identities crashes on launch (measured).
3. **Review-tier never gets a script**, no matter how convincing the finding looks.

---

## The declarative invariant oracle (`--invariants`)

`src/evm/oracles/invariant.rs` lets you express your own economic invariant in a JSON file (no Rust):

```json
{ "invariants": [
  { "name": "vault solvent",
    "op": "le",
    "lhs": { "sum_over_callers": { "sig": "balances(address)" } },
    "rhs": { "native_balance": true } }
] }
```

Operands: `native_balance`, `literal`, `call`, `sum_over_callers`. Operators: `le/lt/ge/gt/eq/ne`. A violation is reported as `Invariant Violation` at `sim-confirmed` tier. If the file cannot be parsed, `evm_main` prints an `error!` and **no** user invariants are checked (not silently).

---

## Next

- **[The Proof Path](The-Proof-Path)** — how a finding becomes an on-chain proof.
- **[Limitations](Limitations)** — what the oracles cannot see.
