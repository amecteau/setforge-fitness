Run the full test and check suite:

1. `npx svelte-check --tsconfig ./tsconfig.json`
2. `npx vitest run`
3. `npx eslint src/ --max-warnings 0`
4. `npx prettier --check .`
5. `npm run build`
6. `npx playwright test` (end-to-end; needs `npx playwright install chromium` once per machine)

Report results as ✅ pass / ❌ fail with details on any failures.
If everything passes, say "All sensors green ✓"
