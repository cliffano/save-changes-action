<!-- BEGIN:AVATAR -->
![Avatar](avatar.jpg)
<!-- END:AVATAR -->

<!-- BEGIN:BADGES -->
[![Build Status](https://github.com/cliffano/save-changes-action/workflows/CI/badge.svg)](https://github.com/cliffano/save-changes-action/actions?query=workflow%3ACI)
[![Security Status](https://snyk.io/test/github/cliffano/save-changes-action/badge.svg)](https://snyk.io/test/github/cliffano/save-changes-action)
<!-- END:BADGES -->

# Save Changes GitHub Action

GitHub Action for adding, committing, and pushing changes to a repository.

## Usage

### Push changes to the current branch

Save the changes made by previous steps and push them to the branch the workflow runs on:

```yaml
on: [workflow_dispatch]

jobs:
  save:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - run: date > changes.txt
      - uses: cliffano/save-changes-action@main
        with:
          message: 'Save changes'
          github_token: ${{ secrets.SAVE_CHANGES_GITHUB_TOKEN }}
```

The action adds all changes in the working directory, commits them with the given message, and pushes the commit and tags back to the current branch.

The github_token must be allowed to push to the current branch. If the branch is protected by a ruleset or branch protection rule that requires pull requests, the push is rejected; use a separate branch and a pull request instead.

When running tests, set push_changes to `false` so the action does not push commits or tags to the remote repository.

### Push changes to a separate branch

Save the changes on a new branch, and push them to that branch instead of the current branch:

```yaml
on: [workflow_dispatch]

jobs:
  save:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - run: date > changes.txt
      - uses: cliffano/save-changes-action@main
        with:
          message: 'Save changes'
          github_token: ${{ secrets.SAVE_CHANGES_GITHUB_TOKEN }}
          branch: 'save-changes/${{ github.run_id }}'
```

When branch is set, the action creates that branch from the current branch before committing the changes, and pushes the commit to it instead of the current branch. The current branch is left unchanged.

Use a branch name that is unique for each run, such as one containing `github.run_id`. If a branch with the same name already exists on the remote repository with different commits, the push is rejected.

When there is nothing to commit, the branch is not pushed, so no empty branch is left behind.

### Create pull request from a separate branch

Save the changes on a new branch, and create a pull request from that branch into the current branch:

```yaml
on: [workflow_dispatch]

jobs:
  save:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - run: date > changes.txt
      - uses: cliffano/save-changes-action@main
        with:
          message: 'Save changes'
          github_token: ${{ secrets.SAVE_CHANGES_GITHUB_TOKEN }}
          branch: 'save-changes/${{ github.run_id }}'
          create_pull_request: 'true'
```

When create_pull_request is `true`, the action creates a pull request from branch into the current branch, titled with the commit message. This requires branch to be set and push_changes to be `true`, otherwise the action fails before making any change. When there is nothing to commit, no pull request is created.

Use a token other than the default `GITHUB_TOKEN`, otherwise the pull request does not trigger CI workflows and required status checks never report.

More examples are in [`examples/`](examples/).

## Configuration

### Input Parameters

| Name | Type | Required | Default | Example |
|------|------|----------|---------|---------|
| `github_token` | string | Yes | | `${{ secrets.SAVE_CHANGES_GITHUB_TOKEN }}` |
| `message` | string | No | `Save changes` | `Upgrade dependencies to latest` |
| `git_user_name` | string | No | `pakkunbot` | `savebot` |
| `git_user_email` | string | No | `pakkunbot@users.noreply.github.com` | `savebot@users.noreply.github.com` |
| `push_changes` | string | No | `true` | `false` |
| `branch` | string | No | `''` (commit on the current branch) | `save-changes/${{ github.run_id }}` |
| `create_pull_request` | string | No | `false` | `true` |

## Colophon

<!-- BEGIN:DEVELOPERS_GUIDE -->
[Developer's Guide](https://cliffano.github.io/developers-guide-github-action.html)
<!-- END:DEVELOPERS_GUIDE -->

<!-- BEGIN:BUILD_REPORTS -->
Build reports:

* [Lint report](https://cliffano.github.io/save-changes-action/lint/yamllint.txt)
* [Test report](https://cliffano.github.io/save-changes-action/test/act.txt)
* [API documentation](https://cliffano.github.io/save-changes-action/doc/action-docs/index.html)

<!-- END:BUILD_REPORTS -->
