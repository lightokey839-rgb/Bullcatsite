# The Bull Cat — Portfolio Concept Site

A premium, cinematic single-page site built around a fictional memecoin brand ("The Bull Cat"), designed as a frontend/Web3 UI portfolio piece.

**[Live site →](#)** _(update this link once deployed)_

## What this is

A static, self-contained `index.html` (no build step, no dependencies) covering:
- Cinematic hero with parallax background and animated brand medallion
- Contract card with working copy-to-clipboard
- Live-market and chart sections with honest "unavailable" fallback states
- EVM wallet connect (`window.ethereum` / MetaMask-compatible)
- A transparency/security section
- Original lore, roadmap, and community sections

## Important note on the contract address

The contract address included in this site (`0xb1f4b1ca60010ab1ab97b60a913e0edb6531049a`) could **not** be verified against any block explorer or DEX data aggregator at the time this was built. A real, unrelated token also called "The Bull Cat" (BULLCAT) trades on **Solana** at a completely different address. See the in-page "Know What You're Buying" section for the full disclosure.

If you're building a real backend for this project, do not wire a live purchase flow to this address without independently re-verifying it first.

## Stack

Plain HTML / CSS / vanilla JS. Fonts via Google Fonts CDN (Cinzel, Manrope, JetBrains Mono). Images embedded as base64 — zero external asset requests.

## Disclaimer

Independent portfolio website concept. Not affiliated with or endorsed by any official token team. Not financial advice.
