# Zabbix 7.4.16 — ReadyStack release `7.4.16-CE-ubuntu24.04-r9`

Generated 2026-12-31 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/zabbix:7.4.16-CE-ubuntu24.04-r9` (linux/amd64). Index digest `sha256:fbb660738bfa535037abd1a2e87523125fb38e9237d3ee2b510d026d75c8f821` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:377ec835a61c630c624e74e0c4f7be4010e1393a855799c38099b710f7f80554` [`TARGET_DIGEST.txt`].
- **Upstream:** Zabbix 7.4.16 built from source at `7.4.16` of https://github.com/zabbix/zabbix — upstream notes: https://github.com/zabbix/zabbix/releases/tag/7.4.16 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `zabbix`.
- **Build:** `source-rebuild-c`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `7.4.16-CE-ubuntu24.04-r8`.

## What changed in this release

- Upstream version unchanged (7.4.16); ReadyStack rebuild.
- Zabbix 7.4.16 is unchanged from the release this supersedes (7.4.16-CE-ubuntu24.04-r8); this release rebuilds it on a refreshed `ubuntu:24.04` base. Changes: `libc6` and `libc-bin` move from 2.39-0ubuntu8.12 to 2.39-0ubuntu8.14 (CVE-2026-100290, CVE-2026-115819, CVE-2026-121758, CVE-2026-124024, ...); `libicu74` moves from 74.2-1ubuntu3.2 to 74.2-1ubuntu3.3 (UBUNTU-CVE-2025-5222, USN-9584-1); `libpq5` and `postgresql-client-16` move from 16.15-0ubuntu0.24.04.1 to 16.16-0ubuntu0.24.04.1 (CVE-2026-116303, CVE-2026-116304, CVE-2026-116306, CVE-2026-116307, ...); `libcurl4t64` moves from 8.5.0-2ubuntu10.16 to 8.5.0-2ubuntu10.18 (CVE-2026-111951, CVE-2026-125700, UBUNTU-CVE-2026-8286, UBUNTU-CVE-2026-8926); `perl`, `perl-base`, `perl-modules-5.38` and `libperl5.38t64` move from 5.38.2-3.2ubuntu0.7 to 5.38.2-3.2ubuntu0.9 (CVE-2026-139841, CVE-2026-139842, CVE-2026-139843, CVE-2026-139845, ...); `libgssapi-krb5-2`, `libk5crypto3`, `libkrb5-3` and `libkrb5support0` move from 1.20.1-6ubuntu2.12 to 1.20.1-6ubuntu2.13 (CVE-2026-131918, CVE-2026-137717, CVE-2026-138338, CVE-2026-144713, ...); `login` and `passwd` move from 1:4.13+dfsg1-4ubuntu3.2 to 1:4.13+dfsg1-4ubuntu3.4 (CVE-2026-150246); `gcc-14-base`, `libgcc-s1` and `libstdc++6` move from 14.2.0-4ubuntu2~24.04.1 to 14.2.0-4ubuntu2~24.04.2 (CVE-2026-102010); `tar` moves from 1.35+dfsg-3ubuntu0.4 to 1.35+dfsg-3ubuntu0.5 (CVE-2026-18477, CVE-2026-18508); `dpkg` moves from 1.22.6ubuntu6.6 to 1.22.6ubuntu6.7 (CVE-2026-91094); `libzstd1` moves from 1.5.5+dfsg2-2build1.1 to 1.5.5+dfsg2-2ubuntu0.1 (CVE-2026-124851); and `gpgv` moves from 2.4.4-2ubuntu17.6 to 2.4.4-2ubuntu17.7. Settings, ports and the database are those of 7.4.16-CE-ubuntu24.04-r8: replace the container with this image, connected to the same database.

## Security status at release (measured 2026-12-29)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `zabbix` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/zabbix:7.4.16-CE-ubuntu24.04-r9` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Known default credential (upstream behaviour, kept):** `Admin` / `zabbix` — upstream's default password for the frontend/API super-admin account Admin, which the schema this image loads into an empty database seeds (create/src/data.tmpl, users row 1: bcrypt hash $2y$10$92nDno4n0Zm7Ej7Jfsz8WukBfgSS/U0QkIuu8WkJPihXBb2A1UrEK; checked 2026-10-22 with bcrypt.checkpw: it is "zabbix"). The account is used only through a Zabbix web frontend, which this image does not contain; change the password in the frontend at the first sign-in, before the frontend is reachable by anyone else. Change it before exposing the service.
- **Before exposing this service:** The schema seeds the frontend account Admin with password zabbix: change it as soon as a frontend is connected.
- **Before exposing this service:** Port 10051 accepts data from any agent or sender that can reach it: keep it on a private network or configure TLS/PSK for agents.

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:377ec835a61c630c624e74e0c4f7be4010e1393a855799c38099b710f7f80554`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 7 of 7 use cases passed (7 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **high** (upstream): Ships a known default credential (Admin) [`RSD-zabbix-1c210a69f2`]

## Defects fixed

- 13 problems found before release and fixed before it shipped (13 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/zabbix:7.4.16-CE-ubuntu24.04-r9
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

