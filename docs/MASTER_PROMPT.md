# LinkSnap — Master Prompt for Claude Code

---

## Your Mission

You are going to build **LinkSnap**, a Rust crate that extracts rich metadata from
any URL. This is the Rust equivalent of the popular JavaScript libraries `unfurl.js`
and `open-graph-scraper`.

Your output will be published to crates.io as a production-quality open source library.
Treat this as production code, not a prototype.

---

## Before Writing Any Code — Read These First

You have access to a `/references/` folder. Read the following files carefully
before writing a single line of Rust:

### 1. Read the Project Documents
```
docs/PROJECT.md          — What we are building and why
docs/TECHNICAL_SPEC.md   — Exact API design, structs, and file structure
docs/RESEARCH.md         — Competitive analysis and what to avoid
```

### 2. Study the JavaScript References
```
references/js/unfurl.js/src/unfurl.ts      — Main orchestration logic (PRIMARY)
references/js/unfurl.js/src/oembed.ts      — oEmbed discovery (PRIMARY)
references/js/open-graph-scraper/lib/extract/  — Per-field extraction (SECONDARY)
```

### 3. Look at What NOT to Do
```
references/rust-existing/opengraph/src/    — Outdated Rust example to avoid
```

---

## What You Are Building

A Rust library crate with this core usage:

```rust
use linksnap::fetch;

#[tokio::main]
async fn main() {
    let meta = fetch("https://www.youtube.com/watch?v=dQw4w9WgXcQ").await.unwrap();
    println!("Title: {:?}", meta.title);
    println!("Image: {:?}", meta.image);
    println!("oEmbed HTML: {:?}", meta.oembed.and_then(|o| o.html));
}
```

---

## Exact Requirements

### Must Have (v0.1.0)
- [x] Async HTTP fetching with `reqwest` (use `rustls`, not `openssl`)
- [x] Open Graph tag extraction (`og:title`, `og:description`, `og:image`, `og:type`,
      `og:site_name`, `article:author`)
- [x] Twitter Card extraction (`twitter:title`, `twitter:description`, `twitter:image`,
      `twitter:card`)
- [x] JSON-LD extraction (`name`/`headline`, `description`, `image`, `author`)
- [x] Plain HTML fallback (`<title>`, `<meta name="description">`, `<link rel="icon">`)
- [x] Intelligent fallback chain (OG → Twitter → JSON-LD → HTML for each field)
- [x] oEmbed discovery via `<link type="application/json+oembed">` tag
- [x] oEmbed fetching and parsing
- [x] Favicon extraction
- [x] Proper async error handling with `thiserror`
- [x] Configurable timeout, user-agent, max redirects
- [x] Follow redirects and return the final URL
- [x] Full doc comments on all public items
- [x] Working examples in `examples/basic.rs`
- [x] Unit tests for HTML parsing (no network required)
- [x] Integration tests with a mock HTTP server

### Must NOT Have
- [ ] Any `unwrap()` or `expect()` in library code
- [ ] Any `unsafe` code
- [ ] OpenSSL dependency (use rustls)
- [ ] Blocking/synchronous HTTP calls
- [ ] Clippy warnings
- [ ] Unused dependencies

---

## Dependency Choices

Use exactly these crates. Do not add others without a strong reason:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
reqwest = { version = "0.12", default-features = false, features = ["rustls-tls", "json"] }
scraper = "0.21"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
url = "2"
thiserror = "2"

[dev-dependencies]
tokio = { version = "1", features = ["full", "macros"] }
httpmock = "0.7"
```

---

## File Structure to Create

```
our-crate/
├── Cargo.toml
├── README.md
├── src/
│   ├── lib.rs        ← public API surface, re-exports, module declarations
│   ├── fetch.rs      ← HTTP fetching: build client, handle redirects, respect limits
│   ├── extract.rs    ← Parse HTML: OG tags, Twitter Cards, JSON-LD, HTML fallbacks
│   ├── oembed.rs     ← Discover oEmbed link tag, fetch oEmbed endpoint, parse response
│   ├── types.rs      ← Metadata, Options, OEmbed, TwitterCard structs
│   └── error.rs      ← LinkSnapError enum with thiserror
├── tests/
│   └── integration.rs
└── examples/
    └── basic.rs
