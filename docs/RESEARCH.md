# LinkSnap — Research & Competitive Analysis

## Market Demand Evidence

### JavaScript Ecosystem (Weekly Downloads)
| Package | Weekly Downloads | GitHub Stars |
|---|---|---|
| `open-graph-scraper` | 97,000+ | 734 |
| `metascraper` | 52,000+ | 2,616 |
| `unfurl.js` | 21,000+ | 502 |

These numbers prove real, sustained demand for this functionality.
The combined weekly downloads exceed 170,000 — for a single category of utility.

### Who Uses Link Previews?
- **Chat apps**: Slack, Discord, WhatsApp, Telegram — every message with a URL
  gets enriched with a preview card. This is powered by exactly this kind of library.
- **Notion**: Their "Link Previews" feature (Jira, Figma, Asana, Slack integration)
  is a major product feature. They even built a public API for it.
- **Social platforms**: Twitter/X Cards, Facebook OG tags — the entire Open Graph
  Protocol exists because of this use case.
- **Content tools**: Bookmarking apps, read-later tools, RSS readers, content
  aggregators — all need to auto-extract page metadata.

### Rust Adoption in 2025-2026
- 45% of organizations now use Rust in production (State of Rust Survey 2025)
- Axum, Actix-web are mature and widely used web frameworks
- Every Rust web backend that handles user-shared links is a potential LinkSnap user

---

## Existing Rust Solutions (Why They Fail)

### `opengraph` (github.com/kumabook/opengraph)
- **Last updated**: 2018 (7 years ago)
- **Monthly downloads**: 23
- **Problems**:
  - Uses Rust 2015 edition (three editions behind)
  - Uses blocking HTTP (`hyper` 0.10, ancient version)
  - No async support
  - No Twitter Cards support
  - No oEmbed support
  - No JSON-LD support
  - No fallback chain
  - No error types (returns `Option` everywhere)
  - Zero documentation examples

### `opengraph-rs`
- A fork of the above. Same problems, different name.

### `html-meta-scraper`
- **Last updated**: 2024 (more recent)
- **Total downloads**: 1,485 (very low)
- **Problems**:
  - Takes raw HTML as input — the user must fetch the URL themselves
  - No HTTP client built in
  - No oEmbed support
  - No JSON-LD support
  - Very limited field coverage

### `link-preview`
- **Status**: Deleted / no longer on crates.io

### `trafilatura`
- Different purpose: article content extraction (readability), not link previews
- Much heavier and more complex
- Not a competitor

---

## JavaScript Reference Libraries (Study These)

### unfurl.js (PRIMARY REFERENCE)
**Repository**: `references/js/unfurl.js/`
**Key files to read**:
- `src/unfurl.ts` — main orchestration logic
- `src/oembed.ts` — oEmbed discovery and fetching
- `src/utils.ts` — helper utilities

**What it does well**:
- Clean TypeScript types for the output
- oEmbed discovery via `<link>` tags
- Falls back gracefully when metadata is missing
- Supports Twitter Cards alongside OG tags

### open-graph-scraper (SECONDARY REFERENCE)
**Repository**: `references/js/open-graph-scraper/`
**Key files to read**:
- `lib/extract/` — one file per metadata field (title.js, description.js, etc.)
- `lib/openGraphScraper.js` — main entry point

**What it does well**:
- Exhaustive fallback chains for each field
- Handles malformed HTML gracefully
- Good test coverage to learn from
- Supports custom meta tags

---

## The Gap We Are Filling

LinkSnap will be the **first production-ready, async, fully-featured** link metadata
extraction crate in the Rust ecosystem.

Specifically, LinkSnap will be the first Rust crate to combine:
1. ✅ Async HTTP fetching (built-in, no manual fetch required)
2. ✅ Open Graph Protocol support
3. ✅ Twitter Cards support
4. ✅ JSON-LD support
5. ✅ oEmbed support
6. ✅ Intelligent fallback chain
7. ✅ Modern Rust (2021 edition)
8. ✅ Proper error types
9. ✅ Full documentation with examples
10. ✅ Active maintenance
