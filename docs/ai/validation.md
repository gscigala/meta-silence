# Validation and evidence limits

## Evidence levels

Keep these levels distinct in every change report:

1. **Static inspection:** recipes, files, Git state, and upstream class/source code read without executing BitBake.
2. **Metadata validation:** layer listing, parsing, and effective-variable inspection in the configured environment.
3. **Package/build validation:** fetch, compile, package, and image tasks actually executed; these are not metadata-only checks.
4. **Target validation:** generated artifacts inspected and behavior tested on the Raspberry Pi Zero WH and attached peripherals.

A result at one level does not prove success at the next. No project-wide test suite or universally verified validation command is documented. Run only checks available and authorized for the task, and report both performed and unperformed checks.

## Pre-validation checklist

- Inspect root and nested `git status --short --branch`; record branches and commits.
- Confirm the selected synchronization playbook, actual checkouts, and `BBLAYERS` paths using the root [versioning checklist](../../../../docs/architecture/versioning.md).
- Review effective non-sensitive `MACHINE` and `DISTRO` values without exposing credentials.
- If machine-specific settings appear absent, inspect all `BBPATH` entries for `conf/machine/${MACHINE}-extra.conf`. Remember that `include` is optional and `require` is mandatory.
- Inspect recipe sources, revisions, submodules, dependencies, task overrides, patches, installed files, and image install lists.
- For service changes, record the intended boot/cron policy before editing. Connected Clock and Commutator must start at boot.
- Keep documentation-only changes outside recipes and product metadata unless a separately requested restoration is involved.

## Metadata and package checks

When authorized, useful checks to evaluate in the actual environment include `bitbake-layers show-layers`, `bitbake -p`, and `bitbake -e <recipe>`. Confirm the exact invocation and inspect its output rather than claiming success from the command's existence.

For recipe changes, verify the effective values relevant to the change, such as `SRCREV`, `DEPENDS`, `RDEPENDS`, `FILES`, `SYSTEMD_SERVICE`, and `SYSTEMD_AUTO_ENABLE`.

Package tasks can fetch and compile code. When separately authorized, inspect package manifests and installed-file lists to verify:

- service units and systemd presets;
- cron filenames, ownership, permissions, and system-crontab syntax;
- ALSA and e-paper configuration/bitmap paths;
- absence of unintended source paths or unpackaged files.

An image build is a separate, explicitly requested validation step.

## Target checks

For Connected Clock and Commutator, verify both `systemctl is-enabled` and `systemctl is-active` after boot, inspect the journal, and check whether any cron entry starts or stops the same unit. Boot startup is the intended policy.

For cron, inspect `/etc/cron.d` file modes and daemon logs. For audio, verify boot overlays, ALSA card ordering/default device, and physical DAC output. For e-paper, verify SPI, display model, wiring, bitmap existence/readability, and the actual cleaning/splash behavior.

No canonical flashing procedure or hardware test suite is documented in the inspected workflows. Do not claim boot, package, network, audio, or display behavior from metadata alone.

## Generated files and secrets

**Never commit secrets to this repository.** Wi-Fi passphrases, service tokens, private keys, and other credentials must not be added to recipes, appends, patches, service files, documentation, examples, or any other tracked file. Enter real secret values manually in the root repository's ignored `build/conf/local.conf`; use only placeholders in tracked metadata and documentation.

Do not hand-edit or commit generated build state such as `build/tmp`, caches, downloads, or build history. Treat credential-bearing generated ConnMan or service configuration as sensitive. Keep credentials out of documentation, diffs, logs, commits, and shared validation reports. Review staged changes carefully before committing.
