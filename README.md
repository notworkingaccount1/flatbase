# Flatbase — shared apartment tracker

Static Vanilla JS application. No React, build step, backend, or database service.

## Deploy to GitHub Pages

1. Create a GitHub repository (public is simplest for public read access).
2. Upload the contents of this folder to the repository root.
3. Keep `data/apartments.json` in place.
4. Open **Settings → Pages** and deploy from the `main` branch, `/ (root)`.
5. Open the published site and click **GitHub: не підключено**.

## Connect the shared database

Enter:
- **GitHub owner** — account or organization that owns the repository.
- **Repository** — repository name.
- **Branch** — normally `main`.
- **JSON path** — `data/apartments.json`.
- **Fine-grained Personal Access Token** — required for edits.

Create the token at [GitHub Fine-grained token settings](https://github.com/settings/personal-access-tokens/new) (Settings → Developer settings → Personal access tokens → Fine-grained tokens).

Recommended token settings:
- Resource owner: the repository owner.
- Repository access: **Only select repositories** → select this repository.
- Repository permissions: **Contents: Read and write**.
- No other permissions are needed by this app.
- Set an expiration and rotate the token periodically.

Each person who needs to edit the shared database must create their own token with write access to the same repository and enter it in their own browser. A public repository can be read without a token, but writing always requires authentication.

## How synchronization works

- The app reads the JSON file from GitHub on connect/startup.
- Every add/edit/delete/status change writes to local cache and queues a GitHub commit.
- Before writing, the app checks that the file SHA has not changed since it was loaded.
- If another user has committed first, the app stops instead of overwriting their work. Use **Оновити з GitHub** to reload the latest version. Reapply any unsaved change afterwards.
- The **Експорт JSON** and **Імпорт** actions remain available as manual backup/restore.

## Security notes

- The PAT is stored in this browser's `localStorage`; it is not embedded in the repository or HTML.
- Anyone with access to the browser profile/devtools can retrieve that token. Do not use this on a shared/public computer.
- A public repository exposes the apartment data to everyone. Use a private repository if the contents should not be public; users still need repository access and their own PAT.
- GitHub Pages is static hosting. There is no server-side secret storage or per-user authorization layer.
- Do not paste a PAT into source code, commit it, or share it in chat.

## Files

- `index.html` — app UI and GitHub API integration.
- `data/apartments.json` — shared source of truth; initialized from the supplied 2026-12-10 backup.
- `robots.txt` — asks crawlers not to index the site.
- `.nojekyll` — disables Jekyll processing.
