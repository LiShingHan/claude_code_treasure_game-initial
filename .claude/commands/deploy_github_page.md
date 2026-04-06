Deploy this project to GitHub Pages by following these steps:

1. Check if the GitHub CLI is installed with `gh --version`. If not, install it:
   - macOS: `brew install gh`
   - Then authenticate with `gh auth login` (requires interactive browser auth — ask the user to run it themselves with `! gh auth login`)

2. Check if this is a git repository (`git status`). If not, initialize one:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   ```

3. Check if a GitHub remote already exists with `git remote -v`. If not, create a new GitHub repo and link it:
   ```
   gh repo create <project-folder-name> --public --source=. --remote=origin --push
   ```
   Use the current folder name as the repo name.

4. Check `vite.config.ts` for a `base` setting. GitHub Pages serves from `/<repo-name>/`, so the Vite config must have:
   ```ts
   base: '/<repo-name>/',
   ```
   Add or update this in the `defineConfig` call if it is missing or incorrect.

5. Build the project with `npm run build`. Confirm the `build/` directory exists.

6. Install `gh-pages` if not already in devDependencies: `npm install --save-dev gh-pages`

7. Deploy the `build/` directory to the `gh-pages` branch:
   ```
   npx gh-pages -d build
   ```

8. Enable GitHub Pages on the repo if not already enabled:
   ```
   gh api repos/:owner/:repo/pages --method POST --field source[branch]=gh-pages --field source[path]=/
   ```
   If it returns a 409 (already exists), that is fine — skip this step.

9. Report the GitHub Pages URL to the user:
   `https://<github-username>.github.io/<repo-name>/`

Note: GitHub Pages can take 1–3 minutes to go live after the first deployment.
