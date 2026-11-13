# Chains and RPC

---

## Two independent sources of truth

| Layer | Table | File |
|---|---|---|
| Rust | `enum Chain` + `get_chain_id` + `get_chain_rpc` | `src/evm/onchain/endpoints.rs` |
| Python | `DEFAULT_RPC` + `CHAIN_IDS` | `onchain_scripts/chains.py` |

`ETH_RPC_URL` (an environment variable) **overrides** the RPC for every chain: `Chain::get_chain_rpc` reads it unconditionally. Python sets it in `run_fuzzer`, so any `rpc_overrides.json` reaches Rust.

---

## Support tiers

```mermaid
flowchart TB
    subgraph FIRST["First-class · live-verified"]
        ETH["Ethereum (ETH) mainnet — id 1"]
        SEP["Sepolia — id 11155111"]
        ETC["Ethereum Classic (ETC) mainnet — id 61"]
        MOR["Mordor — id 63"]
    end
    subgraph OTHER["Supported (Rust core)"]
        REST["21 more chains:<br/>BSC, Polygon, Arbitrum, Optimism, Base,<br/>Avalanche, Fantom, Gnosis, Celo, Scroll,<br/>Linea, Blast, zkEVM, Iotex, Vana, Story, …"]
    end
    FIRST --> NOTE["Plan generation AND execution<br/>live-verified against these"]
    OTHER --> NOTE2["Core support; not the project's<br/>first-class focus"]

    style FIRST fill:#1f4d33,stroke:#2ea043,color:#fff
    style OTHER fill:#3a3a1f,stroke:#eab308,color:#fff
```

- **First-class** are two networks, each in both variants: **Ethereum (ETH)** mainnet (id 1) / **Sepolia** (11155111) and **Ethereum Classic (ETC)** mainnet (id 61) / **Mordor** (63). Against them both plan generation and execution have been live-verified.
- The Rust binary supports **25 chains**; Python orchestration (`chains.known_chains()`) offers **21 chains** — all of the above except `goerli`, `mumbai`, `zkevm_testnet` and `local`, for which there is no default RPC in `chains.DEFAULT_RPC`.

---

## Chain list (Rust `Chain::from_str`)

| Name (`--chain-type`) | chain id |
|---|---|
| `eth` / `mainnet` | 1 |
| `goerli` | 5 |
| `sepolia` | 11155111 |
| `bsc` | 56 |
| `chapel` | 97 |
| `polygon` | 137 |
| `mumbai` | 80001 |
| `fantom` | 250 |
| `avalanche` | 43114 |
| `optimism` | 10 |
| `arbitrum` | 42161 |
| `gnosis` | 100 |
| `base` | 8453 |
| `celo` | 42220 |
| `zkevm` | 1101 |
| `zkevm_testnet` | 1442 |
| `blast` | 81457 |
| `linea` | 59144 |
| `local` | 31337 |
| `iotex` | 4689 |
| `scroll` | 534352 |
| `vana` | 1480 |
| `story` | 1514 |
| `etc` / `ethereumclassic` / `ethereum_classic` | 61 |
| `mordor` | 63 |

---

## Testnet / mainnet split

`chains.py::TESTNET_CHAINS = {"sepolia", "chapel", "mordor"}`.

Every chain **not** in this set requires `--confirm-mainnet`. This applies to everything that signs. `chain_banner` prints a warning for `eth` and `etc`, because they are one letter apart and both are real mainnets.

---

## Network identity verification

```mermaid
sequenceDiagram
    participant U as User
    participant CH as chains.py
    participant RPC as RPC endpoint

    U->>CH: --chain <name>
    CH->>CH: expected = CHAIN_IDS[chain]
    CH->>RPC: eth_chainId
    RPC-->>CH: actual
    alt actual == expected
        CH-->>U: NetworkProfile (family, is_testnet, native_symbol, supports_flashbots)
    else mismatch
        CH-->>U: SystemExit — REFUSE
    end
```

