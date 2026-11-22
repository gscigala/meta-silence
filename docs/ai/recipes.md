# Recipes and image composition

## Images

| Image recipe | Declared role |
|---|---|
| `recipes-core/images/silence-image.bb` | Base image derived from `core-image-base`; installs ConnMan and timezone data, removes selected image features, and requests a read-only root filesystem. |
| `recipes-core/images/silence-dev-image.bb` | Base image plus development/debug features, product applications, test tools, and Dropbear as declared by the recipe. |
| `recipes-core/images/silence-cron-connected-clock-image.bb` | Base image plus the clock-with-cron package. |

Image declarations show intended composition, not successful package resolution. The README's `silence-commutator-image` name has no matching image recipe in this layer.

## Product components

| Component | Recipe location | Metadata evidence |
|---|---|---|
| Connected clock | `recipes-multimedia/connected-clock/` | Meson/systemd recipe; declares GStreamer and Boost build/runtime dependencies. The cron variant depends on `connected-clock` and `cronie`. |
| Commutator display manager | `recipes-multimedia/commutator-display-manager/` | Meson/systemd; declares Boost, sdbus-c++, pugixml, OpenCV, nlohmann-json, and bcm2835. Uses a custom patch task and local service/cron files. |
| IDFM reports, Sytadin, Vigicrues | `recipes-multimedia/commutator-*` | Python setuptools/systemd recipes; install provider-specific service/cron files and declare Python runtime packages. IDFM and Vigicrues units are configured from recipe variables. |
| E-paper utility | `recipes-multimedia/epaper-utility/` | Meson/systemd, bcm2835 dependency, local cross-compilation patch and service/cron files. |
| Waveshare e-paper library/application | `recipes-support/waveshare-e-paper/` | Uses bcm2835, a pinned source revision, and a local patch. |
| `python3-pyvigicrues` | `recipes-devtools/python/` | PyPI source with checksum and setuptools3. |

## Appends

- `recipes-bsp/alsa-state/alsa-state.bbappend` installs local ALSA/modprobe configuration.
- `recipes-bsp/bootfiles/rpi-config_%.bbappend` appends the HiFiBerry overlay setting during deploy.
- `recipes-connectivity/connman/connman_%.bbappend` adds a local ConnMan service and substitutes Wi-Fi settings during configure.
- `recipes-core/systemd/systemd_%.bbappend` enables the time-wait-sync service link.
- `recipes-kernel/linux/linux-raspberrypi_%.bbappend` requests the HiFiBerry device-tree overlay.

For changes, inspect the complete recipe, its adjacent files, the selected upstream source revision, and each image's install list. Keep build dependencies (`DEPENDS`), runtime dependencies (`RDEPENDS:${PN}`), and image/package-group membership distinct. Root workflow guidance is in [`adding-recipe.md`](../../../../docs/workflows/adding-recipe.md).
