# Repository instructions

## Working conventions

- The user understands English, Chinese, German, and very limited Japanese.
  Choose the language that fits the task.
- Prefer self-documenting code over comments. Reuse existing patterns and
  native features; avoid speculative abstractions and dependencies.
- Make architectural decisions for the long term. Do not introduce temporary
  solutions intended to be replaced later.
- Use conventional commits: `<type>(<scope>): <subject>`, where type is
  `feat|fix|docs|style|refactor|test|chore|perf`. Keep the imperative subject
  within 50 characters, without a final period. Keep commits atomic; use a
  one-line message for small changes, or a body wrapped at 72 characters
  explaining what/why and referencing relevant issues for complex changes.
- When interacting with Cloudflare, use the `cf` CLI unless the project has a
  Wrangler configuration file. This repository has `wrangler.jsonc`; use its
  pinned Wrangler version for development and deployment.

## Site and validation

- This is a Jekyll blog published as Cloudflare Workers Static Assets at
  `blog.metaphox.com`, with Worker name `blog`. Preserve the static deployment
  unless the task explicitly requires server-side behavior.
- Edit source files, not generated `_site/` output. `_hidden/` is unpublished
  archive material and must remain unpublished.
- Preserve existing post URLs, Disqus thread URLs, and RSS GUIDs.
- After site or deployment changes, run
  `JEKYLL_ENV=production bundle exec jekyll build` and
  `python3 test/site_test.py`. For deployment configuration changes, also run
  `npx wrangler deploy --dry-run`.
- Exclude repository instructions, dependency/configuration files, and build
  logs from the generated site.

## Cost warning

- Before introducing changes that may add recurring or usage-based charges,
  explain the cost exposure, verify current official pricing and enforceable
  limits, and obtain explicit user authorization unless already authorized.
  This includes paid plan upgrades, metered add-ons, server-side Workers,
  storage/database operations, AI calls, background jobs, build automation,
  and expanded logging/tracing.
- Prefer free plans and static assets when they meet the requirements. Do not
  assume a free allowance on a paid product prevents overage charges.
- A $5 account-wide usage-budget alert to `foxisme@gmail.com` was configured
  on 2026-10-08. Verify that it remains enabled before relying on it.
- That alert is evaluated daily, does **not** cap or stop spending, and
  excludes fixed subscription fees. Do not present it or a delayed automatic
  shutdown as a guaranteed spending ceiling.
- For metered features, use enforceable product-specific limits where
  available. State any remaining exposure, including concurrent-request
  overshoot and charges outside those limits. CPU limits per invocation do
  not cap total requests or monthly spend.
- Recheck the current [budget-alert documentation](https://developers.cloudflare.com/billing/manage/budget-alerts/)
  and the pricing/limits of each affected product before enabling it.
