# `form_urlencoded` — Pure Blood SIMD WHATWG `application/x-www-form-urlencoded` & Percent-Encoding Library

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/form-urlencoded/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/form-urlencoded/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/form-urlencoded@v0.1.0 --name form_urlencoded`
> **Docs & Benchmarks:** [blood-libs.github.io/form-urlencoded/](https://blood-libs.github.io/form-urlencoded/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.112 ms | 2.114 ms | **Blood 1.90× faster** |
| WASM32 `Oz` gz | 8.9 KiB | 10.1 KiB | -12% |
| Native ELF / RSS | 161.6 KiB / 2140 KiB | 304.5 KiB / 2564 KiB | -47% ELF |
| LLVM Tests | 20/20 passed (1.00s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **WHATWG URL Standard §5 (`application/x-www-form-urlencoded`)**
parser & serializer and **WHATWG §1.3 / RFC 3986 percent-encoding** library in pure
**Blood `v0.0.26`** with 100% semantic parity against
[`servo/rust-url`](https://github.com/servo/rust-url) (`form_urlencoded 1.2.3`, `MIT OR Apache-2.0`)
and specialized **SIMD (`u8x32`/`u8x16`) nibble-LUT** acceleration.

## Capabilities & Scope

- **WHATWG §5.1 `application/x-www-form-urlencoded` Parser (`decode.blood`):**
  - Exact `&` segment splitting (ignoring empty segments `""`, `"a=1&&b=2"`, leading/trailing `&`)
    and first-`=` splitting (key-only `"foo"` -> `("foo", "")`, `"=bar"` -> `("", "bar")`,
    `"a=b=c"` -> `("a", "b=c")`).
  - Single-pass `+` -> `' '` and case-insensitive `%XX` decoding (leaving incomplete or invalid
    `%`, `%2`, `%GG`, `%%20` literal).
  - Exact **Unicode §3.9 Table 3-7 / WHATWG UTF-8 lossy decoding** replacing every maximal
    ill-formed subsequence with `U+FFFD` (`0xEF 0xBF 0xBD`), matching Rust `String::from_utf8_lossy`
    and WHATWG `TextDecoder('utf-8', { fatal: false })` bit-for-bit.
  - **Zero-copy borrowed fast path (`parse_str` -> `ParseStr` -> `PairView` / `CowStr`):**
    returns `.Borrowed(view str)` with zero heap allocations whenever a key or value has no `+` or `%`.
  - **Zero-allocation scratch-buffer parsing (`parse_bytes`, `parse_next_into`, `parse_into`,
    `decode_lossy_into`):** decodes directly into caller `[u8]` buffers with an in-place lossy
    UTF-8 fixer and **0 heap allocations** (proven under `@budget(max_heap_allocs: 0)`).
- **WHATWG §5.2 `application/x-www-form-urlencoded` Serializer (`encode.blood`):**
  - Exact WHATWG byte serializer: `' '` -> `'+'`, unchanged `'*'`, `'-'`, `'.'`, `'0'..'9'`,
    `'A'..'Z'`, `'_'`, `'a'..'z'`, all other bytes -> uppercase `%XX`.
  - `byte_serialize` / `ByteSerialize` (plus zero-copy `next_bytes`), `byte_serialize_str` /
    `ByteSerializeStr`, `byte_serialize_into`, `byte_serialize_append`, `byte_serialize_to_str`,
    and `byte_serialize_len`.
  - `Serializer` (`new`, `empty`, `with_capacity`, `for_suffix`, `from_bytes`, `append_pair`,
    `append_key_only`, `extend_pairs`, `extend_keys_only`, `clear`, `finish`, `finish_checked`,
    `into_bytes`) plus zero-allocation `SerializerInto` writing directly into caller `[u8]` buffers.
- **WHATWG §1.3 & RFC 3986 Percent-Encoding Sets (`percent.blood`, `tables.blood`):**
  - Compact 16-byte SIMD-native `AsciiSet` (`add`, `remove`, `union`, `should_percent_encode`)
    with all standard `pub const` sets: `CONTROLS`, `FRAGMENT`, `QUERY`, `SPECIAL_QUERY`,
    `PATH`, `USERINFO`, `COMPONENT`, `NON_ALPHANUMERIC`, and `RFC3986_UNRESERVED_COMPLEMENT`.
  - `percent_encode_byte`, `percent_encode_into`, `percent_encode_append`, `percent_encode`,
    `utf8_percent_encode`, `percent_encode_len`, `percent_decode_into`, `percent_decode`,
    `percent_decode_utf8`, `percent_decode_utf8_lossy`, and `percent_decode_len`.
- **SIMD `u8x32`/`u8x16` & LUT Hot Paths (`tables.blood`, `encode.blood`, `decode.blood`, `percent.blood`):**
  - Fused `u8x32`/`u8x16` nibble-LUT (`swizzle`) fast-copy loops for unchanged runs in both
    `byte_serialize_into` and `percent_encode_into` (works for every built-in and custom `AsciiSet`).
  - Fused `u8x32`/`u8x16` ASCII + `'+' -> ' '` SIMD select pass in `decode_lossy_into` skipping
    UTF-8 validation completely when all decoded bytes are ASCII `< 0x80`.
  - Packed 512-byte `HEX_UPPER_PAIR` table for `%XX` encoding and branchless 256-byte `HEX_VAL_LUT`
    for `%XX` decoding.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles natively and to freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Verified & fuzz-hardened:** 20 VM test suites across `form_urlencoded_tests.blood`
  (upstream doc tests, WHATWG WPT `urlencoded-parser` vectors, exhaustive 256-byte LUT and
  percent-encode set checks, exhaustive Unicode §3.9 Table 3-7 UTF-8 lossy maximal-subpart
  tests, `0..=130` SIMD boundary sweeps) and `budget_property_tests.blood`
  (4 `@budget(max_heap_allocs: 0)` proofs + 3 `std.Tape` property & zero-trap fuzz suites).

## Installation

Add `form_urlencoded` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "form_urlencoded", git: "https://github.com/Blood-Libs/form-urlencoded", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Serializing Query Strings (`Serializer`)

```blood
let ser: form_urlencoded.Serializer = form_urlencoded.Serializer.new("")
ser.append_pair("foo", "bar & baz")
ser.append_pair("saison", "Été+hiver")
assert ser.finish() == "foo=bar+%26+baz&saison=%C3%89t%C3%A9%2Bhiver"

