# Changelog

All notable changes to `form_urlencoded` (`Blood-Libs/form-urlencoded`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Lookup Tables & SIMD Classification (`tables.blood`):** Packed 512-byte uppercase
  `HEX_UPPER_PAIR`, branchless 256-byte `HEX_VAL_LUT`, `FORM_UNCHANGED_LUT`, static
  zero-allocation `percent_encode_byte`, fast `copy_bytes`, and `u8x32`/`u8x16`
  nibble-LUT (`swizzle`) scanners.
- **Core Types (`types.blood`):** `FormError` (`BufferTooSmall`, `AlreadyFinished`),
  zero-copy `CowStr` (`Borrowed(view str)` / `Owned(str)`), `Pair`, `PairView`,
  `RawPairSpan`, and `DecodedLengths`.
- **WHATWG §5.1 Parser & Lossy UTF-8 Decoder (`decode.blood`):** `parse`, `Parse`,
  `ParseIntoOwned`, zero-copy `parse_str` / `ParseStr`, zero-allocation `parse_bytes` /
  `ParseBytes`, `parse_next_into`, `parse_into`, `decode_lossy_into` (fused `u8x32`/`u8x16`
  `+` -> `' '` SIMD pass + Keiser-Lemire UTF-8 validation + zero-alloc in-place Unicode
  §3.9 Table 3-7 maximal-subpart `U+FFFD` fixer), `decode_str_lossy`, `decoded_lossy_len`,
  `decode_utf8_lossy_into`, `replace_plus`, and `replace_plus_into`.
- **WHATWG §5.2 Serializer (`encode.blood`):** `byte_serialize`, `ByteSerialize` (with
  `next`, `next_bytes`, `size_hint`, `collect_str`), `byte_serialize_str` / `ByteSerializeStr`,
  fused SIMD `byte_serialize_into`, `byte_serialize_append`, `byte_serialize_to_str`,
  `byte_serialize_len`, `Serializer` (`new`, `empty`, `with_capacity`, `for_suffix`,
  `from_bytes`, `append_pair`, `append_pair_bytes`, `append_key_only`, `append_key_only_bytes`,
  `extend_pairs`, `extend_keys_only`, `clear`, `finish`, `finish_checked`, `into_bytes`),
  and atomic zero-allocation `SerializerInto`.
- **WHATWG §1.3 & RFC 3986 Percent-Encoding (`percent.blood`):** 16-byte SIMD-native
  `AsciiSet` with `CONTROLS`, `FRAGMENT`, `QUERY`, `SPECIAL_QUERY`, `PATH`, `USERINFO`,
  `COMPONENT`, `NON_ALPHANUMERIC`, and `RFC3986_UNRESERVED_COMPLEMENT`, plus
  `percent_encode_into`, `percent_encode`, `utf8_percent_encode`, `percent_decode_into`,
  `percent_decode`, `percent_decode_utf8`, and `percent_decode_utf8_lossy`.
- **Verification Suite (`form_urlencoded_tests.blood`, `budget_property_tests.blood`):**
  20 VM test suites including upstream doc tests, WPT `urlencoded-parser` edge cases,
  exhaustive 256-byte LUT & percent-encode set checks, exhaustive Unicode §3.9 Table 3-7
  lossy UTF-8 tests, `0..=130` SIMD boundary sweeps, 4 `@budget(max_heap_allocs: 0)` proofs,
  and 3 `std.Tape` property & zero-trap fuzz suites.
