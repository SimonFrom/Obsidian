---
step: 19
status: closed
started: 2026-12-18
closed: 2026-12-18
commit: 13d7c91
---
# Step 19: First release

#### Why
To publish notat on GitHub, so others can install and use it.

#### What I want
Add the MIT license, and make sure there's a section about installing. My plan is to do a release on GitHub.

#### Decisions
- **License:** MIT, "Copyright (c) 2026 Simon From".
- **Installing:** ready-made Linux binaries on the release, plus `go install` and building from source. Made with a small script using `go build` and `gh`; no new tools.
- **First version:** v0.1.0.
- **Version flag:** yes, `notat --version`.

#### How it works
- `LICENSE` in the repo holds the MIT license.
- `notat --version` prints `notat v0.1.0`. A release binary has the version built in; with `go install` it comes from Go's build info, and a local build says `notat dev`.
- `scripts/release.sh v0.1.0` makes a release:
	- It stops if the working tree isn't clean, the version isn't like `v1.2.3`, or the tag exists.
	- It runs `go vet` and `go test`.
	- It builds Linux x86-64 and ARM64 binaries, without cgo, so they run on any Linux.
	- Each goes in `notat_v0.1.0_linux_amd64.tar.gz` (and `_arm64`), with the README and LICENSE, plus a `checksums.txt`.
	- It tags the version, pushes the tag, and makes the GitHub release with notes from a file you write.
- The README's Install section starts with downloading a release, then `go install`, then building from source.

#### Goals
1. The repo has an MIT license.
2. `notat --version` says which version runs.
3. One command builds the binaries and publishes the release.
4. The README explains how to install from the release.

#### Not in this step
- Binaries for macOS or Windows; notat is only tested on Linux.
- Packages for package managers (AUR, Homebrew and so on).
- Running the release itself: Simon runs the script when the README and repo are ready.

#### Plan
- `LICENSE`: the MIT text.
- `version.go` with a test: the version string, from the build flag or Go's build info.
- `main.go`: handle `--version` (and `-v`) before starting the UI.
- `scripts/release.sh`: the steps above.
- `README draft.md`: the Install section.

#### Verification
| Goal | Test or check |
|---|---|
| 1 | `LICENSE` in the repo |
| 2 | `TestVersionString`; `notat --version` checked on a local build (`dev`) and a stamped one (`v0.1.0`) |
| 3 | Both binaries build without cgo; packing, `checksums.txt` and `sha256sum -c` checked by hand. The tag and GitHub release parts run for real only on the first release. |
| 4 | Install section in [[README draft]] |

#### After building
- A local `go install` in the repo doesn't say `dev`: Go stamps it with the commit, e.g. `v0.0.0-20261218064629-f9681eccd698+dirty`. That's more useful, so it stays; `dev` is only shown when there's no build info.
- The README draft was copied into the repo as `README.md`, because the release script needs it.
