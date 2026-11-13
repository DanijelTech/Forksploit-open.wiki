# Installation

## Prerequisites

ForkSploit links the system **Z3**. If `z3-sys` cannot find it, it tries to build all of Z3 from source — which takes very long and often fails. So install the system Z3, `pkg-config` and the C/C++ toolchain **before** building.

| Tool | Why | Debian/Ubuntu |
|---|---|---|
| Rust (`rustup` + `cargo`) | core build (pinned via `rust-toolchain.toml`) | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh -s -- -y` |
| `libz3-dev` + `pkg-config` | Z3 is linked system-wide | `sudo apt-get install -y libz3-dev pkg-config` |
| `clang`, `cmake`, `build-essential` | build | `sudo apt-get install -y clang cmake build-essential` |
| `python3` + requirements | the execution layer | `pip install -r onchain_scripts/requirements.txt` |
| `anvil` (optional) | pre-flight fork | `curl -sL https://foundry.paradigm.xyz \| bash && foundryup` |
| `solc` 0.8.24 (optional) | compile `.sol` | see below |

```bash
# Debian / Ubuntu
sudo apt-get install -y libz3-dev pkg-config clang cmake build-essential
pkg-config --modversion z3        # must print a version (e.g. 4.13.3.0)
```

**macOS (Homebrew):**

```bash
brew install z3 pkg-config
```

**Optional, recommended** (for pre-flight fork simulation and the W1–W3 proof):

- [Foundry](https://github.com/foundry-rs/foundry) (`anvil`, `cast`) — without `anvil` the pre-flight gate silently degrades to "try it" (a missing optional tool never stops a run, it just makes it less frugal).
- `solc` (0.8.24) — needed for `.sol` targets and to redeploy `AttackWallet`; Python calls it on the fly.

### solc 0.8.24 (pinned)

The project looks for exactly `~/.svm/0.8.24/solc-0.8.24`:

```bash
pip install solc-select
solc-select install 0.8.24 && solc-select use 0.8.24
mkdir -p ~/.svm/0.8.24 && cp "$(which solc)" ~/.svm/0.8.24/solc-0.8.24
```

---

## Clone and build

```bash
git clone https://github.com/DanijelTech/ForkSploit.git
cd ForkSploit
cargo build --release          # ~5-10 min the first time
```

Rust is pinned via `rust-toolchain.toml` (nightly):

```toml
[toolchain]
channel = "nightly-2026-10-15"
```

Check the build:

```bash
./target/release/forksploit --version
./target/release/forksploit evm --help
```

The binary embeds the git HEAD (`src/build.rs`), so you can check it is fresh:

```bash
git rev-parse HEAD
./target/release/forksploit --version    # must print the same revision
```

The build must end with **0 errors and 0 project warnings** (the only output is a third-party future-incompat notice for `libafl 0.11.2` / `nom 2.2.1`, which is not this repository's code).

---

## Python dependencies

```bash
pip install -r onchain_scripts/requirements.txt
```

`onchain_scripts/requirements.txt`:

```
requests>=2.28.1
retry>=0.9.2
web3>=8.0
fastapi>=0.110
uvicorn[standard]>=0.29
```

---

## Interactive entry and doctor

```bash
./forksploit.sh --doctor --no-install     # environment check only
./forksploit.sh --dry-run --no-install    # prints the command, does not run it
./forksploit.sh                           # interactive menu + wizard
```

`check_env` checks: z3, pkg-config, clang, cmake, python3, the C/C++ toolchain, git, curl, cargo/rustup, python dependencies, anvil (optional), solc (optional), the binary. `--no-install` checks and reports, does not install. `--doctor` ends after the check with exit code 0 (even if the optional anvil/solc are missing).

---

## Docker (alternative)

The `Dockerfile` already contains all prerequisites (`libz3-dev libssl-dev pkg-config cmake`) and builds three binary variants:

```bash
docker build -t forksploit .
```

The build steps:

```mermaid
flowchart TD
    S[src/**] --> C[cargo build --release]
    CT[Cargo.toml + Cargo.lock] --> C
    RT[rust-toolchain.toml nightly-2026-10-15] --> C
    Z[libz3-dev + pkg-config] --> C
    C --> B[target/release/forksploit]
    B --> CI[ci.yml: cargo test --release --skip …]
    B --> PY[ci.yml: pytest onchain_scripts]
    B --> D[Dockerfile: 3 variants]
```

---

## CI (GitHub Actions, free)

`.github/workflows/ci.yml` runs on GitHub-hosted `ubuntu-22.04` and checks **only the green, deterministic** things — no live network and no `anvil`/`solc`/`forge`:

```bash
# 1) Rust: build + tests (network/state-dependent tests skipped)
cargo build --release --features "cmp dataflow evm print_txn_corpus full_trace force_cache real_balance" --no-default-features --locked
cargo test --release -- \
  --skip onchain_pair_discovery \
  --skip uniswap::tests::test_get_pair \
  --skip uniswap::tests::test_fetch_uniswap_path \
  --skip endpoints::tests::test_get_balance
# -> 139 passed, 0 failed

# 2) Python: doctor + pytest (232 passed without anvil/solc)
./forksploit.sh --doctor --no-install
python -m pytest onchain_scripts -q -p no:cacheprovider
```

**Deliberately NOT gates** (they would be red on the current tree): `cargo fmt --check` (the tree is not rustfmt-clean) and `cargo clippy` (existing warnings).

---

## Next step

Once the build is ready, continue to **[Quick Start](Quick-Start)**.
