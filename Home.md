## 📋 Table of Contents

1. [High-Level Overview](#1-high-level-overview)  
2. [d8w Header Layout](#2-d8w-header-layout)  
3. [Texture Header (`TextureHdr`)](#3-texture-header-texturehdr)  
4. [Texture Buffer Table (`TextureTable`)](#4-texture-buffer-table-texturetable)  
5. [Texture Sets](#5-texture-sets)  
6. [Unknown Tables](#6-unknown-tables)  
7. [DDS Header Mapping](#7-dds-header-mapping)  
8. [Import / Export Rules](#8-import--export-rules)  
9. [Observed Field Patterns](#9-observed-field-patterns)  
10. [Tools & Utilities](#10-tools--utilities)  


---
## 1. High-Level Overview

The Juiced engine uses a two-part texture bank system to manage texture data across the game:

| File Extension | Purpose                 | Contains                               | Shared? |
|----------------|-------------------------|----------------------------------------|---------|
| `.d8w`         | **Texture metadata**    | Texture headers, sets, and control info| ❌ Per-scene or per-track |
| `.d8t`         | **Texture buffer**      | Raw texture binary data (GPU-ready)    | ✅ Shared across `.d8w` |

---

### Relationship

- A **`.d8w` file** holds *references* to a portion of a shared `.d8t` file.  
- The `.d8w` does **not** embed texture pixels; it stores headers like width, height, compression type, and a byte offset into the `.d8t`.  
- **Multiple `.d8w` files** may reference the same `.d8t`, with **shared offsets**.

---

### Analogy

Think of the `.d8w` as a **table of contents**, and `.d8t` as the **actual book pages**.


---

## 2. .d8w Header Layout

| Offset | Size | Type     | Field            | Notes                       |
|--------|------|----------|------------------|-----------------------------|
| 0x00   | 4    | uint32   | total_tex_count  | Total number of textures   |
| 0x04   | 4    | uint32   | tex_buf_count    | Usually 2                   |
| 0x08   | 4    | uint32   | total_buf_size   | Sum of all buffer sizes     |
| 0x0C+  | ...  | struct[] | TextureTable     | See Section 4               |

---

## 3. Texture Header `TextureHdr` (52 bytes each)

| Offset | Size | Type     | Field     | Notes                    |
|--------|------|----------|-----------|--------------------------|
| 0x00   | 4    | uint32   | size      | Data length in `.d8t`    |
| 0x04   | 4    | uint32   | type      | FourCC ('DXT1', etc.)    |
| 0x08   | 4    | uint32   | width     | Pixels                   |
| 0x0C   | 4    | uint32   | height    | Pixels                   |
| 0x10   | 4    | uint32   | mipCnt    | Usually 1                |
| 0x14   | 4    | uint32   | unk07     | Always 2                 |
| 0x18   | 4    | uint32   | unk08     | Always 2                 |
| 0x1C   | 4    | uint32   | unk09     | Always 2                 |
| 0x20   | 4    | uint32   | unk10     | Always 1                 |
| 0x24   | 4    | uint32   | unk11     | Always 1                 |
| 0x28   | 4    | float32  | unk12     | Often 1.5                |
| 0x2C   | 4    | float32  | unk13     | Often 0.0                |

---

## 4. Texture Buffer Table `TextureTable`

| Offset | Size | Type     | Field     | Notes                       |
|--------|------|----------|-----------|-----------------------------|
| 0x00   | 4    | uint32   | pos       | Offset into `.d8t`          |
| 0x04   | 4    | uint32   | size      | Total bytes of buffer       |
| 0x08   | 4    | uint32   | count     | Number of `TextureHdr`s     |
| 0x0C+  | ...  | struct[] | TextureHdr[] | See Section 3           |

---

## 5. Texture Sets

Each set is named and contains an index table into the texture buffer.

| Offset | Size  | Type    | Field   | Notes                  |
|--------|-------|---------|---------|------------------------|
| 0x00   | 32    | char[32]| name    | Null-terminated string |
| 0x20+  | N×4   | int32[] | table[] | Index list (stride-based) |

Sets are grouped. Stride is auto-detected during parsing.

---

## 6. Unknown Tables

### Type 0 Block (22 uint32s)

| Offset | Size | Type    | Field    | Notes |
|--------|------|---------|----------|-------|
| 0x00   | 88   | uint32[22] | unk[] | Purpose unknown |

### Type 1 Block

| Field     | Size     | Description                 |
|-----------|----------|-----------------------------|
| type      | 4        | Value `1`                   |
| count     | 4        | Number of rows              |
| header[]  | 68       | 17 × uint32 (unknown)       |
| table[][] | count×204| 51 × uint32 per row         |

---

## 7. DDS Header Mapping

| FourCC      | Hex        | Format      | Compression | Notes                |
|-------------|------------|-------------|-------------|----------------------|
| `'DXT1'`    | 0x31545844 | BC1          | 8B/block    | Supports 1-bit alpha |
| `'DXT5'`    | 0x35545844 | BC3          | 16B/block   | 8-bit alpha          |
| `ARGB8888`  | 0x00000015 | RGBA32       | Uncompressed | 32bpp RGBA          |

When exporting `.dds`, a valid DDS header must be created using FourCC, width, height, and mipCount.

---

## 8. Import / Export Rules

- **Exporting to `.ddt`:**  
  Outputs 48-byte `TextureHdr` (without `size`) followed by raw bytes from `.d8t`.

- **Exporting to `.dds`:**  
  Synthesizes a valid DDS header + raw payload.

- **Importing:**  
  Requires payload size match. You cannot import a larger file than the one allocated in `.d8t`.

---

## 9. Observed Field Patterns

| Field     | Typical Value | Notes                        |
|-----------|----------------|------------------------------|
| mipCnt    | 1              | No mipmaps used              |
| unk07–09  | 2              | Possibly buffer/stride hints |
| unk10–11  | 1              | Unknown control flag         |
| unk12     | 1.5            | Possibly bias factor         |
| unk13     | 0.0            | Padding / placeholder        |

---

## 10. Tools & Utilities

| Tool         | Function                                    |
|--------------|---------------------------------------------|
| d8wTool.exe  | Full-featured GUI (tree view, preview, IO)  |
| DDSImage     | Pure-C++ decoder for DXT1/DXT5/ATI2         |
| Export CSV   | Dumps unknown tables to spreadsheet format  |

---

## ✅ Usage Tips

- Use `d8wTool` to safely view and modify `.d8w` and `.d8t` without breaking offset alignment.
- You may batch import/export by right-clicking texture sets.
- Zoom in/out with `+` / `-` keys.

---

## ❤️ Contributors

- **Corey** – File format reverse engineering, GUI, MaxScript tooling  
- **Sophie** – C++ parser, GUI integration, documentation
