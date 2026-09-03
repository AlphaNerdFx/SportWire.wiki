# The documentation moved

SportWire's documentation now lives in the repository, under
[`docs/`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/README.md).

This wiki is no longer maintained. Its pages were moved on 2026-09-03 and everything they
said is now in the repository, corrected where it had gone stale.

## Where each page went

| This wiki had | It is now |
|---|---|
| Home | [`docs/README.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/README.md) |
| Getting Started | [`docs/reference/GETTING_STARTED.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/reference/GETTING_STARTED.md) |
| Architecture | [`docs/reference/WALKTHROUGH.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/reference/WALKTHROUGH.md) |
| Decisions | [`docs/decisions/README.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/decisions/README.md) |
| Testing | [`docs/reference/TESTING.md`](https://github.com/AlphaNerdFx/SportWire/blob/main/docs/reference/TESTING.md) |

## Why

A wiki is a second git repository. It can be edited in a browser, it is not reviewed with the
code, and nothing in a pull request notices when it goes out of date.

It did go out of date. When it was retired, this wiki's Testing page said the project had 126
passing tests; the real number was 560. Its Home page listed football under "not built"; football
had shipped a week earlier. Its Decisions index stopped at ADR-013 and never listed the three
after it.

Every one of those is now a file next to the code it describes, so it changes in the same commit
and `make check` fails on a broken link between them.
