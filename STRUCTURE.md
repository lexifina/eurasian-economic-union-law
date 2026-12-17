# Structure

Selected acts of the Eurasian Economic Union and its predecessors, in Russian: the international treaties in
`mezhdunarodnye-dogovory/`, the decisions in `resheniya/`, and a few shared folders and files. The two groups are the
ones the Union's legal portal (docs.eaeunion.org) publishes them in, "Международные договоры" and "Решения".

## Top-level folders

- `mezhdunarodnye-dogovory/`: one folder per international treaty, agreement or protocol (Договор, Соглашение,
  Протокол; 64), named by its act id: `mezhdunarodnye-dogovory/dogovor-o-evraziyskom-ekonomicheskom-soyuze/` (the
  Treaty on the Eurasian Economic Union of 29 May 2014), `mezhdunarodnye-dogovory/eaeu-act-563/`.
- `resheniya/`: one folder per decision (Решение; 263), named by its act id: `resheniya/eaeu-board-doc-9601/` (the
  Board decisions, 215) and `resheniya/eaeu-act-1014/` (the other decisions, 48).
- `data/`: tables the tools read and write: `acts.json` (every act, its dates, source and folder), `paths.json` (each
  act id's folder), `provisions.tsv`, `versions.json`, `laws.csv`, `commits.csv`.
- `tools/`: the build, append and check scripts; `tools/on.py` reads an act on a given day.
- `vulnerabilities/` and `visualisations/`: placeholders, each with a `README.md`.

Each commit's `Kind:` trailer says the same: `treaty` for the folders in `mezhdunarodnye-dogovory/`, `law` for those in
`resheniya/`.

Until 2026-12-17 every act folder was at the top of the repository (`eaeu-act-563/`, `eaeu-board-doc-9601/`). The
commit `Layout: treaties in mezhdunarodnye-dogovory/, decisions in resheniya/ (data/paths.json)` moved them, file for
file, with no change to any text, and added `data/paths.json`, which maps every act id to its folder. Commits before it
hold the old paths: `git log --follow resheniya/eaeu-act-1014/text-01-001.md` follows a file across the move, and
`tools/on.py` takes an act id or folder and reads either layout.

## Inside an act folder

- `README.md`: the act's title, versions, source page and files.
- the text: `text-01-001.md` (the treaties and the other decisions), `official-html-001.md` (the Board decisions, from
  the official HTML attachment), `tekst-dogovora.md` (the Treaty on the Eurasian Economic Union).

## Top-level files

- `README.md`: what the repository holds and where it comes from.
- `REPRODUCE.md`: how the history was built, every act and its span.
- `corpus.json` and `jurisdiction.json`: describe the corpus for tools that read several Lexifina law repositories.
- `LICENSE` and `NOTICE`: the terms.

## Reading an act

    python tools/on.py 2016-01-01 eaeu-act-563
    python tools/on.py 2016-01-01 resheniya/eaeu-act-1014 text-01-001
