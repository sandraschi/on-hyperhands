# on-hypermaking - notes for writing agents

Book config: `book.toml`. Toolkit: `../bookkit` (`just build`, `just lore`, `just critic`).
Series method: `D:\Dev\repos\bookkit\SERIES.md`. Hub: `mcp-central-docs/books/`.

## Write for human readers (Sandra, 2026-12-21)

Readers are not language models and do not carry an encyclopedia in their heads.

- **Not hyperdense.** One idea per paragraph, room to breathe. A paragraph that
  needs three re-reads is a defect.
- **No unexplained acronyms.** Spell out at first use in every chapter, then the
  short form: "the Specific Operations Risk Assessment (SORA)". Common ones
  (EU, USA) are fine. The glossary is a backup, not a substitute.
- **No unexplained asides.** A historical, scientific or technical reference gets
  one plain sentence saying what it was and why it matters here, or it goes.
  Test: would a curious reader without a specialist degree know it? If not,
  explain or cut. (Sandra's example: the Dzungar genocide - she knows it,
  99 percent of readers do not.)
- **Name-drops count too.** People, companies, standards, laws and software
  projects get a short identifying phrase at first mention.
- Run `just critic` on every chapter before handing it to review.
