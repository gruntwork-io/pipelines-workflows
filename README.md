# Gruntwork Pipelines Workflows

These two workflows contain the encapsulated logic for the Gruntwork Pipelines CI/CD system.

They are designed to integrate with the [Gruntwork Pipelines CLI](https://github.com/gruntwork-io/pipelines-cli).

## Workflows

### [pipelines-root.yml](./.github/workflows/pipelines-root.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by the DevOps Foundations `infrastructure-live-root` repository.

### [pipelines-delegated.yml](./.github/workflows/pipelines-delegated.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by all the other repositories vended as part of DevOps Foundations.

### [pipelines-lockfile-update.yml](./.github/workflows/pipelines-lockfile-update.yml)

This workflow regenerates the `.terraform.lock.hcl` file of every Terragrunt unit in the repository with `terragrunt run --all ... providers lock`, recording provider hashes for each requested platform. It runs without cloud credentials and opens or updates a pull request against the branch it ran on. Only lock files are staged, so files Terragrunt generates in unit directories are never committed. If any unit can't be locked, the pull request still contains the lock files that were updated, the lock files of the units that failed are left out of it, and the run fails with a list of those units.

Lock files must not be gitignored: the workflow never force-adds files, and it warns about regenerated lock files that `.gitignore` keeps out of the pull request.

Inputs:

- `platforms` (default `"darwin_arm64,linux_amd64"`): comma- or whitespace-separated list of OpenTofu/Terraform platforms; each entry is passed as `-platform=<entry>`.
- `pipelines_lockfile_update_branch` (default `"lockfile-update"`): the branch the lock file commit is pushed to.
- `pipelines_lockfile_update_filter` (default `""`, every unit): comma- or newline-separated list of path globs, relative to the repository root, that limits which units are locked, e.g. `management/**`. Prefix an entry with `!` to exclude matching units, e.g. `!prod/_global/legacy-unit`. Each entry is passed as `--filter ./<glob>` (or `--filter '!./<glob>'`). A single unit whose `terraform_version_constraint` the installed OpenTofu/Terraform can't satisfy stops `run --all` from running any unit, so exclude such units here. Needs Terragrunt >= 1.0.0; mixing include and `!` exclude entries needs Terragrunt >= 1.0.5.

```yaml
name: Lockfile Update
on:
  workflow_dispatch:
  schedule:
    - cron: "0 6 * * 1"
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
