# On Hyperhands - the cost collapse reaches atoms

Volume 2 of 2 in the On Hypercraft pair of the "On ..." series
(`D:\Dev\repos\bookkit\SERIES.md`, hub: `mcp-central-docs/books/`).
Volume 1, **On Hypercraft** (repo `on-metacraft`), ends with a handover
chapter; this volume opens with the matching onboarding chapter.

**Status:** scaffold 2026-12-21. Every chapter is a stub with an outline and
`[construction]` flags. No prose yet.

**Title:** renamed from On Hypermaking on 2026-12-21 (Sandra). "Hands" as in
hired hands: the book is about the labor cost of making collapsing once the
hands are machines.

## Thesis

Volume 1 showed that the moat around proprietary software was labor cost,
and that agent swarms collapsed it. This volume follows the same collapse
into the physical world: agents now design, simulate and drive machines
that build houses, crawl through rubble and fly mazes. Physics, materials
and the human signature on the permit are what still hold.

## Chapters

| # | File | Working title | Source material |
|---|---|---|---|
| 0 | 00-preface.md | Preface | - |
| I | 01-onboard.md | Onboard | On Hypercraft handover chapter |
| II | 02-the-squirter.md | The Squirter | reports: construction printing in Austria, construction robot machine law |
| III | 03-old-recipes.md | Old Recipes | reports: earth building, Roman hot mixed concrete, timber framing; robotcraft `docs/ARCHETYPES.md` |
| IV | 04-builderbot.md | Builderbot | robotcraft `docs/builderbot/PRD.md`, tools A-E |
| V | 05-locating-the-present.md | Locating the Present | living dated ledger (series convention) |
| VI | 06-thresholds.md | Thresholds | building code, machine law, airspace rules |
| VII | 07-the-zoo.md | The Zoo | robotcraft `docs/robocar/PRD.md` 2.1-2.4 |
| VIII | 08-clean-room-flight.md | Clean-Room Flight | robocar PRD 2.5 |
| IX | 09-the-dojo.md | The Dojo | robocar PRD 2.5 maze dojo; mujoco-mcp |
| X | 10-who-signs.md | Who Signs | Baumeister, permit, liability |
| - | side-glossary.md | Glossary | - |

## Build

```
just build      # reader site + EPUB (needs ../bookkit)
just serve      # http://localhost:11176/
just lore       # consistency check
just critic     # style and AI-writer tells
```

## Authorship

Multi-model drafting with Sandra Schipal as editorial authority, as in
every book of the series. AI involvement is disclosed, not hidden.
