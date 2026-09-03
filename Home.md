# SportWire

A local-first NBA news and scores brief, delivered to Telegram on a schedule.

Runs on one machine, uses only free sources, and records every architectural decision with
the evidence behind it.

> **This wiki navigates. It does not duplicate.** Anything authoritative lives in the
> repository next to the code it describes, so it cannot silently drift out of date. Pages
> here explain *why* and point you at *where*.

---

## Start here

| If you want to… | Go to |
|---|---|
| Run it yourself | [Getting Started](Getting-Started) |
| Understand how it works | [Architecture](Architecture) |
| Know why something was built that way | [Decisions](Decisions) |
| Run it unattended | [`docs/SCHEDULING.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/reference/SCHEDULING.md) |
| Contribute | [`CONTRIBUTING.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/CONTRIBUTING.md) |
| See how it is tested | [Testing](Testing) |

## What it does

Every run fetches NBA games and news, discards anything already delivered, works out which
games were notable, and sends up to three Telegram messages:

1. **Scores** — every game with its final result
2. **Notable** — comeback, overtime, close finish, wire to wire, second-half takeover,
   big quarter, big win, high scoring
3. **News** — a summarised paragraph, or the headline list if the summary fails its check

Empty sections are omitted. Outside the season there are no games, so for much of the year
the brief is news only.

## Current state

| | |
|---|---|
| **Working** | Games (balldontlie), news (ESPN, CBS Sports, Yahoo Sports, r/nba), deduplication across runs, story grouping, notable-game detection, LLM summarisation behind a validator, Telegram delivery, scheduling |
| **Tested** | `[VERIFIED]` 126 passing tests, 1 declared expected failure. Every `processing/` module has behaviour tests |
| **Known broken** | The summary validator grounds *entities*, not *claims* — a sentence of real names can assert something false and pass. One reached a phone on 2026-08-13 |
| **Not built** | NFL and other leagues (post-1.0), feedback capture, individual player statistics |

## Known limitations

Real, documented, and deliberately not hidden:

- **`--date` affects games only.** RSS has no date parameter, so historical headlines cannot
  be fetched. SportWire cannot reconstruct a past day.
- **No individual player statistics.** No free, documented source exists — every option is
  paywalled, blocked from datacenter IPs, or refuses self-identifying clients.
- **Live game payloads are unobserved.** Every captured game reads `Final`, because it has
  been the NBA offseason throughout development. The in-season path has therefore never
  executed, which is the main reason this is versioned `0.x`. Resolves after 2026-09-30.
- **The summariser's pass rate is unmeasured.** A floor of 2 accepted in 19 attempts was
  counted over one soak, and that count mixes code versions. An earlier "~84%" came from a
  single sitting and is not supported.

Full detail in [`SESSION.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/sessions/SESSION.md).

## Why the documentation is like this

An earlier version of this project was built against a handoff document written by an LLM
that described folder structures, failure histories and completed milestones **that did not
exist**. It read perfectly. Weeks of work went into a system that had never once run end to
end.

Everything here therefore carries an evidence tag — `[VERIFIED]`, `[INFERRED]` or
`[UNKNOWN]` — and `[UNKNOWN]` is an acceptable answer. See
[`CLAUDE.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/CLAUDE.md) for the rule and
[`docs/AUDIT.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/history/AUDIT.md) for the
audit that established what the old code actually did.
