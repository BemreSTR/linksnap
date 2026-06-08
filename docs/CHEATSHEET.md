# LinkSnap — Quick Reference (Cheat Sheet)

## One-Line Summary
> A Rust crate that takes a URL and returns structured metadata (title, description,
> image, author, oEmbed) by fetching the page and parsing OG tags, Twitter Cards,
> JSON-LD, and plain HTML — with full oEmbed support.

## Crate Name
`linksnap`

## Core Function Signature
```rust
pub async fn fetch(url: &str) -> Result<Metadata, LinkSnapError>
pub async fn fetch_with_options(url: &str, options: Options) -> Result<Metadata, LinkSnapError>
```

## Extraction Priority (per field)
| Field | Priority |
|---|---|
| title | og:title → twitter:title → JSON-LD → `<title>` |
| description | og:description → twitter:description → JSON-LD → meta description |
| image | og:image → twitter:image → JSON-LD image |
| author | article:author → JSON-LD author → meta author |
| favicon | `<link rel="icon">` → `/favicon.ico` |

## Key Dependencies
- HTTP: `reqwest` with `rustls-tls` (no OpenSSL)
- HTML: `scraper`
- JSON: `serde_json`
- Errors: `thiserror`
- Async: `tokio`

## Files to Create
```
our-crate/src/
  lib.rs      ← public API
  types.rs    ← structs
  error.rs    ← errors
  fetch.rs    ← HTTP
  extract.rs  ← HTML parsing
  oembed.rs   ← oEmbed
```

## References Location
```
references/js/unfurl.js/          ← PRIMARY reference
references/js/open-graph-scraper/ ← SECONDARY reference
references/rust-existing/opengraph/ ← What NOT to do
```

## Quality Gates
```bash
cargo build --release   # must succeed
cargo test              # must pass
cargo clippy            # zero warnings
cargo doc               # no errors
```

## Hard Rules
- No `unwrap()` in library code
- No `unsafe` code
- No OpenSSL
- No blocking HTTP calls
- Full doc comments on all public items
