# Licensing

ForkSploit is **multi-licensed per component**. Different parts of the repository are released under different licenses.

> **⚠️ USE AT YOUR OWN RISK — THE AUTHORS ACCEPT NO LIABILITY.**
> **ForkSploit is provided "AS IS", without warranty of any kind. It is an offensive-security tool that signs and sends REAL transactions and can move REAL funds. It can cause loss of funds, loss of access, legal consequences, or other harm. You use it entirely at your own risk and under your own full responsibility, and the authors and copyright holders accept NO liability whatsoever for any consequences of its use, misuse or inability to use it — to you or to any third party. Use it ONLY on contracts you own, on contracts for which you have the owner's written permission, or on test networks. Unauthorised use against third-party contracts is illegal.** See [`DISCLAIMER.md`](https://github.com/DanijelTech/Forksploit-open/blob/main/DISCLAIMER.md).

---

## Component → license

```mermaid
flowchart LR
    subgraph CORE["AGPL-3.0-or-later"]
        R["src/ , benches/<br/>(Rust core)"]
    end
    subgraph PERM["Apache-2.0"]
        P["onchain_scripts/**/*.py<br/>(Python layer)"]
    end
    subgraph PROP["Proprietary (All Rights Reserved)"]
        S["onchain_scripts/contracts/**/*.sol<br/>onchain_scripts/llm_poc/contracts/**/*.sol"]
    end
    subgraph MIT["MIT"]
        D["dashboard_static/** , server/**"]
    end
    subgraph CC["CC-BY-4.0"]
        DOC["docs/** , skills/** , *.md"]
    end
    subgraph VEND["MIT OR Apache-2.0 (upstream)"]
        V["vendor/**"]
    end

    style CORE fill:#3b2f63,stroke:#8b5cf6,color:#fff
    style PERM fill:#1f4d33,stroke:#2ea043,color:#fff
    style PROP fill:#5a2d2d,stroke:#ef4444,color:#fff
    style MIT fill:#2f3b63,stroke:#60a5fa,color:#fff
    style CC fill:#3a3a1f,stroke:#eab308,color:#fff
```

| Component / path | License | SPDX identifier |
|---|---|---|
| **Rust core** — `src/`, `benches/` | **AGPL-3.0-or-later** | `AGPL-3.0-or-later` |
| **Python execution layer** — `onchain_scripts/**/*.py` | **Apache-2.0** | `Apache-2.0` |
| **On-chain primitives** — `onchain_scripts/contracts/**/*.sol`, `onchain_scripts/llm_poc/contracts/**/*.sol` | **Proprietary (All Rights Reserved)** | `UNLICENSED` |
| **Dashboard** — `onchain_scripts/dashboard_static/**`, `server/**` | **MIT** | `MIT` |
| **Documentation** — `docs/**`, `skills/**`, root prose `.md` | **CC-BY-4.0** | `CC-BY-4.0` |
| **Build/test scripts** — `forksploit.sh`, `server_run.sh`, `run_benchmark.sh` | **Apache-2.0** | `Apache-2.0` |
| **On-chain proof script** — `onchain_scripts/contracts/proof_w1_w2_w3.sh` | **Proprietary** | `UNLICENSED` |
| **Third-party** — `vendor/**` | upstream | **MIT OR Apache-2.0** |

The `SPDX-License-Identifier` header at the top of each file is the per-file source of truth. The machine-readable map is `REUSE.toml`; the full texts are in `LICENSES/`.

---

## Why this split

ForkSploit is **process-separated**: the Rust core and the Python layer do **not** link into one binary — they communicate over `subprocess` and files (`*.plan.json`, `*.t.sol`, …). Legally each layer is a **separate work**, so each can carry its own license without "infecting" the other.

- **Rust core → AGPL-3.0-or-later.** The engine that discovers and synthesizes exploits. AGPL-3.0 is a strong copyleft: anyone who distributes a modified version, **or runs a modified version as a network service (SaaS)**, must release their modified source under the AGPL. Protects against closed forks and closed hosted re-offerings, while remaining a genuine, OSI-approved open-source license.
- **Python layer → Apache-2.0.** A permissive license with an explicit patent grant and attribution requirement. Lets the community freely build tooling and integrations on top, with legal clarity for corporate contributors.
- **On-chain primitives → Proprietary.** `AttackWallet.sol` is the one critical on-chain component that moves real funds; it stays under the author's control.
- **Dashboard → MIT.** Frontend code with no security-critical logic; MIT maximizes contributions.
- **Documentation → CC-BY-4.0.** Docs should spread freely, with attribution.

---

## What this means in practice

- **Using the Rust core** (including offering a modified core as a service): AGPL-3.0-or-later applies — you must provide the corresponding source to your users.
- **Using the Python layer** in your own project: Apache-2.0 — keep the notices; you may use it in closed-source projects.
- **Using `AttackWallet.sol`**: **not permitted** without the author's prior written permission.
- **Reusing the dashboard or the docs**: MIT / CC-BY-4.0 — keep attribution.

For a different combination, contact the author about a commercial or alternative license.

---

## Contributing

By submitting a contribution, you agree it is licensed under the license that applies to the component you modify, and you confirm you have the right to submit it. Because the project may offer alternative/commercial licensing, the maintainer may require a **CLA** or at least a `Signed-off-by` (DCO) line. See `CONTRIBUTING.md`.

---

## Third-party notices

ForkSploit depends on third-party Rust crates and Python/npm packages with their own licenses (see `docs/DEPENDENCIES.md`). `vendor/serde_traitobject-0.2.9-patched` is a patched copy under its upstream **MIT OR Apache-2.0** license and is **not** relicensed here.
