# meta-silence contributor guidance

`meta-silence` is the Silence OS product layer. It supplies the `silence` distro configuration, image recipes, product applications, and product-specific appends. It is a separate Git checkout loaded with Poky, meta-openembedded, and meta-raspberrypi by the root project's `build/conf/bblayers.conf`.

## Navigation

- `conf/layer.conf`: collection, priority, and layer-series compatibility.
- `conf/distro/silence.conf`: distro policy and optional machine-extra include.
- `recipes-core/images/`: image composition.
- `recipes-multimedia/`, `recipes-support/`, `recipes-devtools/`: product applications and libraries.
- `recipes-bsp/`, `recipes-connectivity/`, `recipes-kernel/`: appends and local files.
- `docs/ai/`: canonical product-layer architecture, recipe, dependency, workflow, and validation notes.
- Root `AGENTS.md` and `docs/`: project-wide orchestration, build, and hardware constraints.

Always inspect this checkout's Git state, the active layer revisions, and the effective BitBake configuration before trusting documentation or making a change.

## Change rules

- Check `git status --short --branch` before editing; changes here belong to the `meta-silence` repository, not the root repository.
- Put product behavior in this layer. Use a `.bbappend` for upstream recipes, match its filename to the target recipe, and inspect the actual upstream recipe and active revisions first.
- Keep patches and support files with their recipe. Preserve custom `do_patch` ordering for submodule-based recipes and check patches against the selected source revision.
- Keep source revisions intentional. Some recipes pin `SRCREV`; others use `${AUTOREV}`. Do not claim a moving source is reproducible or silently replace a pin.
- Keep build-time `DEPENDS`, runtime `RDEPENDS`, and image/package-group membership separate. A recipe is not included in an image unless the image or a package group installs it.
- Keep credentials out of metadata, documentation, diffs, and logs. ConnMan values and Commutator service values can be substituted into generated files; treat those outputs as sensitive.
- Do not modify upstream layer clones to implement product behavior. Do not change machine, distro, image, or recipe metadata for a documentation-only task.
- Connected Clock and Commutator services are intended to **start at boot**. Do not disable their systemd boot activation when cleaning up the existing cron integration; review the cron start/stop entries and image composition separately. See `docs/ai/recipe-review-2026-12-20.md`.

## Configuration and validation

`include` is optional in BitBake, while `require` is mandatory. The optional `conf/machine/${MACHINE}-extra.conf` include must be evaluated through `BBPATH` and the effective configuration; its absence from this layer alone is not a parsing error.

The root README documents builds through `docker/run.sh`, the sourced Poky environment, and `bitbake <image>`. No layer test suite or universally verified metadata-only check is documented. Do not report parsing, build, package, or device validation unless it was actually performed, and do not launch a full build unless requested.

Treat `build/tmp`, caches, downloads, and other generated state as build output. Do not hand-edit or commit it. Hardware changes can affect Raspberry Pi boot, SPI, device trees, audio overlays, and the HiFiBerry DAC; validate against the actual target before deployment.
