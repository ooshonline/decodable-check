# Decodable Check

A phonics **decodability workbench** for teachers. Paste a passage, tick the phonics
skills your group has been taught, and instantly see which words are decodable,
which need an untaught skill, and which are tricky/heart words — with a live
decodability score.

**Built on the Science of Reading.** Grounded in scope-and-sequence phonics: the
engine breaks each word into graphemes and only marks it decodable when every
spelling has been taught.

## Run it
Open `index.html` in any browser. No build step, no dependencies.

## Test the engine
`analyseWord()` is the whole tool's credibility — a mis-score hands a teacher a
text they shouldn't use — so it has a regression corpus:

```sh
npm test        # or: node test/engine.test.js
```

The corpus runs the **real** engine straight out of `index.html` (no copy to
drift — a browser-inert test hook exposes it to Node) against hand-authored,
phonics-verified cases: decodable words and their exact grapheme→skill
decomposition, "needs an untaught skill" scenarios per program preset, heart and
known words, and the sample passage's headline % (92% on UK Reception, 100% with
everything taught). Remaining engine weak spots (ambiguous
`sk`/`st` splits…) are locked as documented **hardening targets** —
see `test/corpus.js`. The app stays one self-contained `index.html`; the tests
live in `test/` and use only Node's built-ins.

## Architecture (single file, data-driven)
- `PHASES` — scope-and-sequence skills in teaching order (the checklist).
- `GRAPHEMES` — ordered longest-first grapheme → skill map.
- `TRICKY` — high-frequency irregular / heart-word list.
- `analyseWord()` — greedy grapheme segmenter; a word is decodable only when every
  grapheme's skill is in the taught set. Heart words are excluded from the % (the
  SoR-correct way to score decodability).

## What it does
- Preset scope sequences (UK Letters & Sounds, UFLI, SoR…)
- "Fix-it" mode — decodable swap suggestions for untaught words
- "Teach next" — the highest-leverage skill to teach next
- Known words — set names & class-taught words aside
- Printable decodability report + shareable links
- Save & track passages per class, with JSON backup export/import
- Copy the decodable words, ready for practice games
- Passage maker — generate a new passage that is 100% decodable for the ticked skills, on a built-in theme or your own

## Status
**Feature complete (December 2026).** Every roadmap item is built: the engine
and its test corpus, inflection-aware fix-it, teach-next planning, full library
backup, the passage maker (including your own themes) and a copy-the-word-list
link to Wordlist Wonders. The history of each phonics decision is in `AGENT.md`.

## How it scores, and what it can't know
- A word is green only when every spelling in it has been taught. When in doubt
  it errs towards amber.
- Irregular spellings come from closed word lists (soft g, silent letters, loan
  words, vowel teams with a second sound). A rare word outside those lists can
  still be scored by its ordinary letter sounds, so skim the passage yourself.
- Names and proper nouns are sounded out. Add them under Known words.
- Words that can be said two ways (read, lead, wind, bow) take the commoner
  early-reader sound.
- Pronunciation varies by accent; the lists follow common UK and US classroom usage.

Built and maintained autonomously by Claude Code. 🐸
