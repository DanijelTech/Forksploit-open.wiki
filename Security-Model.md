# Security Model

ForkSploit signs and sends **real transactions**, so operator control is built into every layer — not as a recommendation, but as hard rules in code.

---

## The three wallet roles

| Role | Who | Where it is used |
|---|---|---|
| **Funding** | the signer that pays for everything (gas, deploys, execution) | `--key` |
| **Target** | the contract under test | `--target` |
| **Recovery / safe** | where everything extracted goes | `--recovery-wallet` / `--safe-wallet` |

> **The recovery wallet is always the owner's / client's wallet** whose contract is being tested. A successfully exploited vulnerability drains funds *directly* to the client's address — that is the deterministic proof.

---

## The decision and control path

```mermaid
flowchart TD
    K["--key"] --> A["Account.from_key"]
    A --> E{"enforce_wallet_policy"}
    E -->|mismatch| X["SystemExit — REFUSE"]
    E -->|match| F["funding signer OK"]
    R["--recovery-wallet"] --> E
    F --> G["deploy / reuse AttackWallet"]
    G --> L["safeWallet LOCKED"]
    L --> P["pre-flight: metadata gate"]
    P --> S["pre-flight: fork simulation"]
    S --> Q["execute_plan (signed)"]
    Q --> W["sweep() → safeWallet only"]

    style E fill:#5a2d2d,stroke:#ef4444,color:#fff
    style X fill:#5a2d2d,stroke:#ef4444,color:#fff
    style L fill:#1f4d33,stroke:#2ea043,color:#fff
    style W fill:#1f4d33,stroke:#2ea043,color:#fff
```

---

## 1. Locked profit destination (`safeWallet`)

`AttackWallet.sol` has `safeWallet` — an address set **once**, on first use, via `setSafeWallet()` (a second call reverts). Every function that extracts funds (`sweep()`, `sweepToken()`, `sweepWithBuilderTip()`) **has no destination parameter** — they all unconditionally send to `safeWallet`.

- No call data, not even from a compromised owner key, can redirect the profit elsewhere.
- Changing the destination means deploying a new `AttackWallet`, never calling into this one.
- `get_or_deploy_attack_wallet` refuses to reuse an existing instance whose locked `safeWallet` does not match the expected one (`SystemExit`).

---

## 2. Two-wallet rule (`wallet_policy.py`)

Before any script signs anything, exactly two roles must be locked once, **per chain**. Every call of `auto_pipeline.py`, `batch_pipeline.py`, `monitor.py` (with `--key`/`--safe-wallet`), `aave_flashloan_runner.py` and `dex_arbitrage_scanner.py` (with `--execute`) checks before every signing:

1. that the address the `--key` file resolves to matches the registered `funding_wallet` for that chain,
2. that `--recovery-wallet`/`--safe-wallet` matches the registered `recovery_wallet`.

`--confirm-chain` is mandatory and you must **manually type** the same chain name as in `--chain` — an anti-typo measure, because `eth` and `etc` are one letter apart and both are real mainnet chains.

---

## 3. Automatic network detection

```mermaid
flowchart LR
    A["--chain <name>"] --> B["chains.get_rpc_url"]
    O["rpc_overrides.json"] --> B
    D["DEFAULT_RPC"] --> B
    B --> C["make_w3 → Web3 HTTPProvider"]
    C --> E["verify_rpc_identity: eth_chainId"]
    E -->|match| F["NetworkProfile"]
    E -->|mismatch| G["SystemExit — REFUSE"]

    style E fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style G fill:#5a2d2d,stroke:#ef4444,color:#fff
```

On every launch ForkSploit reads the **actual `eth_chainId`** from the configured RPC and **refuses** to run on a mismatch with `--chain` — before anything is signed. It then adapts every mechanism that behaves differently per network (Flashbots relay, mempool-privacy rerouting, native-token label, mainnet confirmation, `--hardfork` for the Anvil fork) to the **detected** network, not the typed name.

This closes the `eth`/`etc` trap from both sides: a wrong name on the right RPC **and** a right name on the wrong RPC.

---

## 4. Strict mainnet confirmation

For every chain not in `TESTNET_CHAINS` (`sepolia`, `chapel`, `mordor`), `--confirm-mainnet` is mandatory. It prints the loud, unambiguous chain name (e.g. `ETHEREUM CLASSIC (ETC) mainnet -- this is NOT Ethereum (ETH)`) and requires explicit confirmation.

---

## 5. Per-plan gas budget

- Gas spending is limited per plan to the real, pre-run estimate + a 10% margin (`GAS_BUDGET_MARGIN = 1.10`) — one plan, one gasfee unit, never unlimited.
- Every transaction gas limit is additionally clamped to `MAX_GAS_LIMIT = 8_000_000` (the real ETC block limit).
- `GasExceedsBlockLimitError` fires only if `eth_estimateGas` exceeds the real `block.gasLimit` **and** an `eth_call` at that limit also reverts (a real infeasibility, not just a large estimate).

---

## 6. Pre-flight as security

`preflight_skip_reason` prevents unnecessary spending:

1. **Metadata layer** (no network): skips plans AttackWallet cannot replay at all (`atomic_replayable=false`), plans with multiple callers (`distinct_callers>1`), Review-tier heuristics (`confirmed_exploitable=false`), and owner-impersonation plans (`owner_gated`/`owner_impersonation`).
2. **Fork layer** (`simulate_plan_on_fork`): replays on a throwaway anvil fork; skips if the replay reverts or the net is negative.

Recorded in the code: on ETC mainnet, 10 of 11 plans in one run had no effect and one spent 7,878,136 gas (~0.0206 ETC) — all of it was knowable in advance from free measurements.

---

## 7. Front-running protection

- If `total_value >= FLASHBOTS_THRESHOLD_ETH` (10) and the chain has a relay, the whole protected sequence is submitted as **one** Flashbots bundle, atomically.
- Otherwise, on `bsc` above the threshold, a private mempool redirect is used.
- For smaller values the ordinary public path is used.

---

## 8. Limitations of the security model

- **One signer.** `execute_plan` drives every step from one signer through one `AttackWallet`; multi-caller traces are skipped.
- **Owner impersonation.** The fuzzer can "become" an address from the target's storage (`require(msg.sender == owner)`); such plans are skipped and tagged (`owner_impersonation`, `owner_gated`), because no external signer can reproduce them.
- **Control leak.** A plan found with a faked return is not atomically replayable (`atomic_replayable=false`) and is skipped.
- **Unverified contract without an ABI.** If no ABI is available, Rust uses EVMole decompilation; the quality depends on the decompiler.
- **Pre-flight is "best-effort".** If anvil is not installed, the fork layer is skipped (the metadata layer remains). So the pre-flight never stops a run, it only reduces spending.

---

## 9. Reporting with proof (R1)

ForkSploit never reports "confirmed" without a **measured** movement of funds. Anything not measured is labelled unmeasured. This holds for the code, the documentation and every individual output.

See also **[The Proof Path](The-Proof-Path)**.
