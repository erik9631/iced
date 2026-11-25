# The fork

`erik9631/iced`, a GitHub fork of [iced-rs/iced](https://github.com/iced-rs/iced). Branch `fork` is upstream at `98bd48fe011efc0ec5819fee0fa7673a7169ff11` (its development branch, 0.15-dev), the commit `iced_kit` (rust-libs) is built for, plus these changes, one commit each:

- **Clipboard in the browser** (`winit/Cargo.toml`, `winit/src/clipboard.rs`): iced-rs/iced#3355, "Implement clipboard support for wasm". Upstream iced's web clipboard always fails, so copy and paste did nothing in WebAssembly.
- **Selectable text with links** (`widget/src/text/rich.rs`): in a `rich_text` with `selectable(true)`, a press on a link is no longer captured, so the runtime starts a text selection there too, and the link fires only on a click (press and release less than 4 px apart), not at the end of a drag. Rich text without `selectable` behaves as upstream. Without this, text whose every word is a link (`iced_kit::span_text::SpanText` with `on_press`) could not be selected.
- **Scrollables that follow their end** (`widget/src/scrollable.rs`, `Scrollable::stick_to_end(bool)`): a sticky scrollable starts at the end and stays there as the content grows, while the view is at the end; scrolled away it keeps what is shown in place, scrolled back to the end it follows again. For chats and logs (`iced_kit::feed::Feed`).
- **Glyphs without an image** (`vello_cpu/src/text.rs`, `GlyphCache`): a glyph with no image (a space) never entered the cache, so the software renderer scaled it again every frame, its font's hinting program included. `GlyphCache` now remembers such glyphs (`empty`, cleared on trim) and skips them. Measured in rust-libs on 2026-11-25: a page of 1000 key-value components 16.9 -> 10.2 ms per frame, a theme switch 10.1 -> 7.3 ms. A candidate to send upstream; no PR yet.

Everything else is upstream, unchanged.

## Leaving a change behind

When upstream merges a change (or fixes the problem otherwise), the next move to a newer upstream drops that commit and this list loses its entry. When the list is empty, rust-libs points back at upstream iced and this fork is archived.
