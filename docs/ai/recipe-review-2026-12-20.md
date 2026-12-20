# Recipe review and follow-up — 2026-12-20

## Status and scope

This document records static findings and the planned second change set. **No recipe, service, cron, patch, image, or append changes have been applied as part of this document.** Findings are not claims of a failed BitBake parse, package task, image build, or hardware test.

The project owner confirmed the following functional policy on 2026-12-20:

- **Connected Clock services must start at boot.**
- **Commutator services must start at boot.**
- Do not set `SYSTEMD_AUTO_ENABLE` to `disable` for these units to resolve the existing cron integration.
- Review and remove or deprecate conflicting cron start/stop behavior separately.

## Priority 1 — Align cron with boot-time service startup

### Current static evidence

Yocto's `systemd` class enables services at boot by default unless `SYSTEMD_AUTO_ENABLE` is set to `disable`; see the [official Scarthgap systemd class documentation](https://docs.yoctoproject.org/scarthgap/ref-manual/classes.html#ref-classes-systemd). The audited recipes declare `SYSTEMD_SERVICE:${PN}` but do not override that default.

At the same time, these files install cron entries that start and stop the same units:

- `recipes-multimedia/connected-clock/connected-clock-with-cron.bb` generates `/etc/cron.d/connected-clock.crontab`.
- `recipes-multimedia/commutator-display-manager/files/commutator-display-manager.cron`.
- `recipes-multimedia/commutator-idfm-line-reports/files/commutator-idfm-line-reports.cron`.
- `recipes-multimedia/commutator-sytadin/files/commutator-sytadin.cron`.
- `recipes-multimedia/commutator-vigicrues/files/commutator-vigicrues.cron`.

This conflicts with the confirmed boot-time policy: the units can already start at boot, and cron can subsequently stop them. `commutator-display-manager.service` also has `Requires=` and `After=` relationships with the three provider units, so changing only one unit would not define a coherent stack policy.

### Planned changes

1. Keep boot activation enabled for `connected-clock.service`, `commutator-display-manager.service`, and the three Commutator provider services. Making the existing default explicit with `SYSTEMD_AUTO_ENABLE:${PN} = "enable"` is optional; do not change it to `disable`.
2. Remove the Commutator cron start/stop entries and their installation from the four Commutator recipes. Remove `cronie` from their `RDEPENDS:${PN}` only after confirming that no installed application or other file still needs it.
3. Remove the generated Connected Clock start/stop cron entries and reassess `connected-clock-with-cron.bb` and its `cronie` dependency.
4. Reassess `silence-cron-connected-clock-image.bb` and its use in `silence-dev-image.bb`. Do not silently delete or rename this public image target: choose and document whether to retire it, retain it as a compatibility alias, or replace it with a boot-based image composition.
5. Update image/component documentation and commit these recipe changes separately from unrelated cleanup.

### Validation after implementation

- Inspect effective `SYSTEMD_SERVICE` and `SYSTEMD_AUTO_ENABLE` values and generated systemd presets/package scripts.
- Inspect package manifests to ensure obsolete cron files are absent and required units remain installed.
- On the target, verify `systemctl is-enabled` and `systemctl is-active` after boot for the clock and the complete Commutator stack.
- Inspect the journal and `/etc/cron.d` to confirm that no legacy entry stops or duplicates those services.

## Priority 1 — Fix the e-paper cleaning cron file

`recipes-multimedia/epaper-utility/files/epaper-utility-clean.cron` is installed into `/etc/cron.d`, but its entry is:

```cron
5 1 * * * /usr/bin/epaper-utility -c 5
```

A system crontab requires a user field. The recipe also uses `install` without an explicit mode, unlike the other cron installations.

### Planned changes

- Add the intended user, expected to be `root` unless a dedicated service user is introduced:

  ```cron
  5 1 * * * root /usr/bin/epaper-utility -c 5
  ```

- Install the file explicitly as root-owned mode `0644` through the recipe/package installation mechanism.
- Keep this cleaning schedule independent of the Connected Clock/Commutator boot policy.

Cronie 1.7.2's `not_a_crontab()` does **not** reject filenames merely because they contain a dot. Therefore `.cron` and `.crontab` suffixes are not, by themselves, findings to fix. Validate the actual installed files rather than renaming them speculatively.

### Validation after implementation

Inspect the packaged file's owner, mode, and contents; check Cronie logs for syntax/permission errors; and test the cleaning operation on the actual display.

## Priority 1 — Unify e-paper bitmap paths and ownership

The audited files reference three different locations:

- Cross-compilation patches: `/etc/e-paper/2in15g.bmp`.
- `waveshare-e-paper.bb`: installs `2in15g.bmp` under `/etc/waveshare-e-paper/`.
- `epaper-utility-splash.service`: reads `/etc/epaper/splash.bmp`, but no installation of `splash.bmp` was found.

### Planned changes

1. Choose one canonical configuration directory and document it. `/etc/epaper/` is a candidate because the splash unit already uses it; confirm all consumers before selecting it.
2. Update every patch and installation path to that canonical location.
3. Give each bitmap one clear owning package and install it with an explicit mode. Add the missing splash bitmap to the appropriate recipe/`SRC_URI` only if it is intended to be shipped; otherwise correct the unit to use an existing asset.
4. Check read-only-rootfs compatibility and avoid duplicating identical assets across packages without a reason.
5. Recheck patch context against the exact fetched source and submodule revisions after changing paths.

