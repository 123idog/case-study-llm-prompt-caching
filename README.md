# Case study: cutting a live AI agent's model bill by about half with explicit prompt caching

> How I moved a production WhatsApp sales agent with a 36,000-token system prompt to explicit context caching, without changing a single answer and without risking the live bot.
> The employer, brands, people and exact money figures are left out on purpose. Token counts, percentages and ratios are real and rounded.

## TL;DR

- **Situation:** a customer-facing sales agent on WhatsApp answers a few hundred messages a day. Every message re-sent the same **~36,000-token system prompt** to the model. The customer's actual message was a few hundred tokens, so almost all of the bill paid for the same text again and again.
- **What I built:** I stored the instructions once in the provider's explicit context cache. Each message now sends only the conversation plus a reference to the cache. A small job keeps the cache alive, and a gate decides per message whether the cache can be used safely. If it can't, the message silently takes the original path.
- **Result (measured):**
  - **−57%** in the agent's model cost at list price, from a replay of 329 real calls (one full day). The saving is smaller on the real invoice, because the invoice already runs below list price.
  - **Same quality:** decisions agreed **98.65%** between the cache and full paths. Two full-path runs agreed with *each other* only **98.47%**, so the difference is inside the model's own noise. A blind judge scored 9.51 vs 9.48, with 0 vs 2 severe issues.
  - **Live, day 1, at 20% of customers:** **0 errors, 0 fallbacks, 101 of 101 calls served from the cache**, and latency about the same (median 10.9 s vs 10.1 s).
- **What made it work:** it wasn't the caching API itself, which is a few lines. It was the safety design around it: a fingerprint so a stale prompt is never used, an automatic way back to the old path, a percentage switch that needs no deploy, and a rollout where each step needs a human's OK.

## My role

I own the agent and the automation stack it runs on. I designed the cache flow, ran the cost and quality tests, built the rollout and safety switch, deployed it, and measured it live. I built it with an AI coding assistant. The judgement calls (what counts as "same quality", what to watch, when to stop) are mine. The go/no-go at each rollout step belonged to my manager.

## The problem in one picture

```
BEFORE  (every message)
  our server ──► [ 36,000-token instructions ] + [ ~300-token conversation ] ──► model     full price on all of it

AFTER   (every message)
  our server ──► [ cache reference ] + [ ~300-token conversation ] ──► model ──► joins the stored instructions
                                                                           cached tokens cost ~10% of normal input
  once, and refreshed every 30 min
  refresher  ──► [ 36,000-token instructions ] ──► provider's cache (TTL 2 h)          small hourly storage fee
```

Why the provider's *automatic* caching wasn't enough: it hit on only **21 of ~320 calls a day**. Traffic is spread across the day, so the automatic cache had usually expired before the next message arrived. Explicit caching lets you choose how long the cache lives and pay to keep it.

## The cost math (and when it is *not* worth it)

Per call, list price, relative units:

| | Input tokens at full price | Input tokens at cache price (≈10%) | Storage |
|---|---|---|---|
| Before | ~36,300 | 0 | 0 |
| After | ~300 | ~36,000 | flat fee per token-hour, all day |

- Each cached call saves about 90% of the prompt's price.
- Storage costs the same whether the agent gets 0 messages or 1,000.
- **Break-even is about 19 messages a day.** Below that, the cache costs more than it saves. This agent is far above it, but the same design would *lose* money on a low-traffic agent.
- Output tokens don't change, so the total saving (57%) is lower than the 90% on the prompt.

## Architecture

```
incoming message
      │
      ▼
 Cache: Registry ── reads one row: { enabled, pct, cache_name, prompt_hash, expires_at }
      │
      ▼
 Cache: Decide ──── five checks, in order. Any "no" → original path
      │               1. switch on?
      │               2. customer inside the rollout share?   (stable hash of the phone → same customer, same path)
      │               3. a cache exists?
      │               4. more than 2 minutes left before it expires?
      │               5. fingerprint of the live prompt == fingerprint of the cached prompt?
      ├── yes ──► model call with cache reference ──► same parser/guards as before ──► reply
      │                    │ error
      │                    ▼
      │            restore the turn ──► original model call (untouched) ──► reply
      └── no ───► original model call (untouched) ──► reply

 Refresher (every 30 min)
   read the live agent's prompt → fingerprint
   same as cached?  → extend the cache TTL to 2 h
   changed?         → create a new cache from the new prompt
   write { cache_name, prompt_hash, expires_at } back to the registry   (never touches enabled / pct)
```

