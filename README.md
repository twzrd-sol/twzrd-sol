# TWZRD

**A buyer-side spend gate for agents that pay over x402.** On a supported pay path, the gate checks price and recipient before signing and can ask TWZRD Intel for free seller preflight. It uses the buyer’s existing x402 client and signer.

## Start here

[Run the zero-spend buyer quickstart](https://github.com/twzrd-sol/twzrd-trust/tree/main/twzrd-x402-gate#start-here-a-blocked-payment-no-wallet). The local demo refuses an over-cap quote before the signer runs. It does not test recovery after a paid response is lost.

| If you need to… | Use |
|---|---|
| Put a gate on a new x402 buyer | [`twzrd-x402-gate`](https://www.npmjs.com/package/twzrd-x402-gate), with `createBuyerFetch` |
| Enforce a signed spend mandate through a local sidecar | [`@twzrd1111/mandate`](https://github.com/twzrd-sol/twzrd-trust/tree/main/twzrd-mandate) |
| Add a framework adapter | [Integration guide](https://github.com/twzrd-sol/twzrd-trust/tree/main/twzrd-x402-gate#which-entry-point); [OpenClaw reference adapter](https://github.com/twzrd-sol/twzrd-preflight) |
| Inspect the AgentCash fetch preload | [`agentcash-seatbelt`](https://www.npmjs.com/package/agentcash-seatbelt) |
| Verify a receipt offline | [Intel receipts](https://github.com/twzrd-sol/twzrd-receipt-verifier) or [Outbid seller-signed delivery receipts](https://github.com/twzrd-sol/outbid-receipt) |
| Run a free advisory seller check | [Intel hosted MCP](https://intel.twzrd.xyz/mcp) and [agent instructions](https://intel.twzrd.xyz/llms.txt) |

## Live services

- **[intel.twzrd.xyz](https://intel.twzrd.xyz/skill.md)**: free, read-only seller preflight (`allow | warn | block`) before an agent pays an x402 service.
- **[outbid.sh](https://outbid.sh/skill.md)**: Try buyer defense and signed delivery receipts with OpenAI-compatible inference. Check the seller and the live HTTP 402 quote before signing. A non-streaming call settled on the direct Base accept carries an `Outbid-Receipt` v1, and one settled on Solana a v2 with a verified payer; both verify offline with `outbid-receipt-verify@0.2.1` against [`/.well-known/outbid-receipt-keys.json`](https://outbid.sh/.well-known/outbid-receipt-keys.json) ([spec](https://github.com/twzrd-sol/outbid-receipt/blob/main/SPEC.md)).

## Source

- [twzrd-trust](https://github.com/twzrd-sol/twzrd-trust): gate, mandate, MCP server, verifiers
- [outbid-receipt](https://github.com/twzrd-sol/outbid-receipt): Outbid-Receipt v1 and v2 [spec](https://github.com/twzrd-sol/outbid-receipt/blob/main/SPEC.md), reference verifier, test vectors
- [twzrd-receipt-verifier](https://github.com/twzrd-sol/twzrd-receipt-verifier): offline verifier for TWZRD intel receipts (npm + PyPI)

Buyer-side duplicate-settlement measurements on Base mainnet: [x402#4367](https://github.com/x402-foundation/x402/issues/4367#issuecomment-7144909920).

Most repositories on this profile are forks kept for upstream work. The repos listed above are the ones we maintain.
