# DataCleaner community website

The DataCleaner community edition website, published with GitHub Pages at
<https://datacleaner.github.io>.

Pushing to `master` publishes the site automatically. The production build runs
Jekyll 3.10 in GitHub Pages' own environment, so no deploy step is needed here.

## Local development

The site is pinned to the same gem versions GitHub Pages uses (via the
`github-pages` gem), with Ruby 3.3.

```sh
brew install ruby@3.3
export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH"

bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000>.

To build without serving:

```sh
bundle exec jekyll build
```

## Where things live

| Path | Purpose |
| --- | --- |
| `_config.yml` | Site settings, release list, documentation versions, plugins |
| `_posts/` | News posts shown on `/news` and in the RSS feed |
| `docs/` | Generated reference documentation per version |
| `meta/versions.json` | Version/update-check endpoint generated from `site.releases[0]` |
| `_includes/`, `_layouts/`, `_sass/` | Templates and styles |
| `assets/` | Images and the main stylesheet entry point |

Release versions in `_config.yml` drive the downloads table, the "latest
release" download link, and `meta/versions.json`, so keep the newest version
first in `site.releases`.
