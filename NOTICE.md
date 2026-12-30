# Third-Party Notices and Attribution

`web_feeds` is an independent, clean-room implementation written in pure Blood (`v0.0.26`,
`caps: []`, `0 unsafe`), inspired by the data models, specifications, edge cases, and test suites
of the following open-source Rust libraries and web standards.

## 1. `feed-rs`

- **Upstream repository:** <https://github.com/feed-rs/feed-rs>
- **Commit studied:** `ac72f22edfb660f042766109be86d7e628a03269`
- **Original license:** MIT License
- **Original copyright:** Copyright (c) 2019 Hiroki Kumamoto and `feed-rs` contributors
- **Scope of inspiration:** Unified syndication data model (`Feed`, `Entry`, `Link`, `Person`,
  `Category`, `Content`, `MediaObject`, `Image`, `Generator`), namespace dispatch across
  RSS 0.9x/1.0/2.0, Atom 0.3/1.0, and JSON Feed 1.0/1.1, MediaRSS/iTunes/Dublin Core/Content
  extensions, `xml:base` inheritance, lenient date parsing, contact email extraction, NPT/iTunes
  duration parsing, and fixture-derived test scenarios.

## 2. `texting_robots`

- **Upstream repository:** <https://github.com/Smerity/texting_robots>
- **Commit studied:** `8e52f3f4126cd88b23833317b4dadd91d3fcd1d3`
- **Original license:** Dual-licensed under MIT License OR Apache License, Version 2.0
- **Original copyright:** Copyright (c) 2022 Stephen Merity
- **Scope of inspiration:** Forgiving `robots.txt` directive parser, Google `robotstxt` / Reppy /
  Common Crawl edge cases, BOM and line-ending handling, `/robots.txt` URL derivation, and ported
  conformance test cases.

## 3. Specifications Referenced

- **RFC 9309** — *Robots Exclusion Protocol* (IETF / Google)
- **RFC 4287** — *The Atom Syndication Format* (Atom 1.0) & Atom 0.3 draft (`http://purl.org/atom/ns#`)
- **RSS 2.0 / RSS 1.0 (RDF) / RSS 0.9x** specifications
- **JSON Feed 1.0 & 1.1** (<https://www.jsonfeed.org/version/1.1/>)
- **Media RSS 1.5.1** (<https://www.rssboard.org/media-rss>)
- **Sitemaps XML Protocol 0.9** (<https://www.sitemaps.org/protocol.html>), Google Image Sitemap
  1.1, Google News Sitemap 0.9, and XHTML `hreflang` alternate links.
