# rpt (development version)

* The documentation site is now built by the shared `altdoc-multiversion-docs.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of this package's own copy.
  One job builds the site with a token that can only read, and a second job deploys it.
  A pull request's preview is now removed when the pull request closes,
  the navbar shows the version beside the title,
  and a prerelease no longer gets a folder of its own on the site.

* The workflows now ask for only the permissions that they need.
  Apart from the Copilot setup, the checkout steps in this repository's own workflow files
  no longer store the job's token.
  A new check, `lint-workflows.yml`, fails a pull request that brings such a problem back.

* The `/document` and `/style` comment commands no longer run a pull request's code with a token that can write.
  One job runs the code with a token that can only read, and a second job pushes the changed files.
  The commands refuse a pull request from a fork, since the workflow's token cannot push there,
  and stop when the branch changes while they run.

* The workflows now name each action from outside the lab by its full commit,
  with the version in a comment, so an action's owner cannot change the code that they run.

* The documentation check (`R-check-docs.yml`) now calls the shared `check-extra.yml` workflow
  in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) instead of carrying its own copy.
  It checks the same files as before.

* Added a `check-caller-permissions` workflow.
  It fails when a job calls a `Morrison-Lab/gha` reusable workflow without granting the permissions
  that the called workflow's jobs request.
  GitHub rejects such a call at startup with no log.
  The workflow runs on pull requests that change workflow files, on pushes to `main`, and on manual dispatch.

* `.github/scripts/apply-rulesets.sh` now compares each existing ruleset with
  its file before updating it. It leaves a matching ruleset alone, and for one
  that differs it prints a diff and changes nothing unless run with `--yes`,
  so it can no longer silently drop rules added in the GitHub UI (#228).
  `.github/rulesets/README.md` now describes the current ruleset.

* `.github/rulesets/main.json` now matches the live `main` ruleset, plus Copilot
  review: it adds the CodeQL code-scanning and code-quality rules and the
  organization-admin bypass, and maintainer roles keep `always` bypass.
  Before this, running `.github/scripts/apply-rulesets.sh` would have dropped
  CodeQL gating and the admin bypass from the live ruleset (#228).

* `R-CMD-check.yaml` now calls the shared `r-cmd-check.yml` workflow in
  [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) at `@v3` instead of
  carrying its own copy, with the same matrix, container, Quarto, Julia, and
  submodule setup.
  Its check names gain an `R-CMD-check / ` prefix, so the required checks in
  `.github/rulesets/main.json` are renamed to match.

* `check-spelling.yaml` now calls the shared `spellcheck.yml` workflow in
  [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) at `@v3` instead of
  `insightsengineering/r-spellcheck-action`.
  The required check is renamed to `Spellcheck / spellcheck`
  in `.github/rulesets/main.json`.

* `lint-changed-files.yaml` now calls the shared `lint-changed-files.yml`
  workflow in [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) at `@v3`
  instead of carrying its own copy, still with `.lintr.R` as the config.
  The required check is renamed to `lint-changed-files / lint-changed-files`
  in `.github/rulesets/main.json`.

* `news.yaml` now calls the shared `check-news.yml` workflow in
  [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) at `@v3` instead of
  carrying its own copy.
  Pull requests from Dependabot are now exempted by a `no changelog` label that
  `.github/dependabot.yml` applies, rather than by a check on the PR author.
  The required check is renamed to `Check-Changelog / Check Changelog Action`
  in `.github/rulesets/main.json`.

* A new `check-links.yml` workflow checks the links in the package's Markdown,
  R Markdown, Quarto and R files, `DESCRIPTION` and the altdoc site
  configuration with `lychee`, through the
  shared `check-links.yml` workflow in
  [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) at `@v3`.
  It runs on pull requests, on pushes to `main`, and weekly.
  Its first run found four links to the retired `ucd-serg.github.io/rpt` site,
  in `README.Rmd` and two vignettes, and two more were in the site's
  Versions menu in `altdoc/quarto_website.yml`;
  they now point at `morrison-lab.github.io/rpt`.

* `test-coverage.yaml` now calls the shared `test-coverage.yml` workflow in
  [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha) at `@v3` instead of
  carrying its own copy.
  Coverage and test results still go to Codecov.

* `claude-code-review.yml` now grants `checks: read` to the shared review workflow in
  [`Morrison-Lab/gha`](https://github.com/Morrison-Lab/gha),
  which `@v3` requires; without it every review run failed at startup.

* The `callouty-theorem` Quarto extension, copied into the repository, is now version 1.4.2,
  under `altdoc/_extensions/Morrison-Lab/`, matching `lds`.
  In HTML output, the callout titles of numbered divs now carry the theorem number, such as "Example 1 (A first example)".

* `.github/scripts/apply-rulesets.sh` now treats an existing `protect-default-branch` ruleset
  (the shared base ruleset in `Morrison-Lab/ai-config`) as the same ruleset as `main`,
  so a repo that already has it is updated in place rather than given a second one.

* Removed the `summary.yml` workflow that summarized new issues,
  because the inference endpoint it called is retired
  ([`gha#1133`](https://github.com/Morrison-Lab/gha/issues/1133) tracks a replacement).

