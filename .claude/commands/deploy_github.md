# Deploy to GitHub

Deploy the project to GitHub. Handles both initial setup and subsequent updates.

## Steps

1. **Check if git is initialized.** If not, run `git init` in the project root.

2. **Check if a remote named `origin` exists.**
   - If no remote exists, ask the user for their GitHub repository URL (e.g., `https://github.com/username/repo.git` or `git@github.com:username/repo.git`), then run `git remote add origin <url>`.
   - If a remote already exists, confirm it with the user and proceed.

3. **Stage all changes:** Run `git add -A`.

4. **Create a commit:**
   - Check `git status` for what's being committed.
   - Generate a concise, meaningful commit message based on the changes.
   - Ask the user to confirm or edit the commit message before committing.

5. **Push to GitHub:**
   - For the first push, use `git push -u origin main` (or `master`, matching the current branch name).
   - For subsequent pushes, use `git push`.
   - If the push is rejected (e.g., remote has changes), pull first with `git pull --rebase origin <branch>`, then push again.

6. **Confirm success** by showing the remote URL so the user can visit their repo.

## Important
- Never force push without explicit user approval.
- If there are merge conflicts during pull, stop and ask the user how to resolve them.
- Exclude sensitive files — check that `.gitignore` exists and includes common entries (node_modules, .env, build/, dist/) before the first commit.
