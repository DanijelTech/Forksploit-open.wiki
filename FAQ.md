# FAQ

## What is ForkSploit, in one sentence?

An audit-and-offensive platform for EVM smart contracts that, under strict operator control, proves a contract is vulnerable — and proves it by action: by executing the exploit against the real chain state and moving the extracted funds to the recovery wallet.

---

## Is it just another fuzzer?

No. A fuzzer stops at *"this could be vulnerable"*. ForkSploit separates three levels and never conflates them: a **finding** (`sim-confirmed`/`sim-review`, a simulation), a **replayable proof** (`*.plan.json`), and an **on-chain proof** (`CONFIRMED` + a measured `recovery_delta_wei`). The only moment it claims a contract is vulnerable is when an asset has actually moved into the recovery wallet. See **[The Proof Path](The-Proof-Path)**.

---

## Which networks and assets does it support?

- **First-class, live-verified:** Ethereum (ETH) mainnet (id 1) + Sepolia, Ethereum Classic (ETC) mainnet (id 61) + Mordor — in both **testnet and mainnet** variants.
- **Assets:** native currency (ETH/ETC) and all ERC tokens (ERC-20/721/1155/4626).
- **25 chains** in the Rust core. See **[Chains and RPC](Chains-and-RPC)**.

---

## What does `sim-confirmed` mean? Is it "confirmed"?

**No.** `sim-confirmed` means *"the pattern is real in the simulation"* (revm, without gas metering), **not** *"money has moved"*. The `sim-` prefix is deliberate and was added after a real ETC mainnet case where the simulation said "Confirmed" but the real chain rejected the transaction (exceeded `block.gasLimit`). The only `CONFIRMED` allowed in a report is the one returned by `execute_plan()` — it requires a real change of the recovery wallet balance. See **[The Proof Path](The-Proof-Path)**.

---

## Does it sign and send real transactions?

Yes — and that is exactly why operator control is built into every layer: a locked profit destination (`safeWallet`), a two-wallet rule, automatic network-identity detection, mandatory mainnet confirmation, a per-plan gas budget, and a pre-flight gate. It signs and sends **nothing** without the operator's explicit confirmation. See **[Security Model](Security-Model)**.

---

## Can it be used to attack a contract I do not own?

No. Use it only on contracts you own or have written permission for, or on test networks. Under this project's working model the recovery wallet is always the owner's wallet — ForkSploit is built for **defensive** validation, not for attacking third-party contracts. Unauthorized use is illegal.

---

## How do I know it is not just producing false positives?

It separates the confidence tiers and it **proves** exploitability by executing the plan against real state and measuring the recovery-wallet delta. A plan that does not move value is reported as `EXECUTED, NO PROFIT` or `SKIPPED`, never as a confirmed attack. Review-tier findings are never presented as proven attacks and never get an exploit script. In the honest benchmark against the verified source, only one of nine finding types on a real contract was real — which is exactly why the `sim-` label and the on-chain proof exist. See **[Benchmarks](Benchmarks)**.

---

## What does "nothing found" mean?

"Nothing found in this budget with these oracles" — **never** "the contract is safe". `auto_pipeline.py` prints a formal **bounded** claim (`VERDICT: NO VULNERABILITY FOUND (bounded)`) only if ≥80% instruction coverage, ≥300s of actual fuzz time, and `--detectors all` all hold; otherwise it prints `VERDICT: INSUFFICIENT COVERAGE` ("we do not know"). See **[Limitations](Limitations)**.

---

## Why does it use `--detectors all` by default?

An early version defaulted to `high_confidence`, but that caused users to read "nothing found" as "no vulnerability" on a contract whose only real finding was excluded. Silently narrowing the search is a worse mistake than an occasional false positive.

---

## How does it compare to Foundry / Echidna?

They are complementary. Foundry and Echidna are excellent for fuzz-testing *your own* Solidity source with hand-written harnesses. ForkSploit is **not limited to already-deployed bytecode**: it also reviews pre-deploy contracts (`.sol`/`.bin`) and live deployed contracts, needs no property written by hand, and can execute the exploit. See **[Benchmarks](Benchmarks)**.

---

## Why ETC needs `--hardfork shanghai` on anvil

`anvil` defaults to `--hardfork latest`, which expects post-Cancun (EIP-4844 blob gas) block headers that a real pre-Cancun ETC node never returns — so every `eth_call` on such a fork fails with `Excess blob gas not set.` while `eth_chainId`/`eth_blockNumber` keep working. Always pass `--hardfork shanghai` for ETC. See **[Chains and RPC](Chains-and-RPC)**.

---

## What is the biggest known limitation?

The unit of fuzzing is **one transaction** (`EVMInput`); multi-step behaviour arises only across the corpus genealogy, so a class that requires an exact sequence (set up → fund → attack) is reached probabilistically, not by a planner. See **[Limitations](Limitations)** and `BLOCKERS.md` in the repository.

---

## Where can I read the full technical documentation?

The `docs/` directory in the repository is the complete technical documentation (architecture, wiring, data flow, Rust core, Python layer, plan schema, oracles, AttackWallet, configuration, chains, security, build, CLI, tests, troubleshooting, dependencies, developer guide, limitations). Start with `docs/00_INDEX.md`.
