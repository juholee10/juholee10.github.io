# juholee10.github.io

Source for [juholee10.github.io](https://juholee10.github.io): research papers and project code. The site is built with Jekyll and deployed by `.github/workflows/jekyll.yml` on every push to `master`.

## Editing content

- Papers: `_publications/*.md`. `category` must match a key under `publication_category` in `_config.yml`.
- Projects: `_portfolio/*.md`, ordered by `order`.
- Essays: `_writing/*.md` (see `_writing/TEMPLATE.md`). The Writing section appears only when an entry is published.
- Photo: put a square image in `images/` and set `author.avatar` in `_config.yml`.

Each entry has English fields (`title`, `venue`, `excerpt`) and optional Korean ones (`title_ko`, `venue_ko`, `excerpt_ko`). The page body goes in two blocks, `<div lang="en" markdown="1">` and `<div lang="ko" markdown="1">`. The EN / 한국어 switch shows one language at a time, remembers the choice, and can be set from a link with `?lang=ko`.

## Local preview

```
bundle install
bundle exec jekyll serve
```
