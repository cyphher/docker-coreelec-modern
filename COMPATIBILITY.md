# Compatibility

`docker-coreelec.sh` always installs the latest stable Docker, Compose and Buildx, unless a version is pinned with `DOCKER_VERSION` and friends. This page records which upstream versions have been reviewed against the project, and what was found.

- **CI checks** come from the daily [upstream-check](.github/workflows/upstream-check.yml) workflow. It checks that the aarch64 tarball has every binary the script needs, that the real `dockerd` accepts the `daemon.json` the script writes, and that the Compose and Buildx assets and checksums exist.
- **Review** is the weekly look at release notes and deprecations (see [MAINTENANCE.md](MAINTENANCE.md)).
- **Hardware** is a real install on a CoreELEC box. Please report yours in an issue.

| Reviewed | Docker | Compose | Buildx | CI checks | Review notes | Hardware |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-10-09 | 29.9.0 | – | – | pending first run | First review, see below | not yet |
| 2026-10-12 | 29.9.0 | v5.6.0 | v0.38.0 | pass (2026-10-09 to 2026-10-11) | Compose/Buildx baseline; CoreELEC not checked, see below | not yet |
| 2026-10-16 | 29.9.1 | v5.6.0 | v0.38.0 | not part of this change | Fresh-install bug found on hardware, fixed in 1.0.1; start-order bug and leftover failed unit found in an update, fixed in 1.0.2; see below | Odroid C4, CoreELEC 22.0-Piers nightly 20261016: fresh install worked with a `PATH` workaround; update with 1.0.1 rolled back (start order) |
| 2026-10-19 | 29.9.1 | v5.6.0 | v0.38.0 | pass (2026-10-15 to 2026-10-18) | Patch release, nothing breaking; see below | (see 2026-10-16) |
| 2026-10-24 | 29.9.2 | v5.6.1 | v0.38.1 | pass (2026-10-21 to 2026-10-24) | Go 1.26.10 security rebuilds, nothing breaking; CoreELEC 22.0-Piers_rc1 checked; see below | (see 2026-10-16) |
| 2026-11-07 | 29.9.3 | v5.7.0 | v0.38.2 | pass (2026-11-04 to 2026-11-06) | Security and bug-fix release, nothing breaking; no new CoreELEC release; see below | (see 2026-10-16) |
| 2026-11-14 | 29.9.3 | v5.7.1 | v0.39.0 | pass (2026-11-07 to 2026-11-13) | Compose and Buildx bug-fix/feature releases, nothing breaking; CoreELEC 22.0-Piers_rc2 checked; see below | (see 2026-10-16) |
| 2026-11-21 | 29.10.0 | v5.8.0 | v0.39.1 | pass (2026-11-16 to 2026-11-20) | Minor Docker release, nothing breaking for the script; local insecure registries may need a `daemon.json` change; no new CoreELEC release; see below | (see 2026-10-16) |
| 2026-11-28 | 29.10.1 | v5.8.1 | v0.39.1 | pass (2026-11-21 to 2026-11-27) | Security and bug-fix release, nothing breaking; no new CoreELEC release; see below | (see 2026-10-16) |
| 2026-12-12 | 29.10.2 | v5.8.1 | v0.39.1 | pass (2026-11-28 to 2026-12-11) | Security and bug-fix release, nothing breaking; no new CoreELEC release; see below | (see 2026-10-16) |

## Notes per review

### 2026-12-12: Docker 29.10.2

