# opencharly-fedora — native RPM packaging for `charly`

`opencharly.spec` builds the `opencharly` RPM (the `charly` CLI at `/usr/bin/charly`) for
Fedora and the rpm-family distros.

It is consumed two ways, both through the SAME embedded build-vocabulary key
`distro.fedora.format.rpm.local_pkg.build_template`:

- **localpkg deploy** — `charly deploy` / `charly update` / `charly eval run` to a `target:
  vm` (or `target: local`) Fedora target builds this RPM on the host (in a fedora
  container) and `dnf install`s it onto the target, auto-resolving the mandatory
  deps.
- **release artifacts** — `task pkg:fedora` builds a downloadable `.rpm` into
  `dist/`.

The spec packages a prebuilt `charly` binary passed as `%{ovbin}` and takes the
package version from the binary's own CalVer (`%{ovver}`), so `rpm -q opencharly`
always matches `charly version`. Mandatory dependencies are `Requires:` (all in the
Fedora repos, including tailscale); Docker / GPU / k8s tooling is `Suggests:`.

History is this repo's `git log`: one squash commit per PR, carrying its body, at its CalVer tag.
