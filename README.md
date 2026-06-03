# OffCKB DAO Devnet TypeScript Test

This repository runs a Nervos DAO integration test against an OffCKB devnet node.

The test uses `@ckb-ccc/core` to:

- start from the default OffCKB funded account
- deposit a DAO cell
- prepare the DAO withdrawal
- wait until the claim epoch is reached
- withdraw and verify the output is no longer a DAO cell

## Requirements

- Node.js 20+
- npm
- a CKB binary available through `CKB_BINARY`

## Run Locally

```sh
npm ci
npm run build
CKB_BINARY=/path/to/ckb ./run.sh
```

Optional environment variables:

- `CKB_RPC_URL`, default `http://127.0.0.1:8114`
- `CKB_BINARY`, default `ckb`
- `OFFCKB_ACCOUNT_PRIVATE_KEY`, default OffCKB devnet account key
- `OFFCKB_LOG`, default `offckb-devnet.log`

## CI

The GitHub Actions workflow builds `ckb` from `nervosnetwork/ckb`, starts OffCKB with that binary, and runs the TypeScript DAO regression test.