// Append directly to a URL prefix ending in '?'
let url: str = "https://example.com/search?"
let q: form_urlencoded.Serializer = form_urlencoded.Serializer.for_suffix(url, url.len())
q.append_pair("q", "pure blood")
q.append_key_only("fast")
assert q.finish() == "https://example.com/search?q=pure+blood&fast"
```

### Parsing (`parse`, Zero-Copy `parse_str`, Zero-Alloc `parse_next_into`)

```blood
// Owned pairs from arbitrary bytes (exact WHATWG lossy UTF-8)
let p: form_urlencoded.Parse = form_urlencoded.parse("%23first=%25try%25&a=b+c")
let pairs: Vec<form_urlencoded.Pair> = p.collect()
assert pairs[0u64] == form_urlencoded.Pair.new("#first", "%try%")
assert pairs[1u64] == form_urlencoded.Pair.new("a", "b c")

// Zero-copy borrowed fast path on `str`
let ps: form_urlencoded.ParseStr = form_urlencoded.parse_str("lang=en&q=hello+world")
let first: form_urlencoded.PairView = ps.next() ?? return
assert first.is_all_borrowed() && first.key_str() == "lang" && first.value_str() == "en"

// Zero-allocation scratch-buffer parsing (@budget(max_heap_allocs: 0))
let kbuf: [u8; 128] = [0u8; 128]
let vbuf: [u8; 128] = [0u8; 128]
let cur: form_urlencoded.ParseBytes = form_urlencoded.parse_bytes("foo=bar+%26+baz")
if form_urlencoded.parse_next_into(mut cur, "foo=bar+%26+baz", mut kbuf, mut vbuf)? is .Some(lens) {
    assert std.bytes.eq(kbuf[0u64..lens.key_len], "foo")
    assert std.bytes.eq(vbuf[0u64..lens.value_len], "bar & baz")
}
```

### WHATWG Percent-Encoding Sets

```blood
assert form_urlencoded.utf8_percent_encode("foo bar?", form_urlencoded.FRAGMENT) == "foo%20bar?"
assert form_urlencoded.utf8_percent_encode("foo bar?", form_urlencoded.PATH) == "foo%20bar%3F"
assert form_urlencoded.utf8_percent_encode("a/b?c=1&d=2+3", form_urlencoded.COMPONENT) == "a%2Fb%3Fc%3D1%26d%3D2%2B3"
```

## Parity & Coverage vs Upstream `form_urlencoded 1.2.3`

| Capability | Upstream `form_urlencoded 1.2.3` | `form_urlencoded` `v0.1.0` |
|---|---|---|
| `parse`, `Parse`, `ParseIntoOwned` (WHATWG §5.1) | Yes | **Yes** (100% parity) |
| Zero-copy borrowed fast path (`Cow<'a, str>` / `PairView`) | Yes | **Yes** (`parse_str` -> `PairView` / `CowStr`) |
| Zero-allocation scratch-buffer parser (`parse_next_into`, `decode_lossy_into`) | Allocates on `+`/`%`/lossy | **Yes** (`0` heap allocs, proven) |
| Exact Unicode §3.9 Table 3-7 UTF-8 lossy (`U+FFFD` maximal subpart) | Yes (`from_utf8_lossy`) | **Yes** (bit-identical, plus in-place fixer) |
| `byte_serialize` & `ByteSerialize` iterator (`size_hint`) | Yes | **Yes** (plus `ByteSerializeStr`, `byte_serialize_into`) |
| `Serializer` (`new`, `for_suffix`, `append_pair`, `append_key_only`, `extend_pairs`, `extend_keys_only`, `clear`, `finish`) | Yes | **Yes** (plus `SerializerInto`, `finish_checked`) |
| WHATWG `AsciiSet` sets (`CONTROLS`..`COMPONENT`, `NON_ALPHANUMERIC`, RFC 3986) | Separate `percent-encoding` crate | **Yes** (included, 16-byte SIMD-native) |
| SIMD (`u8x32`/`u8x16`) encode & decode acceleration | Scalar | **Yes** (fused nibble-LUT & `+` select) |
| Freestanding `wasm32-unknown-unknown` (`0` host imports) | Yes (`no_std` + `alloc`) | **Yes** (`caps: []`, `0` external deps) |

