# Agent instructions

## README standard

- Keep the README aligned with the current website, data files, and workflows.
- Start with the Bedatty Engineering logo, project name, and a short purpose statement. Use badges only for facts verifiable from the repository or published site.
- Explain the main use case near the top and include a copyable local quick start.
- Use a GitHub-compatible Mermaid diagram when it clarifies the current data or control flow. Use meaningful emojis in section headings and diagram node labels.
- Keep the contents list aligned with GitHub's generated anchors when headings change.
- Preserve seasonal preview instructions, local development, daily update secrets, deployment, and license details while those features exist.
- Keep examples runnable. Never include real credentials, personal access tokens, or private signing keys.

## Project constraints

- This project is a static website with no application build step or runtime dependencies. package.json and package-lock.json contain only the development dependencies used by the shared semantic-release workflow. Keep local development simple and do not add an application framework without an explicit project requirement.
- The browser uses the visitor's local clock for the displayed date. `data/current-day.json` records the scheduled workflow's update; it is not the source of the browser's current date.
- Keep the daily workflow's `America/Sao_Paulo` timestamps, signed commits, and secret handling accurate in documentation.
- GitHub Pages publishes the repository root from `main`. Preserve this deployment configuration when changing site structure.

## README footer

- End the repository README with the shared Bedatty Engineering footer from [the organization README](https://github.com/Bedatty-Engineering/.github/blob/main/README.md). Keep it identical across repositories.
- Do not add a separate `Credits` section just to repeat Bedatty Engineering ownership or maintainer attribution. Keep license and copyright notices in their own section.

## Workflow naming

- Put repository maintenance in `.github/workflows/routine.yml`, including labels, stale item handling, merged-branch cleanup, and manual backmerge when the repository uses backmerge lanes.
- Keep this file as a thin caller of `modules-hub` at the repository tier.
- Do not name consumer workflows `self-*`; that prefix is reserved for `modules-hub` internal entrypoints. Name other workflows after their purpose.


## Release workflow

- Keep stable semantic release and changelog handling together in .github/workflows/release.yml, calling modules-hub reusable workflows at tier-1.
- Use conventional commit messages. Release notes use emoji categories and credit the pull request author beside each change.
- Keep pull request auto-approval as a job in .github/workflows/validate.yml; do not create a separate auto-approval workflow.
