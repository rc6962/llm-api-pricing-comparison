# LLM API Pricing Comparison

How LLM API pricing actually works, and how to compare providers fairly.

## What you pay for

Most APIs price per **1M tokens** separately for:

- **Input** (prompt tokens)
- **Output** (completion tokens)
- **Cached input** — repeated prompt prefixes are often billed at 10-25% of the normal rate

## Typical ranges (per 1M tokens)

| Class | Input | Output |
|---|---|---|
| Frontier (Claude Opus, GPT-6, Gemini 4) | $0.3-1.0 | $0.3-1.0 |
| Mid (GLM-5.3, DeepSeek V4.1 Flash) | $0.02-0.2 | $0.02-0.2 |
| Uncensored / abliterated tier | $0.02-0.5 | $0.02-0.5 |

(Always check live numbers — prices change.)

## Ways to cut the bill

1. **One gateway key** — a reseller/gateway like [LittleUsedBox](https://littleusedbox.com) typically sells at 60-90% below vendor list because of quota arbitrage and cache-rate passes. One prepaid balance, all models.
2. **Prompt caching** — keep the static prefix identical and send long conversations after it.
3. **Smaller model for cheap tasks** — route simple calls to a flash-tier model.
4. **Top-up bonuses** — prepaid crypto top-ups often carry 1-16% bonus tiers.

## Comparison checklist

- per-1M input / output / cached rate
- context window
- is the model censored or abliterated
- does it accept OpenAI AND Anthropic formats
- how you pay (crypto, card) and whether KYC is required

Live pricing: https://littleusedbox.com/pricing


---

*Last reviewed: 2026 — see [littleusedbox.com](https://littleusedbox.com) for live pricing.*
