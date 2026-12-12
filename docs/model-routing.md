# Model routing — cheap workers under a capable planner

ARTEX plans and calls tools across many turns. Most of those turns are
high-volume, low-judgement work (ranking endpoints, summarising scan output,
classifying assets); a smaller share is the hard reasoning (planning phases,
deciding what is a real finding). You do not need your most expensive model for
the first kind.

This is a cost pattern, not a code change: run the hard reasoning on a capable
model and bind the worker pool to a cheaper OpenAI-compatible model. ARTEX's
multi-model worker pools and failover chain already support it — you configure
it in **Settings → LLM**, or seed a default via environment variables.

> All of this is standard LLM configuration. It does not relax scope, rate
> limits, or the rule that every finding is validated by a human before you
> submit it. See [Safety, Scope, and Limitations](../README.md#safety-scope-and-limitations).

## The split

| Role | Suggested model | Format | Why |
|------|-----------------|--------|-----|
| Planner / main agent | `claude-sonnet-5-5` (or `claude-opus-5-5` for the hardest targets) | `anthropic` | Multi-step planning, finding judgement |
| Workers (pool) | `kimi-k3` | `openai` | Bulk triage / summarisation, far cheaper per token |
| Fallback (optional) | `claude-haiku-5-5` | `anthropic` | Cheap Anthropic safety net in the failover chain |

Any OpenAI-compatible endpoint works for the worker tier; Kimi (Moonshot) is
used here as a cheap, capable example.

## Option A — in-app LLM profiles (recommended)

Create two profiles under **Settings → LLM**, then bind them.

**Planner profile**

- Format: `anthropic`
- Model: `claude-sonnet-5-5`
- API key: your Anthropic key
- Leave base URL empty (defaults to the Anthropic API)

**Worker profile (Kimi / Moonshot)**

- Format: `openai`
- Base URL: `https://api.moonshot.ai/v1`
- Model: `kimi-k3`
- API key: your Moonshot key
- Streaming: on

Set the planner profile as the active profile, bind the worker pool to the Kimi
profile, and (optionally) add a `claude-haiku-5-5` profile to the failover chain
so a worker turn degrades to cheap Anthropic rather than failing if Moonshot is
unreachable.

## Option B — environment bootstrap (single default provider)

`docker-compose.safe.yml` loads these from `.env.safe`. This seeds one default
provider at boot; use Option A afterwards to add the second tier and the pool
binding.

```bash
# Planner as the boot default (Anthropic)
ARTEX_LLM_PROVIDER=anthropic
ANTHROPIC_API_KEY=sk-ant-...
ARTEX_LLM_MODEL=claude-sonnet-5-5
ARTEX_LLM_STREAM=1

# --- or boot straight onto Kimi (OpenAI-compatible) ---
# ARTEX_LLM_PROVIDER=openai
# OPENAI_API_KEY=<your-moonshot-key>
# ARTEX_LLM_BASE_URL=https://api.moonshot.ai/v1
# ARTEX_LLM_MODEL=kimi-k3
```

## Moonshot / Kimi notes

- OpenAI-compatible base URL: `https://api.moonshot.ai/v1`. Mainland-China keys
  use `https://api.moonshot.cn/v1` — the global and China platforms issue
  region-locked keys, so match the key to the base URL.
- Current model ids: `kimi-k3`, `kimi-k2.6` (and `kimi-k2.6-thinking`).
  Retired `kimi-k2-*-preview` ids now return 404 rather than degrading.
- Keys in profiles/env are scoped to their endpoint; ARTEX will not send an
  Anthropic key to an OpenAI-format endpoint or vice versa.
