# TwelveBot Issues

This is the **public bug tracker and integration support repo** for [TwelveBot](https://twelvebot.com) — the foundational AI platform by [Ice Water Labs](https://icewaterlabs.com).

This repo contains **no code**. It exists so external integrators can file bugs, ask integration questions, and discuss quorum behavior. The TwelveBot codebase itself is private.

## Quick links

- **Landing:** https://twelvebot.com
- **Public docs:** https://twelvebot.com/docs/
- **API base:** `https://api.twelvebot.ai`
- **OpenAPI spec:** https://api.twelvebot.ai/openapi.json
- **Interactive API explorer:** https://api.twelvebot.ai/docs

## What is TwelveBot?

A multi-bot AI deliberation platform. Instead of asking one LLM, you route prompts through a **quorum** of role-specialized bots — a panel of perspectives, an adversarial Contrarian, and a Conductor that synthesizes attributed reasoning.

Three tiers per quorum:

- **Solo** (~30s, ~$0.05) — single-bot, role-routed
- **Consultation** (~90s, ~$0.25) — lead + 1–2 peer reviewers
- **Deliberation** (~4 min, ~$1.50) — full panel + Contrarian + Conductor synthesis

## Quick start (curl)

Auth: every request needs `X-API-Key: tb_live_...` (or `Authorization: Bearer tb_live_...`).

### Solo
```bash
curl -X POST https://api.twelvebot.ai/quorums/$QUORUM_ID/ask \
  -H "X-API-Key: $TB_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Summarize this contact for our CRM..."}'
```

### Consultation
```bash
curl -X POST https://api.twelvebot.ai/quorums/$QUORUM_ID/consult \
  -H "X-API-Key: $TB_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Valuate this listing...", "lead_role": "property_analyst"}'
```

### Deliberation
```bash
curl -X POST https://api.twelvebot.ai/quorums/$QUORUM_ID/deliberate \
  -H "X-API-Key: $TB_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Should this MMR edition lead with..."}'
```

## Errors

| Status | Meaning |
|---|---|
| `401` | Missing or invalid API key |
| `403` | Scope insufficient (e.g., setting Contrarian system prompt — platform IP) |
| `404` | Quorum not found |
| `408` | Tier timeout exceeded |
| `422` | No eligible bot for the requested role |
| `429` | Rate limit (60 req/min per key) |
| `500` | Upstream LLM error |

## Filing issues

Three templates: **Bug**, **Integration question**, **Quorum behavior question**. Pick whichever fits — we don't gate-keep.

The TwelveBot team responds during US business hours.
