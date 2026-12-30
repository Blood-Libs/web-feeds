# Changelog

All notable changes to `web_feeds` are documented in this file.

## [0.2.0] - 2026-12-30

### Performance
- **XML DOM & Namespace Interning (`xml_dom.blood`):**
  - Added static namespace URI interning (`intern_ns_uri`) for standard Atom, RSS, Dublin Core, Content, WFW, MediaRSS, iTunes, Sitemap, Image, News, and XHTML namespaces, eliminating per-element heap allocations for 24–47 byte namespace URIs.
  - Replaced `maybe_transcode_xml` string allocations with zero-allocation SIMD `std.bytes.find_byte` / `std.bytes.find_byte2` / `std.bytes.find_non_ascii` scanning, bulk ASCII chunk copies, and a static `CP1252_TABLE` lookup.
  - Pre-sized DOM arena and scope stacks (`elements`, `open_stack`, `ns_stack`, `base_stack`), inspected attribute and closing-tag `[u8]` slices before UTF-8 decoding (zero-allocation `EndTag` matching via `std.bytes.eq`), added single-child fast paths for `inner_content`/`trimmed_text`/`raw_text`, destructive `take_trimmed_text`/`take_raw_text` move-extraction, and `parse_xml_doc_compact` to skip container indentation text nodes.
- **Syndication Feed & Sitemap Parsers (`feed_parser.blood`, `feed_media.blood`, `feed_model.blood`, `sitemap.blood`):**
  - Replaced `std.json.Value` DOM materialization in `parse_json_feed` with a single-pass streaming `std.json.Pull` parser dispatching keys directly on `[u8]` by `(len, first_byte)` with zero intermediate `Map` or key allocations, preserving full key-order independence and reducing WASM footprint.
  - Eliminated intermediate `child_elements()` `Vec<u64>` allocations and per-tag `local.clone()` calls across RSS 0.9x/1.0/2.0, Atom 0.3/1.0, MediaRSS, iTunes, and Sitemap parsers, checking default/empty namespaces first and dispatching tags by `(len, first_byte)`.
  - Added a canonical ASCII HTTP(S) fast path in `resolve_uri` / `Link.new` avoiding full `std.url.Url` struct allocations on already-canonical URLs, SIMD `@` scanning in `Person.parse`, zero-allocation integer parsing on `[u8]`, pre-sized `entries` / `urls` vectors, and fast early exits in `clean_comment_links` and `postprocess_media`.
- **Zero-Allocation Date Parser (`date.blood`):**
  - Rewrote RFC 3339 / ISO 8601 / RFC 2822 / RFC 1123 / `asctime` / W3C datetime parsing to operate directly on `[u8]` slices using stack-allocated token spans (`[u64; 10]`), length + first-byte month/weekday/timezone dispatch, and an inline UTC calendar validation fast path in `make_utc_datetime`.
- **Robots Exclusion Protocol (`robots.blood`):**
  - Used SIMD `std.bytes.find_byte3` for line splitting, `std.bytes.find_byte` for `#` comments and `*` wildcards, `std.bytes.find_non_ascii` for ASCII UTF-8 validation, a static 256-byte `NORM_LUT` for percent-encoding normalization, and first-byte directive dispatch in `parse_directive_line`.
  - Added zero-allocation clean ASCII URL path extraction (`extract_clean_path_slice`), rule `prefix_len`/`has_star` fast-prefix rejection, `(match_len DESC, allow DESC)` rule ordering in `RobotsTxt.for_agent` with longest-match early-skip in `Robot.allowed`, and SIMD `std.bytes.find_byte` jumps + trailing-`*` short-circuiting in `glob_match`.

### Infrastructure & Testing
- Added GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native tests, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Added v0.2.0 regression tests covering zero-allocation date/timezone/leap-year edge cases, `resolve_uri` WHATWG parity, key-order-independent streaming JSON Feed parsing, compact XML mixed-content/Windows-1252 transcoding, and `robots.txt` fast-path URLs, wildcard jumps, and tiebreak precedence.

## [0.1.0] - 2026-12-29

### Added
- Initial pure-Blood (`caps: []`, `0 unsafe`) release of `web_feeds` targeting Blood `v0.0.26` (native x86_64/arm64 and freestanding `wasm32-unknown-unknown`).
- Unified syndication parser (`web_feeds.feed`) for RSS 0.9x/1.0/2.0, Atom 0.3/1.0, and JSON Feed 1.0/1.1 with MediaRSS, iTunes Podcast, Dublin Core, `content:encoded`, `xml:base`, Latin-1/Windows-1252 transcoding, and lenient date parsing.
- RFC 9309 Robots Exclusion Protocol parser and linear-time wildcard URL matcher (`web_feeds.robots`).
- Sitemap XML 0.9 (`<urlset>` / `<sitemapindex>`) parser and generator (`web_feeds.sitemap`) with Google Image, Google News, and XHTML `hreflang` extensions.
