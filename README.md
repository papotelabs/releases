# Papote's release repository

What installed Papotes update from, served by GitHub Pages at
**https://papotelabs.github.io/releases**:

| Path under `site/` | What |
|---|---|
| `metadata/` | The TUF metadata: `N.root.json`, `targets.json`, `snapshot.json`, `timestamp.json` |
| `targets/plugins/<id>/<version>/` | The signed plugin packages |
| `updater/<channel>/latest.json` | Tauri's update feed; its installer addresses are assets of [papotelabs/papote's GitHub releases](https://github.com/papotelabs/papote/releases) |
| `index.html` | A page that says so |

The installers are not here: they are assets of the GitHub release of each version.

**Never edit this repository by hand.** Two things write it:

- **Papote's release script** (`tools/release/release.mjs pages` in the papote checkout, kept out of
  its git history; see its README): each release, and each refresh of the signatures, copies the
  release PC's repository into `site/`, writes `signer/papote-commit`, commits and pushes. It
  takes in the timestamp the workflow below pushed before it signs anything, so it never rolls it
  back.
- **The Timestamp workflow** (`.github/workflows/timestamp.yml`), daily: it re-signs
  `site/metadata/timestamp.json` (valid 7 days) with the timestamp key, the repository secret
  `TUF_TIMESTAMP_KEY`, then commits and pushes. It builds its signer, `papote-publish`, from
  papotelabs/papote at the commit `signer/papote-commit` names (the last release's), and caches it.
  It refuses to sign once `snapshot.json` has expired: the release PC must then run
  `release.mjs refresh --only snapshot`.

The **Deploy** workflow publishes `site/` on Pages after each push to `main` and after each
successful Timestamp run.

A hand edit of a signed file breaks the signatures, and every installed Papote then refuses the
repository. Nothing is ever deleted: a published version is immutable, a yanked one stays.

`.gitattributes` turns off every line-end conversion: the signed files must reach Pages byte for
byte. `.nojekyll` keeps Jekyll away should Pages ever be served from the branch instead of the
Deploy workflow.
