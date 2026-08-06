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
| Run it unattended | [`docs/SCHEDULING.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/SCHEDULING.md) |
| Contribute | [`CONTRIBUTING.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/CONTRIBUTING.md) |

## What it does

Every run fetches NBA games and news, discards anything already delivered, works out which
games were notable, and sends up to three Telegram messages:

1. **Scores** — every game with its final result
2. **Notable** — comebacks, overtime, closest finish, biggest win
3. **News** — headlines with author and a short description

Empty sections are omitted. Outside the season there are no games, so for much of the year
the brief is news only.

## Current state

| | |
|---|---|
| **Working** | Games (balldontlie), news (ESPN + CBS Sports), deduplication across runs, notable-game detection, Telegram delivery, scheduling |
| **Built but disabled** | LLM summarisation — every local model tested fabricated player names ([ADR-012](Decisions)) |
| **Not built** | NFL and other leagues (post-1.0), feedback capture, individual player statistics |

## Known limitations

Real, documented, and deliberately not hidden:

- **`--date` affects games only.** RSS has no date parameter, so historical headlines cannot
  be fetched. SportWire cannot reconstruct a past day.
- **No individual player statistics.** No free, documented source exists — every option is
  paywalled, blocked from datacenter IPs, or refuses self-identifying clients.
- **Live game payloads are unobserved.** Every captured game reads `Final`, because it has
  been the NBA offseason throughout development.

Full detail in [`SESSION.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/SESSION.md).

## Why the documentation is like this

An earlier version of this project was built against a handoff document written by an LLM
that described folder structures, failure histories and completed milestones **that did not
exist**. It read perfectly. Weeks of work went into a system that had never once run end to
end.

Everything here therefore carries an evidence tag — `[VERIFIED]`, `[INFERRED]` or
`[UNKNOWN]` — and `[UNKNOWN]` is an acceptable answer. See
[`CLAUDE.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/CLAUDE.md) for the rule and
[`docs/AUDIT.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/AUDIT.md) for the
audit that established what the old code actually did.
