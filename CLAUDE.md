# Updating this site

The owner wants every update published as a numbered version.

1. Pull `main` first. The owner also edits `content.json` and `design.json` through Pages CMS, so never overwrite those edits.
2. Make the change. If a field is added to or removed from the JSON files, update `.pages.yml` and the `#defaults` copy in `index.html` to match.
3. Add an entry in Bangla at the top of `CHANGELOG.md`.
4. Commit, push to `main`, and push a tag for the version (v1.1, v1.2, ...). GitHub Pages serves `main`.
5. Never commit passwords, keys or private details. The repository is public.
