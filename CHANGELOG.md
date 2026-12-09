# Changelog

## 0.2.0

### Breaking changes

- **Requires Sanity Studio v7.** The `sanity` peer dependency is now `^7.0.0`; Studio v6 is no longer supported. Stay on `0.1.x` for Studio v6.
- Peer dependencies now require `react` and `react-dom` `^19.3.1` (React 18 and earlier React 19 releases are no longer supported). `react-dom` is now listed as a peer dependency.
- Requires Node.js 22.21 or later (`engines.node: ">=22.21"`).

### Changes

- Updated imports for the Studio v7 entry points. `SearchResultItemPreview` and `useFormCallbacks` are now imported from Studio's private internals entry, since v7 has no public equivalent; the loading placeholder in a spot's popover now uses the public `DefaultPreview`.
- The plugin's public API (`hotspotPicker`, `HotspotPicker`, `HotspotPickerInput`, `hotspotFields`, `DEFAULT_TYPE_NAME` and the exported types) is unchanged.

## 0.1.1

- README: document the `hotspotImage` type.
