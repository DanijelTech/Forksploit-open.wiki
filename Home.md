# ForkSploit Wiki

**ForkSploit is an audit-and-offensive platform for EVM smart contracts that, under strict operator control, proves a contract is vulnerable — and proves it by action: by executing the exploit against the real chain state and moving the extracted funds to the recovery wallet.**

> **⚠️ USE AT YOUR OWN RISK — THE AUTHORS ACCEPT NO LIABILITY.**
> **ForkSploit is provided "AS IS", without warranty of any kind. It signs and
> sends REAL transactions and can move REAL funds. It can cause loss of funds,
> loss of access, legal consequences, or other harm. You use it entirely at your
> own risk and under your own full responsibility, and the authors and copyright
> holders accept NO liability whatsoever for any consequences of its use, misuse
> or inability to use it — to you or to any third party. Use it ONLY on
> contracts you own, on contracts for which you have the owner's written
> permission, or on test networks. Unauthorised use against third-party
> contracts is illegal.**

> The result is not *"we found a pattern that could be a vulnerability"* but
> **"this contract lost X ETH/ETC (or X ERC tokens) in this way — here is the path, here is the proof."**

---

## Start here

| If you want to… | Read |
|---|---|
| Understand what ForkSploit is and how it proves exploits | **[Architecture](Architecture)** |
| Install and build it | **[Installation](Installation)** |
| Run your first scan | **[Quick Start](Quick-Start)** |
| See which vulnerability classes are covered | **[Attack Surfaces](Attack-Surfaces)** |
| Understand the proof chain (finding → on-chain proof) | **[The Proof Path](The-Proof-Path)** |
| Understand the safety controls before signing anything | **[Security Model](Security-Model)** |
| Look up a CLI flag | **[CLI Reference](CLI-Reference)** |
| See which chains/assets are supported | **[Chains and RPC](Chains-and-RPC)** |
| Know exactly what it cannot do (honest) | **[Limitations](Limitations)** |
| Compare against Echidna on a real contract | **[Benchmarks](Benchmarks)** |
| Understand the licensing (multi-license per component) | **[Licensing](Licensing)** |
| Get answers to common questions | **[FAQ](FAQ)** |

---

## What ForkSploit is (and is not)

**It is:**

- **An attack-surface discovery platform** for EVM contracts — before deploy (local `.sol`/`.bin`) and after it (a live deployed contract over RPC, with or without source).
- **An exploitability prover.** For every real finding it generates a structured, reproducible plan (`*.plan.json`) and attempts to execute it. If it succeeds and the recovery-wallet balance really increases, that is a **proof** — not an estimate.
- **An executor.** It runs the plan through one reused `AttackWallet` contract (deploy + real calls, an Aave flashloan when needed for zero capital), then sweeps the extracted funds to the locked recovery wallet.
- **A post-deploy monitor.** `monitor.py` watches a live contract and, on suspicion of an outflow, attempts to rescue the remaining funds.

**It is not:**

- **Not a false-alarm generator** — every claim is tied to a measured movement of funds.
- **Not a replacement for Foundry/Echidna**, but it complements them (it is not limited to already-deployed bytecode).
- **Not an unsupervised tool** — it signs and sends nothing without the operator's explicit confirmation.

---

## Why proof is different from guessing

Classic tools stop at *"this could be vulnerable"*. ForkSploit separates three levels and never conflates them:

```mermaid
flowchart LR
    A["1. Finding<br/>(attack surface)<br/>Rust core: revm + 47 oracles"] --> B["2. Replayable proof<br/>*.plan.json<br/>reproducible tx trace"]
    B --> C["3. On-chain proof<br/>Python execution layer<br/>CONFIRMED + recovery_delta_wei"]
    A -. "sim-confirmed / sim-review<br/>(SIMULATION)" .-> A
    C -. "truth: funds really moved" .-> C

    style A fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style B fill:#2f3b63,stroke:#60a5fa,color:#fff
    style C fill:#1f4d33,stroke:#2ea043,color:#fff
```

- **Level 1 is a simulation** — that is why the label is `sim-confirmed`, never a bare `confirmed`.
- **Level 3 is truth** — the only moment ForkSploit claims a contract is vulnerable is when an asset has actually moved into the recovery wallet.

---

## Support scope at a glance

