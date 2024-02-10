### Tasks

- Update the index to the latest block
- Pin the chunks to both IPFS and Pinata
- Update the `manifest.json` file
- Publish the `manifest.json` to the smart contract

### Update the index to the latest block

- Run `chifra scrape`, or
- Copy the index from another machine (using `get_index`, for example)

### Pin the chunks to both IPFS and Pinata

- Start the IPFSs daemon in one window. Work in another.
- Run `chifra chunks manifest`. This will show the `$lastIndexBlock` found in the manifest.
- Subtract a few blocks (to avoid off-by-one) `$lastIndexBlock -= 10`.
- **Note:** `$lastIndexBlock` will snap back to the start of the previous chunk.
- Run `chifra chunks index --check` until everything passes (do not proceed otherwise).
- Run `echo no | TB_CHUNKS_PINFIRSTBLOCK=$lastIndexBlock chifra chunks manifest --chain <chain> --pin --remote --sleep 1 --deep`.
  - The `echo no` disables the check that would happen otherwise.
  - `--deep` causes each chunk to be pinned. Without `--deep`, only the manifest and timestamps are pinned.
  - Without `--remote`, the chunks will only be pinned to the local IPFS daemon. `--sleep` is required to avoid rate limiting.
- The above will write the new manifest to a temporary folder. Check it against the existing manifest.
- Check the manifest. Do not proceed unless it's accurate.

### Update the `manifest.json` file

- Run `chifra chunks manifest`. This should report the old latest manifest record (`$lastIndexBlock`).
- Run `chifra chunks manifest --remote`. This should report the same `$lastIndexBlock` from the smart contract.
- Run `echo no | TB_CHUNKS_PINFIRSTBLOCK= chifra chunks manifest --chain <chain> --pin --remote --rewrite`.
- **Note:** We do not include `--deep` here, so it only takes a few seconds. That's why we can start at zero.

### Publish the `manifest.json` to the smart contract

- do this before running `--remote` -- it will overwrite otherwise.
- `chifra chunks manifest` should report new latest manifest record
- `chifra chunks manifest --remote` should report the same lastBlock
