# actions-catalog

Shared GitHub Actions workflows for Bushbaker27 repos. Public so private repos can call it; it holds no
secrets, account ids or customer data. Infrastructure units live in
[infrastructure-catalog](https://github.com/Bushbaker27/infrastructure-catalog).

## `terragrunt.yml`: plan on PR, apply on main

For repos laid out as `infrastructure-live/<env>/environment.hcl` + `infrastructure-live/<env>/<region>/terragrunt.stack.hcl`,
with the infrastructure-catalog `github-oidc` unit applied in each account:

| Event | Role assumed | Command |
|---|---|---|
| `pull_request` | `arn:aws:iam::<aws_account_id>:role/github-plan` (read-only, PRs only) | `terragrunt stack run plan` |
| `push` to `main` | `arn:aws:iam::<aws_account_id>:role/github-apply` (main only) | `terragrunt stack run apply`, then publish the frontend |

The account id is read from the stack's `environment.hcl`. Every stack under `live-dir` runs unless listed in `exclude`.
Plan output goes to the job summary.

```yaml
# .github/workflows/infrastructure.yml in the calling repo
name: Infrastructure
on:
  pull_request:
  push:
    branches: [main]
permissions: {}
jobs:
  terragrunt:
    uses: Bushbaker27/actions-catalog/.github/workflows/terragrunt.yml@<commit sha> # v1.0.0
    permissions:
      contents: read
      id-token: write
    with:
      exclude: infrastructure-live/management   # optional
      spa-dir: frontend                         # optional: build on PR, publish on main
      spa-stack: infrastructure-live/prod/us-east-2
      spa-config: '{apiUrl: .api.url}'          # optional jq over `terragrunt stack output --format json`;
                                                # omit to ship the config.json your build already has
      runs-on: my-runner                        # optional: a self-hosted runner label, private repos only
```

## Security

- Third-party actions are pinned to full commit SHAs; Terraform/Terragrunt binaries are checksum-verified.
- `permissions: {}` by default; jobs get only `contents: read` and, where needed, `id-token: write`.
- Workflow inputs reach shell only through `env:`, never inlined into `run:` (no script injection).
- Pin callers to a commit SHA, not a branch.
