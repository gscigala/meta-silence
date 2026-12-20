# meta-silence

Yocto product layer for Silence OS — <https://github.com/gscigala/silence-os>.

This repository is synchronized by the main Silence OS repository, but it is an independent Git checkout. The root repository supplies the layer set through `build/conf/bblayers.conf`; this layer supplies the `silence` distro, product images, application recipes, and product-specific appends.

## Documentation

- [Layer architecture](docs/ai/architecture.md)
- [Recipes and image composition](docs/ai/recipes.md)
- [Dependencies and source revisions](docs/ai/dependencies.md)
- [Development workflows](docs/ai/workflows.md)
- [Validation and evidence limits](docs/ai/validation.md)
- [Recipe review and follow-up](docs/ai/recipe-review-2026-12-20.md)

Project-wide synchronization, container, versioning, and build instructions are in the [root repository](../../README.md) and its [`docs/`](../../docs/) directory.

## Contributing

Inspect this repository's Git status and the active root configuration before editing. Keep product changes in this layer, use appends for upstream recipes where appropriate, and keep build dependencies, runtime dependencies, and image membership distinct. Do not commit credentials or generated build output.

Connected Clock and Commutator services are intended to start at boot. Existing cron integration and other recipe issues are documented for follow-up in [the recipe review](docs/ai/recipe-review-2026-12-20.md); that document does not claim that those recipe changes have already been applied.

No parsing, build, or hardware validation is implied by this README. See [validation](docs/ai/validation.md) before reporting a check as successful.
