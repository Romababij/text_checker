# Multilingual Content Validator

A tool for SEO specialists and content teams. It checks Excel copy and finds words that do not belong to the page language.

When product descriptions, category pages, or articles are prepared for several markets, foreign words, mixed languages, typos, and look-alike letters from another alphabet often slip in. That copy is harder to read, looks unfinished, and hurts local SEO. Upload a spreadsheet, and the app checks every row against the declared language and shows what needs to be fixed.

## What it is for

- Confirm that German, Dutch, French, and other texts are actually written in the target language
- Catch English or other insertions in localized SEO content
- Find typos and words missing from the target-language dictionary
- Detect Cyrillic, Greek, and other unexpected scripts, plus look-alike letters such as a Cyrillic “а” inside a Latin word
- Flag American spellings in British English (`tires`, `center`, and similar)

Input is an `.xlsx` file with a language column and a text column. Output is a list of problem rows, highlighted cells in Excel, and a CSV report.

## What is checked

| Layer | Check |
|-------|--------|
| **L1** | Unexpected scripts and look-alike letters, for example Cyrillic in Latin text |
| **L2** | Target-language spelling, words from another language, and optional Lingua language mismatch |
| **L3** | American forms in British English (`EN_GB`, `EN`) |

HTML, placeholders, SKUs, short codes, and a base brand list are ignored. Extend that list in `whitelists.py`.

## Requirements

- Python 3.9+

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Run

```bash
streamlit run app.py
```

Open the URL from the terminal, usually http://localhost:8501, upload the Excel file, and run validation.

## Tests

```bash
PYTHONPATH=. pytest tests/test_smoke.py -q
```

## Project layout

```
app.py              # Streamlit UI
validator.py        # L1–L3 checks
language_map.py     # language codes → locale
whitelists.py       # brands, technical terms, GB/US word lists
tests/test_smoke.py
```

## GitHub

https://github.com/Romababij/text_checker

## Accuracy limits

- **pyspellchecker** uses American English, not Hunspell `en_GB`. British forms are whitelisted; American forms are flagged in L3.
- **NL, SV, PL, EL** have no bundled pyspellchecker dictionary, so L2 relies on cross-language hits and can miss issues or raise false positives.
- **Lingua** can mis-detect short snippets, so it is an extra signal rather than the only one.
- Domain-specific terms should be added to `whitelists.py`.
