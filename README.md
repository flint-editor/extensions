# flint extensions index

The extensions [flint](https://flint-editor.github.io/flint) lists under **Browse** on its
Extensions page, and the only versions it installs by itself as updates. flint fetches
`https://github.com/flint-editor/extensions/releases/latest/download/index.ini`, checks it against
the release's `sha256sums.txt`, and keeps it in `$XDG_STATE_HOME/flint/extension-index.ini`.

## Extensions

| Extension | What it does |
| --- | --- |
| [flint-editor/lsp](https://github.com/flint-editor/lsp) | Language servers: completion, problems, hover, navigation, refactoring, formatting, semantic colors and hints |
| [flint-editor/debug](https://github.com/flint-editor/debug) | Debugging: Go (Delve), Python (debugpy), JavaScript and TypeScript (js-debug), C, C++ and Rust (lldb-dap) |
| [flint-editor/tests](https://github.com/flint-editor/tests) | Go, Rust, Python and JavaScript/TypeScript tests in the Testing view: run, debug, diffs, coverage |
| [flint-editor/jupyter](https://github.com/flint-editor/jupyter) | Jupyter notebooks (`.ipynb`) and their kernels |
| [flint-editor/docker](https://github.com/flint-editor/docker) | Containers, images, volumes, Docker contexts and Colima, Docker Hub |
| [flint-editor/vcs](https://github.com/flint-editor/vcs) | GitHub and GitLab (Enterprise and self-managed too): pull requests, reviews in flint's diff, comments, merge, checks and re-runs |
| [flint-editor/flow-icons](https://github.com/flint-editor/flow-icons) | Flow Icons file icon themes |
| [flint-editor/material-icons](https://github.com/flint-editor/material-icons) | Material Icon Theme file icons |
| [flint-editor/catppuccin-icons](https://github.com/flint-editor/catppuccin-icons) | Catppuccin file icons: Latte, Frappé, Macchiato and Mocha |
| [flint-editor/symbols-icons](https://github.com/flint-editor/symbols-icons) | Symbols, minimal file icons |
| [flint-editor/jetbrains-icons](https://github.com/flint-editor/jetbrains-icons) | File icons of the JetBrains IDEs' new UI |
| [flint-editor/vscode-icons](https://github.com/flint-editor/vscode-icons) | vscode-icons file icons |
| [flint-editor/vscode-great-icons](https://github.com/flint-editor/vscode-great-icons) | VSCode Great Icons file icons |
| [flint-editor/modern-material-icons](https://github.com/flint-editor/modern-material-icons) | Icons Modern Material, Material-style file icons |
| [flint-editor/fantasticons](https://github.com/flint-editor/fantasticons) | FantastIcons, colourful file icons |
| [flint-editor/bearded-icons](https://github.com/flint-editor/bearded-icons) | Bearded Icons file icons (GPL-3.0) |
| [flint-editor/seti-icons](https://github.com/flint-editor/seti-icons) | Seti UI file icons, as VS Code ships them |
| [flint-editor/charmed-icons](https://github.com/flint-editor/charmed-icons) | Charmed Icons: Charmed, Soft, Warm and Light |

## Installing an extension in flint

1. Click the **extensions button** in flint's title bar.
2. Either open **Browse** and pick one of the extensions above (they come from this index), or choose
   **Install from GitHub…** and enter `OWNER/NAME`, for example `flint-editor/lsp` (a repository
   URL works too; `OWNER/NAME@vX.Y.Z` pins a version).
3. flint downloads the release archive for your system, checks its SHA-256 (against the release's
   `sha256sums.txt`, and against this index's pin when the index lists that version), shows the
   version and what the extension asks to do, and asks. Click **Add extension**.

An extension installed from this index shows "Reviewed for the flint extensions index"; one that is
not listed says nobody has reviewed it.

## Automatic updates

flint checks for updates once a day. When this index pins a newer version of an installed
extension, flint installs it by itself if it asks for no more access than the installed version;
otherwise the extension's page offers **Update** (and **Roll back** afterwards).

For flint-editor's own extensions the whole chain is automatic:

1. A maintainer pushes a tag `vX.Y.Z` (equal to `version` in its `extension.ini`) to the
   extension's repository. Its `release.yml` builds and publishes `NAME-TARGET.tar.gz` for each
   target, `sha256sums.txt`, and a build attestation.
2. This repository's `bump.yml` runs every hour (or by hand: Actions > bump > Run workflow). For each
   `flint-editor/*` entry whose latest release is newer than its pin, it verifies the attestation
   (built from the tag's commit by that repository's `release.yml`), moves the pin (tag, commit,
   digests), runs `genindex -check`, commits to `main` and publishes a new index release.
3. Every flint picks it up on its next daily check.

Entries of other owners get a pull request from `bump.yml` instead, which a person reviews and
merges.

Scheduled workflows of a repository with no activity for 60 days are paused by GitHub; a push or
running `bump` by hand turns it back on.

## Entries

Each extension has one file, `OWNER/NAME.ini`, pinning one release:

```ini
# flint-editor/extensions: flint-editor/lsp.ini
category = languages
keywords = language server lsp completion definition references rename
maintainer = Shubham076
featured = yes
flint = 0.18.4
tag = v0.3.5
commit = <the tag's commit>
sha256.linux-x86_64 = <digest of lsp-linux-x86_64.tar.gz>
sha256.macos-arm64 = <digest of lsp-macos-arm64.tar.gz>
sha256.windows-x64 = <digest of lsp-windows-x64.tar.gz>
```

`category` is one of `languages formatters themes testing debugging tools packs other`;
`sha256.TARGET` is the digest of `NAME-TARGET.tar.gz` in that release (a target without one shows
"Not for this system"); `flint = 0.19.0` names the oldest flint the version works with. Title,
description, color, version, permissions and a pack's members come from the archive's own
`extension.ini`, which must name `OWNER/NAME` and the tag's version. A data extension (themes,
icon themes, grammars; no program) publishes the same files under every target's name.

## Adding an extension

Open a pull request that adds or changes `OWNER/NAME.ini`. Its checks (`.github/workflows/check.yml`):

- `go run ./tools/genindex -check`: every pinned digest against the release's `sha256sums.txt`,
  one archive downloaded and verified, its manifest's owner, name and version, the 64 MB limit,
  no links or devices in the archive;
- `gh attestation verify` of the Linux archive against the pinned commit and the extension's own
  `.github/workflows/release.yml` (which must attest its archives with
  `actions/attest-build-provenance`), so the review reads that workflow too;
- the protocol's conformance checker (`flint-editor/extension-protocol`, `conformance/ext`) on the
  Linux build, as information;
- a review of the source between the previously pinned commit and the new one.

A person merges.

## The index file

`publish.yml` (on each change to `main`) and `bump.yml` run `go run ./tools/genindex -out dist` and
publish `dist/index.ini` and `dist/sha256sums.txt` as a new release `index-YYYYMMDD-HHMMSS`. The
format (INI that flint's own reader takes: whole-line comments, one-line values of at most 1000
bytes, at most 2000 entries and 1 MB):

```ini
# flint extension index, generated by github.com/flint-editor/extensions; do not edit
format = 1
generated = 2026-12-21T08:00:00Z

[flint-editor/lsp]
title = Language Server
description = Installation guides and language features: …
version = 0.3.5
tag = v0.3.5
commit = …
sha256.linux-x86_64 = …
sha256.macos-arm64 = …
sha256.windows-x64 = …
category = languages
keywords = language server lsp …
needs = documents=write project=read terminal=yes
flint = 0.18.4
featured = yes
maintainer = Shubham076
```

`needs` lists the manifest's `[needs]` as `KEY=VALUE` words (lists comma separated:
`run=gofmt,rustfmt`). flint ignores keys it does not know; a `format` above 1 asks for a newer flint.

`pending/` holds entries whose release is not published yet; the generator skips the folder.

## Development

```sh
go vet ./... && go test ./...
go run ./tools/genindex -check        # check every entry against its release
go run ./tools/genindex -out dist     # write dist/index.ini and dist/sha256sums.txt
```
