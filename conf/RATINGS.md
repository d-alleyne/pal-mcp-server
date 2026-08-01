# How `intelligence_score` is set

`intelligence_score` is a 1–20 integer per model in `conf/*_models.json`. It is the
dominant term in `ModelCapabilities.get_effective_capability_rank()`, which is what auto
mode uses to choose a model. Nothing fetches it at runtime — it is a checked-in judgement,
so it goes stale silently. This file records where the current numbers came from.

**Last re-rated: 2026-08-01.**

## Sources

Neither source is free to query programmatically (Artificial Analysis gates its API behind
a $417/month plan), so this is a periodic manual refresh, not a live feed.

| Source | What was taken |
|---|---|
| [Artificial Analysis](https://artificialanalysis.ai/leaderboards/models) | Intelligence Index |
| [llm-stats.com](https://llm-stats.com/leaderboards/llm-leaderboard) | overall intelligence, used where AA has no row |

The two agree closely where they overlap — GPT-5.6 Sol 59 / 58.0, Kimi K3 57 / 55.7,
DeepSeek V4 Pro 44 / 44.0 — so they are treated as one scale.

Checked and rejected: the [Aider polyglot leaderboard](https://aider.chat/docs/leaderboards/)
is stale, still topped by gpt-5 and o3-pro with nothing from 2026.

## Mapping

    score = round(8 + (index - 25) / 3),  clamped 1..20

Anchored so the observed real range — 25 (Gemini 3.1 Flash-Lite) to 61 (Claude Opus 5) —
spans 8..20, leaving 1..7 for small/legacy models that carry no index.

| model | index | src | score |
|---|---|---|---|
| claude-fable-5 | 60 | AA | 20 |
| gpt-5.6-sol | 59 | AA/LS | 19 |
| kimi-k3 | 57 | AA/LS | 19 |
| gpt-5.6-terra | 55 | AA/LS | 18 |
| claude-sonnet-5 | 53 | AA | 17 |
| claude-opus-4.8 | 52.6 | LS | 17 |
| gpt-5.6-luna | 51 | AA | 17 |
| glm-5.2 | 51 | AA/LS | 17 |
| gemini-3.5-flash | 50 | AA | 16 |
| gemini-3.6-flash | 50 | AA | 16 |
| deepseek-v4-flash | 50 | AA | 16 |
| claude-opus-4.7 | 45.6 | LS | 15 |
| deepseek-v4-pro | 44 | AA/LS | 14 |
| gpt-5.4 | 43.7 | LS | 14 |
| gemini-3.1-pro-preview | 43.6 | LS | 14 |
| gpt-5.2 | 42.1 | LS | 14 |
| qwen3.6-plus | 40 | AA | 13 |
| gemini-3-pro-preview | 39.1 | LS | 13 |
| gemini-3.5-flash-lite | 36 | AA | 12 |
| gemini-2.5-pro | 26 | AA | 8 |
| gemini-3.1-flash-lite | 25 | AA | 8 |

## Models with no published index

They are **not** given invented scores. The whole un-benchmarked cohort is shifted by one
constant, which preserves its existing relative order and keeps it comparable to the
re-rated cohort. Left uncorrected it floats to the top purely because nobody measured it —
before this pass, `claude-opus-4.5` outranked `claude-opus-4.8`, and `gpt-5.4-mini` tied
`gpt-5.4`.

**Shift: −3.** Chosen as the smallest uniform shift that leaves zero version inversions
(an older release scoring above a newer one in the same family and tier). Measured: −0 → 4
inversions, −1 → 3, −2 → 1, −3 → 0. Note this is *not* the cohort's mean shift (−2.11);
the mean does not clear the `claude-opus-4.5` > `claude-opus-4.7` inversion.

## Scope

Only `gemini_models.json` and `openrouter_models.json` were touched — the other providers
(OpenAI, Azure, X.AI, DIAL) are not configured, so their ratings are inert. They still hold
pre-2026-08-01 values and should be re-rated if ever enabled.

## Refreshing

Re-read both leaderboards, update the table above, re-apply the mapping, then re-check
inversions before committing. Two things to watch for, both hit during the 2026-08-01 pass:

- Lowering a benchmarked model can collide it with an un-benchmarked variant that was never
  examined — check the whole list, not just the models you changed.
- `Claude Opus 5` currently tops Artificial Analysis at 61 and **is not in any config file**.
