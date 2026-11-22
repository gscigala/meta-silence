# meta-silence contributor guidance

`meta-silence` is the Silence OS product layer. It supplies the `silence` distro configuration, three image recipes, product application recipes, and product-specific appends for audio, boot, networking, and systemd. It is loaded with Poky, meta-openembedded, and meta-raspberrypi from the root project's `build/conf/bblayers.conf`; it is a separate Git checkout.

## Navigation

- `conf/layer.conf`: collection name, priority, and Scarthgap compatibility.
- `conf/distro/silence.conf`: distro policy and machine-extra include.
- `recipes-core/images/`: base, development, and clock image composition.
- `recipes-multimedia/`, `recipes-support/`, `recipes-devtools/`: product applications and libraries.
- `recipes-bsp/`, `recipes-connectivity/`, `recipes-kernel/`: appends and their local files.
- [`docs/ai/`](docs/ai/): evidence-based architecture, recipe, dependency, workflow, and validation notes.
- Root [`AGENTS.md`](../../AGENTS.md) and [`docs/`](../../docs/): project-wide constraints and broader build/hardware documentation.

## Change rules

- Check this checkout's `git status` before editing; do not treat the layer as root-repository files.
- Put product behavior here. Use a `.bbappend` for upstream recipes and match its name to the target recipe; inspect the actual upstream recipe and active layer revisions first.
- Keep patches and support files with their recipe. Preserve custom `do_patch` ordering for submodule-based recipes and check patches against the selected source revision.
- Keep source revisions intentional. Some recipes pin `SRCREV`, while others use `${AUTOREV}`; do not claim a moving source is reproducible.
- Keep build-time `DEPENDS`, runtime `RDEPENDS`, and image membership separate. A recipe is not included in an image unless the image or a package group installs it.
- Keep credentials out of metadata and logs. ConnMan values and Commutator service values can be substituted into generated files.
- Do not modify upstream layer clones to implement product behavior. Do not change machine, distro, image, or recipe metadata when a task is limited to documentation tooling.

## Validation and safety

The root README documents builds through `docker/run.sh`, the sourced Poky environment, and `bitbake <image>`; no layer test suite or verified metadata-only check is documented. Do not report parsing, build, package, or device validation unless it was actually performed. Do not launch a full build unless requested.

Treat `build/tmp`, caches, downloads, and other generated state as build output. Do not hand-edit or commit it. Hardware changes can affect Raspberry Pi boot, SPI, device trees, audio overlays, and the HiFiBerry DAC; validate against the actual target before deployment. `silence.conf` currently includes `conf/machine/${MACHINE}-extra.conf`, which is absent from this layer, so distro parsing is not established by the metadata alone.
