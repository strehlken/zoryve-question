# The ZORYVE Question

A calibration audit of Arcutis Biotherapeutics (NASDAQ: **ARQT**) — four years of public guidance and performance, scored from outside the room.

**Live article:** https://strehlken.github.io/zoryve-question/zoryve_question.html

## What's in this repo

- [`zoryve_question.html`](zoryve_question.html) — the article (self-contained: D3.js + Google Fonts via CDN).
- [`og/zoryve_question_og.png`](og/zoryve_question_og.png) — social-share image (1200×630).
- [`data/`](data/) — the full source corpus the audit is built on. Every quarterly press release, slide deck, earnings transcript, 10-Q, 10-K, and annual report Arcutis has filed from 2021 through Q1 2026, plus clinical readout decks, 2026 press releases, and product/disease marketing pages. The structured extraction lives in [`data/extractions.csv`](data/extractions.csv).

## Reproducibility

The article's claims are auditable: every metric, guidance statement, and actual outcome cited in the piece is traceable to a row in `data/extractions.csv`, which in turn cites a specific source document in `data/` with a verbatim quote. Re-running the corpus fetch and re-extracting should produce a similar — though not bit-identical, since the underlying language model has some run-to-run variance — result.
