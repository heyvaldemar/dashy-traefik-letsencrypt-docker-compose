# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [2.5.50] - 2027-01-02

### Changed

- **`lissy93/dashy:4.10.17` moved to `lissy93/dashy:4.11.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.49] - 2026-12-31

### Changed

- **`lissy93/dashy:4.10.12` moved to `lissy93/dashy:4.10.17`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.48] - 2026-12-30

### Changed

- **`lissy93/dashy:4.10.11` moved to `lissy93/dashy:4.10.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.47] - 2026-12-29

### Changed

- **`lissy93/dashy:4.10.10` moved to `lissy93/dashy:4.10.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.46] - 2026-12-23

### Changed

- **`lissy93/dashy:4.10.9` moved to `lissy93/dashy:4.10.10`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.45] - 2026-12-22

### Changed

- **`lissy93/dashy:4.10.8` moved to `lissy93/dashy:4.10.9`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.44] - 2026-12-21

### Changed

- **`lissy93/dashy:4.10.7` moved to `lissy93/dashy:4.10.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.43] - 2026-12-20

### Changed

- **`lissy93/dashy:4.10.6` moved to `lissy93/dashy:4.10.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.42] - 2026-12-20

### Changed

- **`lissy93/dashy:4.10.4` moved to `lissy93/dashy:4.10.6`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.41] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.40] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.39] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.38] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.37] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [2.5.36] - 2026-12-02

### Changed

- **`lissy93/dashy:4.10.3` moved to `lissy93/dashy:4.10.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.35] - 2026-11-28

### Changed

- **`lissy93/dashy:4.10.2` moved to `lissy93/dashy:4.10.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.34] - 2026-11-27

### Changed

- **`lissy93/dashy:4.10.0` moved to `lissy93/dashy:4.10.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.33] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.32] - 2026-11-24

### Changed

- **`lissy93/dashy:4.9.21` moved to `lissy93/dashy:4.10.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.31] - 2026-11-23

### Changed

- **`lissy93/dashy:4.9.20` moved to `lissy93/dashy:4.9.21`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.30] - 2026-11-21

### Changed

- **`lissy93/dashy:4.9.19` moved to `lissy93/dashy:4.9.20`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.29] - 2026-11-17

### Changed

- **`lissy93/dashy:4.9.18` moved to `lissy93/dashy:4.9.19`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.28] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.27] - 2026-11-14

### Changed

- **`lissy93/dashy:4.9.17` moved to `lissy93/dashy:4.9.18`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.26] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.5.25] - 2026-11-08

### Changed

- **`lissy93/dashy:4.9.15` moved to `lissy93/dashy:4.9.17`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.24] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.23] - 2026-11-04

### Changed

- **`lissy93/dashy:4.9.12` moved to `lissy93/dashy:4.9.15`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.22] - 2026-11-01

### Changed

- **`lissy93/dashy:4.9.11` moved to `lissy93/dashy:4.9.12`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.21] - 2026-10-31

### Changed

- **`lissy93/dashy:4.9.9` moved to `lissy93/dashy:4.9.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.20] - 2026-10-30

### Changed

- **`lissy93/dashy:4.9.8` moved to `lissy93/dashy:4.9.9`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.19] - 2026-10-27

### Changed

- **`lissy93/dashy:4.9.0` moved to `lissy93/dashy:4.9.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.18] - 2026-10-24

### Changed

- **`lissy93/dashy:4.8.11` moved to `lissy93/dashy:4.9.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.17] - 2026-10-23

### Changed

- **`lissy93/dashy:4.8.8` moved to `lissy93/dashy:4.8.11`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.16] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.15] - 2026-10-22

### Changed

- **`lissy93/dashy:4.8.7` moved to `lissy93/dashy:4.8.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.14] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.13] - 2026-10-17

### Changed

- **`lissy93/dashy:4.8.4` moved to `lissy93/dashy:4.8.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.12] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1daf7eb7aa88…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.11] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:1daf7eb7aa88…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.10] - 2026-10-15

### Changed

- **`lissy93/dashy:4.8.3` moved to `lissy93/dashy:4.8.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.9] - 2026-10-14

### Changed

- **`lissy93/dashy:4.8.2` moved to `lissy93/dashy:4.8.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.8] - 2026-10-13

### Fixed

- `.env.example` names Dashy 4.8.2, the version the compose file pins, in both commented overrides. It still said 4.6.7: each pin refresh rewrites the example only where it names the version being moved off, and this one had fallen behind before that rule existed.

## [2.5.7] - 2026-10-13

### Changed

