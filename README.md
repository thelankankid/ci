# thelankankid/ci

The CI every thelankankid repo shares. Each repo keeps a short `ci.yml` that calls these reusable workflows,
pinned to a commit of this repo, so a fix here reaches every repo through one Dependabot bump instead of a dozen
hand edits. The same idea as [Casso](https://github.com/thelankankid/casso) for the UI.

Public on purpose: workflows hold no secrets (each repo passes its own), and public repos such as Casso can only
call workflows from a public repo.

## The workflows

| Workflow | What it runs | Check name in a calling repo |
| --- | --- | --- |
| [`node-ci.yml`](.github/workflows/node-ci.yml) | `npm ci`, `npm run check`, `npm audit --omit=dev` (high and up) | `node / check` |
| [`hygiene.yml`](.github/workflows/hygiene.yml) | actionlint, every action pinned to a full SHA, gitleaks on the tree | `hygiene / hygiene` |
| [`terraform-check.yml`](.github/workflows/terraform-check.yml) | `terraform fmt -check`, `init -backend=false`, `validate`; no credentials | `terraform / check` |
| [`terraform.yml`](.github/workflows/terraform.yml) | `plan` (posted as a PR comment) or `apply` (default branch only), through an AWS role assumed with GitHub OIDC | `terraform / plan`, `terraform / apply` |
| [`claude.yml`](.github/workflows/claude.yml) | `@claude` on PRs and issues, owner only | (not a check) |

`terraform-check.yml` and `terraform.yml` take `working-directory` (default `terraform`) and `terraform-version`
(default the latest). `terraform.yml` also takes `action` (`plan` or `apply`), `role-arn` (required; use a read-only
role for plans and the apply role for applies) and `aws-region` (default `us-east-1`), plus an optional `tf-vars`
secret: one `NAME=value` per line, exported as `TF_VAR_NAME` and masked. Applies only ever run on the default branch.
See [`templates/infra.yml`](templates/infra.yml).

`node-ci.yml` takes `working-directory` (default `.`), `node-version` (default `22`), `script` (default `check`)
and `audit-level` (default `high`; `none` skips the audit).

Every workflow takes `runs-on` (default `ubuntu-latest`): the runner its jobs use, as a label. Private repos pass
`runs-on: ${{ vars.CI_RUNNER || 'ubuntu-latest' }}`: with the repo variable `CI_RUNNER=tlk` their jobs run on our own
runner host ([`runner/`](runner/README.md)) instead of using Actions minutes, and deleting the variable sends them
back. A self-hosted runner needs Docker (hygiene runs actionlint and gitleaks in containers) and network access
to GitHub and the registries; never point a public repository's workflows at one.

## The runner host

[`runner/`](runner/README.md) sets up one Ubuntu VM (created by core-infra). A dispatcher on it watches the private
repos for queued `tlk` jobs and runs each in a fresh container with a single-use runner registered to that repo,
through a GitHub App, so no personal token is involved. Public repos never use it.

## Using it in a repo

1. Give the repo an `npm run check` that runs whatever applies there: lint, typecheck, tests, build.
2. Copy [`templates/ci.yml`](templates/ci.yml), [`templates/claude.yml`](templates/claude.yml) and
   [`templates/dependabot.yml`](templates/dependabot.yml) into `.github/`, replacing `SHA` with this repo's current
   commit on `main`.
3. Keep repo-specific jobs (Terraform plans, rule tests, version checks) as extra jobs in the same `ci.yml`.
4. Once the repo is green, require the checks on `main`: `bash scripts/require-checks.sh <repo>`. It reads the
   repo's `ci.yml` and requires what it runs (`<job> / check` per Node job, `hygiene / hygiene`) (needs your `gh`
   login; rulesets on private repos need GitHub Pro).

## Changing a workflow

Change it here in a PR (this repo runs its own hygiene check), merge, then release it. A change that would break
callers (a renamed input, a new required script) gets a note in the PR and lands in every repo before the old
behaviour is removed. Tool images (actionlint, gitleaks) are pinned by digest; bump them deliberately.

## Releases

Callers pin a commit with its tag in the comment: `uses: thelankankid/ci/.github/workflows/node-ci.yml@<sha> # v1.2.0`.
Dependabot (`github-actions`, weekly) sees a newer tag and opens one PR per repo that moves both. So after a merge
that callers should get, tag the merge commit:

```bash
git tag v1.3.0 <merge-sha> && git push origin v1.3.0
```

- **Patch** (`v1.2.1`): a fix, docs, or the runner host only (`runner/`; that reaches the VM through core-infra's
  `runner_ci_ref`, not through tags).
- **Minor** (`v1.3.0`): a new input or workflow; callers need no change.
- **Major** (`v2.0.0`): callers must change. Avoid it: add the new thing with a default first.

Tags never move. Past ones: `v1.0.0` the first shared workflows (Nov 7 2026), `v1.1.0` the `runs-on` input,
`v1.2.0` the runner host (Nov 28 2026).
