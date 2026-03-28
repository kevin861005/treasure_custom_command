Deploy this project to GitHub Pages. Follow these steps exactly:

1. Read `vite.config.ts` and ensure the `base` option is set to the repo name for GitHub Pages (e.g., `base: '/treasure_custom_command/'`). The base path must match the GitHub repository name from the git remote origin URL. Only modify the `base` field, do not change anything else.

2. Run `npm run build` to create a production build in the `build/` directory.

3. Use the `gh-pages` npm package to deploy:
   - First check if `gh-pages` is installed: `npx gh-pages --version`. If not available, install it with `npm install --save-dev gh-pages`.
   - Deploy with: `npx gh-pages -d build`

4. After deployment, enable GitHub Pages in the repo if not already enabled by running:
   ```
   gh api repos/{owner}/{repo}/pages -X POST -f build_type=legacy -f source.branch=gh-pages -f source.path=/
   ```
   If it returns a 409 (already exists), that's fine — ignore it.

5. Print the deployed URL: `https://{owner}.github.io/{repo}/`

Do not modify any source code other than the `base` field in `vite.config.ts`.