### Validation after implementation

Inspect package manifests for every bitmap and unit, verify all absolute paths in the target root filesystem, and test splash and cleaning behavior on the Waveshare 2.15-inch G hardware.

## Priority 2 — Correct packaging declarations

Five recipes contain:

```bitbake
FILES:${PN}:append = "${THISDIR}/files"
```

The affected recipes are Connected Clock, Commutator display manager, IDFM, Sytadin, and Vigicrues.

Scarthgap's packaging code searches `FILES` entries from the package staging root. An absolute `${THISDIR}/files` source-directory path is therefore not a valid way to declare installed target files. Static inspection does **not** establish that source files leak into packages; the declaration appears incorrect or ineffective and must be checked against actual package manifests.

### Planned changes

- Remove these source-directory entries after confirming they are unnecessary.
- Declare only explicit installed paths under `${D}`-equivalent target locations, using the existing package splitting defaults where they already cover the files.
- Inspect package manifests before and after to ensure services, cron files (while still required), D-Bus policies, Python modules, and application assets remain in the intended packages.

## Priority 2 — Resolve the unused ALSA configuration

`recipes-bsp/alsa-state/alsa-state/asound.conf` exists and selects card 1 as the default PCM/control device, but `alsa-state.bbappend` neither adds it to `SRC_URI` nor installs it. The append currently installs only `alsa-base.conf`.

### Planned changes

- Confirm the intended HiFiBerry/ALSA card ordering on the target.
- If `asound.conf` is required, add it to `SRC_URI`, install it at the intended `/etc/asound.conf` path with mode `0644`, and ensure `FILES` covers it.
- If it is obsolete, remove it in a separately reviewed cleanup rather than leaving an unused configuration that appears active.
- Keep modprobe ordering, kernel/boot overlays, and userspace default-device configuration consistent.

### Validation after implementation

Inspect the packaged ALSA files and verify card numbering, `aplay -l`, the default PCM/control device, and actual audio output on the Raspberry Pi Zero WH with HiFiBerry DAC+ Zero.

## Priority 2 — Make application source revisions reproducible

`commutator-display-manager.bb` and `epaper-utility.bb` use `${AUTOREV}` with moving branches. Their builds can therefore change without a recipe revision change; submodule-based recipes also require attention to submodule revisions.

### Planned changes

- Select known-good upstream commits through the project's normal review process.
- Replace `${AUTOREV}` with intentional pinned `SRCREV` values when reproducibility is required; do not invent or silently substitute revisions during documentation work.
- Record main-source and relevant submodule revisions in the validation report.
- Reapply and review patches against those exact revisions.

## Priority 3 — Reduce patch duplication safely

Equivalent e-paper cross-compilation patches are duplicated in the Waveshare, e-paper utility, and Commutator display-manager recipe areas.

### Planned changes

- Compare the patches and their target source/submodule layouts before consolidating anything.
- If they are genuinely identical and applicable to the same upstream revision, introduce one reviewed shared patch/include mechanism with clear ownership.
- Otherwise keep recipe-local patches and document why their contexts differ.
- Preserve custom `do_patch` ordering and avoid broad refactoring mixed with functional cron/path fixes.

## Priority 3 — Review license metadata

Static findings include:

- `waveshare-e-paper.bb`: `LICENSE = "CLOSED"`.
- `python3-pyvigicrues_0.0.1.bb`: `LICENSE = "CLOSED"` and an empty `LIC_FILES_CHKSUM`.
- `silence-cron-connected-clock-image.bb`: legacy-looking `LICENSE = "GPLv3"`, while neighboring recipes use `GPL-3.0-only`.

### Planned changes

- Inspect each upstream project's actual license and the project-owned image/recipe licensing intent.
- Replace `CLOSED` only when the upstream license and redistribution terms have been verified; add the correct license-file checksum where required.
- Normalize image license identifiers only after confirming their meaning; do not treat this as a cosmetic bulk edit.
- Run the appropriate license/QA checks when authorized and record any remaining compliance work.

## Suggested implementation order

Use separate, reviewable commits when implementation is authorized:

1. Boot/cron policy for Connected Clock and Commutator, including an explicit decision on the legacy cron image.
2. E-paper cron syntax/mode and canonical bitmap paths.
3. `FILES` and ALSA packaging corrections.
4. Source revision pinning and patch deduplication.
5. License metadata review.

## Validation matrix and current limits

| Level | Planned evidence | Status for this document |
|---|---|---|
| Static | Recipe/file/source inspection and `git diff --check` | Findings recorded; no recipe edits made |
| Metadata | `bitbake-layers`, `bitbake -p`, `bitbake -e` in the configured environment | Not run |
| Package | Package tasks, manifests, presets, modes, installed paths | Not run |
| Image | Explicitly requested image build | Not run |
| Hardware | Boot services, cron, ALSA, SPI/e-paper on target | Not run |

Do not report any of the unrun levels as validated. See [validation.md](validation.md) for the durable validation procedure.
