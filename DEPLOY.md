# MC application site: how it goes live

| Branch | Goes to | When |
|---|---|---|
| `main` | **https://mcegypt.aiesec.org.eg** (live) | every push to `main` |
| any other branch | **https://mcegypt.aiesec.org.eg/preview/** | every push to that branch |

## Making a new version (e.g. MC 27.28)

1. Create a branch from `main` (for example `mc-27-28`) and make the changes there.
2. Push the branch. The **Deploy preview** action publishes it to `/preview/` in about a minute.
   Check it there; push again as often as needed.
3. When it is ready, open a Pull Request into `main` and merge it. The **Deploy live site** action
   publishes it to mcegypt.aiesec.org.eg.
4. To roll back: revert the commit on `main` and push. The previous version is published again.

Only one preview exists at a time: the last branch pushed is the one shown at `/preview/`.
Preview pages are marked "noindex" so search engines skip them.

Do **not** edit files on the server by hand (SFTP). The next deploy overwrites them, and anything on the
server that is not in this repo is **deleted** (the live deploy mirrors `main` exactly, except `/preview/`).

## Safety net

- Every live deploy first runs a dry run. If it would delete more than 25 files from the live site, it stops
  **before changing anything**. If a big deletion is intended, run the workflow by hand with *allow_mass_delete*.
- Actions → *Deploy live site* → **Run workflow** → tick *dry run* lists every file that would be uploaded (`<f`)
  or deleted (`*deleting`), without changing anything.

## How it works

- GitHub Actions copies the repo to the static server with rsync over SSH, uploading only files whose content changed.
- Two deploy keys, each locked on the server (via `rrsync`) to one folder:
  - live key: `/var/www/mcegypt.aiesec.org.eg` only
  - preview key: `/var/www/mcegypt.aiesec.org.eg/preview` only (it can never touch the live site)
  Neither key can log in to the server or reach any other site.
- Repo secrets: `DEPLOY_HOST`, `DEPLOY_KNOWN_HOSTS`, `DEPLOY_SSH_KEY` (live), `PREVIEW_SSH_KEY` (preview).
- Files listed in [.deployignore](.deployignore) are never uploaded.

## Older versions

The code of earlier years is kept in `archive/*` branches (never published by these workflows):
`archive/mc-21-22`, `archive/mc-23-24`, `archive/mc-24-25`, `archive/mc-25-26`. MC 22.23 was not found anywhere.


Earlier years are still online on the same server: mc2526.aiesec.org.eg (MC 25.26),
mc2223.aiesec.org.eg / mc2324.aiesec.org.eg (MC 23.24).
