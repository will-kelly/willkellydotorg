# willkellydotorg

Jekyll site, built and deployed to GitHub Pages by `.github/workflows/jekyll-gh-pages.yml` on every push to `main`.

## Run it locally

You need Ruby 3.x. On a Mac, `brew install ruby` and put it on your PATH.

```sh
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve --livereload
```

Then open http://localhost:4000/willkellydotorg/. Restart the server after editing `_config.yml`; Jekyll doesn't reload that file.

## Add a post

Create `_posts/YYYY-MM-DD-title.md` with front matter:

```yaml
---
title: Sentence case title
---
```

## Where things live

- `_config.yml`: site title, URLs, theme, and plugins
- `index.md`, `about.md`, `writing.md`: pages
- `_posts/`: posts

## Custom domain

The site serves from `/willkellydotorg` as a project site. If you add a custom domain in the repo's Pages settings, set `url` to that domain and `baseurl` to `""` in `_config.yml`.
