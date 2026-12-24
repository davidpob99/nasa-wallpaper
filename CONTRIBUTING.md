# Contributing Guidelines

Contributions are welcome! This guide explains how to propose a change to `nasa-wallpaper`.

## 1. Branch Structure

This project follows the [Gitflow](https://nvie.com/posts/a-successful-git-branching-model/) branching model:

| Branch | Purpose | Branches off | Merges into |
|--------|---------|--------------|-------------|
| `main` | Production-ready code. Every merge is a tagged release | — | — |
| `develop` | Integration branch for the next release | `main` | — |
| `feature/<issue>-<short-description>` | New features | `develop` | `develop` |
| `bugfix/<issue>-<short-description>` | Bug fixes | `develop` | `develop` |
| `chore/<issue>-<short-description>` | Maintenance: documentation, dependencies, CI | `develop` | `develop` |
| `release/<version>` | Release preparation (version bump, final fixes) | `develop` | `main` and `develop` |
| `hotfix/<issue>-<short-description>` | Urgent fixes for production | `main` | `main` and `develop` |

Never push directly to `main` or `develop`: every change, including hotfixes, goes through a pull request. `release/*` branches are created by the maintainers.

## 2. Branch Naming Convention

Use lowercase, hyphens and the number of the corresponding issue. For example:

* `feature/37-automatise-upload-of-versions`
* `bugfix/50-update-nasa-api-url`
* `chore/83-update-markdowns`

## 3. Issue Management

Before writing code, make sure an issue exists. If there is none, [create one](https://github.com/davidpob99/nasa-wallpaper/issues/new) describing the bug, feature or task.

Issues are classified with these labels:

* `bug`: something does not work as expected
* `feature`: new functionality or improvement
* `docs`: documentation changes
* `chore`: maintenance tasks

## 4. Step-by-Step Workflow

These steps are for changes based on `develop`. For a hotfix, use `main` instead.

1. **Fork the repository** on GitHub and clone your fork (maintainers can clone the repository directly):

   ```bash
   git clone https://github.com/<your-username>/nasa-wallpaper.git
   cd nasa-wallpaper
   ```

2. **Create your branch** from an up-to-date `develop`:

   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/12-my-new-feature
   ```

3. **Make your changes.** Write code, comments and documentation in British English, and add or update tests in `src/tests.rs` when the behaviour changes.

4. **Check your changes.** You need [Rust](https://www.rust-lang.org/) 1.95 or newer:

   ```bash
   cargo fmt --check
   cargo clippy --all-targets
   cargo test
   ```

5. **Commit and push** with clear and descriptive commit messages:

   ```bash
   git push -u origin feature/12-my-new-feature
   ```

6. **Open a pull request** against `develop` (or `main` for hotfixes).

   > Include `Closes #12` in the title or description, with the number of your issue. GitHub only closes issues automatically from the default branch, so issues fixed in `develop` may stay open until the change reaches `main`.

## 5. Pull Request Rules

Before a pull request is merged:

* It must be linked to an issue.
* The CI checks must pass. The SonarQube analysis is skipped for pull requests from forks.
* A maintainer must review contributions from other people.

Once it is merged, delete the branch to keep the repository clean.

## 6. Production Releases

Releases are prepared by the maintainers when `develop` is stable:

1. Create `release/<version>` from `develop`.
2. Update the version in `Cargo.toml`, `Cargo.lock` and the `VERSION` constant in `src/main.rs`.
3. Open a pull request from `release/<version>` to `main` and merge it.
4. Tag the merge commit on `main` as `v<version>` (e.g. `v2.1.3`) and push the tag. The CI workflow builds the binaries and attaches them to a draft GitHub release.
5. Wait until every CI build has finished, then review the draft and publish it. This starts the `Publish` workflow, which uploads the new version to [crates.io](https://crates.io/crates/nasa-wallpaper) and the [AUR](https://aur.archlinux.org/packages/nasa-wallpaper/). If one of the uploads fails, use "Re-run failed jobs" in the Actions tab.
6. Merge the release branch back into `develop`.

Hotfixes follow steps 2 to 6 from their `hotfix/*` branch.
