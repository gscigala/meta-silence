# Recipes and image composition

This is the canonical product-layer inventory. It describes declared metadata, not successful dependency resolution, packaging, or image construction. Re-read the actual recipes before editing.

## Images

| Image recipe | Declared role |
|---|---|
| `recipes-core/images/silence-image.bb` | Base image derived from `core-image-base`; installs ConnMan and timezone data, removes selected image features, and requests a read-only root filesystem. |
| `recipes-core/images/silence-dev-image.bb` | Base image plus development/debug features, product applications, test tools, and Dropbear as declared by the recipe. |
| `recipes-core/images/silence-cron-connected-clock-image.bb` | Base image plus the existing `connected-clock-with-cron` package. Its role is under review because Connected Clock is intended to start at boot. |

Image inclusion is controlled by these recipes and package groups. See [the recipe review](recipe-review-2026-12-20.md) before changing or removing the legacy cron variant.

## Product components

| Component | Recipe location | Declared integration |
|---|---|---|
| Connected clock | `recipes-multimedia/connected-clock/` | Meson/systemd; GStreamer and Boost dependencies; existing cron variant depends on `connected-clock` and `cronie`. |
| Commutator display manager | `recipes-multimedia/commutator-display-manager/` | Meson/systemd; declared native dependencies, submodule patch, and local service/cron files. |
| IDFM reports, Sytadin, Vigicrues | `recipes-multimedia/commutator-*` | Python setuptools/systemd; provider-specific runtime packages and local service/cron files; IDFM and Vigicrues units use substituted configuration values. |
| E-paper utility | `recipes-multimedia/epaper-utility/` | Meson/systemd, bcm2835, submodule patch, splash service, and cleaning cron. |
| Waveshare e-paper library/application | `recipes-support/waveshare-e-paper/` | Uses bcm2835, a pinned source revision, a local patch, and an installed bitmap. |
| `python3-pyvigicrues` | `recipes-devtools/python/` | PyPI source with setuptools3 integration. |

Connected Clock and Commutator services are intended to **start at boot**. The existing cron start/stop integration is a known follow-up item; do not disable their systemd activation to resolve it.

## Appends

- `recipes-bsp/alsa-state/alsa-state.bbappend` installs `alsa-base.conf`. The adjacent `asound.conf` is not currently referenced by `SRC_URI` or installed; see the recipe review.
- `recipes-bsp/bootfiles/rpi-config_%.bbappend` appends the HiFiBerry overlay setting during deploy.
- `recipes-connectivity/connman/connman_%.bbappend` adds a local ConnMan service and substitutes Wi-Fi settings during configure.
- `recipes-core/systemd/systemd_%.bbappend` adds the product time-wait-sync integration.
- `recipes-kernel/linux/linux-raspberrypi_%.bbappend` requests the HiFiBerry device-tree overlay.

For changes, inspect the complete recipe, adjacent files, selected upstream source revision, installed-file lists, and every affected image. Keep `DEPENDS`, `RDEPENDS:${PN}`, and image/package-group membership distinct. Root workflow guidance is in [adding-recipe.md](../../../../docs/workflows/adding-recipe.md).
