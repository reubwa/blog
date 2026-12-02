source "https://rubygems.org"

# Full-fat Jekyll: latest 4.x, not the github-pages dependency set
# (which pins Jekyll 3.9). Gems in the :jekyll_plugins group are
# activated automatically when the site is built with `bundle exec`.
gem "jekyll", "~> 4.3"

# Theme
gem "minima", "~> 2.5"

# Windows needs tzinfo-data for local `jekyll serve`; harmless elsewhere
gem "tzinfo-data", platforms: [:mingw, :mswin, :x64_mingw, :jruby]

group :jekyll_plugins do
  # Explicitly enabled in _config.yml
  gem "jekyll-feed"
  gem "jekyll-sitemap"

  # Per-category and per-tag archive pages (/categories/<name>/ and
  # /tags/<name>/). Not on the GitHub Pages whitelist - this only
  # works thanks to the full-fat Actions build.
  gem "jekyll-archives"

  # These run by default on the built-in GitHub Pages build - included
  # so the full-fat build behaves identically ({% seo %}, front-matter-free
  # pages, headings-as-titles, relative markdown links, etc.)
  gem "jekyll-default-layout"
  gem "jekyll-github-metadata"
  gem "jekyll-optional-front-matter"
  gem "jekyll-readme-index"
  gem "jekyll-relative-links"
  gem "jekyll-seo-tag"
  gem "jekyll-titles-from-headings"
end
