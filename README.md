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

Save local changes with commit message 'Save changes':

```yaml
jobs:
  build:
    steps:
      - uses: cliffano/save-changes-action@main
        with:
          message: 'Save changes'
          push_changes: 'true'
```

When running tests, set push_changes to false so the action does not push commits or tags to remote repository.

Save local changes on a new branch, instead of the current branch, e.g. when the default branch does not allow direct pushes:

```yaml
jobs:
  build:
    steps:
      - uses: cliffano/save-changes-action@main
        with:
          message: 'Save changes'
          github_token: ${{ secrets.SAVE_CHANGES_GITHUB_TOKEN }}
          branch: 'save-changes/${{ github.run_id }}'
```

Save local changes on a new branch and create a pull request from it into the current branch:

```yaml
jobs:
  build:
    steps:
      - uses: cliffano/save-changes-action@main
        with:
          message: 'Save changes'
          github_token: ${{ secrets.SAVE_CHANGES_GITHUB_TOKEN }}
          branch: 'save-changes/${{ github.run_id }}'
          create_pull_request: 'true'
```

When there is nothing to commit, the branch is neither pushed nor used to create a pull request. Use a unique branch name per run, e.g. with `github.run_id`, so that a rerun does not collide with an existing branch. Use a personal access token as `github_token`, since pull requests created with the default `GITHUB_TOKEN` do not trigger other workflows such as CI.

## Configuration

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| github_token | GitHub token | Yes | - |
| message | Commit message, also used as the pull request title | No | `Save changes` |
| git_user_name | Git user name | No | `pakkunbot` |
| git_user_email | Git user email | No | `pakkunbot@users.noreply.github.com` |
| push_changes | Whether to push the commit and tags to remote repository | No | `'true'` |
| branch | Name of the branch to create for the commit. When empty, the commit is made on the current branch | No | `''` |
| create_pull_request | Whether to create a pull request from branch into the current branch. Requires branch to be set and push_changes to be `'true'` | No | `'false'` |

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
