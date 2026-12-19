# akshatkarani.github.io

Source for [akshatkarani.github.io](https://akshatkarani.github.io). It is a plain Jekyll site with no theme and no
JavaScript, built and deployed by GitHub Pages from the `master` branch.

## Layout

The words on the home page aren't edited here: they live in `~/personal/resume/content/` (shared.md and
website.md), and `python3 update.py` in that repo writes them into the `generated/` folders below.

```
index.html          the home page: intro, Journey, Experience, Skills, Writing
_posts/             blog posts (Markdown)
_layouts/           page templates
_includes/          shared page parts (head, header, footer, icons)
_includes/generated/  the Journey and the GSoC blurb, written by update.py; don't edit
_data/generated/    profile.json (name, title, links, roles, skills), written by update.py; don't edit
_data/authors.yml   post author details for jekyll-seo-tag
assets/             CSS (light + dark via prefers-color-scheme) and images
redirects/          old URLs (/about/, /archive/) that forward to the home page
_config.yml         site settings; the tagline and description lines are written by update.py
404.html, favicon.ico, sw.js   must stay at the top level; sw.js clears an old service worker and can go after Feb 2027
```

## Writing a post

Create `_posts/YYYY-MM-DD-slug.md`:

```markdown
---
title: "Post title"
description: "One-sentence summary, used for previews and SEO."
---

Post body…
```

Posts appear on the home page automatically. Posts tagged `GSoC` are grouped under the GSoC 2019 series.

## Running locally

With Ruby installed:

```sh
bundle install
bundle exec jekyll serve --livereload   # then open http://localhost:4000
```

Or with Docker (no Ruby needed; gems are cached in `~/.cache/jekyll-bundle` so only the first run downloads them):

```sh
mkdir -p ~/.cache/jekyll-bundle
docker run --rm -u "$(id -u):$(id -g)" -e HOME=/tmp -e BUNDLE_PATH=/bundle -e BUNDLE_APP_CONFIG=/tmp/bundle-config \
  -v ~/.cache/jekyll-bundle:/bundle -v "$PWD":/srv/jekyll -w /srv/jekyll ruby:3.3 \
  sh -c "bundle install --quiet && bundle exec jekyll build"
cd _site && python3 -m http.server 4173   # then open http://127.0.0.1:4173/
```

The page uses root-relative asset paths, so serve `_site` over HTTP rather than opening `index.html` directly.
