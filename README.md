# <img src="https://raw.githubusercontent.com/imazen/cargo-read/master/assets/icon.svg" width="32" height="32" align="absmiddle" alt=""> cargo-read

<!-- crates.io:skip-start -->
[![CI](https://img.shields.io/github/actions/workflow/status/imazen/cargo-read/ci.yml?branch=master&style=flat-square&label=CI)](https://github.com/imazen/cargo-read/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/cargo-read?style=flat-square)](https://crates.io/crates/cargo-read)
[![MSRV](https://img.shields.io/badge/MSRV-1.85-52525b?style=flat-square)](https://github.com/imazen/cargo-read/blob/master/Cargo.toml)
<!-- crates.io:skip-end -->

<a href="#license--support">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://www.imazen.io/badges/cargo-read-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://www.imazen.io/badges/cargo-read-light.svg">
    <img alt="Imazen-Supported cargo-read spec plate" src="https://www.imazen.io/badges/cargo-read.svg">
  </picture>
</a>

Download crate source and show README, metadata, API structure, and docs. Designed for LLM tool use.

## Install

```
cargo install cargo-read
```

## Progressive disclosure

Each command tells you what to run next for more detail.

```
cargo read serde                  # metadata + README + file listing
cargo read --api serde            # public API skeleton with signatures
cargo read --docs serde           # API with doc comments from source
cargo read --render-docs serde    # full compiled rustdoc → markdown (nightly)
```

## Default output

```
cargo read serde
```

```
---
crate: serde
version: 1.0.228
description: A generic serialization/deserialization framework
license: MIT OR Apache-2.0
repository: https://github.com/serde-rs/serde
rust-version: 1.56
edition: 2021
crate-size: 81.7 KB
downloads: 894.9M
features: alloc, default, derive, rc, std, unstable
path: /home/user/.cache/cargo-read/serde-1.0.228
---

[README content]

## Files

/home/user/.cache/cargo-read/serde-1.0.228/src/lib.rs
...

Hint: Run `cargo read --api serde` for API structure, `cargo read --docs serde` for API docs
```

## API skeleton

```
cargo read --api ureq
```

Shows every public type, function, trait, and re-export with fully-qualified module paths and clickable source locations. Extracted from source — no compilation needed.

## API docs

```
cargo read --docs anyhow
```

Same as `--api` but includes `///` doc comments and `//!` module-level docs.

## Full rendered docs (nightly)

```
cargo read --render-docs anyhow
```

Runs `cargo +nightly rustdoc --output-format json` and renders the compiled documentation to markdown. Includes resolved types, trait impls, method listings, enum variants — everything rustdoc knows. Requires nightly Rust; falls back to `--docs` if unavailable. Results are cached.

## Version specifiers

```
cargo read serde              # latest
cargo read serde==1.0.200     # exact version
cargo read serde=^1.0         # semver-compatible
cargo read serde=~1.0         # tilde requirement
```

## All flags

| Flag | Description |
|------|-------------|
| `--api` | Public API skeleton (source-level scan, no compilation) |
| `--docs` | API with doc comments (source-level extraction) |
| `--render-docs` | Full compiled rustdoc → markdown (requires nightly) |
| `--json` | Structured JSON output (combinable with `--api`) |
| `--path-only` | Print only the extracted directory path |
| `--readme-only` | Print only the README content |
| `--force` | Re-download even if the version is already cached |
| `--cache-dir DIR` | Override cache directory (default: `~/.cache/cargo-read/`) |
| `-v, --verbose` | Show progress on stderr |

## Cache

Crates are cached in `~/.cache/cargo-read/` (or `$XDG_CACHE_HOME/cargo-read/`, or `%LOCALAPPDATA%\cargo-read\` on Windows). Each version gets its own directory. The latest version is always checked against crates.io — if it matches the cache, no download happens.

## License & Support
**Imazen-Supported:** Tier 2 — Active Development · **API (Semver):** Evolving

Sustainably maintained by [Imazen](https://www.imazen.io). Our business, for the last 15 years, has been entirely focused on providing reliable OSS libraries, tools, and imaging servers to developers. Need our dual-licensed `zen*` codecs or imaging servers in closed-source or SaaS projects? One [All Products Pack](https://www.imazen.io/pricing) commercial-permissive license covers all of them (starting at $1 for qualifying startups/OSS).

MIT OR Apache-2.0 (forked from [Xion/cargo-download](https://github.com/Xion/cargo-download))

## Part of the Imazen Ecosystem

| | |
|:--|:--|
| **Codecs** ¹ | [zenjpeg] · [zenpng] · [zenwebp] · [zengif] · [zenavif] · [zenjxl] · [zenjxl-decoder] · [jxl-encoder] · [zenbitmaps] · [zentiff] · [ultrahdr] |
| Internals & compression | [rav1d-safe] · [zenavif-parse] · [zenavif-serialize] · [zenav1-svt] · [zenflate] · [zenzstd] · [zenhash] |
| Processing & color | [zenresize] · [zenquant] · [zenblend] · [zenfilters] · [zensally] · [zentone] · [zenpixels] · [zenpixels-convert] · [linear-srgb] · [garb] · [zenyuv] · [lcms] |
| Pipeline, metrics & ML | [zenpipe] · [zencodec] · [zencodecs] · [zenlayout] · [zennode] · [zenwasm] · [zensim] · [zensim-regress] · [fast-ssim2] · [butteraugli] · [zenanalyze] · [zenpredict] · [zenpicker] · [zenanalyze-api] · [imazen-26] |
| Rust foundations | [archmage] · [magetypes] · [magemath] · [enough] · [how-far] · [how-far-really] · [whereat] · [zenbench] · [winarm-cpufeatures] · [cargo-copter] · **cargo-read** |
| Products & catalog | [Imageflow] ([.NET][imageflow-dotnet] · [Node][imageflow-node] · [Go][imageflow-go]) · [Imageflow Server] · [ImageResizer] (C#) · [All 80+ crates & support tiers](https://www.imazen.io/open-source) · [All Products Pack](https://www.imazen.io/pricing) |

<sub>¹ 100% safe, pure-Rust codecs</sub>

[Imazen Open Source](https://www.imazen.io/open-source) · [All Products Pack ($1+)](https://www.imazen.io/pricing) · [@imazen](https://github.com/imazen) · [@lilith](https://github.com/lilith) · [lib.rs/~lilith](https://lib.rs/~lilith)

[zenjpeg]: https://github.com/imazen/zenjpeg
[zenpng]: https://github.com/imazen/zenpng
[zenwebp]: https://github.com/imazen/zenwebp
[zengif]: https://github.com/imazen/zengif
[zenavif]: https://github.com/imazen/zenavif
[zenjxl]: https://github.com/imazen/zenjxl
[zenjxl-decoder]: https://github.com/imazen/zenjxl-decoder
[jxl-encoder]: https://github.com/imazen/jxl-encoder
[zenbitmaps]: https://github.com/imazen/zenbitmaps
[zentiff]: https://github.com/imazen/zenextras
[ultrahdr]: https://github.com/imazen/ultrahdr
[rav1d-safe]: https://github.com/imazen/rav1d-safe
[zenavif-parse]: https://github.com/imazen/zenavif
[zenavif-serialize]: https://github.com/imazen/zenavif
[zenav1-svt]: https://github.com/imazen/zenav1-svt
[zenflate]: https://github.com/imazen/zenflate
[zenzstd]: https://github.com/imazen/zenzstd
[zenhash]: https://github.com/imazen/zenhash
[zenresize]: https://github.com/imazen/zenresize
[zenquant]: https://github.com/imazen/zenquant
[zenblend]: https://github.com/imazen/zenblend
[zenfilters]: https://github.com/imazen/zenpipe
[zensally]: https://github.com/imazen/zensally
[zentone]: https://github.com/imazen/zentone
[zenpixels]: https://github.com/imazen/zenpixels
[zenpixels-convert]: https://github.com/imazen/zenpixels
[linear-srgb]: https://github.com/imazen/linear-srgb
[garb]: https://github.com/imazen/garb
[zenyuv]: https://github.com/imazen/zenjpeg
[lcms]: https://github.com/imazen/lcms
[zenpipe]: https://github.com/imazen/zenpipe
[zencodec]: https://github.com/imazen/zencodec
[zencodecs]: https://github.com/imazen/zenpipe
[zenlayout]: https://github.com/imazen/zenpipe
[zennode]: https://github.com/imazen/zennode
[zenwasm]: https://github.com/imazen/zenwasm
[zensim]: https://github.com/imazen/zensim
[zensim-regress]: https://github.com/imazen/zensim
[fast-ssim2]: https://github.com/imazen/fast-ssim2
[butteraugli]: https://github.com/imazen/butteraugli
[zenanalyze]: https://github.com/imazen/zenanalyze
[zenpredict]: https://github.com/imazen/zenanalyze
[zenpicker]: https://github.com/imazen/zenanalyze
[zenanalyze-api]: https://github.com/imazen/zenanalyze
[imazen-26]: https://github.com/imazen/imazen-26
[archmage]: https://github.com/imazen/archmage
[magetypes]: https://github.com/imazen/archmage
[magemath]: https://github.com/imazen/archmage
[enough]: https://github.com/imazen/enough
[how-far]: https://github.com/imazen/how-far
[how-far-really]: https://github.com/imazen/how-far
[whereat]: https://github.com/lilith/whereat
[zenbench]: https://github.com/imazen/zenbench
[winarm-cpufeatures]: https://github.com/imazen/winarm-cpufeatures
[cargo-copter]: https://github.com/imazen/cargo-copter
[Imageflow]: https://github.com/imazen/imageflow
[Imageflow Server]: https://github.com/imazen/imageflow-dotnet-server
[ImageResizer]: https://github.com/imazen/resizer
[imageflow-dotnet]: https://github.com/imazen/imageflow-dotnet
[imageflow-node]: https://github.com/imazen/imageflow-node
[imageflow-go]: https://github.com/imazen/imageflow-go
