# Anno 1800 `.a7s` Parser Handoff

## Objective

Build a read-only parser for Anno 1800 `.a7s` save files that can extract enough structured state to analyse production and storage without requiring dozens of screenshots.

The target is not initially a general save editor. The first useful deliverable is a set of CSV or JSON tables covering:

- islands and sessions;
- population and workforce by tier and island;
- production buildings, operating state and productivity modifiers;
- stored goods by island;
- trade routes and their cargo instructions;
- calculated supply, demand and surplus/deficit figures that can be compared with the in-game `Ctrl+Q` statistics screen.

There are open source tools for reading .a7s files which have not been explored. TBD

## Available specimen

The conversation included `Autosave 116.a7s`.

| Property                        | Value                                                              |
| ------------------------------- | ------------------------------------------------------------------ |
| File size                       | approximately 2.5 MB                                               |
| SHA-256                         | `5d0f423137253abdcdb126eda55713054479f0bc521f3a666d6e2a8f47c621fe` |
| Container signature             | `Resource File V2.2`                                               |
| Save timestamp                  | `2026-08-20T11:48:36Z`                                             |
| Company/profile                 | `Cthulu`                                                           |
| Map seed                        | `199`                                                              |
| Money found by existing scanner | `172`                                                              |

The save embeds a Ubisoft account UUID. Do not print it, commit it, or include it in generated reports. Treat raw saves as private user data.

The attached save may not be available automatically in a future conversation. Ask the user to attach it again if necessary, then verify the SHA-256 before assuming it is the same specimen.

## Existing tool tested

Repository:

```text
https://github.com/EMRECAN-1907/anno1800-save-tools
```

Commit tested:

```text
c1179f562d95181e6c0b6433ef9e4d791b6e6999
```

It is pure Python and contains:

- `a7s2xml.py`: RDA/FileDB to XML;
- `xml2a7s.py`: XML back to `.a7s`;
- `anno_boost.py`: a focused scanner that locates the human player's money without rebuilding the save;
- `docs/FORMAT.md`: concise reverse-engineered format notes.

Reproduction commands:

```bash
git clone --depth 1 https://github.com/EMRECAN-1907/anno1800-save-tools.git save-tools
python3 save-tools/a7s2xml.py "Autosave 116.a7s" -o autosave116_xml
python3 save-tools/anno_boost.py "Autosave 116.a7s" --show
```

Observed conversion report:

```text
meta.a7s             171 B packed ->        240 B raw -> meta.xml              4 nodes
header.a7s         18142 B packed ->     474968 B raw -> header.xml         5497 nodes
gamesetup.a7s       3430 B packed ->      19952 B raw -> gamesetup.xml      1157 nodes
data.a7s         2521670 B packed ->   84392072 B raw -> data.xml        1180175 nodes
```

## Confirmed file structure

An `.a7s` save is an RDA archive containing four inner files:

| Section         | Contents                                                |
| --------------- | ------------------------------------------------------- |
| `meta.a7s`      | Save version, name and timestamp                        |
| `header.a7s`    | Profile, header/minimap information, setup and UI state |
| `gamesetup.a7s` | Participants, seed, difficulty and session setup        |
| `data.a7s`      | World and economy state                                 |

Each inner file consists of consecutive zlib streams, followed by an empty zlib stream and a trailing little-endian `uint32` containing the total decompressed size.

The decompressed payload is Anno's FileDB binary XML:

```text
[flat node stream][tag dictionary][attribute dictionary][20-byte trailer]
```

Each node begins with:

```text
uint32 size
uint16 id
uint16 reserved
```

Interpretation:

- `id == 0`: closing tag;
- `id & 0x8000`: leaf node followed by `size` bytes, padded to an eight-byte boundary;
- otherwise: opening tag;
- tag ID `1` and leaf ID `0x8000` are unnamed list elements, rendered as `None` by the existing converter.

The final 20-byte trailer contains:

```text
uint32 node_count
uint32 tag_dictionary_offset
uint32 attribute_dictionary_offset
uint32 header_size       # expected 8
uint32 magic             # expected 0xFFFFFFFD
```

All multibyte values are little-endian.

## Critical type issue

FileDB leaves have no embedded type information. The existing XML converter guesses types for display while preserving raw bytes for round trips.

In particular:

- a four-byte IEEE-754 float is normally displayed as an `i32` bit pattern;
- arbitrary even-length data can be mistaken for UTF-16 and appear as gibberish;
- route labels and position data were examples of misleading type guesses in this specimen.

