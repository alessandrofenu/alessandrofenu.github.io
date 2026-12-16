# Homepage_Personale

Local copy of the site served by GitHub Pages from
`alessandrofenu/alessandrofenu.github.io` (branch `main`), live at https://alefenu.com.

## "Upload my folder" / "upload to my GitHub"

When the user asks to upload, publish, push or sync this folder to GitHub, do this:

1. **One-time setup, if the folder is not a git repo yet** (`git rev-parse` fails).
   Link it to the repo without touching any local file:
   ```
   git init -q
   git remote add origin git@github.com:alessandrofenu/alessandrofenu.github.io.git
   git fetch origin main
   git reset origin/main          # mixed reset: moves HEAD/index only, working tree untouched
   git branch -u origin/main
   ```
   If `git fetch` fails with "Permission denied (publickey)", the SSH key is not on GitHub yet:
   tell the user to paste the output of `cat ~/.ssh/id_ed25519.pub` at
   https://github.com/settings/ssh/new, then retry.

2. **Get GitHub's latest first.** The user also edits files directly on github.com,
   so the remote can be newer than the local copy.
   ```
   git fetch origin main
   git status --short
   git diff --stat HEAD origin/main
   ```
   If the remote has commits that are not local, run `git pull --rebase` (commit local
   changes first). For any file changed on both sides, show the user the
   differences and ask which version to keep. Never overwrite a newer GitHub edit silently.

3. **Show what will be uploaded:** list the new, changed and deleted files (`git status --short`)
   and get the user's OK. Deleted files mean deleting them from the live site, so mention
   them explicitly.

4. **Upload:**
   ```
   git add -A
   git commit -m "<short description of the changes>"
   timeout 90 git push origin main   # pushes sometimes hang on the network: on timeout, just retry
   ```
   The site rebuilds in 1–2 minutes. Give the user https://alefenu.com.

   Commits in this repo carry **no** `Co-Authored-By: Claude` trailer (or any other Claude
   attribution): the user is the sole author. Also set in `.claude/settings.local.json`.

## Never upload

- `poisson_redirect/` is the redirect page for the old university address and is not part of this site.
  Keep it listed in `.gitignore`.
- Secrets, tokens or private files of any kind.

## Notes

- `CLAUDE.md` and `BLOG_GUIDE.md` are listed under `exclude:` in `_config.yml`, so they are not served on the site.
- `CNAME` must stay (`alefenu.com`).
- How to write blog posts: `BLOG_GUIDE.md`. Read it before formatting a post.
- When uploading a post, read the diff and check it against the "Common mistakes" table
  in `BLOG_GUIDE.md` and the shortcuts in `_includes/mathjax.html`. Report problems
  (and typos) to the user and ask before fixing: never change their wording without asking.
  The user writes `**Definition (…)**` / `**Theorem (…)**` as plain bold: offer to wrap them in
  `<div class="definition|theorem" markdown="1">…</div>` (blank line after the opening tag and
  before `</div>`).
