# Stellar TimeLock smart contracts

Soroban smart contracts used by the [Stellar TimeLock](https://stellartimelock.com)
wallet for time locks, vaults and vesting on Stellar mainnet.

The code is public so anyone can read what the contracts do with locked funds,
build them, and run the tests. It is licensed under GPL-3.0 (see `LICENSE`).
The wallet app itself is not in this repo and stays closed source.

## Contracts in this repo

| Folder | What it does |
|---|---|
| [`flexible_vesting/`](flexible_vesting/) | Daily vesting with owner controls enforced on-chain: skip today (that day moves to the end), double today (at most 2 per vest-week, taken from tomorrow or from the end), and an optional wait of 1 to 23 hours before a double can be claimed. No early withdrawal, no admin, no upgrade. |
| [`htlc/`](htlc/) | Hash time-locked contract for native XLM. The recipient claims with the preimage before the deadline; the sender gets a refund after it. One instance holds many locks. No admin after `initialize`. |

## Mainnet deployments

Every Stellar TimeLock contract live on Stellar mainnet. WASM hashes were read
from each contract instance on mainnet.

| Contract | Contract id | WASM sha256 | Source |
|---|---|---|---|
| XLM Vault (`xlm_vault`) | [`CCWDMIPD4ZTTIV5LR53PD325MS6VRGF3WJEJRKNCIKK3G7H6AXJ3UE4F`](https://stellar.expert/explorer/public/contract/CCWDMIPD4ZTTIV5LR53PD325MS6VRGF3WJEJRKNCIKK3G7H6AXJ3UE4F) | `eb2e8262657c60520b23c1a02e329257a8cca512329efa30c9c72db6fd799680` | Not published yet (see below) |
| Advanced Vaults (`multi_asset_vault_v2`: cooling-off, vesting, dead man's switch) | [`CAPXQVGAD2TZNEDKZZDX3YKUBHQ2UI2XDI5AND6Z35D2YY2NZ7AJV6LM`](https://stellar.expert/explorer/public/contract/CAPXQVGAD2TZNEDKZZDX3YKUBHQ2UI2XDI5AND6Z35D2YY2NZ7AJV6LM) | `651c5f70fed3d115833e450b8fcfae65263353d203b6a04e67f5e053bfb788aa` | Not published yet (see below) |
| Multi-Asset Vault (`multi_asset_vault`, beta) | [`CBKOYL6BHVCHB4DJFVNHLGJKLCIFVRRRDVN2NRWX6TKRHQJQZQHPCACV`](https://stellar.expert/explorer/public/contract/CBKOYL6BHVCHB4DJFVNHLGJKLCIFVRRRDVN2NRWX6TKRHQJQZQHPCACV) | `c5ad8d9c07b6e153939c1f53612b10afe34b27181cc00e7b259a6a44ea4d4399` | Not published yet (see below) |
| Dual-approval / multi-sig vault (`dual_approval_vault`) | A fresh instance per vault, deployed from this WASM | `703fc35c4823b3becf7ae010e2951da1e4a259d5ec46dd2b85edc7b0151b71c5` | Not published yet (see below) |
| HTLC (`htlc`) | [`CDPWT5VY4YFBUKUTZ7LKQNQ3FVJE5VSKJJD4LFBLUY4VSYYSHKAUTRCH`](https://stellar.expert/explorer/public/contract/CDPWT5VY4YFBUKUTZ7LKQNQ3FVJE5VSKJJD4LFBLUY4VSYYSHKAUTRCH) | `0fb3760c222c362975089dc1d0fd09b47d114793f22b1aa70c02e9da7671e284` | [`htlc/`](htlc/). Deployed Aug 11, 2026. The source here is newer: the 10 XLM minimum for new locks and its Elite exemption were added in Oct 2026 and are not in the deployed instance. |
| Flexible Vesting (`flexible_vesting`) | [`CDEJCL7RKXZB7QUR7U57WSRKGBICVZWSI3LJ3EYF2AMDINRGQ7GEU63I`](https://stellar.expert/explorer/public/contract/CDEJCL7RKXZB7QUR7U57WSRKGBICVZWSI3LJ3EYF2AMDINRGQ7GEU63I) | `50097cd59e34792e11dc9cc28ecce569eb03fcbc85b023a130b080f3baf16337` | [`flexible_vesting/`](flexible_vesting/). Live on mainnet; the app screen for it is coming soon. Its entry points match this source. |

Native XLM SAC on mainnet: `CAS3J7GYLGXMF6TDJBBYYSE3HQ6BBSMLNUQ34T6TZMYMW2EVH34XOWMA`.

## Source not published yet

All Stellar TimeLock contracts are meant to be open source. The Rust source
for XLM Vault, Advanced Vaults, Multi-Asset Vault and the dual-approval vault
lived in an older repository that no longer exists, and it was not found in
any remaining copy we searched (project repos and their git history, local
checkouts and backups). It is not in this repo, and nothing here should be
read as their code. It will be added here if it is recovered. Until then, the
deployed WASM for each one can be inspected on-chain using the ids and hashes
above.

## Build and test

Needs Rust with the `wasm32v1-none` target.

```bash
rustup target add wasm32v1-none
cargo test                                         # all contracts, native host
cargo build --release --target wasm32v1-none       # WASM in target/wasm32v1-none/release/
```

`flexible_vesting` has a `fast-clock` feature (1 day = 120 s) for exercising
multi-day rules quickly. It is for testing only and is never deployed as a
production contract.

## Security

These contracts have not had a third-party audit. If you find a problem,
please open an issue or email stellartimelock@gmail.com.

## License

GPL-3.0. See [`LICENSE`](LICENSE).