Do not build economic calculations on the converter's `t="i32"` annotation alone. Keep the raw leaf bytes and introduce a semantic, path-based type registry. For example, fields such as `Speed`, `Balance`, productivity factors and coordinates are likely floats even when the generic converter reports integers.

Useful decoding helpers:

```python
import struct

def as_i32(raw: bytes) -> int:
    return struct.unpack("<i", raw)[0]

def as_u32(raw: bytes) -> int:
    return struct.unpack("<I", raw)[0]

def as_f32(raw: bytes) -> float:
    return struct.unpack("<f", raw)[0]

def as_i64(raw: bytes) -> int:
    return struct.unpack("<q", raw)[0]
```

## Decoder limitation discovered

The tested `a7s2xml.py` reported successful extraction of 1,180,175 nodes, but its generated `data.xml` ended without closing all XML elements. Standard `xml.etree.ElementTree` failed with:

```text
ParseError: no element found: line 1285549, column 0
```

`lxml.etree.XMLParser(recover=True, huge_tree=True)` could inspect the recovered prefix, but recovered XML must not be treated as canonical or complete.

Possible causes to investigate:

1. the FileDB node walk stops early;
2. the calculated node-stream boundary is wrong for this save version;
3. an unknown leaf or padding rule causes loss of synchronisation;
4. the XML writer finishes without emitting closing tags for the remaining path stack;
5. the binary file itself intentionally omits closures that should be synthesised from the node count.

First compare:

- the trailer's declared node count;
- the number of nodes actually consumed;
- the final byte offset consumed;
- the tag-dictionary offset;
- the parser's remaining open-tag stack.

Prefer a streaming event representation over generating a 38 MB intermediate XML file.

## Economic data already observed

The recovered data includes recognizable structures for:

- `MetaGameManager`;
- economy pairs and asset GUID/value arrays;
- population/high-score values;
- production GUIDs;
- trade-route handlers, ships and transport tasks;
- product GUIDs, source and destination area IDs;
- route travel times;
- ships and object IDs;
- sessions and area IDs;
- quests, diplomacy, notifications and incidents.

Money is found under a path equivalent to:

```text
data.a7s
  MetaGameManager
    EconomyManager
      Pair
        ParticipantID / value / id
        MetaEconomy
          StrgLrg
```

The human player is participant `0`; asset GUID `1010017` is money.

A population snapshot appeared under `MetaPropertyHighscore/Highscore/PopulationScore` as alternating GUID/value pairs. Tentative mappings for this save were:

| GUID       | Tentative tier | Value |
| ---------- | -------------- | -----:|
| `15000000` | Farmers        | 346   |
| `15000001` | Workers        | 287   |
| `15000002` | Artisans       | 133   |
| `15000003` | Engineers      | 0     |
| `15000004` | Investors      | 0     |
| `15000005` | Jornaleros     | 14    |
| `15000006` | Obreros        | 0     |

Treat these as hypotheses until checked against the game UI or `assets.xml`.

## Why `Ctrl+Q` is not immediately available

There was no obvious, self-contained `Statistics` table in the decoded prefix. The save appears to contain underlying simulation state rather than a convenient copy of the complete production screen.

Production and storage analysis will probably require two distinct approaches:

1. **Direct extraction** for values genuinely persisted in the save, such as island inventories, transport tasks and building state.
2. **Reconstruction** for rates calculated by the game, using building templates from `assets.xml`, operating percentages, buffs, specialists, electricity, workforce and population demand.

Historical graphs covering the last two in-game hours may not be stored in a recoverable form. The initial target should be the current snapshot, not historical time-series export.

## Required static asset data

Save records primarily use numerical GUIDs. Meaningful output requires a GUID catalogue derived from the game's static data, especially `assets.xml` and localized text files.

Relevant community reference:

```text
https://github.com/jansepke/anno-toolkit
```

It documents extracting:

```text
data/config/export/main/asset/assets.xml
data/config/gui/texts_english.xml
```

Do not silently depend on an arbitrary online GUID table. Record the source game version and build a repeatable import step.

At minimum, the catalogue must identify:

- goods and product GUIDs;
- residence tiers and needs;
- production buildings and recipes;
- cycle times and output quantities;
- workforce type and requirement;
- modules and fields;
- buffs, items and productivity effects;
- sessions, regions and island/area identifiers.

## Recommended architecture

### Layer 1: RDA reader

- Validate the `Resource File V2.2` signature.
- Read the first block-header offset from `0x310`.
- Walk linked block headers.
- Parse 560-byte directory entries.
- Extract exactly the four expected inner files.
- Reject encrypted blocks explicitly.
- Verify stored and decompressed sizes.

### Layer 2: inner-stream decompressor

