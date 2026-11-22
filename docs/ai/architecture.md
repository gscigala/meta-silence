# Layer architecture

## Scope and position

`meta-silence` is the product layer in the Silence OS workspace. The root `build/conf/bblayers.conf` loads it alongside Poky (`meta`, `meta-poky`, `meta-yocto-bsp`), OpenEmbedded (`meta-oe`, `meta-networking`, `meta-python`), and `meta-raspberrypi`. Root project architecture and build context are documented in [`../../../../docs/architecture/overview.md`](../../../../docs/architecture/overview.md) and [`../../../../docs/architecture/layers.md`](../../../../docs/architecture/layers.md).

The layer's `conf/layer.conf` registers collection `silence-layer`, priority 4, and Scarthgap compatibility. It adds `recipes-*/*/*.bb` and `recipes-*/*/*.bbappend` to BitBake's recipe discovery. It does not declare `LAYERDEPENDS` in the inspected version.

## Responsibilities visible in metadata

- `conf/distro/silence.conf` defines distro identity and policy, inherits Poky's distro configuration, selects systemd and `usrmerge`, removes NFS, and includes a machine-specific extra configuration.
- `recipes-core/images/` composes three images: `silence-image`, `silence-dev-image`, and `silence-cron-connected-clock-image`.
- Product application and library recipes provide connected-clock, Commutator providers/display manager, and e-paper components.
- Appends add product behavior to ConnMan, ALSA state, systemd, Raspberry Pi boot files, and Linux kernel metadata.

The root README documents Raspberry Pi Zero WH, Wi-Fi, and HiFiBerry DAC+ Zero as product intent. The root local configuration selects `raspberrypi0-wifi` but currently selects `DISTRO = "poky"`; these facts do not prove a built or deployed Silence image. Audio overlays are declared in the Linux and Raspberry Pi config appends. The e-paper recipes reference Raspberry Pi-specific `bcm2835` support.

## Configuration caveats

`conf/distro/silence.conf` includes `conf/machine/${MACHINE}-extra.conf`, but no such file is present in this layer's `conf/` tree. The include therefore remains an unresolved configuration issue for this checkout. No project-owned machine configuration is present. The README's proposed U-Boot and SPI settings are local configuration examples, not layer defaults.

The README also mentions `silence-commutator-image`; no recipe with that image name exists in the inspected layer. See [`validation.md`](validation.md) and root [`boot-process.md`](../../../../docs/architecture/boot-process.md) for limits on what metadata establishes.
