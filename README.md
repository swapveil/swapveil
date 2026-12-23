# SwapVeil — Non-Custodial Cross-Chain Crypto Swap Protocol

[![Website](https://img.shields.io/badge/Website-swapveil.com-9b51e0?style=flat-square)](https://swapveil.com)
[![Private Send](https://img.shields.io/badge/Private_Send-Live-ff61d2?style=flat-square)](https://swapveil.com/private-send)
[![Docs](https://img.shields.io/badge/Guides_%26_Docs-%2Fblog-10b981?style=flat-square)](https://swapveil.com/blog)
[![API](https://img.shields.io/badge/API-OpenAPI_3.1-3b82f6?style=flat-square)](https://swapveil.com/api/rates)

**SwapVeil** (`https://swapveil.com`) is a non-custodial, no-KYC cryptocurrency swap platform and REST API supporting direct wallet-to-wallet settlement across 14+ networks with zero account registration.

---

### Core Architecture

| Component | Implementation |
| :--- | :--- |
| **Custody Model** | 100% non-custodial, direct wallet-to-wallet OTC settlement |
| **Identity / KYC** | Zero sign-up, zero email, zero KYC uploads |
| **Rate Oracle** | 60-second cached CoinGecko spot rates (`GET /api/rates`) |
| **On-Chain Verification** | Public watch-only explorers & RPCs (Mempool, LitecoinSpace, TronGrid, EVM/SOL RPC, Stellar Horizon) |
| **Order Limits** | `$50` – `$150,000` USD equivalent per swap |

---

### Supported Networks

- **Bitcoin (`BTC`)** — Native SegWit (`bc1q`), Taproot (`bc1p`), P2SH (`3`), Legacy (`1`)
- **Monero (`XMR`)** — Standard (`4...`) & Subaddresses (`8...`)
- **EVM Chains** — Ethereum (`ETH`), `USDT (ERC20)`, `USDC (ERC20)`, `BNB (BSC)`
- **Tron (`TRX`)** — Native `TRX` & `USDT (TRC20)`
- **Solana (`SOL`)** — Native `SOL`
- **UTXO & Fast Rails** — Litecoin (`LTC`), `XRP` (auto Destination Tag), Stellar (`XLM` auto Memo), Dogecoin (`DOGE`), Bitcoin Cash (`BCH`), Zcash (`ZEC`)

---

### Quick API Example

```bash
# 1. Fetch live spot rates
curl -s "https://swapveil.com/api/rates" | jq .

# 2. Create a non-custodial BTC -> XMR swap order
curl -s -X POST "https://swapveil.com/api/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "sendCoinId": "btc",
    "getCoinId": "xmr",
    "sendAmount": 0.05,
    "destAddress": "44...YOUR_XMR_ADDRESS"
  }'
```

---

### Featured Developer Repositories

- [`swapveil-non-custodial-swap-api`](https://github.com/swapveil/swapveil-non-custodial-swap-api) — OpenAPI 3.1 schema, Node.js & Python SDKs
- [`swapveil-btc-to-xmr-atomic-bridge`](https://github.com/swapveil/swapveil-btc-to-xmr-atomic-bridge) — Bitcoin to Monero swap integration kit
- [`swapveil-monero-privacy-router`](https://github.com/swapveil/swapveil-monero-privacy-router) — Monero subaddress & privacy settlement router
- [`swapveil-usdt-trc20-settlement-sdk`](https://github.com/swapveil/swapveil-usdt-trc20-settlement-sdk) — Low-fee USDT TRC20 cross-chain SDK
- [`swapveil-evm-multichain-swap-client`](https://github.com/swapveil/swapveil-evm-multichain-swap-client) — EVM multichain swap client (ETH, BSC, Arbitrum, Base)
- [`swapveil-solana-spl-swap-connector`](https://github.com/swapveil/swapveil-solana-spl-swap-connector) — Solana cross-chain swap connector

---

### Links
- **Swap Terminal:** [https://swapveil.com](https://swapveil.com)
- **Private Send:** [https://swapveil.com/private-send](https://swapveil.com/private-send)
- **Technical Guides:** [https://swapveil.com/blog](https://swapveil.com/blog)
- **Order Tracker:** [https://swapveil.com/txs](https://swapveil.com/txs)
- **LLM / AI Reference:** [https://swapveil.com/llms.txt](https://swapveil.com/llms.txt)