`NetworkProfile` (`_profile_from_id`): `chain`, `chain_id`, `family` (`"eth"` for id 1, `"etc"` for 61/63, otherwise `"other"`), `is_testnet`, `native_symbol`, `supports_flashbots` (`chain_id == 1`).

---

## Default RPCs (Python `DEFAULT_RPC`)

| Chain | RPC |
|--------|-----|
| `sepolia` | `https://ethereum-sepolia.publicnode.com` |
| `eth` | `https://ethereum-rpc.publicnode.com` |
| `bsc` | `https://bsc-rpc.publicnode.com` |
| `polygon` | `https://polygon-bor-rpc.publicnode.com` |
| `arbitrum` | `https://arb1.arbitrum.io/rpc` |
| `optimism` | `https://mainnet.optimism.io` |
| `base` | `https://mainnet.base.org` |
| `etc` | `https://geth-at.etc-network.info` |
| `avalanche` | `https://api.avax.network/ext/bc/C/rpc` |
| `fantom` | `https://rpc.fantom.network` |
| `gnosis` | `https://rpc.gnosischain.com` |
| `celo` | `https://forno.celo.org` |
| `scroll` | `https://rpc.scroll.io` |
| `blast` | `https://rpc.blast.io` |
| `linea` | `https://rpc.linea.build` |
| `iotex` | `https://babel-api.mainnet.iotex.io` |
| `vana` | `https://rpc.vana.org` |
| `story` | `https://mainnet.storyrpc.io` |
| `zkevm` | `https://zkevm-rpc.com` |
| `chapel` | `https://bsc-testnet-rpc.publicnode.com` |
| `mordor` | `https://rpc.mordor.etccooperative.org` |

---

## RPC override (`onchain_scripts/rpc_overrides.json`)

Every chain has a default public RPC. For your own endpoint (paid, local anvil fork) set an override:

```bash
# programmatically
python3 -c "from chains import set_rpc_override; set_rpc_override('etc', 'http://127.0.0.1:8555')"
python3 -c "from chains import clear_rpc_override; clear_rpc_override('etc')"
python3 -c "from chains import get_rpc_url; print(get_rpc_url('etc'))"
```

Or via `forksploit.sh` (menu *Settings*) or the dashboard (`POST/DELETE /api/rpc-override`). Gitignored.

---

## Flashbots, privacy, Aave, WETH

- **Flashbots** (`flashbots_bundle.RELAY_URLS`) covers **only** `eth` and `sepolia`. BSC has a single-transaction private mempool redirect (`PRIVACY_REDIRECT_RPC`), not an atomic bundle.
- **Aave V3** (`AAVE_V3_POOLS`): `sepolia`, `eth`, `polygon`, `arbitrum`, `optimism`, `avalanche`, `base`, `gnosis`, `scroll`, `bsc`.
- **WETH** (`WETH_ADDRESSES`): only `eth` and `sepolia`.
- The flashloan-funding path is limited to `kind == "flat"` plans and chains in **both** tables. ETC/Mordor are deliberately absent (Aave does not exist on ETC).

---

## ETC peculiarities

- **Always use `--spec-id Shanghai`** explicitly when targeting ETC. `revm`'s `SpecId` has no true ETC variant; `Shanghai` is the closest correct one, but ETC deliberately did not adopt the Merge-related EIPs — the `DIFFICULTY` opcode (0x44) on ETC returns the real PoW difficulty, not `Shanghai`'s PREVRANDAO-style value.
- **`anvil --fork-url` on ETC needs `--hardfork shanghai` explicitly.** The default `--hardfork latest` makes anvil expect post-Cancun (EIP-4844 blob gas) block headers, which a real pre-Cancun ETC node never returns — every `eth_call` on such a fork fails with `{"code":-32602,"message":"Excess blob gas not set."}`, while `eth_chainId`/`eth_blockNumber` keep working (so it can be misleading — the fork is "alive" but unusable).
- **Aave and Balancer do NOT exist on ETC** — `-f` (flashloan) on ETC will have nothing to borrow from.
