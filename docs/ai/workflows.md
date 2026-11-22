# Development workflows

## Before a change

1. Check root and nested checkout status. `meta-silence` is an independent Git repository; changes here belong to that checkout.
2. Identify the owning recipe, append, image, distro setting, or hardware integration point. Read adjacent files and the relevant root architecture/component/workflow docs.
3. For appends, inspect the exact upstream recipe/version and relevant layer commits. Wildcard appends in this layer use `%`.
4. Trace source URI, revision, submodules, custom tasks, patch context, build/runtime dependencies, and image membership.
5. Determine affected machine and images. Treat changes to audio, SPI, kernel, boot, or device-tree metadata as hardware-impacting.

## Recipe and patch changes

Keep product-owned metadata in this layer. Keep patches and service/config files adjacent to their recipe. Check patches against the selected source revision. The display manager and e-paper utility define custom `do_patch` tasks for cross-compilation patches; preserve task ordering and submodule assumptions. Keep revisions intentional and document moving sources when `${AUTOREV}` remains.

Use `DEPENDS` for build-time requirements, `RDEPENDS:${PN}` for runtime packages, and image recipe/package-group declarations for image membership. Do not substitute credentials into committed files.

## Configuration and hardware

Read `conf/distro/silence.conf` and the effective `build/conf/local.conf` before assuming active distro/machine settings. The distro includes a machine-extra file that is absent from the current layer. The README suggests a Raspberry Pi Zero WH target and local U-Boot/SPI settings, but those examples are not equivalent to verified defaults.

For audio changes, trace both kernel overlay and boot `config.txt` integration, then ALSA configuration. For e-paper changes, check display model, SPI configuration, bcm2835 use, wiring, and target board. See root [`hardware-integration.md`](../../../../docs/components/hardware-integration.md) and [`debugging.md`](../../../../docs/workflows/debugging.md).

## Build workflow limits

The root README documents layer synchronization, `docker/run.sh`, sourcing the Poky build environment, and `time nice ionice bitbake <image>`. Its Poky path differs from the checked-in container entrypoint, which uses `sources/poky`. Confirm the actual workspace and generated environment first. Do not assume the README's advertised image names all exist. See root [`build.md`](../../../../docs/workflows/build.md).
