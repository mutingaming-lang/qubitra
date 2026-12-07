# Qubitra

Quantum-safe encryption for apps on the Elysium network: one static site presenting three products, with a live in-browser ML-KEM demo and EVM wallet connection.

- **Q-Seal**: end-to-end encryption with ML-KEM-768 (FIPS 203) + AES-256-GCM. Live demo on the page.
- **PQ Vault**: hybrid ECDSA + ML-DSA-65 (FIPS 204) smart-contract wallet. Planned.
- **Q-Bridge**: cross-chain messages with ML-KEM session keys and SLH-DSA (FIPS 205) proofs. Planned.

## Run locally

Static files only, no build step. Serve the folder over HTTP (ES modules do not load from `file://`):

```sh
python3 -m http.server 8765
# open http://127.0.0.1:8765
```

Wallet extensions (MetaMask, OKX, Bitget, Rabby, Trust, Coinbase) are detected through EIP-6963, with legacy injected providers as a fallback. They do not inject into sandboxed iframes, so test in a normal browser tab.

## Deploy

Any static host works (GitHub Pages, Vercel, Netlify, Cloudflare Pages). For GitHub Pages: Settings → Pages → deploy from branch `main`, folder `/`.

## Network config

At the top of the module script in `index.html`:

```js
const NET={chainId:1339,name:'Elysium Mainnet',symbol:'PYR',rpc:'https://rpc.elysiumchain.tech',explorer:'https://explorer.elysiumchain.tech'};
```

Values come from the public chain registry (ethereum-lists/chains, eip155-1339). Verify them against official Elysium docs before going live.

## Files

- `index.html`: the whole site (Three.js glass scene, Motion animations, wallet picker, ML-KEM demo)
- `logo/`: Qubitra mark, icon and wordmark in SVG and PNG (dark and light)
- `wallets/`: wallet logos from [@web3icons/core](https://github.com/0xa3k5/web3icons); trademarks belong to their owners

## Libraries (loaded from jsDelivr, pinned)

three@0.170.0, motion@11.11.17, @noble/post-quantum@0.2.1

Qubitra is an independent project, not an official Elysium product.
