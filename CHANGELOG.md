# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## 2.1.0 - 2026-12-12
### Added
- Add branch input to commit the changes on a separate branch
- Add create_pull_request input to create a pull request from the branch
- Add save with branch and create pull request examples
- Add README usage sections for pushing to the current branch, a separate branch, and creating a pull request
- Add README Configuration section with input parameters

### Changed
- Rename example workflow to save-changes-action-push-to-main-workflow.yaml
- Upgrade to Actobat 1.7.0
- Skip pushing and creating a pull request when there is nothing to commit on a separate branch
- Pass inputs to shell steps via environment variables instead of inline expressions

## 2.0.0 - 2026-07-19
### Added
- Add example and test workflows
- Add Copilot instructions
- Add push_changes input

### Changed
- Start using Actobat as Makefile
- Shift version setting to action.yml as custom property
- Upgrade ad-m/github-push-action to v1.3.0
- Allow nothing to commit pass-through

## 1.1.0 - 2026-03-14
### Changed
- Switch default email to pakkunbot's noreply email

## 1.0.0 - 2026-02-13
### Added
- Initial version
