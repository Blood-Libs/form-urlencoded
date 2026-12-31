# NOTICE

`form_urlencoded` (`Blood-Libs/form-urlencoded`) is an independent, clean-room pure
Blood implementation of the WHATWG `application/x-www-form-urlencoded` parser and
serializer and WHATWG / RFC 3986 percent-encoding codecs, targeting 100% semantic
parity against `form_urlencoded 1.2.3` (`servo/rust-url`) with zero-allocation
SIMD (`u8x32`/`u8x16`) hot paths.

## Upstream Reference & Specifications Studied

- **Rust Reference Crate:** `form_urlencoded` `1.2.3` (and `percent-encoding` `2.3.2` semantics)
  - **Repository:** <https://github.com/servo/rust-url>
  - **Crates.io `form_urlencoded 1.2.3` VCS SHA-1 (`.cargo_vcs_info.json`):** `ad1c66cbff6e318393d872641e30589ff9687b9c`
  - **Original License:** `MIT OR Apache-2.0`
  - **Original Authors & Copyright:** Copyright 2013-2016 The rust-url developers
- **Standards & Specifications:**
  - **WHATWG URL Standard §5** — *`application/x-www-form-urlencoded` parsing (§5.1) and serializing (§5.2)*.
  - **WHATWG URL Standard §1.3** — *Percent-encoded bytes and standard percent-encode sets (`CONTROLS`, `FRAGMENT`, `QUERY`, `SPECIAL_QUERY`, `PATH`, `USERINFO`, `COMPONENT`)*.
  - **RFC 3986 §2.1 & §2.3** — *Percent-Encoding and Unreserved Characters (`ALPHA / DIGIT / "-" / "." / "_" / "~"`)*.
  - **The Unicode Standard §3.9 Table 3-7** — *Well-Formed UTF-8 Byte Sequences and maximal subpart of an ill-formed subsequence (`U+FFFD` lossy decoding)*.

## Semantics Implemented

- **Parsing & Lossy UTF-8 Decoding (`decode.blood`):** `parse`, `Parse`, `ParseIntoOwned`,
  `parse_str` / `ParseStr` (zero-copy `PairView` / `CowStr.Borrowed`), `parse_bytes` /
  `ParseBytes`, `parse_next_into`, `parse_into`, `decode_lossy_into`, `decode_str_lossy`,
  `decoded_lossy_len`, `decode_utf8_lossy_into`, `replace_plus`, and `replace_plus_into`.
- **Serializing (`encode.blood`):** `byte_serialize`, `ByteSerialize` (plus zero-copy
  `next_bytes`), `byte_serialize_str` / `ByteSerializeStr`, `byte_serialize_into`,
  `byte_serialize_append`, `byte_serialize_to_str`, `byte_serialize_len`, `Serializer`
  (`new`, `empty`, `with_capacity`, `for_suffix`, `from_bytes`, `append_pair`,
  `append_key_only`, `extend_pairs`, `extend_keys_only`, `clear`, `finish`,
  `finish_checked`, `into_bytes`), and zero-allocation `SerializerInto`.
- **Percent-Encoding Sets & Codecs (`percent.blood`, `tables.blood`):** 16-byte SIMD-native
  `AsciiSet` (`CONTROLS`, `FRAGMENT`, `QUERY`, `SPECIAL_QUERY`, `PATH`, `USERINFO`,
  `COMPONENT`, `NON_ALPHANUMERIC`, `RFC3986_UNRESERVED_COMPLEMENT`), `percent_encode_byte`,
  `percent_encode_into`, `percent_encode`, `utf8_percent_encode`, `percent_decode_into`,
  `percent_decode`, `percent_decode_utf8`, and `percent_decode_utf8_lossy`.

This repository contains no source code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26` and
licensed under the MIT License (see `LICENSE`).
