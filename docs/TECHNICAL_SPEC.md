# LinkSnap — Technical Specification

## Crate Name
`linksnap`

## Language & Edition
Rust 2021 edition

## Async Runtime
`tokio` (the de-facto standard for async Rust)

---

## Public API

The API must be simple. A developer should be able to use this crate in under 5 minutes.

### Primary Function

```rust
pub async fn fetch(url: &str) -> Result<Metadata, LinkSnapError>
```

### With Options

```rust
pub async fn fetch_with_options(url: &str, options: Options) -> Result<Metadata, LinkSnapError>
```

### The Metadata Struct

```rust
pub struct Metadata {
    pub url: String,               // final URL after redirects
    pub title: Option<String>,
    pub description: Option<String>,
    pub image: Option<String>,     // URL of the preview image
    pub author: Option<String>,
    pub site_name: Option<String>,
    pub og_type: Option<String>,   // "article", "video", "website", etc.
    pub favicon: Option<String>,
    pub theme_color: Option<String>,
    pub twitter_card: Option<TwitterCard>,
    pub oembed: Option<OEmbed>,    // Rich embed data if available
}
```

### The Options Struct

```rust
pub struct Options {
    pub timeout_ms: u64,           // default: 10_000 (10 seconds)
    pub user_agent: String,        // default: realistic browser UA
    pub max_redirects: u8,         // default: 5
    pub fetch_oembed: bool,        // default: true
    pub max_html_bytes: usize,     // default: 2_000_000 (2MB)
}
```

---

## Metadata Extraction Pipeline

The extraction follows a priority chain. For each field, the first source that
provides a value wins:

### Title Priority
1. `og:title`
2. `twitter:title`
3. JSON-LD `name` or `headline`
4. HTML `<title>` tag

### Description Priority
1. `og:description`
2. `twitter:description`
3. JSON-LD `description`
4. HTML `<meta name="description">`

### Image Priority
1. `og:image`
2. `twitter:image`
3. JSON-LD `image`
4. First `<img>` tag with a reasonable size (heuristic)

### Author Priority
1. `article:author`
2. JSON-LD `author.name`
3. `<meta name="author">`

---

## oEmbed Support

Some platforms expose an oEmbed endpoint that returns richer data than OG tags.
LinkSnap should discover and call these endpoints automatically.

### Discovery Methods
1. Look for `<link type="application/json+oembed" href="...">` in the HTML
2. Match known provider patterns (YouTube, Vimeo, Twitter/X, etc.)

### OEmbed Struct

```rust
pub struct OEmbed {
    pub oembed_type: String,       // "video", "photo", "rich", "link"
    pub title: Option<String>,
    pub author_name: Option<String>,
    pub author_url: Option<String>,
    pub provider_name: Option<String>,
    pub thumbnail_url: Option<String>,
    pub html: Option<String>,      // embed HTML for video/rich types
    pub width: Option<u32>,
    pub height: Option<u32>,
}
```

---

## Error Handling

```rust
pub enum LinkSnapError {
    InvalidUrl(String),
    HttpError(String),
    Timeout,
    TooManyRedirects,
    HtmlParseError(String),
    OEmbedError(String),
}
```

Errors must implement `std::error::Error` and be compatible with `anyhow` and `thiserror`.

---

## Dependencies (to use)

| Crate | Purpose |
|---|---|
| `tokio` | Async runtime |
| `reqwest` | HTTP client (with `rustls` not `openssl`) |
| `scraper` | HTML parsing with CSS selectors |
| `serde` + `serde_json` | JSON parsing for oEmbed and JSON-LD |
| `url` | URL parsing and validation |
| `thiserror` | Ergonomic error types |

**No unnecessary dependencies.** Keep the dependency tree small.

---

## Reference Implementations to Study

Before writing any code, read these files in `/references/`:

1. **`/references/js/unfurl.js/`** — Study the metadata extraction logic and oEmbed
   discovery. Pay attention to `src/unfurl.ts` and `src/oembed.ts`.

2. **`/references/js/open-graph-scraper/`** — Study the fallback chain for each
   metadata field. Pay attention to `lib/extract/` folder.

3. **`/references/rust-existing/opengraph/`** — This is what NOT to do.
   Note the outdated API, blocking HTTP calls, and lack of oEmbed support.

---

## Code Quality Requirements

- All public types and functions must have doc comments (`///`)
- Include usage examples in doc comments
- Zero `unwrap()` calls in library code — use `?` and proper error handling
- No `unsafe` code
- Run `cargo clippy` with zero warnings before considering anything done
- Format with `cargo fmt`

---

## Testing Requirements

Write tests for:
- Parsing OG tags from raw HTML strings (unit tests, no network)
- Parsing Twitter Card tags from raw HTML strings
- Parsing JSON-LD metadata from raw HTML strings
- The fallback chain (e.g., falls back to `<title>` when `og:title` is missing)
- oEmbed discovery from HTML
- Invalid URL handling
- Integration test with a mock HTTP server (use `httpmock` or similar)

---

## File Structure

```
our-crate/
├── Cargo.toml
├── README.md
├── src/
│   ├── lib.rs          ← public API, re-exports
│   ├── fetch.rs        ← HTTP fetching logic
│   ├── extract.rs      ← metadata extraction from HTML
│   ├── oembed.rs       ← oEmbed discovery and fetching
│   ├── types.rs        ← Metadata, Options, OEmbed structs
│   └── error.rs        ← LinkSnapError enum
├── tests/
│   └── integration.rs  ← integration tests
└── examples/
    └── basic.rs        ← simple usage example
```
