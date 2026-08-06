# Decisions

Every architectural choice is recorded as an ADR in
[`docs/decisions/`](https://github.com/AlphaNerdFx/SportWire/tree/main/docs/decisions), with
the evidence behind it and the condition that would reverse it.

This page is an index. **The ADRs themselves are authoritative.**

---

## Recorded decisions

| ADR | Decision | The evidence in one line |
|---|---|---|
| 001 | Rebuild rather than salvage the prototype | Nine concerns implemented 2–3 times over; the delivery layer had never executed |
| 002 | Telegram, not WhatsApp | WhatsApp Business API bills every message with no free tier; unofficial bridges risk a permanent ban |
| [003](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/ADR-003-nba-data-source.md) | balldontlie for game data | `cdn.nba.com` returned **HTTP 403** from two independent networks, contradicting a `[VERIFIED]` claim carried over from an earlier session |
| 004 | SQLite, not Postgres | Tens of rows per run. Also: requiring a database *server* would block anyone cloning the repo |
| 005 | No embeddings yet | Deferred until a real near-duplicate pair exists that lexical matching misses |
| 006 | Human writes interfaces, agent writes bodies | Later reversed by the operator; consequences recorded in ADR-011 |
| 007 | Three-layer explanations at decision points only | Per-change essays would exhaust context faster than the coding |
| 008 | Evidence tagging is mandatory | The fabricated handoff was this project's most expensive failure |
| [009](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/ADR-009-nba-news-source.md) | ESPN's public RSS for news | A published feed is an invitation to consume; scraping the same site is not |
| [010](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/ADR-010-no-player-stats.md) | Team-level "notable games" only | No free documented source for player box scores exists |
| [011](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/ADR-011-slice-1-retrospective.md) | Retrospective on building v0.1 | What actually went wrong and why |
| [012](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/ADR-012-summarisation-off-by-default.md) | LLM summarisation ships **disabled** | Four models tested; every one fabricated facts |
| [013](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/ADR-013-openclaw-stays-external.md) | External assistants may orchestrate SportWire, never be a dependency | OpenClaw reaches WhatsApp via Baileys — the exact mechanism ADR-002 rejected |

---

## Three findings worth reading even if you skip the rest

### Verified evidence expires

`CLAUDE.md` carried a `[VERIFIED]` claim that `cdn.nba.com` "works from anywhere". Retested
live, it returned **HTTP 403** from Akamai — from a sandbox *and* from a residential
connection. The tag had been carried forward from earlier research and restated as fact.

The whole NBA data source had to be replaced. A `[VERIFIED]` tag from a previous session is
now treated as `[Likely]`, not `[Certain]`.

### Fluency is uncorrelated with truth

Given 15 real articles, `gemma3:4b` ignored them entirely and produced fluent, wholly
fabricated NBA news — a Gabe Vincent signing, an Anthony Davis injury return, a Celtics
trade. None of it happened. `mistral:7b`, the best of four models tested, scored perfectly on
one input and then renamed Dillon Brooks to "Devin Booker" on the next.

Summarisation therefore ships off. The headline list is never wrong.

### Rules enforced by mechanism beat rules enforced by memory

The evaluation above concluded, in writing, that single-run testing cannot establish
confidence at this model size. Two commits later a model was adopted on the strength of a
single run — the exact error just documented.

What caught it was a scripted check comparing capitalised names in the output against names
present in the source. Not the rule. The mechanism.

The same principle appears throughout: the virtualenv holds only permitted packages so an
unauthorised import fails at import time, and the failure policy lives in a base-class method
adapters never write.
