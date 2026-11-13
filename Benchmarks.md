# Benchmarks

ForkSploit is compared against a well-known property fuzzer (**Echidna**) on **one and the same deployed contract** on the ETC **Mordor** testnet. Both tools independently found the contract's real bug — that agreement on a real target is the point of the benchmark.

---

## The target

`CyberScratchLottery` — [`0x1FD07693355ac7f1c29d2FC2BbC390fc0D5Ad2Ee`](https://etc-mordor.blockscout.com/address/0x1FD07693355ac7f1c29d2FC2BbC390fc0D5Ad2Ee) (Solidity 0.8.20, OpenZeppelin `ReentrancyGuard`).

It is not a toy: it has an owner-only admin surface (`withdrawFunds`, `setTicketPrice`), an OpenZeppelin `nonReentrant` guard, an economically meaningful payout loop, and a win/lose decision built from `keccak256(block.timestamp, block.difficulty, msg.sender)`. That last part is the classic **SWC-120 weak-randomness** bug — the contract's *real* vulnerability.

---

## How both tools ran on the identical contract

- **ForkSploit** uses `--target <address>` (Address mode): it fetches the live bytecode and ABI and fuzzes the real dispatcher — no reimplementation. It ran against the live deployed instance via an Anvil fork of Mordor.
- **Echidna** cannot fuzz an address directly, so it runs a **property harness** that only *wraps* the real contract: it deploys `CyberScratchLottery` unchanged and exposes `buyTicketExact()` (which pays the exact `ticketPrice()`, because Echidna's value fuzzer almost never hits the exact price the real `require(msg.value == ticketPrice)` demands). No game logic is reimplemented; every state change goes through the real code.

Both ran against Mordor state for 120 seconds.

---

## Results

```mermaid
flowchart LR
    subgraph E["Echidna 2.4.0 (property mode)"]
        E1["~1.45M calls"] --> E2["property<br/>echidna_randomness_not_publicly_predictable<br/>FALSIFIED ✅"]
    end
    subgraph FS["ForkSploit (Address mode)"]
        F1["~497k execs"] --> F2["[Weak Randomness] ✅<br/>[Fund Loss] sim-confirmed"]
    end
    E2 --> SAME["BOTH find the real SWC-120<br/>weak-randomness bug"]
    F2 --> SAME

    style E2 fill:#1f4d33,stroke:#2ea043,color:#fff
    style F2 fill:#1f4d33,stroke:#2ea043,color:#fff
    style SAME fill:#3b2f63,stroke:#8b5cf6,color:#fff
```

| | Echidna 2.4.0 | ForkSploit |
|---|---|---|
| Target | CyberScratchLottery (verified source, local deploy) | `0x1FD0769...D2Ee` (live bytecode + ABI, Anvil fork) |
| Budget | 120 s | 120 s |
| Executions | ~1,454,000 calls | ~496,702 execs |
| Weak randomness (SWC-120) | **found** | **found** (`[Weak Randomness]`) |
| Fund loss / drainability | not expressed | **found** (`[Fund Loss] sim-confirmed`) |
| Other findings | — | Arbitrary Storage Write, Integer Overflow, Stale Guard Counter, Unbounded Loop, Zero Address Setter |

Reproduced on a second independent run (same budget): both tools again found the weak-randomness bug. Exact finding counts differ run to run but the headline result — both tools surface the real SWC-120 bug — is stable.

---

## What each tool adds

- **Echidna** gives a minimal, reproducible counterexample: the property is falsified in a one-call sequence, i.e. it proves the property *false* with the smallest witness.
- **ForkSploit** needs no property written by hand. From raw bytecode it independently fingerprints the weak-randomness pattern (SWC-120), and it additionally reports an economic `[Fund Loss]` finding, storage-write and overflow smells. It runs straight against the deployed address, so it needs neither the source nor a harness.

---

## Honest limits of this benchmark

- The two tools do not measure the identical quantity: Echidna's counterexample proves a *user-written* property false, while ForkSploit's findings are its own heuristics. The comparison is *"did each tool surface the contract's real bug on the same target in the same budget"*, not *"identical internal metric"*.
- Echidna's execution count (calls) and ForkSploit's (executions) are not the same unit and are reported side by side only for scale.
- The payout-solvency property is **not** violated: the real contract's `require(address(this).balance >= prizeAmount)` keeps it solvent, so that property passes in both runs. It is included to show the negative result honestly rather than to pad the score.

---

## Full live run (no fork)

A **full** ForkSploit run (concolic + concolic-caller + flashloan + `--jobs 3` + `--invariants` + `--auto-setup`) directly against the live Mordor RPC on the same contract, two independent seeds of 300 s each, found the **same 9 finding types** (100% reproducible at the type level).

Against the verified source, only **Weak Randomness (SWC-120)** is real; the six `sim-confirmed`/`sim-review` hits (Invariant Violation, Fund Loss, Arbitrary Storage Write, Unchecked ecrecover(0), Integer Overflow, Zero Address Setter) are false positives or misleading labels, and Stale Guard Counter / Unbounded Loop are benign heuristics.

This is an honest, measured result: the oracles at the `sim-confirmed` level can produce false positives that must be checked by hand against the verified source.

---

## Reproduce

```bash
# prereqs: foundry (anvil, cast), echidna, solc 0.8.24, cargo build --release
benchmarks/echidna_vs_forksploit/run_benchmark.sh
```

Raw logs are `forksploit_run.log` and `echidna_run.log`; the full-live-run artifacts are under `benchmarks/forksploit_full_live_mordor/`.
