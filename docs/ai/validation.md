# Validation and evidence limits

## Checks supported by repository guidance

The root project documents a container-based build workflow using `docker/run.sh`, the Poky environment under `sources/poky/oe-init-build-env`, and `bitbake <image>`. The README documents `silence-image`, `silence-dev-image`, and `silence-cron-connected-clock-image` as image recipes present in this layer. It also names `silence-commutator-image`, for which this checkout has no recipe.

The repository documents no dedicated test suite and no verified metadata-only validation command. Do not invent or claim a successful `bitbake-layers` check. A full build is a build validation, not a substitute for target hardware validation, and should only be run when requested.

## Pre-validation checks

- Inspect root and nested `git status --short --branch`; note source layer branches/commits.
- Confirm the selected synchronization playbook and BBLAYERS paths.
- Review effective `MACHINE`, `DISTRO`, and private configuration values without exposing secrets.
- Resolve or account for the `conf/machine/${MACHINE}-extra.conf` include in `conf/distro/silence.conf`; this file is absent from the current layer.
- Inspect recipe sources, revisions, dependencies, task overrides, patches, and image install lists.
- Check that documentation-only changes remain outside `recipes-*`, `conf/`, and other BitBake integration points.

## Compatibility and hardware

The README identifies Raspberry Pi Zero WH and HiFiBerry DAC+ Zero as target intent. Kernel and boot appends configure the HiFiBerry overlay; e-paper recipes use bcm2835. The checked-in local configuration selects `raspberrypi0-wifi` with Poky, while the distro config has the unresolved machine-extra include. These facts do not demonstrate a successful Silence distro parse, image build, boot, Wi-Fi, audio, or display behavior.

For hardware-impacting changes, validate the generated deploy artifacts and actual target board. No canonical flashing procedure or hardware test suite is documented in the inspected root workflows. Record any unperformed parse, build, and device checks explicitly.

## Generated files and secrets

Do not hand-edit or commit generated build state such as `build/tmp`, caches, downloads, or build history. Treat credential-bearing generated ConnMan or service configuration as sensitive. Keep credentials out of documentation, diffs, and logs.
