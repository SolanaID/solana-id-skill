# Solana ID Skill

AI agent skill for looking up wallet reputation on Solana. Gives your agent access to the SOLID Score API — a wallet scoring system based on on-chain activity across DeFi, NFTs, staking, governance, and more.

## Install

```bash
npx skills add SolanaID/solana-id-skill
```

## What it does

- **Look up any wallet** — get a reputation score (0–1000), tier (1–4), and badges for any Solana address
- **Score breakdown** — 32 metrics across 6 categories (SOL balance, SPL tokens, NFTs, DeFi, governance, staking)
- **User segmentation** — classify wallets by tier and badge for eligibility checks, gating, or targeting
- **Perk Frame integration** — embed the Solana ID Display Network widget to show targeted perks to wallet-connected users

## Auth

Get a free API key from [portal.solana.id](https://portal.solana.id) (API Management tab), then set:

```bash
export SOLANA_ID_API_KEY="your-api-key-here"
```

Free tier includes 5,000 API calls.

## Quick example

```bash
curl "https://backend.app.solana.id/api/solid-score/address/{wallet}" \
  -H "x-api-key: $SOLANA_ID_API_KEY"
```

Response:

```json
{
  "solidUser": {
    "solidScore": 750,
    "badges": ["WHALE", "DEFI_MAXI"],
    "tierGroup": "tier_1",
    "dataPoints": { ... },
    "isSolanaIdUser": true
  },
  "status": "up_to_date"
}
```

## Use cases

- Airdrop eligibility based on wallet activity
- Token-gated access using score thresholds
- User segmentation by tier or badge
- Wallet analytics and reputation checks
- On-site perk targeting via the Display Network widget

## Tier thresholds

| Tier | Score | Description |
|------|-------|-------------|
| Tier 1 | 450–1000 | Power users |
| Tier 2 | 300–449 | Active users |
| Tier 3 | 200–299 | Moderate users |
| Tier 4 | 1–199 | New / low-activity |

## Compatible runtimes

- Claude Code
- Codex
- Any agent that supports the skills format

## Docs

- [Solana ID Hub](https://app.solana.id) — user-facing app
- [Solana ID Portal](https://portal.solana.id) — API key management
- [Documentation](https://solana-id.gitbook.io/solana-id-docs)

## License

MIT
