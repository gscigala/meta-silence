# Layer and recipe dependencies

## Layer relationships

The root `build/conf/bblayers.conf` supplies Poky (`meta`, `meta-poky`, `meta-yocto-bsp`), OpenEmbedded (`meta-oe`, `meta-networking`, `meta-python`), meta-raspberrypi, and meta-silence. The root [layer inventory](../../../../docs/architecture/layers.md) is the canonical project-wide list.

Inspect each configured layer's current `conf/layer.conf` for authoritative compatibility and `LAYERDEPENDS` declarations. The absence of a declaration in `meta-silence` does not prove that its distro and recipes need no metadata from other layers. A configured path list is not proof that all providers resolve or that parsing succeeds.

## Recipe dependency mechanisms

- `DEPENDS` expresses build-time recipe dependencies.
- `RDEPENDS:${PN}` expresses runtime package dependencies.
- `IMAGE_INSTALL` and package-group runtime dependencies control image membership.
- `inherit` selects build and integration classes such as `meson`, `setuptools3`, `systemd`, and `pkgconfig`.

Keep these mechanisms separate. Do not copy build dependencies into runtime dependencies without checking the packages and libraries actually required on the target. The canonical component examples and image composition are in [recipes.md](recipes.md); inspect the complete recipes for the current dependency graph.

## External sources and revisions

Recipes fetch code from external Git or PyPI sources. Fixed `SRCREV` values, `${AUTOREV}`, moving branches, layer synchronization pins, Poky versions, and the Silence OS `DISTRO_VERSION` are different mechanisms. Use the root [versioning checklist](../../../../docs/architecture/versioning.md) and record exact application and submodule revisions during validation.

The Commutator display manager and e-paper utility currently use `${AUTOREV}` in the audited recipe set. This is a reproducibility finding tracked in [the recipe review](recipe-review-2026-12-20.md), not a validated build result.

## Configuration inputs with security implications

The ConnMan append substitutes Wi-Fi name, passphrase, and security values into generated service configuration. Commutator recipes substitute service values into units. Keep real credentials out of tracked layer files, documentation, diffs, logs, and shared generated artifacts.