- **`lissy93/dashy:4.8.1` moved to `lissy93/dashy:4.8.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.6] - 2026-10-13

### Changed

- **`lissy93/dashy:4.8.0` moved to `lissy93/dashy:4.8.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [2.5.5] - 2026-10-10

### Changed

- **`lissy93/dashy:4.7.21` moved to `lissy93/dashy:4.8.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.4] - 2026-10-09

### Changed

- **`lissy93/dashy:4.7.19` moved to `lissy93/dashy:4.7.21`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.5.3] - 2026-10-07

### Changed

- **`lissy93/dashy:4.7.17` moved to `lissy93/dashy:4.7.19`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [2.5.2] - 2026-10-03

### Changed

- **`lissy93/dashy:4.7.14` moved to `lissy93/dashy:4.7.17`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.1] - 2026-10-01

### Changed

- **`lissy93/dashy:4.7.10` moved to `lissy93/dashy:4.7.14`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.5.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [2.4.8] - 2026-09-25

### Changed

- **`lissy93/dashy:4.7.8` moved to `lissy93/dashy:4.7.10`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.4.7] - 2026-09-25

### Changed

- **`lissy93/dashy:4.7.7` moved to `lissy93/dashy:4.7.8`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.4.6] - 2026-09-23

### Fixed

- **Dashy stayed down after a host reboot.** The application service had no restart policy while Traefik did, so after a reboot the proxy returned and answered for a dashboard that was not running. It now restarts on its own.

### Changed

- **The README's Testing section describes the workflows as they are.** It still listed the freshness check inside Deployment Verification after that check moved to its own workflow.
- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.
- **Checked daily, as the security policy already said.** This template's schedule was weekly while its SECURITY.md said the pins are re-resolved daily, and nothing recorded a reason for the difference. It now runs daily like the rest of the fleet.
- **`lissy93/dashy:4.7.5` moved to `lissy93/dashy:4.7.7`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

  Upstream's notes for 4.7.7 carry a line worth reading twice — "Use UID/GID=1000
  instead of node as default" — and upstream added documentation for overriding
  `--user` because of it. Asked of the images instead of the notes, nothing
  changes for this deployment: 4.7.5 declares `User=node` and runs as
  `uid=1000(node) gid=1000(node)`; 4.7.7 declares `User=1000:1000` and runs as
  `uid=1000(node) gid=1000(node)`. The same two numbers, written differently.
  The bind-mounted `./config.yml` needs no `chown`, and this compose file sets no
  `user:` override. If you added one, yours is the deployment that note is about.

## [2.4.5] - 2026-09-22

### Changed

- **`lissy93/dashy:4.7.4` moved to `lissy93/dashy:4.7.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.4.4] - 2026-09-21

### Changed

- **`lissy93/dashy:4.7.3` moved to `lissy93/dashy:4.7.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.4.3] - 2026-09-21

### Changed

- **`lissy93/dashy:4.6.14` moved to `lissy93/dashy:4.7.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.4.2] - 2026-09-14

### Changed

- **`lissy93/dashy:4.6.13` moved to `lissy93/dashy:4.6.14`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.4.1] - 2026-09-07

### Changed

- **`update.sh` names any new required variable before it moves.** An update can add a required variable; `docker compose up` used to stop on it after the checkout, with the tree already on the new tag. The script now lists the variables that appeared in `.env.example` since your version and refuses, before anything has moved, when a required one is not in your `.env`. Names only, never values.
- **`lissy93/dashy:4.6.9` moved to `lissy93/dashy:4.6.13`** (automated: the freshness check reported the lag, the deploy job booted the stack on the new image before this landed).

le
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

### Changed

- `lissy93/dashy` 4.6.7 to 4.6.9.

## [2.3.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [2.2.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [2.1.0] - 2026-09-02

### Added

- **`update.sh`**: unattended updates to the newest tagged release,
  and nothing else: a tag is cut only after CI has booted the pinned
  images and passed the smoke tests, so "update to the latest tag" means
  "update to a combination a machine has already run". It refuses to
  cross a major version on its own (`--allow-major` after reading the
  notes), refuses a checkout with local modifications, and supports
  `--dry-run`. Put it on a cron timer for hands-off minor/patch updates.

## [2.0.0] - 2026-09-02

### Changed (major: Dashy 3.x → 4.x)

