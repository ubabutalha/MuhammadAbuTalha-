# Updating this site

The owner wants every update published as a numbered version.

1. Pull `main` first. The owner also edits `content.json` and `design.json` through Pages CMS, so never overwrite those edits.
2. Make the change. If a field is added to or removed from the JSON files, update `.pages.yml` and the `#defaults` copy in `index.html` to match.
3. Add an entry in Bangla at the top of `CHANGELOG.md`.
4. Commit with the version number first in the message ("v1.1: ...") and push to `main`. GitHub Pages serves `main`. Tags may be refused from a Claude session, so do not rely on them.
5. Never commit passwords, keys or private details. The repository is public.
