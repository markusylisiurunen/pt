---
target: repository
schedule: "30 7 * * 1,4"
timezone: Europe/Helsinki
notify: true
persona: gpt-6.3-astra-chatgpt-coder
reasoning: medium
---

Maintain one open PR for PT's Deno and web dependencies. Upgrade direct dependencies to the latest stable releases in their current numerical major, including later 0.x releases. Check the JSR and npm imports in `deno.json`, the Prettier task, the inline `@types/node` pin in `lib/agent/query_process.ts`, and `web/package.json`. Refresh compatible transitive dependencies in `deno.lock` and `web/package-lock.json`.

Find the bot's open PR by the exact final-line marker below. Continue its branch without rewriting history, bring in the current default branch, and account for review feedback. If none exists, start from the current default branch and open a PR only if there are upgrades to commit.

`<!-- cowork-schedule: dependency-maintenance -->`

Run `npm ci --prefix web`, `deno task format`, `deno cache --frozen main.ts lib/agent/query_process.ts lib/agent/python_process.ts`, and `deno task check`. Fix regressions without changing PT's behavior or omit the upgrade that caused them. Rerun checks after changes.

Only commit and push verified updates once checks pass. Keep the PR description current with available major upgrades and reasons for omissions. Keep the marker on the final line. Leave GitHub untouched if nothing has changed. Do not merge, tag, release, or deploy.
