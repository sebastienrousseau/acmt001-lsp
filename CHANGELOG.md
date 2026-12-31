# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- A manual page, `acmt001-lsp(1)`. `make man` generates it from the
  parser of the command line, with `scripts/gen_cli_docs.py`; what the
  parser does not know (exit status, examples) is in
  `scripts/man_pages.py`. A test compares the page with `--help`, in both
  directions.
- `GNUmakefile`: `make install` and `make uninstall` with `PREFIX` and
  `DESTDIR` for the launcher and its page, as in pain001. `make man-check`,
  run in CI, installs into an empty folder and fails when a program has
  no page or `man` gives a warning.
- `acmt001-lsp --help` and `--version`: they used to start the server.

### Changed

- With GNU make, `make install` is now the Unix install. For the CI
  environment in `.venv`, use `make -f Makefile install`.
- An unknown option now ends the server with status 2. Before, it
  ignored its whole command line. `--stdio`, which some editors pass, is
  accepted.
- Dependency updates folded from Dependabot (#48 to #52, #54, #55) into
  `requirements/`: opentelemetry-api 1.46.2 (runtime), mypy 2.5.0 and
  ruff 0.17.8 (CI), filelock 4.7.0, urllib3 2.8.1 and docutils 0.23.2
  (audit and build), and the action pins.
- The shared suite conformance file is split by theme into
  `tests/test_suite_conformance.py` (versioning, the coverage gate, the
  Python floor) and `tests/test_suite_conformance_tooling.py` (shipped
  files, toolchain, CI), each within the 500-line file ceiling and each
  with its own canonical stamp. Every assertion is unchanged;
  `_dev_spec` is split into helpers to bring it under the complexity
  ceilings, and a new check fails if either file goes missing.
- The copy also catches up with the canonical one: the release-workflow
  check accepts a published GitHub release as well as a tag push, and
  the scheduled-check test matches `pypi` as a bare word rather than
  the `pypi.org` hostname, which CodeQL read as URL sanitisation.
- Dependency updates folded from Dependabot (#25, #28, #31, #34, #36):
  anyio 4.16.0 and certifi 2026.11.20 (both floored in the
  `requirements/*.in` that name them), packaging 26.4, ruff 0.17.6 and
  complexipy 9.0.0 (range widened to `<10` in `pyproject.toml` and
  `requirements/ci.in`). complexipy 9 scores cognitive complexity
  differently, so `compare()` in `scripts/check_complexity.py` is split
  in two to stay within the ceiling.

### Security

- `docutils >= 0.23.1` in the build tree: earlier releases have
  GHSA-c3cf-rq9c-2hg9 and GHSA-v94f-35v7-v735.
- `requirements/audit.in` floors `filelock >= 4.3.0` and
  `requirements/audit.txt` locks 4.3.3 (it pinned 4.2.4), so none of the
  30 filelock advisories published on 2026-12-04 (GHSA-jcf5-mpj4-xfg8
  and 29 others, all fixed in 4.3.0) can resolve. Only filelock moved.

## [0.0.15] - 2026-10-29

Ships with the acmt001 suite at `0.0.15`, after the core. The suite's
manuals move to Sphinx 9; this server has no manual of its own, so it
changes only in its version and its core floor.

### Changed

- Requires `acmt001 >= 0.0.15, < 1` in `pyproject.toml` and
  `requirements/runtime.in`.

## [0.0.14] - 2026-10-27

The suite moves to Python 3.11 and ships `0.0.14` together, core
first: this release requires `acmt001` 0.0.14.

### Security

- **`acmt001` is floored at `>=0.0.14,<1`**, the core release this one
  ships with, in `pyproject.toml` and `requirements/runtime.in`;
  `runtime.txt`, `ci.txt` and `fuzz.txt` pin it at 0.0.14.
- `requirements/audit.txt`, the Security workflow's pip-audit
  environment, is compiled for Python 3.12, the only Python that installs
  it, and floors `filelock` at `>=4.2.1` (GHSA-9vhv-jxww-xfm5,
  GHSA-567q-5qvw-pf92, GHSA-v4x8-3wr5-3wq8). The Python 3.10 split had
  pinned `filelock 4.1.0`; 4.2.1 needs Python 3.11.

### Removed

- **Python 3.10 is no longer supported; the floor is 3.11**, a decision
  taken for the whole `acmt001` suite, which now shares one floor
  (`acmt001-mcp` moved first, when Hypothesis 6.170.12 stopped
  resolving on 3.10). `pyproject.toml` declares
  `python = ">=3.11,<4.0"` (and the classifiers Poetry derives from
  it), ruff, black and mypy target 3.11, the CI test matrix runs 3.11
  to 3.14, and `make pip-compile` compiles for 3.11. The `tomli`
  backport is gone from the dev group and `requirements/ci.in`, and
  `scripts/check_suite_consistency.py` imports the stdlib `tomllib`
  directly. `requirements/ci.txt`, `runtime.txt` and `build.txt` are
  recompiled for 3.11, which only removes the 3.10 forks: no pin for
  3.11 or newer moves. The README, `CONTRIBUTING.md`, the quickstart
  and the examples state the new floor.

### Changed

- The release workflow's `pypa/gh-action-pypi-publish` pin moves to
  v1.14.3 (`7245906`).
- GitHub Actions pins move to `actions/setup-python` v7.1.0 and
  `github/codeql-action` v4.39.1 (#12).

## [0.0.13] - 2026-10-23

Security and supply-chain hardening. The version moves from `0.0.9`
straight to `0.0.13`, skipping `0.0.10` to `0.0.12`, so that `acmt001`,
`acmt001-lsp` and `acmt001-mcp` ship one number again: `acmt001-mcp`
already published `0.0.11`, and the core's `0.0.12` is yanked (it broke
`acmt001-mcp 0.0.11` at import), with `0.0.13` as its fix.

### Security

- **`acmt001` is floored at `>=0.0.13,<1`**, the core release this one
  ships with, so the core's own advisory floors (among them
  `cryptography >=50.0.0`) reach every install of this package.
- The development and CI toolchain is floored past published
  advisories: `black ^26.10.1` (CVE-2026-114134), and `cryptography`,
  `anyio`, `opentelemetry-api`, `certifi` and `urllib3` wherever they
  resolve.

### Fixed

- `pygls` is required at `>=2.0,<3`. The server is written against the
  pygls 2 API, and the previous `>=1.3` admitted releases it cannot
  import.
- A document nested deeper than the JSON parser can read now gets an
  "Invalid JSON: nested too deeply to parse" diagnostic instead of
  making the diagnostics handler raise.

### Added

- Hash-pinned `requirements/*.txt` trees compiled with uv from
  `requirements/*.in`; every install in CI uses them.
- CodeQL, OpenSSF Scorecard, DCO, Atheris fuzzing, a version-sources
  check, bandit and pip-audit workflows.
- Release provenance: SLSA build attestations, keyless signatures, PEP
  740 attestations on PyPI, and CycloneDX and SPDX SBOMs on the GitHub
  release.
- A complexity gate (cyclomatic 10, cognitive 15, Halstead difficulty
  30, 60 lines per function, 500 per file) against a committed baseline
  that may only shrink.

### Changed

- Version aligned to `0.0.13` across the suite.
- `compute_diagnostics` is split into small helpers, with no change in
  what it reports.
- The README badge row follows the suite's single style.

## [0.0.9] - 2026-08-29

Aligns the `acmt001` suite on one version number, and adds the two gates
that were missing: a benchmark and a scheduled drift check.

### Added

- `benches/bench_diagnostics.py` measures diagnostics latency against the
  thresholds that matter for an editor — one frame (~16 ms) and the
  ~100 ms limit of feeling instant — across document sizes, plus
  completion, hover, and the mid-edit path a document spends most of its
  life in.
- `scripts/check_suite_consistency.py` and a scheduled `Suite
  Consistency` workflow compare this tree, and every published member of
  the suite, against PyPI.
- `tests/test_suite_conformance.py`, the shared suite conformance gate.
- `SECURITY.md`, which the conformance gate requires and this repository
  did not ship.

### Changed

- Version aligned to `0.0.9` across `acmt001`, `acmt001-lsp` and
  `acmt001-mcp`. These three ship as one suite and had drifted to
  `0.0.5`, `0.0.2` and `0.0.8` respectively.

## [0.0.2] - 2026-08-28

The first release since 0.0.1, and the one that brings this package up to
the rest of the suite's testing standard.

### Changed

- **`black` floored at 26.3.1,** from `^24.0.0`. Versions in
  `>=24.3.0, <26.3.1` carry a high-severity advisory — arbitrary file
  writes from an unsanitised cache filename. `^24.0.0` cannot reach the
  fix, so the constraint itself was the problem. Every sibling in the
  suite was already on 26.3.1; this package was the one left behind.

- **The `acmt001` floor moves to `>=0.0.5`,** from `>=0.0.1`. 0.0.5 is
  the first release built against `xmlschema >=4.3.2`. Anything lower
  admits 0.0.4, which pins `xmlschema<4.0.0` and cannot be installed
  beside `pain001` or `camt053`. A resolver that lands there reports
  `ResolutionImpossible` without naming the cause.

- **The server reports the package version instead of a literal.** It
  announced itself as `v0.0.1` from a hardcoded string, which had
  already outlived the release it named. An editor showing a stale
  server version is a confusing thing to debug.

### Added

- **A coverage gate at 100%,** with branch coverage. There was none, and
  the module sat at **73%** — the outlier in a suite where everything
  else is at 98 or above.

- **`tests/test_lsp_glue.py`,** covering what the 73% left out: all four
  `@server.feature` handlers, the mapping to `lsprotocol` types, `main`,
  and the line-offset heuristic underneath every diagnostic.

  The heuristic was the part worth testing. It finds each record by
  tracking top-level `{`, and a brace inside a string or a nested object
  must not be mistaken for one — get that wrong and every subsequent
  squiggle lands on the wrong record, silently, with nothing raised. Two
  of the new assertions were mutation-tested against exactly that:
  removing the escape-handling branch, and inverting the unknown-severity
  fallback, each fail the test written for them.

## [0.0.1] - 2026-06-16

### Added

- Initial release of `acmt001-lsp`, a [pygls](https://github.com/openlawlibrary/pygls)-based
  Language Server Protocol (LSP) server for authoring acmt001 account-data
  JSON files (Python 3.10+)
- An `acmt001-lsp` console entry point that starts the language server over
  stdio for editor LSP clients
- **Diagnostics** — schema validation of each record against a message
  type's input JSON Schema (missing required fields, types, patterns) plus
  IBAN / BIC / LEI validation of identifier fields
- **Completion** — every input field (with its schema description) and the
  full list of supported acmt message types
- **Hover** — schema descriptions for the field under the cursor
- Pure, importable helper functions (`compute_diagnostics`,
  `completion_items`, `hover_text`) backed by the shared `acmt001.services`
  layer, so editor behaviour matches the CLI, REST API, and MCP server
- Part of the **acmt001 suite** alongside the core `acmt001` library and the
  `acmt001-mcp` Model Context Protocol server

[0.0.1]: https://github.com/sebastienrousseau/acmt001-lsp/releases/tag/v0.0.1