- **Dashy updated to 4.6.7** (was release-3.1.15). The 4.x line is the
  active upstream line; 3.x receives no further releases. The shipped
  starter `config.yml` works unchanged, and in testing a 3.x-era config
  loaded cleanly. Still, skim your own `config.yml` against the
  [Dashy 4 docs](https://dashy.to/docs/) after upgrading.
- **Config mount moved to `/app/user-data/conf.yml`**: the path Dashy 4
  reads. If you override the volume in your own compose file, update the
  container-side path.
- **`platform: linux/amd64` removed**: 4.x images are multi-arch
  (amd64 + arm64), so ARM servers now run natively instead of under
  emulation.
- The freshness gate reads the newest Dashy version from Docker Hub tags
  instead of GitHub releases. Upstream publishes patch tags (such as
  4.6.7) without cutting a GitHub release for each.

## [1.0.0] - 2026-09-02

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Changed

- **Dashy updated to release-3.1.15** (was release-3.1.1) and **Traefik to
  v3.7** (was 3.2), both pinned by `tag@sha256:digest` in the compose
  `x-images` block. `git pull` delivers the tested versions;
  `DASHY_IMAGE_TAG` / `TRAEFIK_IMAGE_TAG` in `.env` override deliberately.
- Required variables (`DASHY_HOSTNAME`, `TRAEFIK_ACME_EMAIL`,
  `TRAEFIK_HOSTNAME`, `TRAEFIK_BASIC_AUTH`) now fail fast with a
  `${VAR:?…}` guard instead of silently deploying half-configured;
  `TRAEFIK_LOG_LEVEL` has a default.
- `.env` is no longer tracked in git. Copy `.env.example` to `.env` and
  fill in your values; the previous tracked file carried only example
  values, so nothing needs rotating.
- Removed the unused `DASHY_URL` variable.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; a Trivy
  scan of each pinned image; daily `check-pin-freshness` (digest drift +
  Dashy/Traefik release lag); and a deploy-and-test job that boots the
  full stack with an ephemeral `.env` and requires the Dashy UI to answer
  200 over HTTPS through Traefik.
- `.env.example` with generation commands; `.gitignore` for `.env`.

[Unreleased]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.50...HEAD
[2.5.50]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.49...v2.5.50
[2.5.49]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.48...v2.5.49
[2.5.48]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.47...v2.5.48
[2.5.47]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.46...v2.5.47
[2.5.46]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.45...v2.5.46
[2.5.45]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.44...v2.5.45
[2.5.44]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.43...v2.5.44
[2.5.43]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.42...v2.5.43
[2.5.42]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.41...v2.5.42
[2.5.41]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.40...v2.5.41
[2.5.40]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.39...v2.5.40
[2.5.39]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.38...v2.5.39
[2.5.38]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.37...v2.5.38
[2.5.37]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.36...v2.5.37
[2.5.36]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.35...v2.5.36
[2.5.35]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.34...v2.5.35
[2.5.34]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.33...v2.5.34
[2.5.33]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.32...v2.5.33
[2.5.32]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.31...v2.5.32
[2.5.31]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.30...v2.5.31
[2.5.30]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.29...v2.5.30
[2.5.29]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.28...v2.5.29
[2.5.28]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.27...v2.5.28
[2.5.27]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.26...v2.5.27
[2.5.26]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.25...v2.5.26
[2.5.25]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.24...v2.5.25
[2.5.24]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.23...v2.5.24
[2.5.23]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.22...v2.5.23
[2.5.22]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.21...v2.5.22
[2.5.21]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.20...v2.5.21
[2.5.20]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.19...v2.5.20
[2.5.19]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.18...v2.5.19
[2.5.18]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.17...v2.5.18
[2.5.17]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.16...v2.5.17
[2.5.16]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.15...v2.5.16
[2.5.15]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.14...v2.5.15
[2.5.14]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.13...v2.5.14
[2.5.13]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.12...v2.5.13
[2.5.12]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.11...v2.5.12
[2.5.11]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.10...v2.5.11
[2.5.10]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.9...v2.5.10
[2.5.9]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.8...v2.5.9
[2.5.8]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.7...v2.5.8
[2.5.7]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.6...v2.5.7
[2.5.6]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.5...v2.5.6
[2.5.5]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.4...v2.5.5
[2.5.4]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.3...v2.5.4
[2.5.3]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.2...v2.5.3
[2.5.2]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.4.8...v2.5.0
[2.4.5]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.4.4...v2.4.5
[2.4.4]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.4.3...v2.4.4
[2.4.3]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.4.2...v2.4.3
[2.4.2]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.4.1...v2.4.2
[2.4.1]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.4.0...v2.4.1
[2.4.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.3.0...v2.4.0
[2.3.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/heyvaldemar/dashy-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
