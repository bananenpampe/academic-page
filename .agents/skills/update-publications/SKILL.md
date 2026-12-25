---
name: update-publications
description: Check Google Scholar, OpenAlex, arXiv and Crossref for new or newly published papers, update the shared bibliography, and publish it to both the website and the CV repo. Use when the user runs /update-publications or asks to update, check or sync their publication list.
---

# Update publications

`_bibliography/papers.bib` in this repo is the **only** publication list. The website renders it with jekyll-scholar,
and the CV repo (`bananenpampe/cv`, private) compiles an identical copy, `papers.bib`, with biblatex. Never edit the CV
copy directly: change this file, then copy it over. The CV sorts papers itself (see `cv.tex`'s `\DeclareSourcemap`):
`journal={arXiv preprint}` puts an entry under "Preprints", and an author list starting with `Kellner,` adds the
first-author dagger.

## 1. Collect

- Google Scholar profile, read with the web-fetch agent:
  `https://scholar.google.com/citations?user=1I4MnkMAAAAJ&hl=en&sortby=pubdate&pagesize=100`.
  It can be partial ("Show more") or rate-limited; treat it as one source, not the truth.
- OpenAlex, by ORCID:
  `curl -s "https://api.openalex.org/works?filter=author.orcid:0009-0008-3849-7813&per_page=100&sort=publication_date:desc"`.
- Ignore datasets, supplementary data, Zenodo / Materials Cloud / figshare / DaRUS records, peer-review records, and
  the 2002 Z. Anorg. Allg. Chem. paper on selenium halometalates (misattributed to this ORCID).

## 2. Compare

Match against `papers.bib` by DOI, arXiv ID, then normalised title. For every entry that is still a preprint:

- arXiv API (`https://export.arxiv.org/api/query?id_list=<ids>`): `journal_ref`, `arxiv:doi`, newer versions, and
  author-list changes (compare the full list).
- Crossref (`https://api.crossref.org/works?query.title=...`, then `/works/<doi>`): a journal version with
  volume, issue and pages.

## 3. Edit `_bibliography/papers.bib`

House style (copy an existing entry):

- `@article`, key `firstauthorYEARfirstword` (e.g. `abbott2026unconstrained`); keep existing keys when updating.
- Full author list as `Family, Given Initials`, with `{\"a}`-style accents.
- Preprint: `abbr={arXiv}`, `journal={arXiv preprint}`, `year`, `arxiv={id}`.
- Published: journal `abbr` (JPCL, JCP, JCTC, Nat. Commun., MLST, ...), full `journal`, `volume`, `number`,
  `pages={a--b}`, `year`, `publisher`, `doi`. Keep `arxiv`, `code`, `website` and `selected` when a preprint gets
  published, and move the entry down among the published papers (the file is ordered preprints first, then newest first).
- Always `bibtex_show={true}`. Set `selected={true}` only when the user asks.
- Never add a `keywords` field: the CV source map writes it.

If nothing changed, say so and stop.

## 4. Check

```bash
export PATH="/opt/homebrew/opt/ruby/bin:$PATH"
bundle exec jekyll build   # then grep _site/publications/index.html for the changed titles
```

Clone the CV repo into the scratchpad (`gh repo clone bananenpampe/cv <dir>`), copy the bib over byte for byte,
and compile with `latexmk -pdf cv.tex` (TeX is in `/Library/TeX/texbin`). With `pdftotext -layout`, check that every
paper sits in the right section and that the daggers are exactly on Kellner-first papers. One biber warning,
"6 characters of junk seen at toplevel", comes from the Jekyll front matter (`---`) and is expected.

## 5. Publish (ask first)

Show the user the bib diff and what changed in the CV, and push only after they agree. Order matters, because the
website deploy downloads the CV PDF:

1. Commit `papers.bib` in the CV clone and push. Wait for its "Build CV" run (`gh run watch --repo bananenpampe/cv`)
   and check that the `latest` release's `CV.pdf` was updated.
2. Commit `_bibliography/papers.bib` here and push to `main`. Wait for "Deploy site". Check that it is green, that
   the "Fetch latest CV" step log shows no error (the step has `continue-on-error`), and that
   `https://kellner.science/assets/pdf/CV.pdf` has the same SHA-256 as the release asset.
3. Remind the user to pull from GitHub in Overleaf before editing the CV there.

## 6. Offer a news item

For a new preprint or a newly published paper, offer a one-line news item in `_news/YYYY-MM-DD-slug.md`
(`layout: post`, `inline: true`, `related_posts: false`, dated to the arXiv or publication date). Keep it short:
"I contributed to the new preprint **Title**. Read it on [arXiv](...)!"
