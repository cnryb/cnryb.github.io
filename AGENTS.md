## Cursor Cloud specific instructions

This is a Jekyll static blog. No databases, APIs, or external services are required.

### Running the dev server

```
jekyll serve --host 0.0.0.0 --port 4000
```

The site is accessible at `http://localhost:4000/`. Auto-regeneration is enabled by default — editing posts or templates triggers a rebuild.

### Build (lint check equivalent)

```
jekyll build
```

Sass deprecation warnings about `/` division are expected and non-blocking.

### Key dependencies

- Ruby 3.2+
- `jekyll` gem
- `jekyll-paginate` gem

No `Gemfile` exists; gems are installed globally via `sudo gem install jekyll jekyll-paginate`.

### Creating posts

Posts go in `_posts/` with filename format `YYYY-MM-DD-title.md`. Front matter must include `layout: post`, `title`, `date`, and `categories`.
