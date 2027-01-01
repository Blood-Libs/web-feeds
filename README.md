# `web_feeds`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/web-feeds/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/web-feeds/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/web-feeds@v0.2.0 --name web_feeds`
> **Docs & Benchmarks:** [blood-libs.github.io/web-feeds/](https://blood-libs.github.io/web-feeds/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.690 ms | 3.444 ms | **Blood 4.99× faster** |
| WASM32 `Oz` gz | 177.4 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 770.0 KiB / 3440 KiB | 2883.9 KiB / 6428 KiB | -73% ELF |
| LLVM Tests | 41/41 passed (2.58s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) Web Standards library with **`caps: []`** and **`0 unsafe`** (zero I/O,
zero FFI, native & `wasm32-unknown-unknown` compatible), bundling three cohesive submodules:

1. **`web_feeds.feed`** — Unified parser for **RSS 0.9x / 1.0 / 2.0**, **Atom 0.3 / 1.0**
   (including standalone `<entry>`), and **JSON Feed 1.0 / 1.1**, inspired by
   [`feed-rs`](https://github.com/feed-rs/feed-rs).
2. **`web_feeds.robots`** — **RFC 9309** (Robots Exclusion Protocol) parser and linear-time
   wildcard/anchor URL matcher, inspired by
   [`texting_robots`](https://github.com/Smerity/texting_robots) and Google's `robotstxt`.
3. **`web_feeds.sitemap`** — **Sitemap XML 0.9** (`<urlset>`) and **Sitemap Index**
   (`<sitemapindex>`) parser and XML generator with **Google Image**, **Google News**, and
   **XHTML `hreflang`** extensions.

Plus shared calendar/timestamp utilities in **`web_feeds`** (`DateTime`, `parse_timestamp`,
`parse_w3c_datetime`) covering all `i32` years (including year `0001` seen in real RSS feeds) with
lossless bridging to `std.time.Timestamp`.

## Installation

Add `web_feeds` to your Blood package via Git (or a local `.Path` workspace member):

```sh
blood pkg add github:<owner>/web-feeds@v0.1.0
```

Or in `package.blood`:

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep { name: "web_feeds", source: .Git { url: "https://github.com/Blood-Libs/web-feeds.git", tag: "v0.2.0" } }
    ]
}
```

`web_feeds` declares `caps: []` and depends only on Blood's `std` and official pure-Blood `xml`
package (`caps: []`).

## Quick Examples

### 1. Unified Feed Parsing (`web_feeds.feed`)

```blood
let feed: web_feeds.feed.Feed = web_feeds.feed.parse(raw_xml_or_json)?
match feed.feed_type {
    .Rss2 | .Rss1 | .Rss0 | .Atom | .Atom03 | .Json => {
        for entry in feed.entries {
            let _ = entry.id
            let _ = entry.title
            let _ = entry.published
        }
    },
}
```

Pass a base URI for relative links and `xml:base` resolution:

```blood
let bs: [u8] = raw_atom
let feed: web_feeds.feed.Feed = web_feeds.feed.parse_with_options(
    bs,
    web_feeds.feed.ParseOptions { base_uri: .Some("https://example.com/feed.xml") },
)?
```

### 2. RFC 9309 `robots.txt` Matching (`web_feeds.robots`)

```blood
let robots_txt: str = "User-agent: Googlebot\nDisallow: /private/\nAllow: /\n\nUser-agent: *\nDisallow: /"
let doc: web_feeds.robots.RobotsTxt = web_feeds.robots.parse(robots_txt)

let gbot: web_feeds.robots.Robot = doc.for_agent("Googlebot/2.1")
assert gbot.allowed("https://example.com/public")
assert !gbot.allowed("https://example.com/private/secret")
assert !doc.is_allowed("OtherBot", "https://example.com/public")

let target: str = web_feeds.robots.robots_url("https://user:pass@example.com:8080/blog?p=1")?
assert target == "http://example.com:8080/robots.txt" || target == "https://example.com:8080/robots.txt"
```

### 3. Sitemap XML Parsing & Generation (`web_feeds.sitemap`)

```blood
let parsed: web_feeds.sitemap.Sitemap = web_feeds.sitemap.parse(xml_text)?
match parsed {
    .UrlSet { set } => {
        for u in set.urls {
            let _ = u.loc
            let _ = u.alternates
            let _ = u.images
            let _ = u.news
        }
    },
    .Index { index } => {
        for sm in index.sitemaps {
            let _ = sm.loc
        }
    },
}

// Generate valid, properly escaped Sitemap XML (extension xmlns emitted only when needed)
let u: web_feeds.sitemap.UrlEntry = web_feeds.sitemap.UrlEntry.new("https://example.com/a?x=1&y=2")
u.changefreq = .Some(.Daily)
u.priority = .Some(0.8)
let xml_out: str = web_feeds.sitemap.urlset_to_xml(web_feeds.sitemap.UrlSet { urls: [u] })
```

## Module Layout

| File | Namespace | Responsibility |
|---|---|---|
| `date.blood` | `web_feeds` | `DateTime` (all `i32` years), lenient RFC 3339 / RFC 2822 / RFC 1123 / W3C / blog date parser |
| `xml_dom.blood` | `web_feeds` | Bounded namespace-aware XML DOM over `xml.Scanner`, UTF-8 BOM, ISO-8859-1/CP1252 transcoding, `xml:base` |
| `feed_model.blood` | `web_feeds.feed` | Unified data model, `Person.parse`, NPT & iTunes duration parsers, URI resolution, BLAKE3 deterministic IDs |
| `feed_media.blood` | `web_feeds.feed` | MediaRSS (`media:*`), iTunes (`itunes:*`), RSS `<enclosure>`, scope inheritance, merge/dedup |
| `feed_parser.blood` | `web_feeds.feed` | Format auto-detection + RSS 0.9x/1.0/2.0, Atom 0.3/1.0, JSON Feed 1.0/1.1 parsers |
| `robots.blood` | `web_feeds.robots` | RFC 9309 parser, 500 KiB limit, BOM/CRLF/NUL handling, UA specificity, linear O(N+M) `*`/`$` matcher, percent normalization |
| `sitemap.blood` | `web_feeds.sitemap` | `<urlset>` + `<sitemapindex>` parser, Image/News/XHTML extensions, XML generator |
| `feed_tests.blood` | `web_feeds.feed` | Feed, extension, encoding, `xml:base`, and lenient timestamp tests |
| `robots_tests.blood` | `web_feeds.robots` | RFC 9309, Google `robotstxt`, Reppy, Reddit, BOM, 500 KiB, and adversarial wildcard tests |
| `sitemap_tests.blood` | `web_feeds.sitemap` | UrlSet, SitemapIndex, Image/News/hreflang, XML generation round-trip, and validation error tests |

## Parity & Coverage vs Upstream

### `web_feeds.feed` vs `feed-rs`

| Capability | Status | Notes |
|---|---|---|
| Format auto-detection (RSS 0.9x, 1.0, 2.0, Atom 0.3, 1.0, standalone `<entry>`, JSON Feed 1.0/1.1) | Implemented | Leading BOM + whitespace skipped; distinguishes `Atom03` vs `Atom` |
| Unified model (`Feed`, `Entry`, `Link`, `Person`, `Category`, `Content`, `MediaObject`, `Image`, `Generator`) | Implemented | Pure value types with `@derive(Eq, Show)` |
| Dublin Core (`dc:creator`, `dc:date`, `dc:description`, `dc:language`, `dc:rights`, `dc:subject`) | Implemented | Matched by namespace URI or `dc:` prefix fallback |
| `content:encoded` + RSS `<enclosure>` | Implemented | `<enclosure>` merged & deduplicated with MediaRSS |
| MediaRSS (`media:group`, `media:content`, `media:player`, `media:thumbnail`, `media:title`, `media:description`, `media:community`, `media:credit`, `media:text`, `media:rating`) | Implemented | Nested scope inheritance + max depth guard (32) |
| iTunes (`itunes:image`, nested `itunes:category`, `itunes:explicit`, `itunes:author`, `itunes:owner`, `itunes:title`, `itunes:duration`, `itunes:summary`, `itunes:subtitle`, `itunes:season`, `itunes:episode`) | Implemented | Full `MM:SS` / `H:MM:SS` / seconds duration parsing |
| Comments (`<comments>`, `wfw:commentRss`/`commentRSS`) + duplicate comment-link cleanup | Implemented | Matches `feed-rs` `clean_links` |
| `xml:base` inheritance & relative URI resolution | Implemented | 1024-byte length guard, `ParseOptions.base_uri` |
| Lenient timestamps (RFC 3339, RFC 2822, RFC 1123, W3C, reversed MDY, wrong/non-English weekdays, `24:MM`, `UTC`/`-0000`, `asctime`, year `0001`) | Implemented | Custom `DateTime` avoids `i64` ns overflow outside 1677–2262 |
| Deterministic missing-ID generation | Implemented | BLAKE3 hash of link/base/title (pure `caps: []`, no OS RNG) |
| Legacy XML encodings (`ISO-8859-1`, `windows-1252`) | Implemented | Detected via XML prolog and transcoded before scanning |
| HTML sanitization (`ammonia` feature in `feed-rs`) | Phase 2 | Intentionally omitted from pure parser; raw/decoded markup preserved |
| Podcast Index 1.0 (`podcast:person` 60-role taxonomy, `podcast:transcript`) | Phase 2 | Core `itunes:season`/`episode` covered; Podcast 2.0 taxonomy deferred |
| Exotic non-Latin legacy encodings (`Shift_JIS`, `EUC-JP`, `GBK`) | Phase 2 | UTF-8, ASCII, ISO-8859-1, Windows-1252 supported |

### `web_feeds.robots` vs RFC 9309 & `texting_robots`

| Capability | Status | Notes |
|---|---|---|
| Grouped `User-agent` blocks (case-insensitive, split groups merged, unknown/`Sitemap` lines do not split headers) | Implemented | Full Google `robotstxt` & RFC 9309 §2.2.1 semantics |
| Most-specific `User-agent` matching + `*` fallback | Implemented | `Googlebot-News` beats `Googlebot` beats `*`; token-boundary aware |
| `Allow`, `Disallow` (+ typos & colonless lines), `Sitemap`, `Crawl-delay` | Implemented | Top-level fallback `Crawl-delay` supported |
| Wildcards `*` and end-of-path anchor `$` | Implemented | Linear O(N+M) two-pointer glob matcher — immune to ReDoS / DFA blowups |
| Longest-match precedence (`Allow` wins ties) | Implemented | Uses RFC 9309 normalized pattern length |
| Percent-encoding normalization (RFC 9309 §2.2.2) | Implemented | Uppercases `%xx`, percent-encodes non-ASCII UTF-8, preserves `%2F` vs `/` |
| UTF-8 BOM (full & partial), `\r`/`\n`/`\r\n`/`\x00` line breaks | Implemented | Matches Google C++ BOM behavior |
| 500 KiB RFC 9309 byte cap (`MAX_BYTES_RFC9309 = 512_000`) | Implemented | Mid-line cut safely drops incomplete trailing rule; sets `truncated = true` |
| `/robots.txt` URL derivation (`robots_url`) | Implemented | Strips userinfo/path/query/fragment; preserves non-default ports |

### `web_feeds.sitemap` vs Sitemaps 0.9

| Capability | Status | Notes |
|---|---|---|
| `<urlset>` (`loc`, `lastmod`, `changefreq`, `priority`) | Implemented | Supports `0.9`, legacy `0.84`, and default namespace |
| `<sitemapindex>` (`loc`, `lastmod`) | Implemented | Auto-detected alongside `<urlset>` via `sitemap.parse` |
| `image:image` (`loc`, `caption`, `geo_location`, `title`, `license`) | Implemented | Google Image Sitemap 1.0 & 1.1 |
| `news:news` (`publication`, `publication_date`, `title`, `keywords`, `genres`, `stock_tickers`) | Implemented | Google News Sitemap 0.9 |
| `xhtml:link` (`rel`, `hreflang`, `href`) | Implemented | Multilingual alternate links |
| Valid XML generator (`to_xml`, `urlset_to_xml`, `index_to_xml`) | Implemented | Minimal namespace declarations, `xml.escape_text`/`escape_attr`, lossless round-trip |
| Google Video Sitemap (`video:video`) extension | Phase 2 | Documented as future extension |

## Running Verification Gates

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `feed-rs` 3.1.1 + `texting_robots` 0.2.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`11895379030403205374`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Parse RSS 2.0 (100 items) + Atom 1.0 (100 entries) + JSON Feed 1.1 (80 items), plus parse a 200-rule `robots.txt` and evaluate 300 URLs across 3 user-agents (253 KiB bundle).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.690 ms/call | 3.444 ms/call | **Blood 4.99× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `1.006 ms` → **`0.690 ms`** | — | **1.46× faster** (1.42× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 3440 KiB | 6428 KiB | -46% |
| **Native ELF binary** (stripped release) | 770.0 KiB | 2883.9 KiB | -73% |
| **Release build time** (cold) | 5.0s | 15.1s | 3.0× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.301 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 618.2 KiB / **230.8 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 396.2 KiB / **177.4 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=41 executed=41 passed=41 failed=0 skipped=0 refused=0` (2.58s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, streaming `std.json.Pull`, SIMD XML/robots scanning, static namespace interning, and zero-alloc RFC 2822/3339 date parsing sped up Blood to `0.690 ms` — **4.99× faster than Rust natively**, with 73% smaller ELF and 46% lower RSS, plus freestanding WASM32 (`0` host imports; upstream `feed-rs` fails freestanding WASM due to `uuid`/`getrandom`).
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
Upstream attributions and exact commits studied are documented in [`NOTICE.md`](NOTICE.md).
