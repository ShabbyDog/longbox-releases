# longbox-releases

Public changelog data for **Longbox Comic Reader**. The app itself lives in a private repo;
this repo exists only to expose a clean, public, machine-readable release history that the
[6-1.app](https://6-1.app) website reads live.

- **`longbox-releases.json`** — newest release first. Each entry is uniform:

  ```json
  { "version": "r9", "date": "2026-11-08",
    "highlights": [ { "title": "Short headline", "text": "One or two sentences." } ] }
  ```

  Keep the shape identical for every version. Describe user-facing changes only — no build
  artifacts, internal notes, version-code plumbing or per-release boilerplate.

The website fetches the raw file directly from GitHub, so a push here updates the site within a
few minutes with no site redeploy:

```
https://raw.githubusercontent.com/ShabbyDog/longbox-releases/main/longbox-releases.json
```

## Updating on each release

When a Longbox release `rN` is cut, prepend one entry to the `releases` array (newest first),
set `updated` to the release date, then commit and push. This is a documented step in the app
repo's release workflow.
