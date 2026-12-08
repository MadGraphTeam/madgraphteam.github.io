# madgraphteam.github.io
MadGraph website — source for [madgraph.org](https://madgraph.org), built with [Jekyll](https://jekyllrb.com) and hosted on GitHub Pages.

## Local development

**Prerequisites:** Ruby ≥ 3.0 and Bundler (`gem install bundler`).

1. Install dependencies:
   ```bash
   bundle install
   ```

2. Start the local server with live reload:
   ```bash
   bundle exec jekyll serve --livereload
   ```

3. Open [http://localhost:4000](http://localhost:4000) in your browser. The site rebuilds automatically whenever you save a file.

To do a one-off build without serving (output goes to `_site/`):
```bash
bundle exec jekyll build
```

## Content editing

| What to change | File |
|---|---|
| Site title, URLs, external links | `_config.yml` |
| Landing page | `index.html` |
| Team members | `_data/team.yml` |
| Publications list | `_data/publications.yml` |
| Styles | `_sass/main.scss` |
| Navigation / footer | `_includes/header.html`, `_includes/footer.html` |

Team members are a flat list in `_data/team.yml`, kept in alphabetical order by surname (the page shows them in file order). Each entry has `name`, `role` and `affiliations` (primary first), plus an optional `photo`. Photos go in `assets/images/team/` (e.g. `photo: "/assets/images/team/jane-doe.jpg"`); without one, the card shows the person's initials. Links are shown as small icons under the affiliation: an optional `url` (website, house icon) and an INSPIRE icon for everyone (Academicons, SIL OFL 1.1). The INSPIRE icon uses the `inspire` field (full author-profile URL) and falls back to an INSPIRE author search for the person's name.

The Ecosystem page (`ecosystem.md`) lists codes, physics features, plugins and associated tools from `_data/ecosystem.yml`, by component or by person. Names come from records only: `refs` are arXiv numbers whose authors are read from `_data/publications.yml`, and `mg7` lists the contributors named in the section footnotes of the MadGraph7 paper. `contact` is opt-in and stays empty unless the person has agreed.

Publications in `_data/publications.yml` have three lists, `main`, `contributing` and `external`, shown in file order. `contributing` is split into sections (`section`, `id`, `papers`) that follow the MadGraph7 paper, with papers newest first. Each entry is rendered by `_includes/publication.html` and gets the anchor `#pub-<arXiv number>`, so other pages can link to it.

The logo placeholder in the header is a dashed square in `_includes/header.html` — replace the `<div class="logo-placeholder">` element with an `<img>` tag once the logo is ready.
