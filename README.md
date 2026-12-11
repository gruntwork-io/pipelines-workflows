# Gruntwork Pipelines Workflows

These two workflows contain the encapsulated logic for the Gruntwork Pipelines CI/CD system.

They are designed to integrate with the [Gruntwork Pipelines CLI](https://github.com/gruntwork-io/pipelines-cli).

## Workflows

### [pipelines-root.yml](./.github/workflows/pipelines-root.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by the DevOps Foundations `infrastructure-live-root` repository.

### [pipelines-delegated.yml](./.github/workflows/pipelines-delegated.yml)

This workflow handles the CI/CD for deploying updates to infrastructure managed by all the other repositories vended as part of DevOps Foundations.

### [pipelines-lockfile-update.yml](./.github/workflows/pipelines-lockfile-update.yml)

A minimal workflow that updates the `.terraform.lock.hcl` files of the Terragrunt units in the repository and opens a pull request with the result. It runs one command, without cloud credentials:

```bash
terragrunt run --provider-cache --no-dependency-outputs --all --non-interactive -- init -upgrade -backend=false
```

The workflow fails before running anything if the repository's Terragrunt is older than `1.2.0`. `--no-dependency-outputs` only exists from `1.2.0` on; without it, dependency blocks call `output` to resolve their values, which needs cloud credentials and deployed state. Raise the `terragrunt` version in your `mise.toml` to fix it.

If the command fails, the run fails and no pull request is opened. Otherwise only `.terraform.lock.hcl` files are committed, never the files Terragrunt generates in unit directories, and gitignored lock files are skipped. The commit is force-pushed to the pull request branch, so don't push your own commits to it, and the branch can't be the repository's default branch or the branch the workflow ran on. The pull request targets the branch the workflow ran on.

Inputs:

- `pipelines_lockfile_update_filter` (default `""`, every unit): a Terragrunt filter expression, passed as `--filter`.
- `pipelines_lockfile_update_branch` (default `"lockfile-update"`): the branch the lock file commit is force-pushed to.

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
```

## Customization

Ask Gruntwork Support for guidance on this if you have a subscription.
