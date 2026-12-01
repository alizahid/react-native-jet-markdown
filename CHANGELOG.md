# Changelog

## [1.5.1](https://github.com/alizahid/react-native-jet-markdown/compare/v1.5.0...v1.5.1) (2026-12-01)


### Bug Fixes

* parse reddit spoilers that open a list item ([43c9cc2](https://github.com/alizahid/react-native-jet-markdown/commit/43c9cc21aa776e342ab9451cd47417f304dc6948))

# [1.5.0](https://github.com/alizahid/react-native-jet-markdown/compare/v1.4.0...v1.5.0) (2026-11-10)


### Features

* fontVariant for orderedListMarker ([f9fd4ee](https://github.com/alizahid/react-native-jet-markdown/commit/f9fd4eebfdbc8e0ef0a21f90c8414d3ecc7f7768))

# [1.4.0](https://github.com/alizahid/react-native-jet-markdown/compare/v1.3.0...v1.4.0) (2026-11-10)


### Features

* per-kind list marker styles with textAlign and horizontal margins ([f282d5a](https://github.com/alizahid/react-native-jet-markdown/commit/f282d5af37533e401f96f744887e2379e265d7b5))

# [1.3.0](https://github.com/alizahid/react-native-jet-markdown/compare/v1.2.0...v1.3.0) (2026-10-26)


### Bug Fixes

* render stray numbered lines like "1990." as text ([5b08ea7](https://github.com/alizahid/react-native-jet-markdown/commit/5b08ea71603e9e1353dfeb5a6c79c46e4726b25d))

## 1.2.0

### Added

- Image captions: a block image's non-empty alt text renders as a caption below it, inside the image block at the image's width. Style it with the new `styles.caption` (`MarkdownCaptionStyle`): text styles plus `marginTop` for spacing and `textAlign` for alignment within the image. `defaultStyles`: 14pt, muted, `marginTop` 6. Use empty alt text to omit it.
- Tapping a caption fires `onImagePress` with the image's frame (excluding the caption).

### Compatibility

- Block images with alt text now show it as a caption. Use empty alt text (`![](…)`) to keep the previous look.
- Image `backgroundColor` and `borderRadius` apply to the image only, not the caption below it.
- No breaking API changes from 1.1.0.

## 1.1.0

Includes the inline video support introduced in `1.1.0-beta.0` and the styling and sizing improvements from `1.1.0-beta.1`.

### Added

- HTML video embeds: `<video src="…" poster="…"/>` and paired `<video></video>` tags. Attributes support HTML quoting, entities, and case-insensitive names. Code and escaped tags remain literal.
- Native inline playback on iOS through the optional `react-native-jet-video` integration, including posters, native controls, fullscreen, and shared player pooling.
- Tap-to-play with offscreen pausing. Scrolling back leaves the video paused until another tap, and posters stay visible until the first play.
- `styles.video` and the exported `MarkdownVideoStyle` type, with the same options as image styles: `backgroundColor`, `borderRadius`, `height`, and `maxHeight`.
- Intrinsic video sizing: a full-width, 200-point placeholder resizes to the video's natural aspect ratio after metadata loads. Sizing follows image behavior, including height overrides, maximum height, and fitting the available width without upscaling.
- Video embeds preserve surrounding text and formatting, including within lists and block quotes. Rebinding an unchanged source preserves playback and loaded dimensions.

### Compatibility

- Inline playback requires `react-native-jet-video` 1.1.0 or later and its `react-native-nitro-modules` peer. Install pods and rebuild after adding or upgrading the native dependency.
- Jet Video remains optional: iOS falls back to an **Open video** link when the adapter is absent. Android renders video links; the web fallback continues to display raw markdown.
- Videos inside tables and spoilers render as links. Additional HTML video attributes and nested `<source>` elements are not interpreted.
- No breaking changes from 1.0.0.

## 1.0.0

First stable release of the native Fabric markdown renderer, with per-element styles, self-sizing layout, images, tables, spoilers, mentions, and shared parse/layout caches. Android support is experimental.
