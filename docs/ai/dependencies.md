# Layer and recipe dependencies

## Layer relationships

The root `build/conf/bblayers.conf` configures these layers:

| Layer | Role evidenced by configured path |
|---|---|
| Poky `meta`, `meta-poky`, `meta-yocto-bsp` | OpenEmbedded core, Poky distro, and reference BSP metadata. |
| OpenEmbedded `meta-oe`, `meta-networking`, `meta-python` | Additional general, networking, and Python recipes. |
| `meta-raspberrypi` | Raspberry Pi machine, kernel, and boot metadata. |
| `meta-silence` | Product distro, images, recipes, and appends. |

`meta-silence/conf/layer.conf` does not declare `LAYERDEPENDS`. Its recipes refer to providers and classes supplied by the configured layers, and `silence.conf` requires Poky's distro configuration. The configured list is not proof that all dependencies resolve or that parsing succeeds. Check each layer's current `conf/layer.conf` and the active source synchronization configuration before changing layer composition.

## Recipe dependency mechanisms

- `DEPENDS` expresses build-time recipe dependencies. For example, connected-clock declares GStreamer and Boost; e-paper recipes declare bcm2835.
- `RDEPENDS:${PN}` expresses runtime package dependencies. The clock cron recipe names `connected-clock` and `cronie` here.
- Image `IMAGE_INSTALL` and package-group runtime dependencies control image membership. A standalone recipe is not automatically installed in an image.
- `inherit` selects build/integration classes; examples in this layer include `meson`, `setuptools3`, `systemd`, and `pkgconfig`.

These examples are taken from the product recipes and are not an exhaustive resolved dependency graph. For actual providers and versions, inspect the active layers and effective BitBake configuration.

## External sources and revisions

Recipes fetch code from external Git or PyPI sources. Some Git recipes use fixed `SRCREV`; the Commutator display manager and e-paper utility use `${AUTOREV}` in the inspected checkout. A moving revision is not an immutable or reproducible source selection. Layer synchronization playbooks in the root project select layer revisions, which are separate from recipe `SRCREV` values.

## Configuration inputs with security implications

The ConnMan append substitutes Wi-Fi name, passphrase, and security values into generated service configuration. Commutator recipes substitute service values into units. Keep real credentials out of tracked layer files, logs, and shared generated artifacts. Do not infer that generated outputs are safe to publish merely because the source recipe contains empty defaults.
