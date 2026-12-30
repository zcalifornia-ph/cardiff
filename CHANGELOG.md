# Changelog

Status: pre-alpha; `UNIT-001` is complete and the repository currently contains QR-directive rendering, deterministic/Unicode rendering clarification work, normalized reference-evidence comparison, fail-fast unknown-template-placeholder rejection, initial GitHub Actions validation/release automation, and normalized tracked-source attribution headers.

## Unreleased

### Added or Changed
- Fixed JSON and YAML requests silently keeping the last value of a repeated key (#67). Remove duplicate keys before submitting a request. Validation now returns a `contract_error` for each affected field path.
- Fixed XeLaTeX rendering failing with `I can't find file` whenever the system temp directory path contains `~`, as Windows 8.3 short paths such as `C:\Users\RUNNER~1\AppData\Local\Temp` do. `XeLaTeXAdapter` in `cardiff/src/cardiff/rendering/tex.py` now runs `xelatex` inside its temporary directory and passes a bare file name, so TeX no longer parses the temp path. Added the regression test `test_xelatex_compiles_when_the_temp_directory_contains_a_tilde`.
- Updated `.github/workflows/ci.yml` so the test job runs on `windows-latest` as well as `ubuntu-latest`, for Python `3.12` and `3.13`, with bash as the job's default shell. The Windows-only `test_windows_drive_relative_paths_are_rejected` contract test now runs in CI instead of being skipped (#46).
- Updated `.github/workflows/ci.yml` so the test job installs XeLaTeX (TeX Live `texlive-xetex` on Ubuntu, MiKTeX on Windows) and fails early, with the full XeLaTeX log, if a minimal document does not compile. The three `test_bundled_template_compiles_with_xelatex` cases now run in CI instead of being skipped.
- Updated the rendering and CLI tests that render successful PDFs so they write to pytest's `tmp_path` instead of overwriting the tracked samples in `cardiff/tests/fixtures/approved-samples/business-card/`. A sample left open in a PDF viewer, which locks the file on Windows, no longer breaks a local test run.
- Updated `CONTRIBUTING.md` Verification Notes with the CI OS matrix, the XeLaTeX install, and the current suite baseline: `tests/contract` `50 passed, 1 skipped` (`51 passed` on Windows), `tests/rendering` `46 passed` (`42 passed, 4 skipped` without `xelatex`), and `tests/cli` `19 passed`.

### For Deletion
- None from this change.

## v0.1.7

### Added or Changed
- Advanced the root public release markers from `v0.1.6` to `v0.1.7` in `README.md` and `REQUIREMENTS.md`.
- Updated `cardiff/pyproject.toml` so the package metadata and tag-gated release workflow remain aligned at `0.1.7`.
- Normalized the required attribution/license header block across the tracked Python files that were still missing it, including `cardiff/src/cardiff/paths.py`, the rendering package modules, and the rendering test modules.
- Updated `README.md` so the repo-level project summary, repository layout, and latest versioned-doc reference all call out the attribution-normalization release.
- Updated `CONTRIBUTING.md` so future Python-source edits preserve the required attribution header and the release-tag example stays aligned to the current package version.
- Added `docs/version-0-1-7-docs.md` with the detailed release notes for this attribution-normalization and release-doc alignment update.
- Verified the targeted suite baseline for the current repo state: `tests/contract` passes (`9`), `tests/rendering` passes (`25`), and `tests/cli` passes (`14`).

### For Deletion
- `cardiff/tests/fixtures/approved-samples/business-card/.cardiff-qr/` generated QR work directory from non-deterministic rendering runs.
- `cardiff/tests/fixtures/approved-samples/business-card/_directive-work/` generated QR directive test work directory.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-uxq_h5e2/` inaccessible temporary QR directory left behind by an earlier run.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-xymbgoy7/` inaccessible temporary QR directory left behind by an earlier run.
- `cardiff/tests/fixtures/tmp5jdz_7bl/` orphaned temporary test directory left behind by an earlier failed cleanup attempt.
- `cardiff/tests/fixtures/tmpr9v8b8nh/` orphaned temporary test directory left behind by an earlier failed cleanup attempt.
- `cardiff/pytest-cache-files-6m2fab6s/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-73ljzvxn/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-a6saqzj0/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-cucgfg1_/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-itctf5rq/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-iusr931u/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-qyz2mto6/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/pytest-cache-files-r82e4azx/` temporary pytest cache directory that is currently permission-denied in this workspace.
- `cardiff/tmpgremi45_/` orphaned temporary project-root directory left behind by an earlier failed cleanup attempt.
- `cardiff/tmpn4v7ks5z/` orphaned temporary project-root directory left behind by an earlier failed cleanup attempt.
- `tmphk9u2kf5/` orphaned temporary root directory.

## v0.1.6

### Added or Changed
- Advanced the root public release markers from `v0.1.5` to `v0.1.6` in `README.md` and `REQUIREMENTS.md`.
- Added `.github/workflows/ci.yml` so pushes and pull requests targeting `main` or `rev` now run the targeted contract, rendering, and CLI suites across Python `3.12` and `3.13`, with cleanup patterns that match Cardiff's actual transient test directories.
- Added `.github/workflows/release.yml` so pushed `v*` tags now validate `cardiff/pyproject.toml` version metadata, rerun the targeted suites, build distributions, and publish only after those gates pass.
- Updated `cardiff/pyproject.toml` so the distribution metadata now uses `cardiff-cli` and the in-tree package version is aligned to `0.1.6` while preserving the `cardiff` console entrypoint.
- Updated `README.md`, `REQUIREMENTS.md`, and `CONTRIBUTING.md` so the public docs now reflect the current CI/release workflows, the `cardiff-cli` distribution name, and the fact that `main` and `rev` are both valid integration targets under the current automation.
- Added `docs/version-0-1-6-docs.md` with the detailed release notes for this CI/release automation and metadata-alignment update.
- Verified the targeted suite baseline for the current repo state: `tests/contract` passes (`9`), `tests/rendering` passes (`25`), and `tests/cli` passes (`14`).

### For Deletion
- `cardiff/tests/fixtures/approved-samples/business-card/.cardiff-qr/` generated QR work directory from non-deterministic rendering runs.
- `cardiff/tests/fixtures/approved-samples/business-card/_directive-work/` generated QR directive test work directory.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-*/` inaccessible temporary QR directories left behind by earlier runs.
- `cardiff/tests/fixtures/tmp5jdz_7bl/` orphaned temporary test directory left behind by an earlier failed cleanup attempt.
- `cardiff/tests/fixtures/tmpr9v8b8nh/` orphaned temporary test directory left behind by an earlier failed cleanup attempt.
- `cardiff/pytest-cache-files-*/` temporary pytest cache directories that are currently permission-denied in this workspace.
- `cardiff/tmpgremi45_/` orphaned temporary project-root directory left behind by an earlier failed cleanup attempt.
- `cardiff/tmpn4v7ks5z/` orphaned temporary project-root directory left behind by an earlier failed cleanup attempt.
- `tmphk9u2kf5/` orphaned temporary root directory.

## v0.1.5

### Added or Changed
- Advanced the root public release markers from `v0.1.4` to `v0.1.5` in `README.md` and `REQUIREMENTS.md`.
- Added unknown-template-placeholder failure detection in `cardiff/src/cardiff/rendering/pipeline.py` so unresolved template placeholders now fail with `template_placeholder_unknown` instead of silently rendering as empty strings.
- Added `RenderFailureClass.TEMPLATE_PLACEHOLDER_UNKNOWN` in `cardiff/src/cardiff/rendering/models.py` to give callers a stable failure taxonomy for this render error.
- Strengthened `cardiff/tests/rendering/test_pipeline.py` so placeholder-regression coverage uses isolated temp template files and explicitly proves compilation never starts when unknown placeholders are present.
- Updated `cardiff/docs/render-pipeline.md`, `cardiff/docs/cli-quickstart.md`, and `cardiff/docs/template-authoring.md` so the public rendering contract now documents placeholder validation and the approved placeholder boundary.
- Updated `CONTRIBUTING.md` so template-related test changes now explicitly require fail-fast unknown-placeholder coverage and acknowledge the current targeted verification baseline.
- Added `docs/version-0-1-5-docs.md` with the detailed release notes for this placeholder-validation and documentation-alignment update.
- Verified the targeted suite baseline for the current repo state: `tests/contract` passes (`9`), `tests/rendering` passes (`25`), and `tests/cli` passes (`14`).

### For Deletion
- `cardiff/tests/fixtures/approved-samples/business-card/.cardiff-qr/` generated QR work directory from non-deterministic rendering runs.
- `cardiff/tests/fixtures/approved-samples/business-card/_directive-work/` generated QR directive test work directory.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-*/` inaccessible temporary QR directories left behind by earlier runs.
- `cardiff/tests/fixtures/tmp5jdz_7bl/` orphaned temporary test directory left behind by an earlier failed cleanup attempt.
- `cardiff/tests/fixtures/tmpr9v8b8nh/` orphaned temporary test directory left behind by an earlier failed cleanup attempt.
- `cardiff/pytest-cache-files-*/` temporary pytest cache directories that are currently permission-denied in this workspace.
- `cardiff/tmpgremi45_/` orphaned temporary project-root directory left behind by an earlier failed cleanup attempt.
- `cardiff/tmpn4v7ks5z/` orphaned temporary project-root directory left behind by an earlier failed cleanup attempt.
- `tmphk9u2kf5/` orphaned temporary root directory.

## v0.1.4

### Added or Changed
- Advanced the root public docs and requirements snapshot from `v0.1.3` to `v0.1.4`, including the current README status line and versioned-doc references.
- Replaced ignored-environment-path setup examples in `README.md` with a generic `venv` example so the public quickstart no longer references ignored local environment paths.
- Normalized render evidence so manifest fingerprints come from parsed manifest JSON and request fingerprints come from canonical request payloads without source metadata, which keeps approved evidence portable across checkout paths and line endings.
- Added rendering determinism coverage that would fail if source metadata or manifest line endings start affecting normalized evidence again.
- Refreshed `cardiff/tests/fixtures/approved-samples/business-card/reference-evidence.json` to the new normalized manifest/request fingerprints and restored the CLI reference-comparison path to exit code `0`.
- Updated `cardiff/docs/render-pipeline.md`, `cardiff/docs/cli-quickstart.md`, `CONTRIBUTING.md`, and `REQUIREMENTS.md` to document the normalized evidence contract and current verification baseline.
- Added `docs/version-0-1-4-docs.md` with the detailed release notes for this evidence-portability and root-doc alignment update.
- Verified the targeted suite baseline for the release snapshot: `tests/contract` passes (`9`), `tests/rendering` passes (`23`), and `tests/cli` passes (`14`).

### For Deletion
- `cardiff/tests/fixtures/approved-samples/business-card/.cardiff-qr/` generated QR work directory from non-deterministic rendering runs.
- `cardiff/tests/fixtures/approved-samples/business-card/_directive-work/` generated QR directive test work directory.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-*/` inaccessible temporary QR directories left behind by earlier runs.
- `cardiff/pytest-cache-files-*/` temporary pytest cache directories that are currently permission-denied in this workspace.
- `tmphk9u2kf5/` orphaned temporary root directory.

## v0.1.3

### Added or Changed
- Reconciled the root release markers by normalizing the previous top `CHANGELOG.md` block into `v0.1.2` and advancing the public `README.md` version/docs references to `v0.1.3`.
- Clarified in `README.md` that `xelatex` is recommended for Unicode-safe local rendering and that the deterministic fallback is only suitable for ASCII-only preview/title text.
- Expanded `cardiff/tests/rendering/test_pipeline.py` coverage so deterministic mode fails clearly for non-ASCII `full_name`, `role`, `organization`, `address_lines`, and template-title inputs.
- Updated `cardiff/docs/render-pipeline.md` to document the ASCII-only limit of `DeterministicTeXAdapter` and to direct Unicode-safe local rendering to `XeLaTeXAdapter`.
- Refreshed `cardiff/tests/fixtures/approved-samples/business-card/qr-evidence-stability.pdf` in the approved sample set alongside the rendering test changes.
- Verified the targeted suite baseline for the current repo state: `tests/contract` passes (`8`), `tests/rendering` passes (`21`), and `tests/cli` currently has one failing reference-comparison test (`11` passed, `1` failed) because `reference-evidence.json` fingerprints are stale.
- Added `docs/version-0-1-3-docs.md` with the detailed release notes for this deterministic-rendering clarification update.

### For Deletion
- `cardiff/tests/fixtures/approved-samples/business-card/.cardiff-qr/` generated QR work directory from non-deterministic rendering runs.
- `cardiff/tests/fixtures/approved-samples/business-card/_directive-work/` generated QR directive test work directory.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-*/` inaccessible temporary QR directories left behind by earlier runs.
- `cardiff/pytest-cache-files-*/` temporary pytest cache directories that are currently permission-denied in this workspace.
- `tmphk9u2kf5/` orphaned temporary root directory.

## v0.1.2

### Added or Changed
- Reconciled the root public docs with the current repo state, including the checked-in QR directive/rendering additions and the latest verification caveats.
- Updated `README.md` so it now documents `segno`-backed QR preprocessing, the expanded rendering test surface, and a Windows-friendly virtual-environment activation flow.
- Updated `CONTRIBUTING.md` so contributors refresh directive coverage and reference evidence when template, approved-request, or deterministic-output behavior changes.
- Recorded the current verification reality of the checked-in tree: `tests/contract` passes (`8` tests), `tests/rendering` passes (`16` tests), and `tests/cli` currently has one failing reference-comparison test because `cardiff/tests/fixtures/approved-samples/business-card/reference-evidence.json` is stale relative to the current manifest and request fingerprints.
- Documented that broad `python -m pytest tests -q -p no:cacheprovider` collection can fail until temporary QR work directories under `cardiff/tests/fixtures/approved-samples/business-card/` are cleaned.

### For Deletion
- `cardiff/tests/fixtures/approved-samples/business-card/.cardiff-qr/` generated QR work directory from non-deterministic rendering runs.
- `cardiff/tests/fixtures/approved-samples/business-card/_directive-work/` generated QR directive test work directory.
- `cardiff/tests/fixtures/approved-samples/business-card/cardiff-qr-*/` inaccessible temporary QR directories left behind by earlier runs.
- `cardiff/pytest-cache-files-*/` temporary pytest cache directories that are currently permission-denied in this workspace.
- `tmphk9u2kf5/` orphaned temporary root directory.

## v0.1.1

### Added or Changed
- Refreshed `README.md` so its public structure aligns more closely with the repository's standard project-doc layout while preserving the existing Cardiff-specific product, roadmap, and contact content.
- Added root README badges, action links, a table of contents, `Built With` badges, back-to-top anchors, and contributor-facing footer sections.
- Updated the current public documentation line from `v0.1.0` to `v0.1.1` in `README.md`, `REQUIREMENTS.md`, and `cardiff/pyproject.toml` for version coherence.
- Added `docs/version-0-1-1-docs.md` with the full documentation-release notes for this README refresh.

### For Deletion
- `cardiff/__pycache__/` generated Python bytecode cache directory.
- `cardiff/src/cardiff.egg-info/` editable-install metadata directory.
- `cardiff/src/cardiff/**/__pycache__/` generated package bytecode cache directories.
- `cardiff/tests/**/__pycache__/` generated test bytecode cache directories.
- `cardiff/**/*.pyc` generated Python bytecode files currently present in the source and test trees.

## v0.1.0

### Added or Changed
- Promoted the public release line from `v0.0.4` to `v0.1.0` now that `UNIT-001` is complete and the CLI MVP is in place.
- Added root `REQUIREMENTS.md` as the public requirements snapshot for the current implementation scope, acceptance baseline, and post-`UNIT-001` roadmap.
- Added `docs/version-0-1-0-docs.md` with milestone-level release notes for the completed `UNIT-001` baseline.
- Updated `README.md`, `CONTRIBUTING.md`, and `SECURITY.md` to align with `v0.1.0` and remove public references to ignored internal workflow paths.

### For Deletion
- None from this task context (documentation and package-metadata alignment only).

## v0.0.4

### Added or Changed
- Completed `UNIT-001 / BOLT-001C` and marked `UNIT-001` complete in the project requirements baseline.
- Added the first CLI operator flow in `cardiff/src/cardiff/cli.py` with `validate` and `render` commands, structured JSON status output, stable exit codes, deterministic-mode support, and optional reference-evidence comparison.
- Added shared entry paths for the CLI through `cardiff/src/cardiff/__main__.py`, the `cardiff` console script in `cardiff/pyproject.toml`, and the source-checkout bootstrap file `cardiff/cardiff.py`.
- Added command-level CLI coverage in `cardiff/tests/cli/test_cli.py` plus the negative fixture `cardiff/tests/fixtures/requests/invalid-request-missing-email.yaml`.
- Added operator documentation in `cardiff/docs/cli-quickstart.md`.
- Refreshed `cardiff/tests/fixtures/approved-samples/business-card/reference-evidence.json` so deterministic CLI comparison now matches the approved request fingerprint.
- Updated `README.md` from `v0.0.3` to `v0.0.4` and realigned the root project summary, current capability list, getting-started flow, and roadmap to the landed CLI surface.
- Updated `CONTRIBUTING.md` so contributors now maintain CLI docs/tests when they change command behavior.
- Added `docs/version-0-0-4-docs.md` with the full version-level implementation notes beyond this changelog.

### For Deletion
- Local Python cache files and editable-install metadata generated during validation runs.

## v0.0.3

### Added or Changed
- Implemented `UNIT-001 / BOLT-001B`, adding the shared render pipeline, manifest-driven template resolution, and deterministic evidence generation.
- Added the approved `business-card` template package under `cardiff/src/cardiff/templates/business-card/`.
- Added rendering tests, approved sample fixtures, and `cardiff/docs/render-pipeline.md`.
- Updated `README.md` from `v0.0.2` to `v0.0.3` to reflect the landed render baseline.

### For Deletion
- Local Python cache files or editable-install metadata generated during development should stay out of commits.

## v0.0.2

### Added or Changed
- Added the nested Python project under `cardiff/` with package metadata, a public package surface, and the first reusable implementation baseline.
- Implemented `UNIT-001 / BOLT-001A`, covering the canonical render contract, validation rules, sanitization hooks, and stable validation issue classes.
- Added contract-focused tests and fixtures under `cardiff/tests/contract/` and `cardiff/tests/fixtures/`.
- Added `cardiff/docs/validation-contract.md` and realigned the root docs to the actual Cardiff implementation baseline.

### For Deletion
- Local Python cache files generated during development should stay out of commits.

## v0.0.1

### Added or Changed
- Established the initial Cardiff repository bootstrap and public documentation baseline.
- Defined the project direction around standardized, print-ready business-card rendering from structured input.
- Prepared the repo for the nested Python implementation that landed in `v0.0.2`.

### For Deletion
- None from this task context (bootstrap-only baseline).
