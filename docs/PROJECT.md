# LinkSnap — Project Overview

## What is LinkSnap?

LinkSnap is a Rust crate that takes a URL and returns rich metadata about that webpage —
title, description, image, author, and more. It is the Rust equivalent of popular
JavaScript libraries like `unfurl.js` and `open-graph-scraper`.

When you share a link on Slack, Discord, or WhatsApp, a rich preview card appears
automatically. LinkSnap is the library that makes building that feature easy in Rust.

```rust
let meta = linksnap::fetch("https://www.youtube.com/watch?v=dQw4w9WgXcQ").await?;

println!("{}", meta.title);       // "Rick Astley - Never Gonna Give You Up"
println!("{}", meta.description); // "Official video..."
println!("{}", meta.image);       // "https://i.ytimg.com/vi/..."
println!("{}", meta.site_name);   // "YouTube"
```

## The Problem

Every modern web application needs link previews:
- Chat apps (show a card when a URL is pasted)
- Social platforms (enrich shared links)
- Content aggregators (display article summaries)
- Bookmarking tools (auto-fill title and thumbnail)

### In JavaScript — Solved
The JS ecosystem has mature, widely-used solutions:
- `open-graph-scraper` → 97,000+ weekly npm downloads
- `metascraper` → 52,000+ weekly npm downloads
- `unfurl.js` → 21,000+ weekly npm downloads

### In Rust — Broken
| Crate | Last Updated | Monthly Downloads | Problem |
|---|---|---|---|
| `opengraph` | 2018 | 23 | Dead, uses Rust 2015 edition |
| `opengraph-rs` | 2019 | very few | Fork of the dead one |
| `html-meta-scraper` | 2024 | ~150 | No HTTP fetch, no oEmbed support |
| `link-preview` | deleted | — | No longer exists |

**There is no production-ready link preview / metadata extraction crate in Rust.**

## Our Solution

LinkSnap fills this gap with a clean, async, well-documented crate that:

1. Takes a URL as input
2. Makes an HTTP request to fetch the page
3. Parses the HTML for metadata from multiple sources (OG, Twitter Cards, JSON-LD, plain HTML)
4. Optionally calls oEmbed endpoints for rich embeds (YouTube, Twitter, Vimeo, etc.)
5. Returns a clean, typed `Metadata` struct

## Target Users

- Rust backend developers using Axum, Actix-web, Rocket, or any other framework
- Anyone building a feature that shows link previews
- Anyone building a web crawler, content aggregator, or bookmarking tool
- Anyone migrating a Node.js service to Rust who misses `unfurl.js`

## Publishing

This crate will be published to [crates.io](https://crates.io) — Rust's official package registry.
It is free and open source (MIT license). No API keys, no external services, no paid plans.
Everything runs locally on the user's own server.
