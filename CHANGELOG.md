# Changelog

All notable changes to this project are documented here.

## [0.1.1] - 2026-12-10

### Fixed

- The in-process catalog now invalidates when routing inputs change, not only when
  `catalog_ttl_seconds` expires. The key covers `provider_models_cache.json`, `config.yaml`, `.env`,
  `ui-preferences.json` and the plugin directories, so a model-list refresh is visible to the next
  route without restarting the gateway or Desktop app.
- `provider_models_cache.json` is authoritative for provider model additions and removals. An
  explicit empty model list keeps that provider empty instead of falling back to a TTL snapshot or
  the static catalog.
- A discovered provider no longer inherits stale model ids from `visible-models`. A model removed by
  a provider refresh disappears instead of being appended back into the catalog.
- A provider with no visible and no known picker entries is treated as new and included with its
  discovered models. This makes a newly added provider usable before a picker edit.
- A provider that remains only in `visible-models` after its plugin was removed is added only when
  core can resolve credentials for it. Removed providers no longer reappear as dead routes.

### Changed

- README and `docs/internals.md` document catalog freshness, provider plugin load boundaries, and
  the old-session behavior: route resolution is per call, while the session's tool schema is fixed
  at creation.
- Tests now cover new providers, removed providers, removed models, explicit empty provider caches,
  and cache invalidation when a model input changes.

## [0.1.0] - 2026-11-20

Initial release.
