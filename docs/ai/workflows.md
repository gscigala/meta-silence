# Development workflows

## Before a change

1. Check root and nested checkout status. `meta-silence` is an independent Git repository; changes here belong to that checkout.
2. Identify the owning recipe, append, image, distro setting, or hardware integration point. Read adjacent files and the canonical root documentation.
3. For appends, inspect the exact upstream recipe/version and relevant layer commits. Match the append filename to the upstream recipe and inspect wildcard applicability before editing.
4. Trace source URI, revision, submodules, custom tasks, patch context, build/runtime dependencies, installed files, and image membership.
5. Determine affected machines and images. Treat audio, SPI, kernel, boot, and device-tree changes as hardware-impacting.
6. For service changes, record the intended boot/cron policy. Connected Clock and Commutator services must start at boot; see [the recipe review](recipe-review-2026-12-20.md).

## Recipe and patch changes

Keep product-owned metadata in this layer. Keep patches and service/config files adjacent to their recipe unless a shared, reviewed mechanism is introduced. Check patch applicability against the selected source and submodule revisions. The display manager and e-paper utility define custom `do_patch` tasks; preserve the required task ordering and inspect the submodule layout before changing them.

Use `DEPENDS` for build-time requirements, `RDEPENDS:${PN}` for runtime packages, and image/package-group declarations for image membership. Do not substitute credentials into committed files. Pin moving sources deliberately rather than silently replacing existing revisions.

## Configuration and hardware

Read `conf/distro/silence.conf` and the effective root `build/conf/local.conf` before assuming active settings. The distro's machine-extra `include` is optional; inspect `BBPATH` and effective configuration instead of treating its absence from this layer as a parse error.

For audio changes, trace kernel overlay, boot `config.txt`, ALSA configuration, and card ordering. For e-paper changes, check display model, SPI, `bcm2835`, wiring, package ownership, and every bitmap consumer. See root [hardware-integration.md](../../../../docs/components/hardware-integration.md) and [debugging.md](../../../../docs/workflows/debugging.md).

## Build workflow and evidence

The root README documents layer synchronization, `docker/run.sh`, `sources/poky/oe-init-build-env`, and `time nice ionice bitbake <image>`. Confirm the actual workspace and generated environment first, and use the canonical image inventory in [recipes.md](recipes.md).

Do not launch a full build unless requested. See [validation.md](validation.md) and root [build.md](../../../../docs/workflows/build.md) for evidence levels and reporting requirements.