- Read from the release notes and the vendored deprecations page in the docker/docs repository (the docs website and the CoreELEC announcements could not be read in this run).
- Docker 29.10.2 (2026-12-10) is a security and bug-fix release: Go 1.27.5, `golang.org/x/crypto` v0.60.0 (SSH certificate validation), `golang.org/x/net` v0.64.0 (CPU exhaustion on Unicode hostnames, CVE-2026-97044, and on HTTP/2 trailers, CVE-2026-97047), gRPC v1.85.1, BuildKit v0.35.2 with nine security fixes (writes outside the state directory, daemon crashes, Git cache poisoning and tag-signature checks), a Windows-only junction fix (CVE-2026-115540), containerd v2.4.3 in the static tarball (was 2.4.2), RootlessKit v3.4.0, and CLI fixes for error reporting on failed connection upgrades and canceled streaming requests.
- The Docker CLI now uses hybrid post-quantum TLS key exchange by default for its own TLS connections (to a remote daemon over TCP+TLS or to registries through the CLI). The script talks to the local daemon over the Unix socket, so it is not affected. A very old TLS proxy that cannot handle the larger handshake could fail; that is for the proxy to fix.
- Nothing touches the `daemon.json` keys the script writes, `dockerd --validate`, the minimum API version, cgroup v1, old kernels, storage drivers, the containerd image store, iptables/nftables, systemd `Type=notify` or the tarball contents (daily check: all expected binaries present, configuration accepted with and without `MIN_API_VERSION`). The deprecations list has no new entries.
- Compose v5.8.1 and Buildx v0.39.1 are unchanged (reviewed 2026-11-28 and 2026-11-21).
- CoreELEC: no release since 22.0-Piers_rc2 (checked with the git tags of CoreELEC/CoreELEC), so no change to the Kodi Docker add-on or the userspace architecture.
- No code change needed.

### 2026-11-28: Docker 29.10.1, Compose v5.8.1

- Read from the release notes in the docker/docs repository and the git history of the tags (the docs website, the GitHub release pages and the CoreELEC announcements could not be read in this run).
- Docker 29.10.1 (2026-11-24) is a security and bug-fix release: unbounded reads when parsing user, group and ID-mapping files (CVE-2026-135844), and a container process making a read-only bind mount writable during `docker cp` into that container (CVE-2026-135124). Further: BuildKit v0.35.1, a fix for builds failing with "invalid Read on closed Body", a default AppArmor profile fix for hosts with `kernel.apparmor_restrict_unprivileged_unconfined=1` (CoreELEC does not use AppArmor), and two network fixes (`docker network rm` with stale endpoints, a Swarm endpoint race).
- Nothing touches the `daemon.json` keys the script writes, `dockerd --validate`, the minimum API version, cgroup v1, old kernels, storage drivers, the containerd image store, iptables/nftables, systemd `Type=notify` or the tarball contents (daily check: all expected binaries present, configuration accepted with and without `MIN_API_VERSION`). The deprecations list has no new entries.
- Compose v5.8.1 (2026-11-27): `pre_stop` hooks now run as part of the plan before a container is stopped, a container is stopped once per plan, option validation lists every accepted value, `up --wait` waits for every replica, the jobs extension is treated as unsupported on engines without HTTP/2, plus `watch`, model and OCI-cache fixes. The release build and asset names are unchanged (only a new nightly-build workflow was added; daily check: `docker-compose-linux-aarch64` and `.sha256` present). The script does not use Compose to start containers.
- Buildx is unchanged at v0.39.1 (reviewed 2026-11-21).
- CoreELEC: no release since 22.0-Piers_rc2 (checked with the git tags of CoreELEC/CoreELEC), so no change to the Kodi Docker add-on or the userspace architecture.
- No code change needed. This review builds on the 2026-11-21 review, which was not yet merged.

### 2026-11-21: Docker 29.10.0, Compose v5.8.0, Buildx v0.39.1

