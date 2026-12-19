# Game Definitions Extraction

This document explains how to obtain and extract SCS game definition files for cargo metadata generation.

## Overview

The cargo metadata (`src/ets2/generated/cargo_metadata.rs`) is generated from SCS game definition files (`.sii`, `.sui`) using the `xtask` tool and is tracked in git. The game definition files under `def/` are **not tracked in git** (gitignored) and must be obtained by unpacking the game's main `.scs` archives.

## Obtaining Definition Files

The definition files are not loose files in the game installation; they are packed inside the game's `.scs` archives (such as `def.scs` / `base.scs`). Unpack them with **SCS Extractor** (the Game Archive Extractor) as documented on the SCS Modding Wiki:

- Documentation and downloads: <https://modding.scssoft.com/wiki/Documentation/Tools/Game_Archive_Extractor>
- Usage: `scs_extractor archive.scs [output_path]`
- Use the 1.55+ build for game versions 1.55 and newer.

Steam game installation locations:

### Linux
```
~/.steam/steam/steamapps/common/Euro Truck Simulator 2/
~/.steam/steam/steamapps/common/American Truck Simulator/
```

### macOS
```
~/Library/Application Support/Steam/steamapps/common/Euro Truck Simulator 2/
~/Library/Application Support/Steam/steamapps/common/American Truck Simulator/
```

### Windows
```
%ProgramFiles(x86)%\Steam\steamapps\common\Euro Truck Simulator 2\
%ProgramFiles(x86)%\Steam\steamapps\common\American Truck Simulator\
```

Extract the archive(s) containing the `def/` tree (typically `def.scs` and/or `base.scs`) into the repository's gitignored `def/` directory:

```bash
# From repo root
scs_extractor "/path/to/Euro Truck Simulator 2/def.scs" def/
```

Archive entries include the leading `def/` path component, so extracting into `def/` produces the layout expected by the xtask (`--defs def/def`). The xtask specifically needs:
- `def/def/cargo/*.sui` - Cargo definitions
- `def/def/body_type_to_trailer_category.sii` - Trailer category mapping

## Running the Extraction

```bash
# From repo root
cargo xtask extract-ets2-defs --defs def/def
```

This generates:
- `src/ets2/generated/cargo_metadata.rs` - Rust const array (used by achievements)
- `target/ets2-defs/cargo_metadata.json` - JSON export

## xtask Implementation

Located in `xtask/src/main.rs`:

### Steps
1. Parse `body_type_to_trailer_category.sii` → `body_type_categories` map
2. Read all `def/def/cargo/*.sui` files
3. For each cargo file, extract:
   - `cargo_data: cargo.<id>` → cargo ID
   - `name:` → localized name key (e.g., `@@cn_apples@@`)
   - `group[]:` → cargo groups
   - `adr_class:` → ADR class
   - `fragility:` → fragility value
   - `body_types[]:` → body types
4. Map body types → trailer categories via `body_type_categories`
5. Generate sorted Rust array and JSON

### Cargo Metadata Structure

```rust
pub struct CargoMetadata {
    pub id: &'static str,              // e.g., "apples"
    pub name: &'static str,            // e.g., "@@cn_apples@@"
    pub groups: &'static [&'static str], // e.g., ["refrigerated"]
    pub adr_class: Option<&'static str>, // e.g., Some("3")
    pub fragility: Option<&'static str>, // e.g., Some("0.35")
    pub body_types: &'static [&'static str], // e.g., ["curtainside", "dryvan"]
    pub trailer_categories: &'static [&'static str], // e.g., ["dryvan"]
}
```

## Usage in Achievements

The generated `CARGOS` array is used by `src/ets2/achievements.rs`:

- `achievement_categories_for_cargo()` - Maps cargo ID → achievement categories
- `cargo_metadata_by_id()` - Lookup for analytics cargo_category_coverage

## Updating Definitions

When game updates add new cargoes:

1. Unpack updated game archive(s) into `def/` with SCS Extractor
2. Run `cargo xtask extract-ets2-defs --defs def/def`
3. Commit the generated `src/ets2/generated/cargo_metadata.rs`

## File Format Notes

### `.sui` Cargo Files
Text format similar to SiiN but simpler:
```
cargo_data: cargo.apples
{
    name: "@@cn_apples@@"
    adr_class: 3
    fragility: 0.35
    group[]: refrigerated
    group[]: containers
    body_types[]: curtainside
    body_types[]: dryvan
}
```

### `body_type_to_trailer_category.sii`
Maps body types to trailer categories:
```
trailer_category_def: .category.1
{
    trailer_category: dryvan
    trailer_body_matches[]: dryvan
    trailer_body_matches[]: curtainside
}
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "missing cargo_data declaration" | Check .sui file format matches expected structure |
| "trailer_body_matches[] before trailer_category" | Ensure body_type_to_trailer_category.sii is valid |
| No cargoes generated | Verify `def/def/cargo/` exists and contains .sui files |

## Alternative: Pre-generated Metadata

The repo includes a pre-generated `cargo_metadata.rs` so the crate compiles without game files. Only regenerate when you need updated cargo data for new achievements/analytics.