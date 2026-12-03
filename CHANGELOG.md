# Changelog

## v1.0.5

- The production guard no longer checks who started the run. Before, a production deploy stopped unless MakeItShip's app or a login in the `PRODUCTION_DEPLOYERS` repository variable started it, so a person, or an agent working with their GitHub access, could not deploy production by hand. A production deploy still runs only on a `vX.Y.Z` tag when the caller sets `require_version_tag`. Publish and Roll back from MakeItShip work as before.
- `allowed_deployers` is ignored, and the templates no longer pass it. An existing caller that passes it keeps working without a change; the `PRODUCTION_DEPLOYERS` variable can be deleted.

## v1.0.4

- Vercel: the site is built on Vercel (`vercel deploy`), no longer in the runner (`vercel pull` + `vercel build` + `vercel deploy --prebuilt`). A runner build could not read the project's Secret variables — Vercel's default type for Production and Preview — so a value the build needs came out empty without an error; System variables were missing too. Nothing changes in an existing caller.
- Vercel: the staging address is set in the project's team (`vercel alias set --scope`). Before, a team-owned project failed this step whenever the token owner's default scope was another team or their personal account, although the deploy itself had worked.

## v1.0.3

- MakeItShip's Roll back is for production only; a staging change is reverted with your agent. `rollback.yml` keeps its inputs, and MakeItShip always sends `production` as `target_environment`. Nothing changes in an existing caller.
- Vercel template `rollback.yml` no longer passes `vercel_staging_alias`: it mattered only when staging was rolled back. An existing caller may keep the line.
- README: the deploy markers are bootstrapped once, for `production`.

## v1.0.2

- The production guard also admits `makeitship-release-early[bot]`, the bot of MakeItShip's early-access App, beside `makeitship-release[bot]`.

## v1.0.1

- Vercel: the token reaches the CLI only through the `VERCEL_TOKEN` environment variable, never on the command line, as Vercel's CLI docs recommend.
- Vercel template `rollback.yml` passes `vercel_staging_alias`, so rolling staging back also moves its stable address. Copy the line into an existing caller to get it.
- Vercel template `deploy-production.yml` no longer lists a placeholder it does not use.
- README: the host's secrets go into the repository's secrets, never into an environment (GitHub Free ignores environment secrets on a private repository).

## v1.0.0

- `deploy.yml`: production guard, build and deploy to Vercel, Netlify or Cloudflare Workers, and the deploy markers.
- `guard.yml`, `mark.yml`: the guard and the markers on their own, for a repository that keeps its own deploy step.
- `bootstrap.yml`: seeds `deploy/{env}/current` once per environment.
- Caller templates for each host in `templates/`.
