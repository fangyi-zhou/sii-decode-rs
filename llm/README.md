# LLM Reference Documentation

This directory contains documentation for LLMs working with the `sii-decode-rs` codebase.

## Contents

| File | Description |
|------|-------------|
| [DECODING.md](DECODING.md) | How SII file decoding works, file formats, pipeline, reference implementations |
| [ACHIEVEMENTS.md](ACHIEVEMENTS.md) | ETS2 achievements tracked, criteria, cargo category mapping, output format |
| [DEFINITIONS.md](DEFINITIONS.md) | How to obtain game definition files, run xtask extraction, cargo metadata structure |

## Key Entry Points

- **Decode to text**: `file_type::decode_until_siin()`
- **Decode to BSII**: `file_type::decode_until_bsii()`
- **WASM decode**: `wasm::decode()`
- **WASM analyze**: `wasm::analyze_ets2_save()`

## Regenerating Cargo Metadata

```bash
# 1. Unpack game .scs archives with SCS Extractor into def/ (gitignored; see DEFINITIONS.md)
# 2. Run extraction
cargo xtask extract-ets2-defs --defs def/def
```
