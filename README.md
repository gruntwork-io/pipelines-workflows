# Gruntwork Pipelines Workflows

These two workflows contain the encapsulated logic for the Gruntwork Pipelines CI/CD system.

They are designed to integrate with the [Gruntwork Pipelines CLI](https://github.com/gruntwork-io/pipelines-cli).

## Workflows

### [pipelines-root.yml](./.github/workflows/pipelines-root.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by the DevOps Foundations `infrastructure-live-root` repository.

### [pipelines-delegated.yml](./.github/workflows/pipelines-delegated.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by all the other repositories vended as part of DevOps Foundations.

### [pipelines-lockfile-update.yml](./.github/workflows/pipelines-lockfile-update.yml)

This workflow regenerates the `.terraform.lock.hcl` file of every Terragrunt unit in the repository, recording provider hashes for each requested platform. It runs without cloud credentials and opens or updates a pull request against the branch it ran on. Only lock files are staged, so files Terragrunt generates in unit directories are never committed. If any unit can't be locked, the pull request still contains the lock files that were updated, the lock files of the units that failed are left out of it, and the run fails with a list of those units.

How it runs:

- `terragrunt run --all --provider-cache ... -- init -upgrade -backend=false` runs for every selected unit (without `-upgrade` when `pipelines_lockfile_update_upgrade` is `false`). Terragrunt's provider cache shares provider downloads between units.
- `terragrunt run --all --provider-cache ... -- providers lock -platform=...` then runs for every unit that `init` wrote a lock file for. Through the provider cache, `init` can record a provider's exact version as its `constraints` and drop the lock file's header comment (seen for units with a `terraform.source`); `providers lock` restores both and records `h1:` hashes for each requested platform.
- With Terraform, `providers lock` through the Terragrunt provider cache server can time out on slow or congested links: it was seen to funnel downloads through one upstream connection and to time out fetching `SHA256SUMS`. If that happens, re-run the workflow or lower `pipelines_lockfile_update_parallelism`.
- OpenTofu's `providers lock` bypasses every cache and downloads each requested platform for every unit (roughly 340 MB per unit for the AWS provider at two platforms), so expect long runs in large repositories. Use `pipelines_lockfile_update_filter` to split them across several runs.
- Only units that succeeded in every run they took part in are committed.
- Failures in stack-generated units (under `.terragrunt-stack`) are reported as warnings and don't fail the run, because their lock files are never committed.
- The Pipelines repository `ignore_list` setting is not applied; use `pipelines_lockfile_update_filter` to skip units.

The pull request branch is force-pushed on every run, so don't push your own commits to it. The workflow refuses to use the repository's default branch.

Lock files must not be gitignored: the workflow never force-adds files, and it warns about regenerated lock files that `.gitignore` keeps out of the pull request.

Inputs:

- `platforms` (default `"darwin_arm64,linux_amd64"`): comma- or whitespace-separated list of OpenTofu/Terraform platforms; each entry is passed as `-platform=<entry>`. These are at least the platforms recorded; OpenTofu >= 1.12 already records hashes for every published platform during `init`.
- `pipelines_lockfile_update_branch` (default `"lockfile-update"`): the branch the lock file commit is force-pushed to. It can't be the repository's default branch.
- `pipelines_lockfile_update_filter` (default `""`, every unit): comma- or newline-separated list of path globs, relative to the repository root, that limits which units are locked, e.g. `management/**`. Prefix an entry with `!` to exclude matching units, e.g. `!prod/_global/legacy-unit`. Each entry is passed as `--filter '{./<glob>}'` or `--filter '!{./<glob>}'`. A single unit whose configuration can't be evaluated stops `run --all` from running any unit, so exclude such units here: for example, one whose `terraform_version_constraint` the installed OpenTofu/Terraform can't satisfy, or one that calls a function needing cloud credentials (`get_aws_account_id`, `run_cmd("aws ...")`, `sops_decrypt_file`). Needs Terragrunt >= 1.0.0; mixing include and `!` exclude entries needs Terragrunt >= 1.0.5.
- `pipelines_lockfile_update_upgrade` (default `true`): run `init` with `-upgrade`, so providers move to the newest versions their constraints allow. Set to `false` to keep the versions already pinned in lock files.
- `pipelines_lockfile_update_parallelism` (default `"8"`): the maximum number of units Terragrunt processes at once in each run (`--parallelism`).

```yaml
name: Lockfile Update
on:
  workflow_dispatch:
  schedule:
    - cron: "0 6 * * 1"
permissions:
  id-token: write
jobs:
  GruntworkPipelines:
    uses: gruntwork-io/pipelines-workflows/.github/workflows/pipelines-lockfile-update.yml@v4
    secrets:
      PIPELINES_READ_TOKEN: ${{ secrets.PIPELINES_READ_TOKEN }}
      PR_CREATE_TOKEN: ${{ secrets.PR_CREATE_TOKEN }}
    with:
      platforms: "darwin_arm64,linux_amd64"
```

## Customization

Ask Gruntwork Support for guidance on this if you have a subscription.