Design decisions worth calling out:

- **The original path was not modified.** The cache path was added *beside* it. Rolling back means turning the switch off, with no deploy.
- **The fingerprint check is what makes it safe to edit prompts.** Other people edit this agent's instructions. If someone changes the prompt at 10:05, messages at 10:06 see a fingerprint mismatch and take the full path *with the new rule*, until the refresher builds a new cache. No one has to remember the cache exists.
- **The switch lives in data, not in the workflow.** Moving from 0% to 20% to 100% is a single row update. Changing a live workflow is slower and carries its own risk.
- **Customers stick to one path.** The share is decided by a hash of the phone number, not per message, so one conversation never mixes the two paths and per-customer outcomes can be compared.

## How quality was proven before anything went live

1. **Cost replay:** I replayed 329 real calls from one day through both paths to get the cost difference.
2. **Quality A/B:** I ran 100 real turns twice on the full path and twice on the cache path, all through the agent's real parser and output guards. The key comparison is **cache vs full against full vs full**. LLMs aren't deterministic, so the honest baseline is how much the model disagrees with itself.
3. **Blind judge:** a model scored the paired answers without knowing which path produced them. Most pairs (56) were ties.
4. **Full copy of the production agent:** I ran 10 scenarios on each path, plus repeats. CRM writes went to real records (then deleted). Messaging, group alerts and notifications were stubbed out.
5. **Every fallback triggered on purpose:** cache deleted, prompt changed, cache expired, cache error. Each one fell back to the full path and still answered correctly.

## Rollout

| Step | What | Gate |
|---|---|---|
| 0 | Deploy with the switch **off** (0%). Live end-to-end run with fake phone numbers, which always take the cache path | manager's OK |
| 1 | **20%** of customers | manager's OK |
| 2 | 50% for two days | manager's OK, after reviewing step 1 |
| 3 | 100% | manager's OK |

Stop conditions agreed in advance: a broken answer, a wrong CRM field, or slower replies → switch off at once.

## Live results so far (step 1, 20%)

| | Cache path | Full path |
|---|---|---|
| Customers | 34 | 74 |
| Model calls | 101 | 234 |
| Errors | **0** | 0 |
| Fallbacks to full | **0** | — |
| Served from cache | **101 / 101** | — |
| Median model time | 10.9 s | 10.1 s |

**Being watched, not concluded:** on day 1 a larger share of cache-path customers were handed to a human (41% vs 27%), and fewer qualified leads came from the cache path (0 vs 4). With 34 customers this is well within chance. The handoff *reasons* looked the same on both paths, and the offline A/B showed no decision drift. But that's exactly why the rollout stays at 20% for a few more days instead of jumping to 50% on a clean error count. Errors are the easy metric. Business outcomes need more data.

## Lessons

1. **Measure the baseline noise before you call anything a regression.** Cache vs full agreed 98.65%. Without the full-vs-full number (98.47%), a 1.35% difference looks like a problem.
2. **The cheap trick needs an expensive safety net.** The API change took minutes. The fingerprint, fallback, switch and refresher took most of the work, and they're what made it safe on a live revenue channel.
3. **Caching has a break-even.** A fixed storage fee means it can *raise* the cost of a quiet agent. Do the math per agent.
4. **Design for other people editing the prompt.** The fingerprint check turns "remember to rebuild the cache" from a human task into an automatic one.
5. **Zero errors is not the finish line.** Watch the business metrics (handoffs, leads) per path, and let them decide the pace of the rollout.

## Stack

Workflow engine (n8n) · HTTP calls to the model provider's context-cache API · a data table as the registry and switch · CRM and messaging platform downstream · comparison scripts in Node.js
