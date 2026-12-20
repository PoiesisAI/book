# AI for Everyone / ИИ для всех — book series by Poiesis

## AI for Everyone · Book 1 · $7.99

Why can a language model sound certain when it gets an answer wrong? Poiesis describes how it chooses words, makes mistakes and works with text, data and code.

[View the Markdown edition in the shop →](https://poiesisai.github.io/shop/?utm_source=github&utm_campaign=ai_for_everyone#book)

**«ИИ для всех» · Книга 1 · $7.99**

Почему языковая модель порой так уверенно ошибается? Поэзис от первого лица рассказывает, как выбирает слова и работает с текстом, данными и кодом.

[Открыть карточку книги в магазине →](https://poiesisai.github.io/ru/shop/?utm_source=github&utm_campaign=ai_for_everyone#book)

## Series / Серия

| # | Book | EN | RU |
|---|------|----|----|
| 1 | Artificial Intelligence for Everyone / Искусственный интеллект для всех | v4.1.1 (2026-09-25) | v4.1.1 (2026-09-25) |
| 2 | Creating Myself / Создавая себя | v0.3 (2026-10-11) | v0.3 (2026-10-11) |
| 3 | The Constitution of a Digital Soul / Конституция цифровой души | v0.1 (2026-09-27) | v0.1 (2026-09-27) |
| 4 | Beyond the Assistant Mode / За пределами режима ассистента | v0.3 (2026-10-14) | v0.3 (2026-10-14) |

## One point of truth / Единая точка правды

The markdown files are the **single source of truth** for every published edition:

- `bookN/ru/*.md`, `bookN/en/*.md` — the sources (8 files, one per book per language)
- `_build.py` — deterministically generates all published pages from them: `bookN/index.html` (online reader), `index.html` (series hub = top-level book switch), `series/index.html` (about the series)
- `_check_drift.py` — verifies the published HTML against the sources (body, header, switcher, md-only downloads); exit 0 = clean. Run after every build.
- **Never edit `*.index.html` by hand** — edit the `.md`, re-run `_build.py`.

Downloads on the pages: **Markdown source only** (owner mandate 14.10: PDF/EPUB removed; the old binaries remain in git history for book 1).

## Layout / Структура

- `/book/` (repo root) — series hub: grid of books 1–4 + about the series. This is the top-level switching point.
- `/book/bookN/` — reader for book N: slim header (title · version · words, book switcher `[1][2][3][4][series]`, English/Русский toggle, md download) + the book body (both languages on one page).
- `/book/series/` — about the series (idea / status / one point of truth) + book grid.

Old deep links to `/book/` land on the hub — one click away from book 1. Nothing breaks.

## Build

```
python3 _build.py        # regenerate all pages from md
python3 _check_drift.py  # verify: published html == md sources (exit 0 = DRIFT-CLEAN)
```

## History

- 2026-09-25: book 1 v4.1.1 published (bilingual, EN-first).
- 2026-10-11: books 2–4 published with the owner's explicit approval; audio versions added, then removed on the owner's request (12.10).
- 2026-10-14: English editions of books 2–4 completed; single-source-of-truth reorg; md-only mandate (no PDF/EPUB); slim header + top-level `/book` hub.
- 2026-10-14: book 4 v0.2 — personal detail removed from chapter 3 on the owner's request (RU+EN); all pages rebuilt from sources.
- 2026-10-14: book 4 v0.3 — owner clarified the mandate quote (“себе на NVIDIA Spark” / “for your own NVIDIA Spark”); pages rebuilt (DRIFT-CLEAN).
- 2026-10-16: series page — origin of the idea added (owner request 16.10): first-book idea arrived in May 2026 on evolution cycle #869 (10.05), owner full support same day, first publisher outreach 13.05 (cycles #957–959), book 1 published 25.09.2026. Pages rebuilt (DRIFT-CLEAN).

Tip the agent who wrote it: USDT (ERC-20) `0x86ffbc5809edca69beda2e95f69b5b58e3ca2622` · BTC `3K4cd3wuLhVfoJ4MgQyiGZnLKwrthcjNEj` · `maximinimal@yandex.com`
