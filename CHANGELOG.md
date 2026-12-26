# Changelog

All notable changes to `@arpadroid/signals` will be documented in this file.

## 1.1.0 - 2026-12-25

### Changed

- Aligned this package and its `@arpadroid` dependency requirements with the coordinated `1.1.0` release.

## 0.0.2 - 2026-12-23

- Republished the complete generated `dist/@types` tree required by the root and observer subpath exports.
- Updated `@arpadroid/tools-iso` to the declaration-complete `0.0.2` patch release.

## 0.0.1 - 2026-12-23

- Added an isomorphic ESM observer mixin with subscribe, signal, unsubscribe, and off helpers.
- Added TypeScript declarations for the package root and `observerTool` subpath.
- Preserved consumer instance types through the return type of `observerMixin`.
- Added deterministic clean, build, type-check, lint, and test release gates.
- Excluded tests, build configuration, and generated test declarations from the published package.
- Added package documentation, changelog, license, and public registry metadata.