- Docker 29.10.0 (2026-11-16) is a minor release. Read from the release notes in the docker/docs repository and the moby source at the tag (the docs website could not be read in this run).
- **Potential breaking change for some users: local insecure registries.** When `insecure-registries` is set in `daemon.json`, Docker no longer treats loopback addresses (`127.0.0.0/8`, `::1`) as insecure on top of it. A user who kept their own `daemon.json` with `insecure-registries` and pulls from or pushes to an HTTP registry on `localhost` must add that address (for example `localhost:5000`) to the list. Without the key, loopback stays insecure as before. The default `daemon.json` of the script does not set `insecure-registries`, so fresh installs and migrations with a new config are not affected. `dockerd --validate` still accepts existing files (it is a behaviour change, not a removed key).
- New: support for configuration drop-ins for containerd in a `containerd.d` directory next to the daemon configuration file. It is only read in the experimental `embedded-containerd` mode, which the script does not enable, and a missing directory is ignored (checked in the source).
- New: experimental "jobs" extension, opt-in with `--enable-extension`; not used by the script.
- The default AppArmor and seccomp profiles now block obsolete socket families. Normal media and network containers do not use them.
- runc 1.5.3 in the static tarball (was 1.5.2), BuildKit v0.35.0, Go 1.27.4. API version 1.57; the default minimum API version stays 1.40 (unchanged since 29.3.0).
- nftables and iptables fixes (port publishing with the userland proxy disabled, leftover iptables rules after switching to nftables, rules after firewalld restarts) and a fix for a container starting without networking after an earlier network error. None of them changes how the script configures the daemon; CoreELEC has no firewalld.
- Nothing touches the other `daemon.json` keys the script writes, cgroup v1, old kernels, storage drivers, the containerd image store default, systemd `Type=notify` or the tarball contents (daily check: all expected binaries present, configuration accepted with and without `MIN_API_VERSION`). The deprecations page has no new entries; the v30.0 removals (`docker commit --pause`, legacy links environment variables) are unchanged.
- Compose v5.8.0 (2026-11-17): support for the new Docker jobs extension, `up --wait` streams logs, fixes for `up`, `down -v`, `--scale` and dry-run hooks, Docker CLI v29.10.0 libraries. The release build and asset names are unchanged (git diff of the tags; daily check: `docker-compose-linux-aarch64` and `.sha256` present). The script does not use Compose to start containers.
- Buildx v0.39.1 (2026-11-19): only BuildKit v0.35.1 vendored. Asset names and `checksums.txt` are unchanged (daily check).
- CoreELEC: no release since 22.0-Piers_rc2 (checked with the git tags of CoreELEC/CoreELEC; the announcements page could not be read in this run), so no change to the Kodi Docker add-on or the userspace architecture.
- **Correction to the 29.x notes and the README:** since Docker 29.3.0 the default minimum API version is 1.40 (Docker 19.03), not 1.44. Older clients down to API 1.40 connect again without `MIN_API_VERSION`.
- No code change needed.

### 2026-11-14: Compose v5.7.1, Buildx v0.39.0, CoreELEC 22.0-Piers_rc2

- Docker is unchanged at 29.9.3 (reviewed 2026-11-07).
- Compose v5.7.1 (2026-11-11): fixes for the OCI and Git caches of remote projects (manifests are verified against their digest, cache entries are replaced atomically), `down` keeps images outside the selected services, uid/gid/mode warnings for services scaled to zero, built with Go 1.27. The release build and asset names are unchanged (daily check: `docker-compose-linux-aarch64` and `.sha256` present). The script does not use Compose to start containers, so nothing here affects it.
- Buildx v0.39.0 (2026-11-11): BuildKit v0.35.0 vendored, Go 1.27, `bake` filesystem-entitlement fixes, `imagetools` annotation handling, Kubernetes driver changes. Asset names and `checksums.txt` are unchanged (daily check). Nothing affects the plugin install.
- The release notes were read from the git history of the tags (the GitHub release pages could not be read in this run).
- CoreELEC 22.0-Piers_rc2 (tagged 2026-11-10, checked with the git tags of CoreELEC/CoreELEC; the announcements page could not be read in this run): the Kodi Docker add-on only gets version bumps (Docker 29.9.3, Compose 5.7.0, containerd 2.4.2, add-on revision 22). Its paths, unit name (`service.system.docker.service`) and `docker.conf` are unchanged. systemd goes from 262 to 262.2; the userspace architecture is unchanged.
- No code change needed.

### 2026-11-07: Docker 29.9.3, Compose v5.7.0, Buildx v0.38.2