* `R CMD check` no longer reports the `vignettes/macros/.claude` directory of the `macros` submodule as a hidden directory.

* The documentation check no longer fails when a newer `roxygen2` only rewrites
  the `Config/roxygen2/version` or `RoxygenNote` field in `DESCRIPTION`.
  It still fails on any other change to `DESCRIPTION`, `NAMESPACE`, or `man/`.

* Added `AGENTS.md`, which points AI coding agents to the shared lab rules in [`Morrison-Lab/ai-config`](https://github.com/Morrison-Lab/ai-config), and registered the `Morrison-Lab` plugin marketplace in the existing `.claude/settings.json`; both are excluded from the package build.

* The `news.yaml` check now also runs on pull requests that change only workflow files.
  The branch rules require it to report a status,
  and a skipped workflow never reports,
  so those pull requests could not merge.

- Switch altdoc dependency from `d-morrison/altdoc@recursive-qmd-search`
  to `d-morrison/altdoc@main` (268 commits ahead, 0 behind).

- Contributing docs now ask for screenshots of the rendered documentation
  site on pull requests that change it, preferring a link into the PR-preview
  deployment over a local capture, and repair an unbalanced code fence that
  was making several sections of `.github/copilot-instructions.md` render as
  a code block (#43).

- `_docs_base_url()` in the version dropdown generator
  (`.github/scripts/generate_version_dropdown.py`) now warns on `stderr` when
  it falls back to the hard-coded `https://d-morrison.github.io/rpt/` default
  (no `DOCS_BASE_URL` or GitHub repository metadata available), so a fork
  running the script locally is told its dropdown links may point at the
  wrong site instead of silently generating incorrect links (#164).
- Installed the `coatless-quarto/custom-callout` and `d-morrison/revealjs-html-links`
  Quarto extensions (ported from `d-morrison/qwt` and `d-morrison/rme`) and wired
  `coatless-quarto/custom-callout` into the docs site's `callouty-theorem` filter
  chain so theorem/example/proof callouts get distinct colors. Also switched every
  `callouty-theorem` type to `override-title: true`, since `false` rendered a bare
  callout title like `Exm` instead of a readable label — now every type shows its
  English name plus the heading text, e.g. `Example (A first example)` (#168).
- Enabled Quarto's `lightbox: true` (click-to-zoom images) site-wide for HTML
  docs (`altdoc/quarto_website.yml`) and for vignette/article RevealJS decks
  (`vignettes/_metadata.yml`), matching `d-morrison/qwt` and `d-morrison/rme`
  (#168).
- Bumped the development version to `1.0.2.9000` after the `v1.0.2` release so
  `/dev/` docs stay labeled with the live development version.
- Fixed README/site badges for this fork by pointing badge URLs at
  `d-morrison/rpt`, removing fork-invalid CodeFactor/CRAN badges, and updating
  package URLs in `DESCRIPTION` (#160).
- Released `v1.0.2` to validate multiversion documentation deployment,
  including stable `/`, development `/dev/`, and versioned release docs
  (`/v1.0.2/`) (#161).

- Every CI workflow job now sets a `timeout-minutes` cap of at most 50, so a
  runaway or hung job can no longer tie up a runner indefinitely. The convention
  is documented in `.github/copilot-instructions.md` (#75).
- On PR-preview builds, the navbar GitHub icon now links to the PR conversation
  page, and "Edit this page" / "View source" resolve to the correct fork and
  branch. Man-page "View source" links now point at the committed `.Rd` source
  file rather than the build-time-generated `.qmd` file (#136).
- Docs deployment now uses versioned directories for stable/development docs (`/latest-tag/`,
  `/dev/`, and release tags like `/v1.2.3/`), and publishes a root landing-page
  redirect in the same style as `r-pkgdown-multiversion` (#158).
- The "Report an issue" documentation link now always points at the
  repository's main issues page, including on PR previews (where it previously
  followed the rewritten `repo-url`).

- Added a committed Claude Code configuration (`.claude/`) and a `CLAUDE.md`
  guidance file, so packages created from this template inherit slash commands,
  safe execution permissions, and a PR-review skill out of the box.
- Added a Dependabot configuration (`.github/dependabot.yml`) that keeps the
  `macros` git submodule and the pinned GitHub Actions in `.github/workflows/`
  up to date automatically: Dependabot opens a PR whenever the submodule
  advances or a newer action release is available, so packages created from
  this template inherit hands-off submodule and action bumps.
- Updated README to cover new template features:
  - Working examples for `example_function()` and `calculate_summary()`
  - Multi-format Quarto vignettes/articles (HTML, RevealJS slides, DOCX)
  - `slidebreak` shortcode for RevealJS, PowerPoint, and Beamer slide decks
  - Mathematical notation in roxygen2 (`\eqn{}`, `\deqn{}`)
  - Preinstalled Quarto extensions (`div-anchors`, `equation-anchors`, `callouty-theorem`)
  - LaTeX macro submodule at `vignettes/macros/`
  - Package structure visualization article using `foodwebr`

- Updated the docs workflow for altdoc multiversion deployment inspired by
  `etiennebacher/jarl`: pushes to `main` now deploy documentation to `/dev/`,
  while releases deploy stable documentation to `/`.

- Enhanced the docs site version dropdown to show version numbers: the current
  release is labeled with its tag (e.g., `v1.0.0 (stable)`), the development
  version is labeled with its `DESCRIPTION` version (e.g., `0.0.0.9017 (dev)`),
  and a "Previous versions" section lists all older release tags with links to
  their archived docs. Releases are now also deployed to a versioned subdirectory
  (e.g., `/v1.0.0/`) so prior docs remain accessible after new releases.

- Fixed LaTeX macros appearing as visible raw text on the documentation website (#111) by moving the `macros` git submodule to `vignettes/macros/`, which includes it in the package tarball and makes it available in both vignettes (R CMD check) and articles (altdoc) via a simple `{{< include macros/macros.qmd >}}` shortcode; Quarto/pandoc expands the macro definitions at compile time

* Extended `slidebreak` shortcode to support all slide deck formats (RevealJS, PowerPoint, Beamer) by checking for `revealjs`, `pptx`, and `beamer` formats explicitly (#103)
* Added demonstration of mathematical notation in roxygen2 comments using cross-format compatible syntax (`\eqn{}`, `\deqn{}`)
* Installed Quarto extensions for enhanced documentation: `d-morrison/div-anchors` (permalink anchors for theorem/proof divs), `d-morrison/equation-anchors` (permalink anchors for equations), and `sun123zxy/callouty-theorem` (render theorems as callout blocks). Added callouty-theorem YAML settings based on `d-morrison/rme`.
* Added package structure visualization article using foodwebr to demonstrate function dependencies and call graphs
* Created layered helper function architecture for realistic foodwebr demonstrations
* Added `calculate_summary()` function for computing summary statistics

* Switched from pkgdown to altdoc for documentation generation. Now using Quarto Website for documentation with native math equation support via MathJax.
* Removed pkgdown-specific configurations and workflows.
* Retained RevealJS multi-format support for Quarto vignettes and articles.
* Fixed index page rendering by switching from `index.md` to `index.qmd` to properly process Quarto include directive (#58)
* Switched from `pkgdown` to `altdoc` (#45)
* Updated lintr configuration to match serodynamics reference with enhanced linter rules
* PR preview comments now use `recreate: true` to ensure they always appear at the bottom of the PR conversation, preventing them from being hidden in collapsed sections (#31)

* Added RevealJS presentation format for Quarto vignettes and articles in pkgdown documentation. HTML pages now display an "Other Formats" section with links to slide versions (#29)

# rpt 0.0.0.9000

* Initial development version
