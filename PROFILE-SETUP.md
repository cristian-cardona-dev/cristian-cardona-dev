# Profile README setup

## 1. Create the special profile repository

Create a **public** repository named exactly:

`cristian-cardona-dev`

The repository name must match your GitHub username character-for-character. Do not initialize a second README if you are uploading this package as the first commit.

## 2. Upload the files

Copy these files into the repository root:

- `README.md`
- `.github/workflows/metrics.yml`

Commit them to the default branch, preferably `main`.

## 3. Configure the metrics token

The metrics action needs a personal access token because the repository-scoped `GITHUB_TOKEN` cannot read all user-level GitHub resources.

1. In GitHub, open **Settings → Developer settings → Personal access tokens**.
2. Create a token intended only for reading public profile/repository data. Start with no scopes for this workflow's public-only configuration.
3. Do not grant the broad `repo` scope. Do not enable private-repository metrics for a public profile.
4. Open the new `cristian-cardona-dev` repository → **Settings → Secrets and variables → Actions**.
5. Create a repository secret named `METRICS_TOKEN` and paste the token value.
6. Open **Actions → Update profile metrics → Run workflow**.

The workflow requires `contents: write` only so the generated SVG can be committed into this repository. If the action reports that a selected feature needs an additional permission, check that plugin's documentation and add only its documented minimum permission; do not broaden access as a generic fix.

## 4. Confirm the graph

When the workflow finishes successfully, it should create/update `github-metrics.svg` in the repository. The README image will then render automatically. The scheduled job refreshes it once per day; you can also run it manually.

## 5. Finish the GitHub profile itself

- Set the profile name to `Cristian Cardona`.
- Use a concise bio such as: `Full Stack Developer | AI Engineering & Automation | TypeScript, Python, Cloud`.
- Add the Professional Evolution Portfolio as the website URL.
- Pin the strongest public repositories: the portfolio, AI Automation Workflow Lab, AI Engineering Reliability Lab, and Cloud Dashboard (or Marea Bistro Demo if you want to show a visual web build).
- Keep private repositories out of the public profile README unless you have explicitly reviewed what can be disclosed.

## Notes on data quality

- The public README intentionally excludes private repository metrics.
- The Cloud Dashboard project uses synthetic sample data; do not describe its graphs as live cloud telemetry.
- The AI Chat API Lab is deterministic and does not make live model-provider calls.
- The AI Automation Workflow Lab is a bounded synthetic reproduction, not an autonomous production system.
- The Professional Evolution Portfolio is the source for longer-form case studies and the evolution timeline. Review its milestones before describing old planned or in-progress items as completed.
- GitHub contribution graphs and language analysis are platform-generated signals, not measures of productivity, seniority, or skill level.