- Docker 29.9.3 (2026-11-03) is a security and bug-fix release: fixes for excessive CPU use on crafted RSA keys (CVE-2026-116587) and a panic when decompressing zstd data (CVE-2026-116591), two Swarm fixes (overlay encryption after firewalld flushes the rules, CVE-2026-115538; manager certificate after a leader change, CVE-2026-115539), BuildKit v0.34.2 with two security fixes, a fix for the daemon hanging on container, image and system API requests under load, and a CLI fix for quoting `<<` keys in YAML.
- Nothing touches the `daemon.json` keys the script writes, `dockerd --validate`, the minimum API version, cgroup v1, old kernels, storage drivers, the containerd image store, iptables/nftables, systemd or the tarball contents (daily check: all expected binaries present, configuration accepted with and without `MIN_API_VERSION`). The Swarm and firewalld fixes do not apply: CoreELEC has no firewalld and the script does not use Swarm. The deprecations page has no new entries since the last review.
- Compose v5.7.0 (2026-11-02): interactive `up` now runs on a single plan, `depends_on` conditions are checked before the first poll, `up -t` is honoured when an attached `up` stops, fixes for `use_api_socket` credentials and `watch` paths, plus refactoring. The release build and asset names are unchanged (git diff of the tags; daily check: `docker-compose-linux-aarch64` and `.sha256` present). The script starts containers with `docker start`, not Compose, so the start-order logic of 1.0.2 is not affected.
- Buildx v0.38.2: BuildKit v0.34.2 vendored and two `bake` filesystem-entitlement fixes. Asset names and `checksums.txt` are unchanged (daily check).
- CoreELEC: no release since 22.0-Piers_rc1 (checked with the git tags of CoreELEC/CoreELEC; the announcements page could not be read in this run), so no change to the Kodi Docker add-on or the userspace architecture.
- No code change needed.

### 2026-10-24: Docker 29.9.2, Compose v5.6.1, Buildx v0.38.1, CoreELEC 22.0-Piers_rc1

- Docker 29.9.2 (2026-10-20), Compose v5.6.1 (2026-10-21) and Buildx v0.38.1 (2026-10-20) are rebuilds with Go 1.26.10 for CVE-2026-111943, with no functional changes. Go now rejects TLS certificate chains that use eight revoked eMudhra intermediates (`EM DV/OV/EV TLS CA - G3B/G3C`, `EM OV CS CA - G3B/G3C`), so pulls and pushes to a registry that still uses such a chain fail with a certificate error. That is for the registry to fix, not the script.
- Nothing touches the `daemon.json` keys the script writes, `dockerd --validate`, the minimum API version, cgroup v1, old kernels, storage drivers, the containerd image store, iptables/nftables, systemd or the tarball contents (daily check: all expected binaries present). The deprecations page is unchanged since the 29.x review.
- Compose and Buildx asset names and checksum files are unchanged (daily check). The Buildx `v0.38.1` tag points to the same source commit as `v0.38.0`.
- **Correction to the 2026-10-19 review:** CoreELEC 22.0-Piers_rc1 was released on 2026-10-03, not "no release since beta2". Compared with beta2 (git diff of the tags), the Kodi Docker add-on only got newer bundled versions (Docker 29.7.2 → 29.8.2, containerd 2.3.4 → 2.4.1, Compose 5.5.0 → 5.5.1, add-on revision 14 → 18). Its paths, unit name and `docker.conf` are unchanged, and so is the userspace architecture. systemd goes from 261.2 to 262; `/storage/.config/system.d` stays the unit directory and `systemd-run --collect` is still supported. The Amlogic kernel moves to a newer source commit, with no change to the kernel options Docker needs (cgroups, netfilter, overlay, namespaces, seccomp).
- No code change needed.

### 2026-10-19: Docker 29.9.1

- Docker 29.9.1 (2026-10-14) is a patch release: containerd v2.4.2 in the static tarball (three security fixes for crashes and disk exhaustion during image pulls), and bug fixes for `--link-local-ip`, `docker ps -s`, `docker save`, the `fluentd` log driver, registry mirrors, plugins, firewalld zones and rootless `--domainname`.
- Nothing touches the `daemon.json` keys the script writes, `dockerd --validate`, the minimum API version, cgroup v1, old kernels, storage drivers, the containerd image store, iptables/nftables, systemd or `docker-proxy`. The firewalld changes do not apply: CoreELEC has no firewalld.
- The deprecations page has no new entries since the 29.x review. Removal of `docker commit --pause` and of the legacy links environment variables is targeted for v30.0; the script uses neither.
- The tarball contents are unchanged (daily check: all expected binaries present, no new files).
- Compose v5.6.0 and Buildx v0.38.0 are unchanged and still the latest releases (checked with the git tags). Their GitHub release pages could not be read in this run; the daily check confirms the asset names and checksum files.
- CoreELEC: no release since 22.0-Piers_beta2 (2026-09-07), so no change to the Kodi Docker add-on or the userspace architecture.
- No code change needed. Docker 29.9.1 was already used in the hardware test of 2026-10-16.