```

---

## The Metadata Struct (Exact Definition)

```rust
#[derive(Debug, Clone, Default, serde::Serialize, serde::Deserialize)]
pub struct Metadata {
    /// The final URL after following redirects
    pub url: String,
    /// Page title (og:title → twitter:title → JSON-LD → <title>)
    pub title: Option<String>,
    /// Page description (og:description → twitter:description → JSON-LD → meta description)
    pub description: Option<String>,
    /// Preview image URL (og:image → twitter:image → JSON-LD image)
    pub image: Option<String>,
    /// Author name (article:author → JSON-LD author → meta author)
    pub author: Option<String>,
    /// Site name (og:site_name)
    pub site_name: Option<String>,
    /// Content type (og:type): "article", "video.movie", "website", etc.
    pub og_type: Option<String>,
    /// Favicon URL
    pub favicon: Option<String>,
    /// Theme color from <meta name="theme-color">
    pub theme_color: Option<String>,
    /// Twitter Card data
    pub twitter_card: Option<TwitterCard>,
    /// oEmbed data if discovered and fetched
    pub oembed: Option<OEmbed>,
}
```

---

## Extraction Logic (Implement Exactly This)

### For `title`:
```
1. Look for <meta property="og:title" content="...">
2. Else look for <meta name="twitter:title" content="...">
3. Else look for JSON-LD: parse <script type="application/ld+json">, extract "name" or "headline"
4. Else look for <title>...</title>
5. Else None
```

### For `description`:
```
1. <meta property="og:description" content="...">
2. <meta name="twitter:description" content="...">
3. JSON-LD "description"
4. <meta name="description" content="...">
5. None
```

### For `image`:
```
1. <meta property="og:image" content="...">
2. <meta name="twitter:image" content="...">
3. JSON-LD "image" (may be string or object with "url" key)
4. None
```

### For `favicon`:
```
1. <link rel="icon" href="...">
2. <link rel="shortcut icon" href="...">
3. Construct "/favicon.ico" from the base URL
```

### For oEmbed:
```
1. Look for <link type="application/json+oembed" href="..."> in <head>
2. If found, make a GET request to that href
3. Parse the JSON response into OEmbed struct
4. If any step fails, set oembed to None (do not error out)
```

---

## Code Style Rules

- Use `///` doc comments on every public struct, enum, field, and function
- Include at least one `# Example` in the main `fetch` function doc comment
- Use `?` for error propagation everywhere
- Name variables clearly — no single-letter names except iterators
- Keep functions small and focused (under 50 lines each ideally)
- Add inline comments explaining non-obvious logic

---

## README.md Requirements

The README must include:
1. A one-line description
2. A quick start code example (copy-pasteable, works immediately)
3. A table of all extracted fields
4. Comparison table showing LinkSnap vs existing Rust alternatives
5. Installation instructions (`cargo add linksnap`)
6. License (MIT)

---

## Workflow

1. Read all reference files and docs first
2. Create `our-crate/Cargo.toml` with the dependencies listed above
3. Create `src/types.rs` with all structs
4. Create `src/error.rs` with the error enum
5. Create `src/extract.rs` with HTML parsing logic (write unit tests as you go)
6. Create `src/oembed.rs` with oEmbed logic
7. Create `src/fetch.rs` with the HTTP client
8. Create `src/lib.rs` wiring everything together
9. Run `cargo build` — fix all errors
10. Run `cargo test` — fix all failures
11. Run `cargo clippy` — fix all warnings
12. Create `examples/basic.rs`
13. Write `README.md`
14. Final `cargo build --release` must succeed with zero warnings

Do not stop until `cargo build`, `cargo test`, and `cargo clippy` all pass cleanly.

---

## Success Criteria

The crate is done when:
- `cargo build --release` succeeds with zero warnings
- `cargo test` passes all tests
- `cargo clippy -- -D warnings` exits with code 0
- `cargo doc` generates documentation without errors
- The basic example in `examples/basic.rs` compiles and runs
- A developer can copy the README quick-start example and it works immediately
