# Degen Den Stats

Static Telegram Mini App / web page with live stats for a Solana token. No backend, no keys.

Open with `?mint=<mint>` (or Telegram Mini App `startapp=<mint>`).

Data comes straight from the browser:
- DexScreener public API (price, MC, liquidity, volume, txns, socials)
- GeckoTerminal public API (candles, ATH estimate, holder summary fallback)
- A public keyless Solana RPC gateway (top holder list), with the GeckoTerminal summary as fallback

Read-only market data. Not financial advice.
