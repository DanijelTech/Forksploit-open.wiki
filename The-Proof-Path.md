# The Proof Path

ForkSploit's central claim is that it does not merely *find* an exploit — it **proves** it by executing the exploit against the real chain state and moving the extracted funds to the recovery wallet. This page describes that chain.

---

## Three levels, never conflated

| Level | Where it arises | What it means | How it is reported |
|---|---|---|---|
| **Finding (attack surface)** | Rust core (revm + 47 oracles) | An observable pattern or a directly observed violation in **simulation** | `sim-confirmed` / `sim-review` |
| **Replayable proof** | `*.plan.json` | Every finding carries a **reproducible transaction trace** (who, what, calldata, value) | field `evidence: "replayable_transaction_trace"` |
| **On-chain proof** | Python execution layer | A real transaction was sent and the **recovery wallet really received funds** | `CONFIRMED` + measured `recovery_delta_wei` |

```mermaid
flowchart TD
    L1["Level 1 — SIMULATION<br/>Rust revm (no gas metering)<br/>label: sim-confirmed / sim-review"] --> L2["Level 2 — REPLAYABLE<br/>*.plan.json<br/>exact observed steps"]
    L2 --> L3["Level 3 — TRUTH<br/>real tx sent<br/>recovery wallet measurably increased"]
    L1 -. "NEVER call this 'confirmed'" .-> X1["❌"]
    L3 -. "the ONLY moment we claim a vulnerability" .-> OK["✅ CONFIRMED"]

    style L1 fill:#3a3a1f,stroke:#eab308,color:#fff
    style L3 fill:#1f4d33,stroke:#2ea043,color:#fff
    style OK fill:#1f4d33,stroke:#2ea043,color:#fff
    style X1 fill:#5a2d2d,stroke:#ef4444,color:#fff
```

> The key point: level 1 is a **simulation**. That is why the label is `sim-confirmed`, never a bare `confirmed`. Level 3 is **truth** — the only moment ForkSploit claims a contract is vulnerable is when an asset has actually moved into the recovery wallet.

---

## The 8-step chain

```mermaid
flowchart TD
    S1["1. Registration / deploy<br/>.sol/.bin (fresh) or 0x… (already deployed)"] --> S2["2. Proxy resolution<br/>unwrap EIP-1967/1822/1167/7702"]
    S2 --> S3["3. Fuzzing<br/>--run-forever + concolic"]
    S3 --> S4["4. Plan merging<br/>strategy_layer.compose_plan"]
    S4 --> S5["5. Pre-flight gate (ON by default)<br/>metadata + fork simulation"]
    S5 --> S6["6. Execution<br/>AttackWallet.executeBatch / sequential / flashloan"]
    S6 --> S7["7. Extraction<br/>sweep() / sweepToken() → locked recovery wallet"]
    S7 --> S8["8. Report<br/>status + measured proof"]

    style S5 fill:#5a2d2d,stroke:#ef4444,color:#fff
    style S7 fill:#1f4d33,stroke:#2ea043,color:#fff
```

1. **Registration / deploy.** From `.sol`/`.bin` (fresh deploy) or `0x…` (already deployed). Optionally static analysis (Slither) and funding of the target.
2. **Proxy resolution.** `resolve_proxy_chain()` unwraps the stack and adds each implementation as an extra target, so ForkSploit fuzzes the **implementation, not the ~45-byte dispatcher**.
3. **Fuzzing.** Launch the Rust core with `--run-forever` (it does not stop at the first finding) and concolic solving.
4. **Plan merging.** `strategy_layer` merges all plans into one coherent multi-step plan (`unlock → neutral → objective → reentrancy last`); each plan is also attempted **on its own**.
5. **Pre-flight profitability gate (ON by default).** Before any plan is sent for real, it is evaluated in two layers:
   - **Metadata (no network):** a plan with `atomic_replayable=false`, with more than one `msg.sender`, or with `confirmed_exploitable=false` is skipped immediately.
   - **Fork simulation:** if `anvil` is available, a temporary fork of the node's **same** state is started, the plan is replayed step by step, and the **real** recovery-wallet delta **and** real gas used are measured. The plan is skipped if it reverts or if it extracts less than its gas costs.
