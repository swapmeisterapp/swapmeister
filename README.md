<div align="center">
  <img src="SwapMeister_logo.png" alt="SwapMeister logo" width="136" />

  <h1>SwapMeister</h1>
  <h3>Self-Learning AI Spot Scalper for Binance | Android</h3>

  <p><strong>Learns from trades. Adapts to markets. Manages risk.</strong></p>

  <a href="https://github.com/swapmeisterapp/swapmeister/releases/latest"><strong>Download the latest APK</strong></a> ·
  <a href="https://github.com/swapmeisterapp/swapmeister/releases/latest/download/SwapMeister_User_Manual.pdf">User manual (PDF)</a>
</div>

---

## Smart multi-coin spot trading

SwapMeister is a free Android trading bot for Binance Spot. It scans selected USDC pairs, evaluates momentum and liquidity, executes eligible orders and adapts its trading behavior using recorded net results.

- **Self-learning Spot AI** — rule-based feedback from previous completed trades helps select faster or stricter entries for individual coins and adjust to market conditions.
- **Smart Chase** — occasional larger entries when momentum, buy pressure, volume, order-book depth and other qualifying signals agree.
- **Adaptive exits & trailing** — evaluates the full sellable assigned inventory against its average acquisition cost and expected fees.
- **Market Shield** — responds to portfolio drawdown and broad market weakness; may pause buys or reduce exposure.
- **Profit Lock** — sets aside confirmed positive net profits in USDC, within the app's local allocation.
- **Market monitoring** — USDC and USDT market signals, BTC context, buy pressure and order-book analysis.
- **Background trading** — designed for continuous operation with an Android foreground service, subject to Android, network and exchange limits.

## Download & installation

1. Open [GitHub Releases](https://github.com/swapmeisterapp/swapmeister/releases/latest) and download the signed APK and its SHA-256 checksum file.
2. Install on a compatible Android 7.0+ ARM or ARM64 device. Android may request permission to install from this source.
3. Read the [illustrated user manual](https://github.com/swapmeisterapp/swapmeister/releases/latest/download/SwapMeister_User_Manual.pdf).
4. Create a separate Binance API key, enabling only the permissions needed for reading and Spot trading. **Do not enable withdrawals.** Follow Binance's requirements for account eligibility and IP restrictions.
5. Connect Binance, enter your own USDC allocation, review the coin slots, and save the inventory.
6. Review Android notification and battery settings. Start only after reading the live trading confirmation.

If updating an existing public installation, use the APK signed with the same release certificate to preserve app data. Do not uninstall a running bot or clear its data. Stop and reconcile orders before updating.

## Default portfolio

| Preset | Preset |
|---|---|
| SOL/USDC | NEAR/USDC |
| SUI/USDC | ADA/USDC |
| HYPE/USDC | AAVE/USDC |
| FET/USDC | RENDER/USDC |
| AVAX/USDC | ZEC/USDC |

Coin slots are preselected with zero assigned quantities on a fresh install. Starting USDC capital is entered by the user. The minimum nominal Spot order value is fixed at **5.10 USDC**, or higher where Binance requires it. Larger entries and full-inventory exits remain possible. Pairs must be available to your Binance account; fees, fills and rounding can change the final received amount.

## Free to use — support the project

SwapMeister is free to download and use. If you enjoy it, you can become a **Supporter** in the app through an optional one-time contribution starting at 4.99 USDC on Ethereum. The process uses an exact payment amount and on-chain verification.

Supporters receive recognition in the app and **free lifetime updates while the project is maintained**. Keep the private recovery code securely so you can restore Supporter status on another installation.

Never send a payment to an amount or address copied from an example. Use the invoice generated inside your app.

## Security & trading risk

- SwapMeister places **real Spot orders** with your Binance account.
- You control the capital assigned to the bot. Keep API credentials private.
- Crypto prices can fall rapidly. Trading fees, slippage, insufficient liquidity, connectivity and Android background-service limits can cause losses or interruptions.
- Market Shield is a risk-management feature, not a guaranteed stop-loss or insurance. Self-learning does not imply profitable predictions.
- SwapMeister is an independent app, not affiliated with or endorsed by Binance.

**No guaranteed profits. Trade responsibly.**

## Feedback

For a bug report, include the app version, device and Android version, and a description of the behavior. Remove API keys, account balances, private recovery codes and other personal data from logs and screenshots.

[Report an issue](https://github.com/swapmeisterapp/swapmeister/issues) · [Latest release](https://github.com/swapmeisterapp/swapmeister/releases/latest)