## Known Limitations

- **Custom legacy `encoding_override` callback (`EncodingOverride`):** Upstream's legacy
  non-UTF-8 `Fn(&str) -> Cow<[u8]>` hook (for Shift_JIS / Windows-1252 form submissions)
  is not modeled as a stored trait-object closure; callers needing pre-encoded non-UTF-8
  bytes can pass raw byte slices directly to `Serializer.append_pair_bytes`,
  `Serializer.append_key_only_bytes`, `SerializerInto.append_pair`, or `byte_serialize_into`.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `form_urlencoded` 1.2.3 using identical fixtures, identical FNV-1a 64-bit output checksums (`17311816450666469450`), ABBA interleaving, and `5×` liveness gates. Full harness and all 330 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 314-form-urlencoded Benchmark Workload (WHATWG `application/x-www-form-urlencoded` Parsing, Lossy UTF-8 Decoding & Query-String Re-Serialization)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.112 ms/call | 2.114 ms/call | **Blood 1.90× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2140 KiB | 2564 KiB | -17% |
| **Native ELF binary** (stripped release) | 161.6 KiB | 304.5 KiB | -47% |
| **Release build time** (cold) | 1.5s | 1.9s | 1.3× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 1.296 ms/call | 2.809 ms/call | **Blood 2.17× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 21.6 KiB / **8.6 KiB** | 25.1 KiB / 10.4 KiB | -18% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 20.5 KiB / **8.9 KiB** | 21.1 KiB / 10.1 KiB | -12% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=20 executed=20 passed=20 failed=0 skipped=0 refused=0` (1.00s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.90× faster natively** (`1.112 ms` vs `2.114 ms`) and **Blood is 2.17× faster in WASM32** (-12% `Oz` gz), with `0 unsafe`, `caps: []`, -47% native ELF, and -17% Peak RSS.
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

## Credits & License

- Licensed under the **MIT License** (see [`LICENSE`](LICENSE)).
- Upstream attribution and WHATWG / RFC / Unicode references are documented in [`NOTICE.md`](NOTICE.md).