6. **Execution.** Via `AttackWallet.executeBatch` (atomic, in one transaction) or sequentially (reentrancy), with an **Aave V3 flashloan** when needed (zero attacker capital).
7. **Extraction.** `sweep()` / `sweepToken()` — **no destination parameter**, always to the locked recovery wallet.
8. **Report.** For each plan a status + measured proof.

---

## Statuses

Each plan gets one of the following statuses, and **only `CONFIRMED` is a proven attack**:

```mermaid
flowchart TD
    P[plan.json] --> M{metadata gate}
    M -->|reason| S1[SKIPPED, NOT EXTRACTABLE]
    M -->|none| G{gas gate}
    G -->|oversized| S2[OVERSIZED GAS]
    G -->|ok| F{fork simulation}
    F -->|revert| S3[SKIPPED, UNPROFITABLE]
    F -->|net ≤ 0| S3
    F -->|profit| E[execute_plan]
    E --> C{recovery delta > 0?}
    C -->|yes| OK[CONFIRMED]
    C -->|no, a step reverted| NC[NOT CONFIRMED]
    C -->|no, all steps OK| NP[EXECUTED, NO PROFIT]
    E -->|unfunded| IC[INCONCLUSIVE]

    style OK fill:#1f4d33,stroke:#2ea043,color:#fff
    style S3 fill:#5a2d2d,stroke:#ef4444,color:#fff
```

| Status | Meaning |
|---|---|
| `CONFIRMED` | A real, on-chain reproduced execution — the recovery wallet **measurably** received funds (`recovery_delta_wei`) |
| `EXECUTED, NO PROFIT` | All steps succeeded without reverting, but the recovery wallet balance did not rise — **not** a confirmed attack |
| `NOT CONFIRMED` | Revert against real state — likely a false positive or it needs different preconditions |
| `INCONCLUSIVE` | Not actually attempted (e.g. an unrealistic amount) — no signal either way |
| `SKIPPED, UNPROFITABLE` | The free pre-flight already proved a revert or unprofitability — **no** transaction was signed |
| `SKIPPED, NOT EXTRACTABLE` | Found, but with no executable extraction step (Review-tier heuristic, non-replayable or multi-caller trace) |
| `OVERSIZED GAS` | Measured gas exceeds the block gas limit — physically not includable in one block |

For each finding a structured proof is also written (`build_proof`): `replayed`, `gas_used`, `net_profit_wei`, and `blockers` (e.g. `owner_gated`, `owner_impersonation`, `atomic_replayable=false`).

---

## How the on-chain proof is measured

`execute_plan` captures the **real** recovery-wallet balance immediately before and after every plan:

```mermaid
sequenceDiagram
    participant AP as execute_plan
    participant AW as AttackWallet
    participant RW as Recovery wallet

    AP->>RW: balance BEFORE (ETH + recognised ERC-20)
    AP->>AW: executeBatch / execute (signed)
    AW->>AW: run the exploit steps
    AP->>AW: sweep() / sweepToken()
    AW->>RW: funds transferred
    AP->>RW: balance AFTER
    Note over AP: CONFIRMED only if the delta actually rose
```

- **ETH** is compared via `recovery_delta_wei`.
- **ERC-20** is compared via the `stolen_asset` field in `plan.json` + `sweepToken()`.

This is why the string `CONFIRMED` in the pipeline's own output actually means *"money landed in the recovery wallet for THIS plan"*, not just *"the steps did not revert"*.

---

## Honest caveats

- **A `sim-review` finding without additional verification is NOT proof of exploitability.** Every `sim-review` finding *is* provably reproduced in simulation (a `.t.sol` exists) but is not proven exploitable in the sense of real profit on the real chain.
- **A negative result is bounded.** "Nothing found" means "nothing found in this budget with these oracles". `auto_pipeline.py` computes a formal **bounded** claim (`VERDICT: NO VULNERABILITY FOUND (bounded)`) only if ≥80% instruction coverage, ≥300s of actual fuzz time, and `--detectors all` all hold; otherwise it prints `VERDICT: INSUFFICIENT COVERAGE` (which means "we do not know", **not** "safe").

See **[Limitations](Limitations)** for the full list.
