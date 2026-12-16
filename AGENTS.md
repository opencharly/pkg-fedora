# AGENTS.md — opencharly/pkg-fedora

RPM packaging material for the `charly` CLI (Fedora / rpm-family). The repo holds
`opencharly.spec`; the `.rpm` that ships is built by the `charly release-package` command
plugin (nFPM) from the charly release binary and `packaging/charly.yml`'s `packaging:`
section, through `opencharly/.github`'s shared `package-build.yml` workflow that
`opencharly/charly-fedora` calls.

Canonical files:

- `opencharly.spec` — the RPM spec: `Requires:` for the mandatory runtime deps
  (all in the Fedora repos, including tailscale), `Suggests:` for the
  situational tooling (docker / GPU / k8s). The binary is passed as `%{ovbin}`
  and the version as `%{ovver}` (the binary's own CalVer).
- `README.md` — user overview only; never agent guidance.

## Load these skills first (R0)

- `/charly-internals:repo-setup` — the org landing automation (required workflow,
  native auto-merge, tag-on-merge CalVer) and the new-repo checklist.
- `/charly-tools:charly` — the `charly` toolchain candy and the runtime OS
  dependencies the package must carry.

## Build / validate / test

- Release build: `charly release-package --formats rpm` (the nFPM command plugin),
  run by `opencharly/.github`'s `package-build.yml` workflow from
  `opencharly/charly-fedora`'s `build.yml`; the output is published at
  opencharly.github.io/charly-fedora.
- The **localpkg deploy** path installs that published `.rpm` with `dnf` on a Fedora
  `target: vm` / `target: local`
  (`distro.fedora.format.rpm.local_pkg` in charly's embedded vocabulary).
- There is no local build task in this repository.
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`); this repo carries no
  per-repo candy gate.

## Modify this repo

- Every mandatory runtime OS dependency belongs in the spec's `Requires:` (all
  must be present in the Fedora repos so `dnf install` auto-resolves); the
  situational tools are `Suggests:`.
- `opencharly.spec` packages a prebuilt `charly` binary (`%{ovbin}`) and welded plugins
  (`%{ovplugins}`); there is no compile step in the spec.

## Landing

- PR-only. Every change lands through a pull request; the org-required
  `charly/pr-validator` validates the diff and body and arms native auto-merge on
  PASS. Direct pushes to `main` are blocked.
- History is `git log`: one squash commit per PR, whose message is the PR title and
  body, at its CalVer tag.
- The authoritative rulebook is the umbrella `AGENTS.md` in
  `opencharly/opencharly` and `charly/AGENTS.md` in the charly repo. Do not
  restate its rules here.
