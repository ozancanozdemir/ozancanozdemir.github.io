# ozancanozdemir.github.io

Source of my personal academic website: <https://ozancanozdemir.github.io>

I am a PhD candidate in the Intelligent Systems group at the Bernoulli Institute, University of Groningen. The site collects my publications, talks, teaching material, projects and public writing.

## Structure

- `_pages/` – main pages (home, publications, talks, teaching, CV, ...)
- `_publications/`, `_talks/`, `_teaching/`, `_portfolio/`, `_posts/` – content collections
- `_data/navigation.yml` – top menu
- `_config.yml` – site-wide settings and sidebar profile
- `files/` – PDFs and other downloads

## Run locally

```bash
bundle install
bundle exec jekyll serve
```

The site is then served at `http://localhost:4000`.

## Credits

Built with [Jekyll](https://jekyllrb.com) on the [AcademicPages](https://github.com/academicpages/academicpages.github.io) template, a fork of [Minimal Mistakes](https://mademistakes.com/work/minimal-mistakes-jekyll-theme/) (MIT License, see `LICENSE`).
