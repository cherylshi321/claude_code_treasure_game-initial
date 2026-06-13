Deploy this project to GitHub Pages and return the live URL.

## Pre-flight checks

1. Check if `gh` CLI is installed: `gh --version 2>/dev/null`
   - If missing, stop and tell the user: "Install GitHub CLI first with `brew install gh`, authenticate with `! gh auth login`, then retry `/deploy-github`."
2. Verify GitHub auth: `gh auth status 2>&1`
   - If not authenticated, stop and tell the user: "Run `! gh auth login` first, then retry `/deploy-github`."
3. Get the authenticated GitHub username: `gh api user --jq '.login'`

## Set up git and GitHub remote

4. Check if git repo exists: `git rev-parse --is-inside-work-tree 2>/dev/null`
   - If not a repo: `git init && git add . && git commit -m "Initial commit"`
5. Check for an existing remote: `git remote get-url origin 2>/dev/null`
   - If no remote: create a public GitHub repo and push in one step:
     `gh repo create claude_code_treasure_game-initial --public --source=. --remote=origin --push`
   - If remote already exists: commit any uncommitted changes and push:
     `git add . && git commit -m "Update" --allow-empty && git push -u origin HEAD`

## Build for GitHub Pages

6. Extract the repo name from the remote URL:
   `git remote get-url origin | sed 's/.*\///' | sed 's/\.git$//'`
7. Build with the correct base path (required so assets load on GitHub Pages):
   `npx vite build --base=/<repo-name>/`
   The output directory is `build` (set in vite.config.ts).

## Deploy to gh-pages branch

8. Install gh-pages package if not present:
   Check `package.json` for `gh-pages`; if missing run `npm install --save-dev gh-pages`
9. Push the `build` folder to the `gh-pages` branch:
   `npx gh-pages -d build`
10. Enable GitHub Pages to serve from the `gh-pages` branch (safe to ignore "already enabled" errors):
    `gh api --method POST "repos/<username>/<repo-name>/pages" --field "source[branch]=gh-pages" --field "source[path]=/" 2>/dev/null || true`

## Present the result

11. The live URL is: `https://<username>.github.io/<repo-name>/`
    Show it clearly on its own line. Note that GitHub Pages can take up to 2 minutes to go live on the first deployment.

## Important notes

- The `--base` flag must exactly match the repo name (case-sensitive) or assets will 404.
- If the `gh-pages` branch already exists, `npx gh-pages -d build` will overwrite it — that is expected behavior.
- Do not modify `vite.config.ts`; use the `--base` CLI flag at build time instead.
- Always show the final `https://<username>.github.io/<repo-name>/` URL so the user can click it.
