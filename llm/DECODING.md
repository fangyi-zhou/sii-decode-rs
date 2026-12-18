# SII File Decoding Guide

This document explains how to decode SII files used by SCS Software games (Euro Truck Simulator 2, American Truck Simulator) and where to find reference implementations.

## File Formats

SCS games use three SII file formats, identified by their 4-byte header:

| Header | Format | Description |
|--------|--------|-------------|
| `ScsC` | Encrypted + Compressed | zlib/DEFLATE compressed, then AES-256-CBC encrypted |
| `BSII` | Binary SII | Binary serialization with prototype metadata |
| `SiiN` | Textual SII | Human-readable text format |

## Decoding Pipeline

The decoding flow (implemented in `src/file_type.rs`):

```
Input file
    │
    ▼
detect_file_type()  ──► ScsC ──► ScscFile::parse() ──► ScscFile::decode() ──►
    │                      (AES-256-CBC + zlib)
    ├──► BSII ──► BsiiFile::parse() ──► BsiiFile::to_siin() ──►
    │
    └──► SiiN ──► pass through
```

### ScsC Decryption (`src/scsc_file.rs`, `src/scsc_parse.rs`)
1. Parse header: magic (`ScsC`), HMAC (32 bytes), IV (16 bytes), decompressed size (u32 LE)
2. Decrypt payload with AES-256-CBC using a fixed, community-reverse-engineered key (`ENCRYPTION_KEY` in `src/scsc_file.rs`) and the IV from the header
3. Decompress with zlib (flate2) into `size` bytes

### BSII Parsing (`src/bsii_parse.rs`, `src/bsii_file.rs`)
- Uses `nom` parser combinators
- Little-endian numeric parsers
- Format: header → version → prototype table → data blocks
- Prototype metadata preserved (unlike SiiN)
- Structures borrow from input buffer (zero-copy where possible)

### BSII to SiiN Output (`src/bsii_output.rs`)
- Converts binary BSII to textual SiiN format
- Prototype information used for field names and structure

## Reference Implementations

| Project | Language | Link |
|---------|----------|------|
| **SII_Decrypt** (František Milt) | C# | <https://github.com/TheLazyTomcat/SII_Decrypt> |
| **sii-decryptsharp** (Joshua Menzel) | C# | <https://gitlab.com/jammerxd/sii-decryptsharp> |

This Rust implementation (`sii-decode-rs`) is a port of the above C# projects.

## Community Resources

- **SCS Forum thread** (delivery log reverse engineering): <https://forum.scssoft.com/viewtopic.php?start=10&t=317674>
- **ETS2/ATS save file structure**: Documented in `src/ets2/save.rs` (parameter indices for delivery log)

## Usage

### CLI
```bash
cargo run -- path/to/file.sii
```

### WebAssembly (browser)
```bash
wasm-pack build --all-features
# Use pkg/ in web app
```

### Library
```rust
use sii_decode::file_type::decode_until_siin;

let decoded = decode_until_siin(file_bytes)?;
let text = String::from_utf8(decoded)?;
```

## Key Files

- `src/file_type.rs` - Main entry point: `decode_until_siin()`, `decode_until_bsii()`
- `src/scsc_parse.rs` - ScsC header parsing (nom)
- `src/scsc_file.rs` - ScsC file structure, decryption key, and decode logic
- `src/bsii_parse.rs` - BSII nom parser
- `src/bsii_file.rs` - BSII in-memory model
- `src/bsii_output.rs` - BSII → SiiN text formatter
- `src/wasm.rs` - wasm-bindgen exports: `decode()`, `analyze_ets2_save()`