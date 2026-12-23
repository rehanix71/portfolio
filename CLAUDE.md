# Portfolio: rules for Claude

One-page portfolio of Muhammad Rehan. The whole site is `index.html` (plain HTML, CSS and JS, no build step).

- Folder: `/media/r7/R/3 project/portfolio` (the path has a space, so quote it in commands)
- Repo: https://github.com/rehanix71/portfolio
- Live site: https://rehanix71.vercel.app

## Deploy

1. Open `index.html` in a browser and check the change.
2. Run `git status`, then add only the files you changed, by name. Do not use `git add .` or `git add -A`.
3. Commit, then run `git push origin main`. Vercel updates the live site.
4. Open the live site and check it.

Commit or push only when the user asks. A push to `main` goes live.

## Rules

- The only email allowed in public files is `rehanix.builds@gmail.com`. Never add any other address, from any provider.
- The email is in two places in `index.html`: the `EMAIL` constant and the `#email` span. Keep them the same.
- Do not touch `resume.pdf`. The user replaces it.
- Keep untracked images, such as `linkedin-banner.png`, out of git.
- Use only real project names, results and links. Never invent numbers.
- Keep the site in one file, with no framework or packages.

See `FLOW.md` for how the page works and `PROGRESS.md` for what is left.
Update `PROGRESS.md` when something on its list changes.
