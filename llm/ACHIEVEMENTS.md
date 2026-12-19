# ETS2 Achievement Tracking

This document describes the achievements tracked by the save analyzer (`src/ets2/achievements.rs`).

## Overview

The analyzer parses ETS2 save files (BSII format) and extracts delivery log entries to evaluate achievement progress. Achievements are evaluated in `evaluate_achievements()` and exposed via the wasm `analyze_ets2_save()` function.

## Tracked Achievements

| ID | Display Name | Description | Target |
|----|--------------|-------------|--------|
| `experience_beats_all` | Experience Beats All | Complete deliveries with all 8 trailer type categories | 8 categories |
| `test_drive_limited` | Test Drive Limited (5 Truck Brands) | Drive ≥999 km with each of ≥5 owned-truck brands | 5 brands |
| `all_is_possible` | All Is Possible | Complete jobs with ≥30 different cargoes | 30 cargoes |
| `reliable_contractor` | Reliable Contractor | Perform jobs for ≥15 different companies | 15 companies |
| `long_hauler` | Long Hauler | Complete a delivery >2,000 km | 2,000 km |
| `profit_hunter` | Profit Hunter | Complete one job worth >130,000 EUR AND ≥2,200 km | Both thresholds |

## Achievement Details

### 1. Experience Beats All
- **Categories** (8): Machinery, ADR cargo, Container, Refrigerated, Liquid cargo, Fragile cargo, Construction, Bulk cargo
- **Logic**: Maps cargo ID → category via `CARGOS` metadata (groups, trailer_categories, adr_class, fragility)
- **Source**: `EXPERIENCE_BEATS_ALL_CATEGORIES` constant + `achievement_categories_for_cargo()`

### 2. Test Drive Limited
- **Job types counted**: `cargo`, `external`, `compn`, `on_compn` (owned truck jobs only)
- **Excluded**: `quick`, `freerm`, `spec_oversize`, etc.
- **Distance threshold**: 999 km per brand
- **Target brands**: 5

### 3. All Is Possible
- **Counts**: Unique cargo IDs (stripped of `cargo.` prefix) from completed deliveries
- **Target**: 30 unique cargoes

### 4. Reliable Contractor
- **Counts**: Unique company IDs from source + destination (stripped of `company.volatile.` prefix, take first segment)
- **Target**: 15 companies

### 5. Long Hauler
- **Metric**: Maximum single delivery distance
- **Target**: >2,000 km

### 6. Profit Hunter
- **Requires BOTH**: Revenue >130,000 EUR AND distance ≥2,200 km on SAME job
- **Progress**: 0, 1, or 2 (requirements met)
- **Evidence**: Shows qualifying job or best revenue job if none qualify

## Cargo Category Mapping

The `achievement_categories_for_metadata()` function maps cargo metadata to achievement categories:

| Category | Conditions |
|----------|------------|
| Machinery | `groups` contains "machinery" |
| ADR cargo | `adr_class` present OR `groups` contains "adr" |
| Container | `groups` contains "containers" OR `trailer_categories` contains "container" |
| Refrigerated | `groups` contains "refrigerated" OR `trailer_categories` contains "refrigerated" |
| Liquid cargo | `groups` contains "liquid" OR `trailer_categories` contains "tr_tank" |
| Fragile cargo | `fragility` present OR `id` == "glass_packed" OR `groups` contains "inloader" |
| Construction | `groups` contains "construction" |
| Bulk cargo | `groups` contains "bulk" OR `trailer_categories` contains "bulk" |

## Delivery Log Extraction

From `src/ets2/save.rs`:
- **Block prototype**: `delivery_log`
- **Entries field**: `entries` (IdArray of `delivery_log_entry` blocks)
- **Entry prototype**: `delivery_log_entry`
- **Params field**: StringArray with at least 19 elements

Parameter indices (0-based):
| Index | Field |
|-------|-------|
| 1 | Source company |
| 2 | Destination company |
| 3 | Cargo |
| 5 | Revenue |
| 6 | Distance (km) |
| 16 | Truck |
| 18 | Job type |

## Output Format

The wasm `analyze_ets2_save()` returns JSON:

```json
{
  "analytics": {
    "delivery_count": 123,
    "total_distance_km": 45678,
    "total_revenue": 1234567.89,
    "unique_cargos": [...],
    "unique_companies": [...],
    "job_type_breakdown": {...},
    "brand_distance_km": {...},
    "cargo_category_coverage": {...}
  },
  "achievements": [
    {
      "id": "experience_beats_all",
      "display_name": "Experience Beats All",
      "description": "...",
      "status": "complete" | "in_progress",
      "progress": { "current": 8, "target": 8, "unit": "categories" },
      "evidence": [
        { "label": "Machinery", "value": "digger1000", "items": ["digger1000"], "complete": true },
        ...
      ]
    },
    ...
  ]
}
```

## Running the Analyzer

```bash
# Via CLI (decode first, then analyze manually)
cargo run -- save.sii

# Via wasm in browser
# Uses analyze_ets2_save(bytes) from wasm module
```

## Requirements

- Save file must be **binary BSII format** (not textual SiiN)
- Uses the checked-in generated cargo metadata (`src/ets2/generated/cargo_metadata.rs`); only regenerating it requires unpacking game definitions under `def/` (see DEFINITIONS.md)
- Delivery log must exist in save (`delivery_log` block with `entries`)