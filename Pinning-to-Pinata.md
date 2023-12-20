Use this command:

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