- **First-class, live-verified:** Ethereum (ETH) mainnet (id 1) + Sepolia (11155111), Ethereum Classic (ETC) mainnet (id 61) + Mordor (63) — in both **testnet and mainnet** variants.
- **Assets:** native currency (ETH/ETC) and all ERC tokens (ERC-20/721/1155/4626).
- **25 chains** in the Rust core; **47 attack surfaces** implemented as oracles.

```mermaid
flowchart TB
    FS["ForkSploit"]
    FS --> NET["Networks"]
    FS --> AST["Assets"]
    FS --> PRF["Proof"]
    NET --> ETH["Ethereum ETH<br/>mainnet + Sepolia"]
    NET --> ETC["Ethereum Classic ETC<br/>mainnet + Mordor"]
    NET --> MORE["+ 21 more chains"]
    AST --> NAT["Native ETH / ETC"]
    AST --> ERC["ERC-20 / 721 / 1155 / 4626"]
    PRF --> OR["47 attack surfaces"]
    PRF --> TIER["sim-confirmed / sim-review / chain-verified"]

    style FS fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style ETH fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style ETC fill:#1f4d33,stroke:#2ea043,color:#fff
```

---

## The lifecycle ForkSploit fits

```mermaid
flowchart LR
    D["development<br/>.sol / .bin"] --> P["BEFORE DEPLOY<br/>ForkSploit proves exploitability<br/>WITHOUT risk"]
    P --> C["DEPLOY<br/>contract goes to chain"]
    C --> M["AFTER DEPLOY<br/>monitor.py guards;<br/>on outflow it rescues remaining funds"]
    P -. "will this contract lose funds<br/>when I load them?" .-> P
```

ForkSploit answers a key business question: **is it safe to load funds into this contract** — and if not, exactly where the hole is and how to close it.

---

## Security model in one picture

```mermaid
flowchart TD
    K["--key (funding signer)"] --> A["Account.from_key"]
    A --> E{"enforce_wallet_policy"}
    E -->|mismatch| X["SystemExit — refuse"]
    E -->|match| F["signer OK"]
    R["--recovery-wallet"] --> E
    F --> G["deploy / reuse AttackWallet"]
    G --> L["safeWallet LOCKED (set once)"]
    L --> P["pre-flight: metadata gate"]
    P --> S["pre-flight: fork simulation"]
    S --> Q["execute_plan"]
    Q --> W["sweep() → safeWallet only"]

    style E fill:#5a2d2d,stroke:#ef4444,color:#fff
    style L fill:#1f4d33,stroke:#2ea043,color:#fff
```

- **Locked profit destination** (`safeWallet`) — set once; `sweep*` has no destination parameter; even a compromised owner key cannot redirect payouts.
- **Two-wallet rule** — funding and recovery roles locked per chain, checked before every signature.
- **Automatic network detection** — reads the real `eth_chainId` and refuses a mismatch (the `eth`/`etc` one-letter trap).
- **Mandatory pre-flight** — metadata + fork simulation before anything is sent.

See **[Security Model](Security-Model)** for the full detail.

---

## Honesty rules

ForkSploit follows strict working rules (R1–R3), visible in every document:

- **R1 — proof before claim.** No "done" without a reproducible proof (a test, a measurement, a command output).
- **R2 — no invented results.** Anything not measured is labelled **unmeasured**.
- **R3 — do not hide limitations.** Every gap is written down, not omitted.

> **A negative result is bounded.** "Nothing found" means "nothing found in this budget with these oracles" — never "the contract is free of vulnerabilities".

---

## Repository and license

- **Repository:** <https://github.com/DanijelTech/Forksploit-open>
- **License:** Proprietary — All Rights Reserved. See [`LICENSE`](https://github.com/DanijelTech/Forksploit-open/blob/main/LICENSE).

---

## Wiki map

```mermaid
graph TD
    HOME[Home] --> ARCH[Architecture]
    HOME --> INST[Installation]
    HOME --> QS[Quick Start]
    HOME --> AS[Attack Surfaces]
    HOME --> PP[The Proof Path]
    HOME --> SM[Security Model]
    HOME --> CLI[CLI Reference]
    HOME --> CH[Chains and RPC]
    HOME --> LIM[Limitations]
    HOME --> BM[Benchmarks]
    HOME --> FAQ[FAQ]
    ARCH --> PP
    PP --> SM
    AS --> PP
    QS --> CLI
    QS --> CH
    INST --> QS

    style HOME fill:#3b2f63,stroke:#8b5cf6,color:#fff
```
