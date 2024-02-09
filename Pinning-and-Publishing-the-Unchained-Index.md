An attempt to capture the process for first pinning (and thereby creating the manifest.json) and then publishing the manifest.json to the chain.

### Pinning the Unchained Index to IPFS and updating the manifest

   - [ ] a
   - [ ] a
   - [ ] a

### Publishing the manifest to the smart contract
   - [ ] a
   - [ ] a
   - [ ] a

### Use this command:

```
export TB_CHUNKS_PINFIRSTBLOCK=4500000 # or whatever
echo no | chifra chunks manifest --chain sepolia --pin --remote --sleep 1 --deep
```

then this command:

```
export TB_CHUNKS_PINFIRSTBLOCK=
echo no | chifra chunks manifest --chain sepolia --pin --remote --rewrite
```

Then publish the hashes to the Unchained Index using EtherScan