<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/oxleaf/cms/main/docs/brand/oxleaf-logo-dark.svg">
    <img src="https://raw.githubusercontent.com/oxleaf/cms/main/docs/brand/oxleaf-logo.svg" alt="Oxleaf" width="260">
  </picture>
</p>

<h3 align="center">What this repository is, in one line.</h3>

<p align="center">
  <a href="https://oxleaf.dev">Website</a> ·
  <a href="https://github.com/oxleaf/cms">Oxleaf CMS</a> ·
  <a href="https://github.com/oxleaf/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/oxleaf/REPOSITORY/issues/new/choose">Report an issue</a>
</p>

<p align="center">
  <a href="https://github.com/oxleaf/REPOSITORY/actions/workflows/ci.yml"><img src="https://github.com/oxleaf/REPOSITORY/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-4A2416" alt="MIT license"></a>
</p>

## Set up this repository

A new Oxleaf repository starts from this template. Remove this section when every step is done.

Building a website? The [site starter](https://github.com/oxleaf/cms/tree/v0.1.0-alpha.5/fixtures/starter)
is part of the CMS workspace. [Oxleaf 0.1.0-alpha.5](https://github.com/oxleaf/cms/releases/tag/v0.1.0-alpha.5)
uses Laravel Rust `0.4.0`. For Inertia, install `@oxleaf/core` and either `@oxleaf/vue` or
`@oxleaf/react` at the same version as the `oxleaf` crate.

1. Replace `REPOSITORY` in this file and in `AGENTS.md` with the repository's name, and write the
   line under the logo and the first paragraph of `AGENTS.md`.
2. Add `.github/workflows/ci.yml`, named "CI", in the style of the core's
   [`ci.yml`](https://github.com/oxleaf/cms/blob/main/.github/workflows/ci.yml): actions pinned to a
   commit, `permissions: contents: read`, `concurrency`, `ubuntu-24.04`, and for Rust the
   toolchain of `rust-toolchain.toml` and a job "Dependencies" with `cargo deny check advisories`
   and `cargo audit`. Put its commands under "Checks" in `AGENTS.md`.
   `.github/dependabot.yml` keeps the pinned actions up to date.
3. Install the skills of the [standard set](https://github.com/oxleaf/skills#the-standard-set)
   that fit; `git-conventions` is already here. A third-party skill gets its license notice in
   `.agents/skills/NOTICE.md`.
4. On GitHub, the settings of the other repositories: merge commits only, "Automatically delete
   head branches", and a ruleset for `main` that blocks deletion and force pushes and requires a
   pull request with green CI and the approval of a code owner, with a bypass for repository
   admins. A repository with releases also gets the ruleset for `v*` tags. Copy the labels with
   `gh label clone oxleaf/skills --force`. A new public repository gets secret scanning, push
   protection and private vulnerability reporting from the organization's defaults.
5. Once the package is published, add its version badge next to the CI badge.

`main` is the only long-lived branch; work happens on short-lived `feature/`, `fix/` and `chore/`
branches, and releases are SemVer tags on `main`. The contributing guide, the security policy, the
issue forms and the pull request template come from [`oxleaf/.github`](https://github.com/oxleaf/.github).
Add a file of your own only when this repository needs a different one.

## License

[MIT](LICENSE)