### 2026-10-16: first hardware report, fresh install

- Box: Odroid C4, CoreELEC 22.0-Piers nightly 20261016, kernel 5.15.196, aarch64, cgroup v2. No Docker installed before.
- Versions: Docker 29.9.1, Compose v5.6.0, Buildx v0.38.0.
- With 1.0.0, `install` stopped before changing anything: `dockerd --validate` refused the new `daemon.json` with `invalid userland-proxy-path: userland-proxy is enabled, but userland-proxy-path is not set`. dockerd looks up `docker-proxy` in `PATH`, and on a fresh install the new binaries were only in `/storage/.docker/update-tmp/docker`. Updates were not affected because an older `docker-proxy` was in `PATH`, and the daily check missed it because the GitHub runner has its own `docker-proxy`.
- Workaround with 1.0.0: `PATH=/storage/.docker/update-tmp/docker:$PATH bash docker-coreelec.sh install`, which then completed.
- Fixed in 1.0.1: validation runs with the new binary directory first in `PATH`. The daily check now uses only the new release's binaries in `PATH`.
- Later the same day, a real update with 1.0.1 (`FORCE=1 docker-coreelec install`, Docker 29.9.1, 23 containers) found two more problems:
  - **Start order.** `qbittorrent` uses `network_mode: service:gluetun` and was listed before `gluetun`, so Docker refused to start it (`cannot join network namespace of a non running container: container gluetun is exited`). The update rolled back, and the rollback hit the same error (`WARNING: not running: qbittorrent`). A manual `docker start qbittorrent` afterwards worked.
  - **Leftover failed unit.** The failed background run stayed in `systemctl --failed` as `docker-coreelec-<time>.service`.
- Fixed in 1.0.2: containers that share another container's network start after the others, containers that did not start get up to 3 more tries before the check, and the background run uses `systemd-run --collect`.

### 2026-10-12: Compose and Buildx baseline

- Docker is unchanged at 29.9.0 (reviewed 2026-10-09).
- First recorded Compose (v5.6.0) and Buildx (v0.38.0) versions. The daily check confirms that the assets the script downloads still exist with the same names: `docker-compose-linux-aarch64` with its `.sha256`, and `buildx-v0.38.0.linux-arm64` with an entry in `checksums.txt`. No code change is needed.
- The release notes of Compose and Buildx and the CoreELEC announcements could not be read in this run (the websites were not reachable from the maintenance task). They should be checked in the next review.

## Notes per Docker version

### 29.x (reviewed 2026-10-09)

- **Minimum API version is now 1.44.** Older clients, such as Portainer before 2.33.5 LTS, cannot connect. The script supports `MIN_API_VERSION=1.24` for a transition period, and the README explains it.
- **The containerd image store is the default for new installs.** The script sets `"containerd-snapshotter": false` to keep overlay2, so existing images keep working and rollback stays possible.
- **cgroup v1 is deprecated** but supported until at least May 2029. Many CoreELEC boxes still use cgroup v1 on kernel 4.9.
- **Options that newer Docker refuses** are no longer accepted: `cluster-store`, `cluster-advertise`, `cluster-store-opts` (removed in 23.0), `overlay2.override_kernel_check` (24.0), `oom-score-adjust` (25.0) and `api-cors-header` (28.0). `allow-nondistributable-artifacts` is deprecated as of 28.0. Several of these appear in the tamusiunas `daemon.json`, which `dockerd --validate` therefore rejects; the script then replaces it.
- **Docker 28's networking hardening** (FORWARD policy, unpublished ports) only affects containers on bridge networks. Host-network containers, such as a typical WireGuard or Pi-hole setup, are not affected.
