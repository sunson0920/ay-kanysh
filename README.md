# AY KANYSH ($AYKANYSH) – website

Static site. Flat files in this folder. Upload to GitHub / Vercel with no build step.

## Set the chain and the contract address
Open `index.html` and find `const CONFIG` in the `<script>` block.

```js
const CONFIG = {
  chain: "bsc",            // "bsc" | "solana" | "ethereum" | "base" | "tron"
  ca: "0xcomingsoon",      // paste the official contract address here
  ...
};
```

- While `ca` contains "comingsoon": shows `0xcomingsoon`, Buy/Chart/GMGN/explorer are "soon", DexScreener placeholder says chart goes live with the CA.
- With a real CA + `chain: "bsc"`: PancakeSwap, DexScreener embed, GMGN, BscScan fill in automatically.
- Change `chain` to switch presets. Add chains in `CHAINS`. Use `overrides` for a single link. `extraStats` for verified numbers only.

## Content notes
- Taigan gift: confirmed by CZ in the NYT (Oct 2026).
- Name "Ay Kanysh": community claim via @Sonny_crypto + Kyrgyz Union of Cynologists email; not confirmed by CZ on X.
- Gallery images are original cartoon illustrations.
- Not affiliated with CZ, Japarov, Binance, or @Sonny_crypto.
