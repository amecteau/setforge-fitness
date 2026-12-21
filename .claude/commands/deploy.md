Verify the site is ready to deploy to GitHub Pages:

1. Run `npm run build` — confirm it exits 0 with no errors
2. Check that `build/` directory exists and contains `index.html`
3. Check that `static/.nojekyll` exists
4. Check that `static/CNAME` contains `setforge.fitness` and that `vite.config.ts` sets no `paths.base` (the site is served from the domain root)
5. Check that `.github/workflows/deploy.yml` exists and deploys `./build` with `actions/upload-pages-artifact` and `actions/deploy-pages` on push to `main`
6. Check that all download URLs in `site.config.ts` are real (not placeholder `#` links)
7. Check that `app.html` has correct `<title>`, meta description, and OG tags filled in

Report each check as ✅ ready / ❌ not ready.

If all checks pass: "Site is deploy-ready. Push to main to trigger the GitHub Actions deploy workflow."
If any check fails: list what needs to be fixed before deploying.
