## Cursor Cloud specific instructions

This is a Jekyll static blog (Ruby). No database, no backend services — only the Jekyll dev server is needed.

### Running the dev server

```
jekyll serve --host 0.0.0.0 --port 4000
```

The site is served at `http://localhost:4000/`. Jekyll auto-regenerates when files change (no restart needed).

### Key notes

- **No Gemfile/Bundler**: gems are installed globally via `gem install jekyll jekyll-paginate`.
- **Sass deprecation warnings**: the SCSS uses `/` for division which triggers Dart Sass warnings — these are cosmetic and do not break the build.
- **No automated test suite**: this is a static blog. Verify correctness by running the server and checking pages render.
- **Lint**: no linter is configured for this project.
- **Build command**: `jekyll build` generates the static site into `_site/`.
- **Posts**: add Markdown files in `_posts/` following the `YYYY-MM-DD-title.md` naming convention with proper YAML front matter.
