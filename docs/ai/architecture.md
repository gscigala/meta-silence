# Layer architecture

## Scope and position

`meta-silence` is the Silence OS product layer. The root `build/conf/bblayers.conf` loads it alongside Poky, meta-openembedded, and meta-raspberrypi. It is an independent Git repository, not a directory tracked by the root repository.

Project-wide architecture and build context are documented in the root repository:

- [`docs/architecture/overview.md`](../../../../docs/architecture/overview.md)
- [`docs/architecture/layers.md`](../../../../docs/architecture/layers.md)
- [`docs/architecture/versioning.md`](../../../../docs/architecture/versioning.md)

The layer's `conf/layer.conf` is authoritative for its collection, priority, recipe discovery patterns, compatibility, and dependencies. Re-read it before changing the layer rather than relying on a copied inventory.

## Responsibilities

- `conf/distro/silence.conf`: product distro identity and policy, derived from Poky, with systemd and `usrmerge` selected and NFS removed.
- `recipes-core/images/`: product image composition; see [recipes.md](recipes.md) for the canonical inventory.
- `recipes-multimedia/`, `recipes-support/`, and `recipes-devtools/`: product applications and libraries.
- `recipes-bsp/`, `recipes-connectivity/`, `recipes-core/`, and `recipes-kernel/`: product appends and integration files.

The root README documents Raspberry Pi Zero WH, Wi-Fi, and HiFiBerry DAC+ Zero as product intent. The effective `MACHINE`, `DISTRO`, bootloader, and SPI settings must be read from the ignored local configuration and, when authorized, from BitBake's effective environment. Do not record private configuration values in this documentation.

## Configuration semantics

`conf/distro/silence.conf` uses `include conf/machine/${MACHINE}-extra.conf`. BitBake `include` is optional; `require` is mandatory. If the file is absent from this layer, inspect every `BBPATH` entry and the effective configuration to determine whether another layer supplies it or whether expected machine settings are missing. Its absence from `meta-silence` alone is not a parsing error.

## Service policy

Connected Clock and Commutator services are intended to **start at boot**. Existing cron start/stop entries are legacy integration to review, not a reason to disable systemd boot activation. See [the dated recipe review](recipe-review-2026-12-20.md) for the current static findings and planned recipe work.

See [validation.md](validation.md) for evidence limits and the root [boot-process.md](../../../../docs/architecture/boot-process.md) for hardware validation requirements.