- Iterate zlib streams until the empty terminator.
- Verify the trailing decompressed-size field.
- Return raw FileDB bytes and diagnostics.

### Layer 3: lossless FileDB event reader

Yield events without guessing types:

```python
Open(tag_id, tag_name, offset)
Leaf(leaf_id, leaf_name, raw_bytes, offset)
Close(offset)
```

Maintain a path stack and retain:

- raw offset;
- raw bytes;
- dictionary ID and decoded name;
- complete logical path;
- parent/list context.

Assert that parsing reaches the tag-dictionary offset exactly. Report rather than conceal any mismatch.

### Layer 4: semantic decoders

Use path-specific handlers rather than global byte-length guesses:

- economy pairs;
- participants;
- sessions and areas;
- population tiers;
- world objects and buildings;
- factories and productivity/buffs;
- island storage;
- trade routes and ships.

Unknown structures should be preserved as raw nodes and logged, not discarded.

### Layer 5: domain model

Suggested normalized records:

```text
SaveSummary
Participant
Session
Island
PopulationTier
WorkforceTier
Building
ProductionBuilding
InventoryEntry
TradeRoute
TradeRouteLeg
CargoInstruction
```

### Layer 6: statistics reconstruction

For each island and good:

```text
nominal_output_per_minute
effective_output_per_minute
local_population_demand_per_minute
production_input_demand_per_minute
net_local_balance_per_minute
stored_amount
storage_capacity
import/export instructions
```

Keep observed and calculated values separate. Every output field should include provenance such as `save-direct`, `asset-derived`, `calculated`, or `tentative`.

## Proposed outputs

Start with JSON for lossless inspection, then produce these CSV files:

### `save_summary.csv`

```text
save_name,timestamp,game_version,map_seed,company,money
```

### `islands.csv`

```text
session_id,area_id,island_name,owner_participant_id,warehouse_capacity
```

### `population.csv`

```text
area_id,tier_guid,tier_name,residences,population,workforce_total,workforce_used,workforce_available
```

### `buildings.csv`

```text
area_id,object_id,building_guid,building_name,enabled,productivity,electricity,buff_guids
```

### `production.csv`

```text
area_id,product_guid,product_name,building_count,nominal_rate,effective_rate,input_demand,population_demand,net_balance,provenance
```

### `storage.csv`

```text
area_id,product_guid,product_name,stored_amount,capacity,reserved_amount,provenance
```

### `trade_routes.csv`

```text
route_id,ship_id,source_area_id,destination_area_id,product_guid,product_name,load_amount,unload_amount,round_trip_time
```

## Implementation sequence

1. Reproduce extraction and save all byte offsets and node-count diagnostics.
2. Fix or replace the FileDB event walk so the full `data.a7s` payload parses cleanly.
3. Add unit tests for RDA extraction, zlib termination, trailer validation and node boundaries.
4. Import a versioned GUID/name catalogue from static game assets.
5. Extract participants, sessions and areas to establish ownership and island identity.
6. Extract direct storage records and validate them against one warehouse/storage screenshot.
7. Extract residence and population records and validate them against the population UI.
8. Extract production buildings and their operating state.
9. Reconstruct nominal production rates from asset recipes.
10. Add buffs, items, electricity and other productivity modifiers incrementally.
11. Extract trade routes and relate area IDs to islands and product GUIDs to names.
12. Compare calculated production/demand with `Ctrl+Q` for one island and document discrepancies.
13. Only after read-only output is reliable, consider supporting multiple save versions or write-back.

## Validation strategy

Ask the user for a small validation set rather than comprehensive screenshots:

- one `Ctrl+Q` Production screenshot for a selected island;
- one Storage screenshot for that island;
- the top-bar population/workforce figures;
- the exact save made immediately before those screenshots.

Use these to verify:

- island and product mapping;
- storage quantities;
- production and demand rates;
- paused buildings;
- effects of electricity and equipped items;
- whether statistics reflect actual throughput or theoretical capacity.

Never modify the user's only save. Work on copies and keep the parser read-only until extraction is well tested.

## First task for the next session

Do not begin by generating more XML. Begin by instrumenting or rewriting the FileDB node reader to answer:

1. What does the trailer declare as the node-stream boundary and node count?
2. How many nodes are actually consumed?
3. At what byte offset does the current parser stop?
4. What remains on the open-tag stack?
5. Is the early stop caused by malformed data, a parser bug, or an incorrect section boundary?

Once the complete event stream is trustworthy, locate candidate storage structures by searching paths around known product GUIDs and quantities, then correlate area IDs with islands. Storage is the best first economic target because it is persisted state and easier to validate than calculated production rates.
