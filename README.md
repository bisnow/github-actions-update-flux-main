# Force-update flux-main branch

A composite GitHub Action that automatically updates the `flux-main` branch to match your current branch when specific conditions are met.

## When does it update?

The action updates `flux-main` when either:
- A container was built AND the image tag was successfully updated
- No container was built AND Kubernetes files changed

## Usage

This action is designed to be used after other jobs in your workflow. It requires outputs from previous jobs to determine whether to update the `flux-main` branch.

### Basic Example

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      build-container: ${{ steps.check-build.outputs.build }}
      k8s-changed: ${{ steps.check-k8s.outputs.changed }}
    steps:
      # Your build steps here
      - id: check-build
        run: echo "build=true" >> $GITHUB_OUTPUT
      - id: check-k8s
        run: echo "changed=false" >> $GITHUB_OUTPUT

  update-image-tag:
    needs: build
    runs-on: ubuntu-latest
    if: needs.build.outputs.build-container == 'true'
    steps:
      # Your image tag update steps here
      - run: echo "Updating image tag..."

  update-flux-main:
    needs: [build, update-image-tag]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - uses: bisnow/github-actions-update-flux-main@v1
        with:
          build-container: ${{ needs.build.outputs.build-container }}
          k8s-changed: ${{ needs.build.outputs.k8s-changed }}
          update-image-tag-result: ${{ needs.update-image-tag.result }}
```

### Example with custom branch

```yaml
  update-flux-main:
    needs: [build, update-image-tag]
    runs-on: ubuntu-latest
    if: always()
    steps:
      - uses: bisnow/github-actions-update-flux-main@v1
        with:
          build-container: ${{ needs.build.outputs.build-container }}
          k8s-changed: ${{ needs.build.outputs.k8s-changed }}
          update-image-tag-result: ${{ needs.update-image-tag.result }}
          branch-name: 'my-custom-branch'
```

### Setting the image tag in the same push

If your branch keeps a placeholder tag, don't push the real tag to `flux-main` in a later step: Flux can fetch in between and deploy the placeholder. Pass the tag here instead, so `flux-main` moves once:

```yaml
      - uses: bisnow/github-actions-update-flux-main@v2
        with:
          build-container: 'false'
          k8s-changed: 'true'
          update-image-tag-result: 'success'
          environment: prod
          image-tag: v1.2.3
          manifest-path: .k8s/prod/app-helm-release.yaml
```

Every `tag:` line in the manifest is set, as `github-actions-update-image-tag-k8s` does with `update-pattern: tag`. The action fails without pushing if only one of the two inputs is set, the tag isn't valid, the manifest is missing, or it has no `tag:` line.

### Keeping non-prod as it is on prod deploys

Non-prod deploys always keep `.k8s/prod` from `flux-main`. Prod deploys push your branch's `.k8s/non-prod` by default, which resets non-prod to the image tag on your branch. To keep what non-prod is running, pass:

```yaml
          preserve-path: ${{ env.DEPLOY_ENVIRONMENT == 'prod' && '.k8s/non-prod' || '' }}
```

Changes to `.k8s/non-prod` on your branch then reach `flux-main` with the next non-prod deploy.

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `build-container` | Whether a container was built (`true`/`false`) | Yes | - |
| `k8s-changed` | Whether Kubernetes files changed (`true`/`false`) | Yes | - |
| `update-image-tag-result` | Result of the update-image-tag job (`success`/`failure`/`skipped`) | Yes | - |
| `branch-name` | Branch name to push to flux-main | No | Current branch (`github.ref_name`) |
| `environment` | Deployment environment (`prod` or non-prod). Non-prod environments preserve `.k8s/prod/` from the existing `flux-main`. | No | `''` |
| `image-tag` | Image tag to set in `manifest-path` before pushing. Requires `manifest-path`. | No | `''` |
| `manifest-path` | Manifest whose `tag:` lines are set to `image-tag`. Requires `image-tag`. | No | `''` |
| `preserve-path` | Directory to keep exactly as it is on `flux-main`. | No | `''` |

## Important Notes

- This action overwrites `flux-main` with `--force-with-lease`, leased to the `flux-main` commit it read at the start of the run. If `flux-main` moves before the push (for example, a prod promotion committed straight to `flux-main`), the push is refused and the job fails. Re-run the deploy.
- If `flux-main` can't be read (any `git ls-remote` failure other than "branch doesn't exist"), the action stops before pushing.
- The `update-flux-main` job should use `if: always()` to run even if previous jobs fail
- Use `needs.job-name.result` to pass the job result status
- When `environment` is not `prod`, the action replaces `.k8s/prod/` with the copy on the current `flux-main` before pushing, so non-prod deploys can't affect production Kubernetes config. Files under `.k8s/prod/` that exist only on your branch are dropped too. If `flux-main` has no `.k8s/prod/`, your branch's copy is pushed as before. If the restoration fails, the push is blocked.

## Versioning

This action uses rolling major version tags. You can pin to:

- A specific version: `@v3.1.0` (exact, never changes)
- A major version: `@v3` (recommended, gets bug fixes and new features)

When a new semantic version tag (e.g., `v3.2.0`) is pushed, a GitHub Actions workflow automatically updates the corresponding major version tag (`v3`) to point to the new release.