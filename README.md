# opencharly-fedora — native RPM packaging for `charly`

The `opencharly` RPM (the `charly` CLI at `/usr/bin/charly`) for Fedora and the rpm-family
distros is built by the `charly release-package` command plugin (nFPM) from the charly
release binary and `packaging/charly.yml`'s `packaging:` section. `opencharly/charly-fedora`
runs it through `opencharly/.github`'s shared `package-build.yml` workflow and publishes the
result at opencharly.github.io/charly-fedora.

- **localpkg deploy** — `charly deploy` / `charly update` / `charly eval run` to a
  `target: vm` (or `target: local`) Fedora target installs the published `.rpm` with
  `dnf` (`distro.fedora.format.rpm.local_pkg` in charly's embedded vocabulary),
  auto-resolving the mandatory deps.
- **release artifacts** — the `charly-fedora` build workflow runs
  `charly release-package --formats rpm`.

`opencharly.spec` packages a prebuilt `charly` binary passed as `%{ovbin}` and takes the
package version from the binary's own CalVer (`%{ovver}`), so `rpm -q opencharly`
always matches `charly version`. Mandatory dependencies are `Requires:` (all in the
Fedora repos, including tailscale); Docker / GPU / k8s tooling is `Suggests:`. The
`charly release-package` build does not read it.

History is this repo's `git log`: one squash commit per PR, carrying its body, at its CalVer tag.
