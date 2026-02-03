<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Juiced File Format Specification</h1>
<blockquote>
<p><strong>Game:</strong> Juiced (2005) — PC / Xbox<br>
<strong>Engine:</strong> Juice Games / THQ proprietary<br>
<strong>Byte Order:</strong> Little-Endian<br>
<strong>Research by:</strong> mariokart64n, Ikskoks (DAT), Ekay/hax0r (JFS Hash), SxnnyB (D8F table)</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#file-relationship-diagram">File Relationship Diagram</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#data-type-reference">Data Type Reference</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat--archive-container">DAT — Archive Container</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-header">DAT Header</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-chunk-table">DAT Chunk Table</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-directory-entry">DAT Directory Entry</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-file-identification-heuristics">DAT File Identification Heuristics</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-jfs-hash-algorithm">DAT JFS Hash Algorithm</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ddt--ptd--texture">DDT / PTD — Texture</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ddt-header">DDT Header</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ddt-pixel-data-layout">DDT Pixel Data Layout</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pts--texture-conversion-script">PTS — Texture Conversion Script</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m--directx-8-model-retail">D8M — DirectX 8 Model (Retail)</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-file-structure">D8M File Structure</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-face-buffer">D8M Face Buffer</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-mesh-entry">D8M Mesh Entry</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-bounding-volume-object">D8M Bounding Volume (Object)</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-vertex-fvf-definition">D8M Vertex FVF Definition</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-fvf-data-type-reference">D8M FVF Data Type Reference</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-fvf-semantic-type-reference">D8M FVF Semantic Type Reference</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-known-fvf-profiles">D8M Known FVF Profiles</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-vertex-buffer">D8M Vertex Buffer</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-coordinate-system-notes">D8M Coordinate System Notes</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-validation">D8M Validation</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta--directx-8-model-prototype">D8M Beta — DirectX 8 Model (Prototype)</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta-file-structure">D8M Beta File Structure</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta-vertex-fixed-layout">D8M Beta Vertex (Fixed Layout)</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta-mesh-definition">D8M Beta Mesh Definition</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-retail-vs-beta-detection">D8M Retail vs Beta Detection</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g--geometry-container">D8G — Geometry Container</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-file-header">D8G File Header</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-mesh-entry">D8G Mesh Entry</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-transform-node">D8G Transform Node</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-vertex-type-special-cases">D8G Vertex Type Special Cases</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd--object-collision-data">OCD — Object Collision Data</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-file-structure">OCD File Structure</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-vertex">OCD Vertex</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-face">OCD Face</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-face-map-index">OCD Face Map Index</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-bvh-node">OCD BVH Node</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd--material-definition">PMD — Material Definition</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-file-structure">PMD File Structure</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-shader-types">PMD Shader Types</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-shader-parameter-profiles">PMD Shader Parameter Profiles</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-property-reference">PMD Property Reference</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f--font-atlas">D8F — Font Atlas</a>
<ul>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f-file-structure">D8F File Structure</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f-glyph-table-entry">D8F Glyph Table Entry</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f-image-sheet">D8F Image Sheet</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#lod-distance-reference">LOD Distance Reference</a></li>
<li><a href="https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#appendix-known-file-types-in-dat-archives">Appendix: Known File Types in DAT Archives</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p>Juiced stores the majority of its assets inside <strong>DAT archives</strong> — zlib-compressed containers identified by hash rather than filename. Inside these archives, the engine uses a family of proprietary binary formats for models, textures, collision, fonts, and materials.</p>
<p>The core asset pipeline looks like this:</p>
<pre><code>DAT Archive
 ├── DDT / PTD ─── Texture pixel data (DXT1–DXT5, Palettized, Raw RGBA)
 ├── D8M ───────── 3D Model (meshes, vertices, faces, LOD)
 │    └── references ──► PMD ─── Material definition (shader, textures, colours)
 │                        └── references ──► DDT / PTD ─── Texture files
 ├── D8G ───────── Scene geometry (multi-mesh container with transforms)
 │    └── uses same vertex format as D8M
 ├── OCD ───────── Collision mesh (simplified geometry + BVH)
 ├── D8F ───────── Font atlas (palettized glyph sheets + glyph table)
 ├── CAM ───────── Camera paths
 ├── INI / BAT ─── Configuration scripts
 └── MAT ───────── Material script (text)
</code></pre>
<p><strong>Key relationships:</strong></p>
<ul>
<li>A <strong>D8M model</strong> contains one or more sub-meshes. Each sub-mesh has a <code>mesh_name</code> field that corresponds to a <strong>PMD file</strong> of the same name.</li>
<li>A <strong>PMD material</strong> specifies a shader type and references one or more <strong>DDT/PTD textures</strong> by filename.</li>
<li>A <strong>D8G geometry</strong> file is a scene-level container that holds multiple meshes (using the same vertex format as D8M) plus 4×4 transform matrices for instanced placement.</li>
<li>An <strong>OCD collision</strong> file is a simplified triangle mesh with a spatial partitioning structure (BVH) for physics/collision queries.</li>
<li>A <strong>D8F font</strong> file contains a palette, a glyph lookup table, and one or more palettized image sheets.</li>
</ul>
<hr>
<h2>File Relationship Diagram</h2>
<pre><code>┌──────────────────────────────────────────────────────────────┐
│                        DAT Archive                           │
│  ┌────────────┐    ┌──────────┐    ┌──────────┐             │
│  │  DDT / PTD │◄───│   PMD    │◄───│   D8M    │             │
│  │  (texture) │    │(material)│    │ (model)  │             │
│  └────────────┘    └──────────┘    └──────────┘             │
│        ▲                                                     │
│        │           ┌──────────┐                              │
│        └───────────│   D8G    │  (scene geometry, uses same  │
│                    │(geometry)│   vertex format as D8M)       │
│                    └──────────┘                              │
│                                                              │
│  ┌────────────┐    ┌──────────┐                              │
│  │    OCD     │    │   D8F    │                              │
│  │(collision) │    │  (font)  │                              │
│  └────────────┘    └──────────┘                              │
└──────────────────────────────────────────────────────────────┘
</code></pre>
<hr>
<h2>Data Type Reference</h2>
<p>All multi-byte values are <strong>little-endian</strong>.</p>

Notation | C Type | Size | Description
-- | -- | -- | --
uint8 | uint8_t | 1 | Unsigned byte
int8 | int8_t | 1 | Signed byte
uint16 | uint16_t | 2 | Unsigned 16-bit integer
int16 | int16_t | 2 | Signed 16-bit integer
uint32 | uint32_t | 4 | Unsigned 32-bit integer
int32 | int32_t | 4 | Signed 32-bit integer
float32 | float | 4 | IEEE 754 single-precision float
char[N] | char[N] | N | Null-terminated ASCII string padded to N bytes
byte[N] | uint8_t[N] | N | Raw byte array

</body></html><!--EndFragment-->
</body>
</html># Juiced File Format Specification

> **Game:** Juiced (2005) — PC / Xbox  
> **Engine:** Juice Games / THQ proprietary  
> **Byte Order:** Little-Endian  
> **Research by:** mariokart64n, Ikskoks (DAT), Ekay/hax0r (JFS Hash), SxnnyB (D8F table)

---

## Table of Contents

- [[Overview](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#overview)](#overview)
- [[File Relationship Diagram](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#file-relationship-diagram)](#file-relationship-diagram)
- [[Data Type Reference](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#data-type-reference)](#data-type-reference)
- [[DAT — Archive Container](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat--archive-container)](#dat--archive-container)
  - [[DAT Header](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-header)](#dat-header)
  - [[DAT Chunk Table](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-chunk-table)](#dat-chunk-table)
  - [[DAT Directory Entry](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-directory-entry)](#dat-directory-entry)
  - [[DAT File Identification Heuristics](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-file-identification-heuristics)](#dat-file-identification-heuristics)
  - [[DAT JFS Hash Algorithm](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#dat-jfs-hash-algorithm)](#dat-jfs-hash-algorithm)
- [[DDT / PTD — Texture](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ddt--ptd--texture)](#ddt--ptd--texture)
  - [[DDT Header](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ddt-header)](#ddt-header)
  - [[DDT Pixel Data Layout](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ddt-pixel-data-layout)](#ddt-pixel-data-layout)
  - [[PTS — Texture Conversion Script](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pts--texture-conversion-script)](#pts--texture-conversion-script)
- [[D8M — DirectX 8 Model (Retail)](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m--directx-8-model-retail)](#d8m--directx-8-model-retail)
  - [[D8M File Structure](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-file-structure)](#d8m-file-structure)
  - [[D8M Face Buffer](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-face-buffer)](#d8m-face-buffer)
  - [[D8M Mesh Entry](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-mesh-entry)](#d8m-mesh-entry)
  - [[D8M Bounding Volume (Object)](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-bounding-volume-object)](#d8m-bounding-volume-object)
  - [[D8M Vertex FVF Definition](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-vertex-fvf-definition)](#d8m-vertex-fvf-definition)
  - [[D8M FVF Data Type Reference](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-fvf-data-type-reference)](#d8m-fvf-data-type-reference)
  - [[D8M FVF Semantic Type Reference](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-fvf-semantic-type-reference)](#d8m-fvf-semantic-type-reference)
  - [[D8M Known FVF Profiles](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-known-fvf-profiles)](#d8m-known-fvf-profiles)
  - [[D8M Vertex Buffer](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-vertex-buffer)](#d8m-vertex-buffer)
  - [[D8M Coordinate System Notes](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-coordinate-system-notes)](#d8m-coordinate-system-notes)
  - [[D8M Validation](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-validation)](#d8m-validation)
- [[D8M Beta — DirectX 8 Model (Prototype)](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta--directx-8-model-prototype)](#d8m-beta--directx-8-model-prototype)
  - [[D8M Beta File Structure](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta-file-structure)](#d8m-beta-file-structure)
  - [[D8M Beta Vertex (Fixed Layout)](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta-vertex-fixed-layout)](#d8m-beta-vertex-fixed-layout)
  - [[D8M Beta Mesh Definition](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-beta-mesh-definition)](#d8m-beta-mesh-definition)
  - [[D8M Retail vs Beta Detection](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8m-retail-vs-beta-detection)](#d8m-retail-vs-beta-detection)
- [[D8G — Geometry Container](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g--geometry-container)](#d8g--geometry-container)
  - [[D8G File Header](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-file-header)](#d8g-file-header)
  - [[D8G Mesh Entry](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-mesh-entry)](#d8g-mesh-entry)
  - [[D8G Transform Node](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-transform-node)](#d8g-transform-node)
  - [[D8G Vertex Type Special Cases](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8g-vertex-type-special-cases)](#d8g-vertex-type-special-cases)
- [[OCD — Object Collision Data](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd--object-collision-data)](#ocd--object-collision-data)
  - [[OCD File Structure](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-file-structure)](#ocd-file-structure)
  - [[OCD Vertex](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-vertex)](#ocd-vertex)
  - [[OCD Face](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-face)](#ocd-face)
  - [[OCD Face Map Index](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-face-map-index)](#ocd-face-map-index)
  - [[OCD BVH Node](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#ocd-bvh-node)](#ocd-bvh-node)
- [[PMD — Material Definition](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd--material-definition)](#pmd--material-definition)
  - [[PMD File Structure](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-file-structure)](#pmd-file-structure)
  - [[PMD Shader Types](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-shader-types)](#pmd-shader-types)
  - [[PMD Shader Parameter Profiles](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-shader-parameter-profiles)](#pmd-shader-parameter-profiles)
  - [[PMD Property Reference](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#pmd-property-reference)](#pmd-property-reference)
- [[D8F — Font Atlas](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f--font-atlas)](#d8f--font-atlas)
  - [[D8F File Structure](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f-file-structure)](#d8f-file-structure)
  - [[D8F Glyph Table Entry](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f-glyph-table-entry)](#d8f-glyph-table-entry)
  - [[D8F Image Sheet](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#d8f-image-sheet)](#d8f-image-sheet)
- [[LOD Distance Reference](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#lod-distance-reference)](#lod-distance-reference)
- [[Appendix: Known File Types in DAT Archives](https://claude.ai/chat/880fd7ba-cd93-4f11-882b-c7545a506554#appendix-known-file-types-in-dat-archives)](#appendix-known-file-types-in-dat-archives)

---

## Overview

Juiced stores the majority of its assets inside **DAT archives** — zlib-compressed containers identified by hash rather than filename. Inside these archives, the engine uses a family of proprietary binary formats for models, textures, collision, fonts, and materials.

The core asset pipeline looks like this:

```
DAT Archive
 ├── DDT / PTD ─── Texture pixel data (DXT1–DXT5, Palettized, Raw RGBA)
 ├── D8M ───────── 3D Model (meshes, vertices, faces, LOD)
 │    └── references ──► PMD ─── Material definition (shader, textures, colours)
 │                        └── references ──► DDT / PTD ─── Texture files
 ├── D8G ───────── Scene geometry (multi-mesh container with transforms)
 │    └── uses same vertex format as D8M
 ├── OCD ───────── Collision mesh (simplified geometry + BVH)
 ├── D8F ───────── Font atlas (palettized glyph sheets + glyph table)
 ├── CAM ───────── Camera paths
 ├── INI / BAT ─── Configuration scripts
 └── MAT ───────── Material script (text)
```

**Key relationships:**

- A **D8M model** contains one or more sub-meshes. Each sub-mesh has a `mesh_name` field that corresponds to a **PMD file** of the same name.
- A **PMD material** specifies a shader type and references one or more **DDT/PTD textures** by filename.
- A **D8G geometry** file is a scene-level container that holds multiple meshes (using the same vertex format as D8M) plus 4×4 transform matrices for instanced placement.
- An **OCD collision** file is a simplified triangle mesh with a spatial partitioning structure (BVH) for physics/collision queries.
- A **D8F font** file contains a palette, a glyph lookup table, and one or more palettized image sheets.

---

## File Relationship Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                        DAT Archive                           │
│  ┌────────────┐    ┌──────────┐    ┌──────────┐             │
│  │  DDT / PTD │◄───│   PMD    │◄───│   D8M    │             │
│  │  (texture) │    │(material)│    │ (model)  │             │
│  └────────────┘    └──────────┘    └──────────┘             │
│        ▲                                                     │
│        │           ┌──────────┐                              │
│        └───────────│   D8G    │  (scene geometry, uses same  │
│                    │(geometry)│   vertex format as D8M)       │
│                    └──────────┘                              │
│                                                              │
│  ┌────────────┐    ┌──────────┐                              │
│  │    OCD     │    │   D8F    │                              │
│  │(collision) │    │  (font)  │                              │
│  └────────────┘    └──────────┘                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Data Type Reference

All multi-byte values are **little-endian**.

| Notation | C Type | Size | Description |
|---|---|---|---|
| `uint8` | `uint8_t` | 1 | Unsigned byte |
| `int8` | `int8_t` | 1 | Signed byte |
| `uint16` | `uint16_t` | 2 | Unsigned 16-bit integer |
| `int16` | `int16_t` | 2 | Signed 16-bit integer |
| `uint32` | `uint32_t` | 4 | Unsigned 32-bit integer |
| `int32` | `int32_t` | 4 | Signed 32-bit integer |
| `float32` | `float` | 4 | IEEE 754 single-precision float |
| `char[N]` | `char[N]` | N | Null-terminated ASCII string padded to N bytes |
| `byte[N]` | `uint8_t[N]` | N | Raw byte array |

---

## DAT — Archive Container

**Extension:** `.dat`  
**Contains:** All game assets (textures, models, scripts, fonts, etc.)  
**Compression:** zlib (individual chunks of up to 32,767 bytes)  
**Reference:** [[Xentax Wiki — Juiced DAT](http://wiki.xentax.com/index.php/Juiced_DAT)](http://wiki.xentax.com/index.php/Juiced_DAT)

Files within the archive are identified by a hash value rather than a plaintext filename. A separate `filelist.ini` maps hashes to filenames using the JFS Hash algorithm. Files are stored in a different order than the directory — file 1 in the directory may be file 523 in the data section.

### DAT Header

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `num_files` | Total number of files in the archive |
| 0x04 | `uint32` | 4 | `dir_offset` | Absolute offset to the directory table |

### DAT Chunk Table

Located at each file's `file_offset`. Each file is split into zlib-compressed chunks of up to 32,767 bytes. The chunk table sits at the start of the file's data region.

**Chunk Table Entry** (8 bytes each, repeated `num_chunks` times):

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `chunk_offset` | Absolute offset to the compressed chunk data |
| 0x04 | `uint32` | 4 | `chunk_size` | Size of the compressed chunk in bytes |

> **Parsing Tip:** To determine `num_chunks` from the file data alone (without the directory), read the first `chunk_offset` value at the file's start. Then: `num_chunks = (chunk_offset - file_offset) / 8`.

After the chunk table, the compressed data follows at the offsets specified.

### DAT Directory Entry

Located at `dir_offset`. Each entry is 20 bytes, repeated `num_files` times.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `file_hash` | JFS hash of the file path (see hash algorithm below) |
| 0x04 | `uint32` | 4 | `file_offset` | Absolute offset to this file's chunk table |
| 0x08 | `uint32` | 4 | `num_chunks` | Number of compressed chunks |
| 0x0C | `uint32` | 4 | `compressed_size` | Total compressed size (all chunks) |
| 0x10 | `uint32` | 4 | `decompressed_size` | Total decompressed size |

> **Folder detection:** If `num_chunks == 0 && compressed_size == 0 && decompressed_size == 0`, the entry represents a folder, not a file.

### DAT Parsing Walkthrough

```
1.  Read header: num_files, dir_offset
2.  Seek to dir_offset
3.  For each of num_files entries:
    a.  Read 20-byte directory entry (hash, offset, chunks, zlib_size, dest_size)
    b.  If all sizes are 0 → skip (folder entry)
    c.  Seek to file_offset
    d.  Read num_chunks × 8-byte chunk table entries
    e.  For each chunk:
        i.   Seek to chunk_offset
        ii.  Read chunk_size bytes of compressed data
        iii. Decompress with zlib inflate
    f.  Concatenate all decompressed chunks → final file data
    g.  Identify file type via magic bytes or hash lookup
```

### DAT File Identification Heuristics

When filenames are unknown, the extractor uses magic-byte heuristics on the decompressed data:

| Check | Condition | Extension |
|---|---|---|
| `bytes[0:4]` | `== 0x6574614D` ("Mate") | `.mat` |
| `bytes[0:4]` | `== 0x65746F6E` ("note") | `.bat` |
| `bytes[0:4]` | `== 0x20534444` ("DDS ") | `.dds` |
| `bytes[12:16]` | `== 0x3F800000` (1.0f) | `.d7m` |
| `bytes[4:8]` and `bytes[8:12]` | Both are powers of 2 (8–4096) | `.ptd` |
| `bytes[0:4]` and `bytes[4:8]` | Powers of 2, and `bytes[12:16] == 0xFF` | `.ttd` |
| `bytes[0:4]` | `== 0x4B`, `bytes[4:8] == 2`, `bytes[8:12] == 0x3C` | `.d6m` |
| `bytes[0:4] * 2 < length` | and `bytes[4:8] == 0x00010000` | `.d8m` |
| `bytes[0:4] * 16 < length` | and `bytes[16:20] == 0x3F800000` | `.cam` |
| `bytes[0:2]` | `== 0x0A0D` (CR LF) | `.ini` |
| `bytes[0:2]` | `== 0x9C78` (zlib header) | `.zlb` |
| `bytes[0:2]` | `== 0xFEFF` (BOM) | `.msg` |
| `bytes[0:1]` | `== 0x5B` (`[`) or `== 0x3B` (`;`) | `.ini` |

### DAT JFS Hash Algorithm

Discovered by Ekay. Used to map filenames to hash IDs. Input is **lowercase**.

```c
uint32_t JfsHash(const char* str) {
    uint32_t hash = 0;
    uint32_t len = strlen(str);
    if (len < 2) return 0;
    for (uint32_t i = 0; i < len - 1; i++) {
        for (uint32_t j = i; j < len; j++) {
            hash += (uint32_t)(
                ((uint8_t)str[i] + i) *
                ((uint8_t)str[i] + 7) *
                ((uint8_t)str[j] + 19) *
                ((uint8_t)str[j] + j)
            );
        }
    }
    return hash % 0xEE6B2800;
}
```

The hash-to-name mapping is provided externally via `filelist.ini` files in the format:

```ini
3988103470="cars/hatch/body_hi.d8m"
```

---

## DDT / PTD — Texture

**Extensions:** `.ddt`, `.ptd`  
**Purpose:** Texture image data used by materials (PMD).  
**Note:** DDT and PTD share the same binary format. The extension difference is cosmetic. Both are proprietary wrappers around DXT-compressed or palettized pixel data (essentially a DDS without the standard DDS header).

### DDT Header

The header is always 44 bytes (0x2C) for DXT formats. For palettized textures, 8 additional bytes follow the base header.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `type` | Pixel format identifier (see table below) |
| 0x04 | `uint32` | 4 | `height` | Image height in pixels |
| 0x08 | `uint32` | 4 | `width` | Image width in pixels |
| 0x0C | `uint32` | 4 | `mip_count` | Number of mipmap levels |
| 0x10 | `uint32` | 4 | `param1` | Unknown, typically `1` |
| 0x14 | `uint32` | 4 | `param2` | Unknown, typically `1` |
| 0x18 | `uint32` | 4 | `param3` | Unknown, typically `1` |
| 0x1C | `uint32` | 4 | `param4` | Unknown, typically `1` |
| 0x20 | `uint32` | 4 | `param5` | Unknown, typically `1` |
| 0x24 | `float32` | 4 | `param6` | Unknown, typically `-1.5` |
| 0x28 | `float32` | 4 | `param7` | Unknown, typically `0.0` |

**Type field values:**

| Value | FourCC | DDS Equivalent | Description |
|---|---|---|---|
| `0x31545844` | `DXT1` | BC1 | 4bpp compressed, 1-bit alpha |
| `0x32545844` | `DXT2` | BC1 | 4bpp compressed, pre-multiplied alpha |
| `0x33545844` | `DXT3` | BC3 | 8bpp compressed, explicit alpha |
| `0x34545844` | `DXT4` | BC3 | 8bpp compressed, pre-multiplied alpha |
| `0x35545844` | `DXT5` | BC3 | 8bpp compressed, interpolated alpha |
| `0x15` | — | A8R8G8B8 | 32bpp uncompressed RGBA (used for re-import) |
| Other | — | Palettized | See palettized layout below |

### DDT Pixel Data Layout

**DXT Compressed Textures:**
- Pixel data starts immediately at offset `0x2C` (after the 44-byte header).
- Data is standard DXT block-compressed pixels, identical to what would appear after a DDS header.
- Total data size = `file_size - 0x2C`.

**Palettized Textures (256-colour):**
- Two additional fields follow the base header:

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x2C | `uint32` | 4 | `param8` | Unknown, typically `0` |
| 0x30 | `uint32` | 4 | `palette_size` | Palette size in bytes. `1024` = 256 × 4-byte RGBA entries |

- **Palette data** (256 × RGBA): offset `0x34`, size 1024 bytes.
- **Index data** (1 byte per pixel): offset `0x0434`, size `width × height`.
- Each index byte references a 4-byte RGBA entry in the palette.

**DDT → DDS Conversion Pseudocode:**

```
if type is DXT1..DXT5:
    create DDS header (128 bytes) with appropriate format
    copy pixel data from offset 0x2C to end
else if palette_size == 1024 and param8 == 0:
    create DDS header for R8G8B8A8 (128 bytes)
    for each pixel index at 0x0434:
        look up RGBA colour at 0x0034 + (index * 4)
        write 4 bytes to output
```

### PTS — Texture Conversion Script

**Extension:** `.pts`  
**Purpose:** Sidecar text file that preserves DDT header parameters during DDS→DDT round-trip conversion.  
**Format:** INI-style key=value pairs.

```ini
; Juiced Texture Conversion Script

format  = DXT1
width   = 256
height  = 256
lods    = 8
param1  = 1
param2  = 1
param3  = 1
param4  = 1
param5  = 1
param6  = -1.500000
param7  = 0.000000
param8  = 0
```

When converting a DDS back to DDT, the tool reads the `.pts` file with the same base name to restore the original header parameters.

---

## D8M — DirectX 8 Model (Retail)

**Extension:** `.d8m`  
**Purpose:** 3D model with meshes, LOD distances, vertex data, and material references.  
**Used by:** Vehicle models, environment objects, props.

### D8M File Structure

```
D8M File
├── Face Buffer (global, shared by all meshes)
│    └── uint16 indices × face_count
├── Mesh Array
│    ├── Mesh[0]
│    │    ├── mesh_name ──► maps to PMD material filename
│    │    ├── face_start / face_count ──► index into global face buffer
│    │    ├── bounding volume
│    │    ├── LOD distances + render flag
│    │    └── Vertex Data
│    │         ├── FVF Definitions ──► describes vertex layout
│    │         ├── stride + count
│    │         └── Vertex[0..count-1] ──► interleaved components
│    ├── Mesh[1]
│    │    └── ...
│    └── Mesh[N]
└── Global Bounding Volume
```

### D8M Top-Level Layout

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `face_count` | Total number of face indices in the global buffer |
| 0x04 | `uint16[face_count]` | face_count × 2 | `faces` | Global face index buffer (shared by all meshes) |
| — | `uint32` | 4 | `mesh_count` | Number of sub-meshes |
| — | `Mesh[mesh_count]` | variable | `meshes` | Mesh entry array (see below) |
| — | `Object` | 44 | `global_bounds` | Global bounding volume for the entire model |

> **Face index limit:** Face indices are `uint16`, max value `32767` (0x7FFF). The engine uses `0xFFFF` as a strip-restart sentinel in tri-strip mode.

### D8M Mesh Entry

Each mesh entry describes a sub-object within the model. Size is variable due to the FVF definitions and vertex data.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `char[32]` | 32 | `mesh_name` | Null-terminated, zero-padded to 32 bytes. Matches the PMD filename |
| 0x20 | `uint32` | 4 | `face_start` | Starting index into the global face buffer |
| 0x24 | `uint32` | 4 | `face_count` | Number of indices this mesh uses |
| 0x28 | `uint32` | 4 | `face_type` | `0` = Triangle Strip, `1` = Triangle List |
| 0x2C | `Object` | 44 | `bounds` | Per-mesh bounding volume (see below) |
| 0x58 | `float32` | 4 | `lod_dist_spawn` | LOD fade-in distance (squared units) |
| 0x5C | `float32` | 4 | `lod_dist_despawn` | LOD fade-out distance (squared units) |
| 0x60 | `uint32` | 4 | `render_flag` | Render layer: `0`=Normal, `1`=Unknown, `3`=Cast Shadow |
| 0x64 | `VertexData` | variable | `vertices` | FVF definitions + vertex buffer (see below) |

### D8M Bounding Volume (Object)

Used both per-mesh and as the global model bounds. 44 bytes.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `float32` | 4 | `position.x` | Bounding centre X |
| 0x04 | `float32` | 4 | `position.y` | Bounding centre Y |
| 0x08 | `float32` | 4 | `position.z` | Bounding centre Z |
| 0x0C | `float32` | 4 | `scaler` | `1.0` for mesh bounds, `0.0` for global bounds |
| 0x10 | `float32` | 4 | `bound_sphere` | Bounding sphere radius |
| 0x14 | `float32` | 4 | `bound_min.x` | AABB minimum X |
| 0x18 | `float32` | 4 | `bound_min.y` | AABB minimum Y |
| 0x1C | `float32` | 4 | `bound_min.z` | AABB minimum Z |
| 0x20 | `float32` | 4 | `bound_max.x` | AABB maximum X |
| 0x24 | `float32` | 4 | `bound_max.y` | AABB maximum Y |
| 0x28 | `float32` | 4 | `bound_max.z` | AABB maximum Z |

**Rebuilding bounds from vertices:**

```
bound_min = min(all_vertices) - 1.0    // 1.0 padding on each axis
bound_max = max(all_vertices) + 1.0
position  = (bound_min + bound_max) / 2.0
bound_sphere = (distance(bound_max, bound_min) + distance(position, origin)) / 2.0
```

### D8M Vertex FVF Definition

Each mesh prefixes its vertex data with a Flexible Vertex Format (FVF) definition table that describes the interleaved layout of vertex components. Each entry is 8 bytes.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint16` | 2 | `flag` | `0` = active entry, `0xFF` (255) = terminator |
| 0x02 | `uint16` | 2 | `pos` | Byte offset of this component within a single vertex |
| 0x04 | `uint16` | 2 | `data` | Data type code (see table below). `17` on terminator |
| 0x06 | `uint8` | 1 | `type` | Semantic type code (see table below) |
| 0x07 | `uint8` | 1 | `map` | Map channel index (for TexCoord: 0 = UV0, 1 = UV1) |

The definition count is read as a `uint32` before the definitions array. If the count is `0`, definitions are read sequentially until a terminator entry (`flag == 0xFF`) is encountered (Xbox variant).

**The definition array MUST end with a terminator entry:**

| flag | pos | data | type | map |
|---|---|---|---|---|
| `255` | `0` | `17` | `0` | `0` |

### D8M FVF Data Type Reference

| Code | Size (bytes) | Components | Description |
|---|---|---|---|
| `1` | 8 | `float32[2]` | Two 32-bit floats (UV coordinates) |
| `2` | 12 | `float32[3]` | Three 32-bit floats (position, normal) |
| `4` | 4 | `uint8[4]` | Four bytes, normalized to 0.0–1.0 (vertex colour RGBA) |
| `17` | 0 | — | Terminator (no data, marks end of definitions) |

### D8M FVF Semantic Type Reference

| Code | Semantic | Typical Data Type | Description |
|---|---|---|---|
| `0x00` | Position | `float32[3]` (data=2) | Vertex position in model space |
| `0x03` | Normal | `float32[3]` (data=2) | Vertex normal vector |
| `0x05` | TexCoord | `float32[2]` (data=1) | Texture coordinate. `map` selects UV channel |
| `0x0A` | VertexColour | `uint8[4]` (data=4) | Per-vertex colour (RGBA, each byte / 255.0) |

### D8M Known FVF Profiles

The engine uses a fixed set of vertex layouts. These are the profiles observed in game files:

**Profile 1 — Position + UV** (stride: 20)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 1 | 5 | 0 | UV0 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 2 — Position + Colour** (stride: 16)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 4 | 10 | 0 | Vertex Colour (uint8×4) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 3 — Position + Normal + UV** (stride: 32)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 2 | 3 | 0 | Normal (float32×3) |
| 3 | 24 | 1 | 5 | 0 | UV0 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 4 — Position + Colour + UV** (stride: 24)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 4 | 10 | 0 | Vertex Colour (uint8×4) |
| 3 | 16 | 1 | 5 | 0 | UV0 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 5 — Position + Normal + UV0 + UV1** (stride: 40)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 2 | 3 | 0 | Normal (float32×3) |
| 3 | 24 | 1 | 5 | 0 | UV0 (float32×2) |
| 4 | 32 | 1 | 5 | 1 | UV1 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 6 — Position + Normal + Colour + UV** (stride: 36)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 2 | 3 | 0 | Normal (float32×3) |
| 3 | 24 | 4 | 10 | 0 | Vertex Colour (uint8×4) |
| 4 | 28 | 1 | 5 | 0 | UV0 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 7 — Position + Colour + UV0 + UV1** (stride: 32)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 4 | 10 | 0 | Vertex Colour (uint8×4) |
| 3 | 16 | 1 | 5 | 0 | UV0 (float32×2) |
| 4 | 24 | 1 | 5 | 1 | UV1 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

**Profile 8 — Full (Position + Normal + Colour + UV0 + UV1)** (stride: 44)

| # | pos | data | type | map | Description |
|---|---|---|---|---|---|
| 1 | 0 | 2 | 0 | 0 | Position (float32×3) |
| 2 | 12 | 2 | 3 | 0 | Normal (float32×3) |
| 3 | 24 | 4 | 10 | 0 | Vertex Colour (uint8×4) |
| 4 | 28 | 1 | 5 | 0 | UV0 (float32×2) |
| 5 | 36 | 1 | 5 | 1 | UV1 (float32×2) |
| T | 0 | 17 | 0 | 0 | Terminator |

### D8M Vertex Buffer

Immediately after the FVF definitions:

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `stride` | Bytes per vertex (must match sum of FVF component sizes) |
| 0x04 | `uint32` | 4 | `count` | Number of vertices |
| 0x08 | `byte[stride × count]` | variable | `data` | Interleaved vertex data |

**Parsing each vertex:**

```
for v = 0 to count - 1:
    vertex_start = buffer_offset + (v * stride)
    for each FVF definition where flag == 0:
        seek to vertex_start + definition.pos
        read data according to definition.data type
        assign to component according to definition.type + definition.map
```

### D8M Coordinate System Notes

Juiced uses a coordinate system where **Y is up in-engine**, but the model data stores coordinates as `[X, Y, Z]` where `Y` and `Z` are swapped compared to 3ds Max:

- **Import to 3ds Max:** Position/Normal = `[X, Z, Y]` (swap Y and Z)
- **Export from 3ds Max:** Position/Normal = `[X, Z, Y]` (swap back)
- **UV coordinates:** V is flipped: `V_file = 1.0 - V_max`
- **Vertex colour:** Each byte is normalized: `component = byte_value / 255.0`

### D8M Validation

To verify a file is a valid retail D8M:

```
1. File size > 32 bytes
2. Read face_count at offset 0
3. face_count * 2 < file_size  (face buffer doesn't exceed file)
4. Read uint32 at offset 4 → must equal 0x00010000
   (this is actually the first face index 0x0000 followed by the
    first part of the mesh_count/signature check)
```

The MaxScript uses: `face_count < file_size` AND `bytes[4:8] == 0x00010000`

---

## D8M Beta — DirectX 8 Model (Prototype)

**Extension:** `.d8m` (same extension, different internal layout)  
**Purpose:** Model format used in pre-release/beta builds of Juiced.  
**Key differences:** Global shared vertex/index buffers, variable mesh definition stride, reversed section order.

### D8M Beta File Structure

```
D8M Beta File
├── Global Bounding Volume (44 bytes)      ← at the START (retail puts this at END)
├── Global Vertex Buffer (shared)
│    ├── vertex_count (uint32)
│    └── Vertex[count] × fixed 36-byte stride
├── Global Index Buffer (shared)
│    ├── index_count (uint32)
│    └── uint16[count]
├── Mesh Definitions
│    ├── mesh_count (uint32)
│    └── MeshDef[count] × variable stride
```

### D8M Beta Detection

| Check | Retail | Beta |
|---|---|---|
| `bytes[12:16]` | Not `0x3F800000` | `== 0x3F800000` (1.0f — the `scaler` field of bounds at file start) |

### D8M Beta Vertex (Fixed Layout)

All beta vertices use a fixed 36-byte (0x24) stride with a hardcoded layout:

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `float32[3]` | 12 | `position` | Vertex position [X, Y, Z] |
| 0x0C | `float32[3]` | 12 | `normal` | Vertex normal [X, Y, Z] |
| 0x18 | `uint8[4]` | 4 | `colour` | Vertex colour [R, G, B, A] (each / 255.0) |
| 0x1C | `float32[2]` | 8 | `texcoord0` | UV coordinates [U, V] |

### D8M Beta Mesh Definition

The mesh definition stride is **variable** and must be calculated:

```
mesh_def_stride = (file_size - material_section_offset) / mesh_count
```

This means the stride can differ between files. Each mesh definition:

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `char[32]` | 32 | `mesh_name` | Null-terminated, zero-padded to 32 bytes |
| 0x20 | `uint32` | 4 | `face_buf_pos` | Starting index into the global index buffer |
| 0x24 | `uint32` | 4 | `face_buf_count` | Number of indices for this mesh |
| 0x28 | `uint32` | 4 | `vertex_buf_pos` | Starting vertex in the global vertex buffer |
| 0x2C | `uint32` | 4 | `vertex_buf_count` | Number of vertices for this mesh |
| 0x30 | `uint32` | 4 | `face_type` | Only present if `mesh_def_stride > 92`. `0`=Strip, `1`=List |
| 0x34 | `Object` | 44 | `bounds` | Per-mesh bounding volume |

> **Note:** Face indices in the beta format are absolute into the global buffer and must be adjusted: `local_index = global_index - vertex_buf_pos`.

---

## D8G — Geometry Container

**Extension:** `.d8g`  
**Purpose:** Scene-level geometry container with multiple meshes, each with per-instance transform matrices. Used for environment/world geometry.

### D8G File Header

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `vert_type` | Vertex type flag. `1`=standard, `2`=billboard quads (see below) |
| 0x04 | `uint32` | 4 | `face_type` | Geometry type. `1`=Triangle List, `2`=Triangle Strip |
| 0x08 | `uint32` | 4 | `mesh_count` | Number of meshes in this container |
| 0x0C | `Mesh[mesh_count]` | variable | `meshes` | Mesh entry array |

### D8G Mesh Entry

Each mesh contains geometry, per-mesh face data (not shared globally like D8M), and one or more transform nodes for instancing.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `texture_index` | Texture/material index (purpose uncertain) |
| 0x04 | `float32[4]` | 16 | `position` | Bounding centre [X, Y, Z, W] |
| 0x14 | `float32` | 4 | `bound_sphere` | Bounding sphere radius |
| 0x18 | `float32` | 4 | `lod_min` | Minimum LOD distance |
| 0x1C | `float32` | 4 | `lod_max` | Maximum LOD distance |
| 0x20 | conditional | 0 or 16 | `padding` | See parsing note below |
| — | `VertexData` | variable | `vertices` | FVF definitions + vertex buffer (same format as D8M) |
| — | `uint32` | 4 | `face_count` | Number of face indices for this mesh |
| — | `uint16[face_count]` | face_count × 2 | `faces` | Per-mesh face index buffer |
| — | `uint32` | 4 | `node_count` | Number of transform instances |
| — | `Transform[node_count]` | node_count × 64 | `nodes` | 4×4 transform matrices |

**Conditional padding parsing:**

After `lod_max`, read a `uint32`. If the value is `> 0`, it is the start of the vertex FVF `definition_count` — seek back 4 bytes and continue reading vertices. If the value is `0`, read 3 more `uint32` values (16 bytes total of padding zeros), then continue to vertex data.

### D8G Transform Node

64 bytes — a standard 4×4 transformation matrix stored in row-major order.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `float32[4]` | 16 | `row0` | Matrix row 0 |
| 0x10 | `float32[4]` | 16 | `row1` | Matrix row 1 |
| 0x20 | `float32[4]` | 16 | `row2` | Matrix row 2 |
| 0x30 | `float32[4]` | 16 | `row3` | Matrix row 3 (translation in [X, Y, Z, W]) |

**Instancing:** The first node's transform is applied to the mesh. Additional nodes create instanced clones of the same geometry at different transforms. In 3ds Max, this is implemented as instance copies.

**Transform application (for 3ds Max import):**

```
mesh.transform = rotateXMatrix(-90) × node_transform
mesh.position  = [row3.x, -row3.y, -row3.z]
mesh.transform *= rotateXMatrix(90)
```

### D8G Vertex Type Special Cases

When `vert_type == 2` (billboard quads), the vertex data represents billboard corners. Every 4 vertices form a quad that should be expanded:

```
corner_offsets = [(-1, 0, 0), (1, 0, 0), (1, 0, -1), (-1, 0, -1)]
for each group of 4 vertices:
    for j = 0 to 3:
        vertex[j].position += corner_offsets[j] × 20.0
```

---

## OCD — Object Collision Data

**Extension:** `.ocd`  
**Purpose:** Simplified collision mesh with spatial partitioning for physics.  
**Structure:** Four sequential arrays with count prefixes.

### OCD File Structure

```
OCD File
├── vertex_count (uint32) + Vertex[count] × 16 bytes
├── face_count (uint32) + Face[count] × 32 bytes
├── facemap_count (uint32) + FaceIndex[count] × 4 bytes
└── bvh_count (uint32) + BVHNode[count] × 48 bytes
```

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `vertex_count` | Number of vertices |
| 0x04 | `Vertex[vertex_count]` | count × 16 | `vertices` | Vertex position data |
| — | `uint32` | 4 | `face_count` | Number of faces |
| — | `Face[face_count]` | count × 32 | `faces` | Face data (indices + normals) |
| — | `uint32` | 4 | `facemap_count` | Number of face map entries |
| — | `FaceIndex[facemap_count]` | count × 4 | `facemap` | Spatial partitioning face indices |
| — | `uint32` | 4 | `bvh_count` | Number of BVH nodes |
| — | `BVHNode[bvh_count]` | count × 48 | `bvh_nodes` | Bounding Volume Hierarchy |

### OCD Vertex

16 bytes per vertex.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `float32` | 4 | `x` | Position X |
| 0x04 | `float32` | 4 | `y` | Position Y |
| 0x08 | `float32` | 4 | `z` | Position Z |
| 0x0C | `float32` | 4 | `w` | Homogeneous W (typically `1.0`) |

**Coordinate swap for 3ds Max:** `[X, Z, Y]` (same as D8M)

### OCD Face

32 bytes per face.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `index_a` | Vertex index A (0-based) |
| 0x04 | `uint32` | 4 | `index_b` | Vertex index B (0-based) |
| 0x08 | `uint32` | 4 | `index_c` | Vertex index C (0-based) |
| 0x0C | `uint32` | 4 | `index_pad` | Unused / padding (always `0`) |
| 0x10 | `float32` | 4 | `normal.x` | Face normal X |
| 0x14 | `float32` | 4 | `normal.y` | Face normal Y |
| 0x18 | `float32` | 4 | `normal.z` | Face normal Z |
| 0x1C | `float32` | 4 | `normal.w` | Face normal W (typically `1.0`) |

**Face normals** are computed via cross product of edge vectors. The fourth index (`index_pad`) is always `0` and its purpose is unknown.

### OCD Face Map Index

4 bytes per entry. An index into the face array used by the BVH for spatial queries.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `face_index` | Index into the face array |

### OCD BVH Node

48 bytes per node. Bounding Volume Hierarchy for collision acceleration.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `float32[4]` | 16 | `bounds` | Bounding position/extents [X, Y, Z, W] |
| 0x10 | `float32` | 4 | `radius` | Bounding radius / extent |
| 0x14 | `uint32[3]` | 12 | `flags` | Flag or index for each child/face reference |
| 0x20 | `int32` | 4 | `parent_index` | Index to parent node (`-1` if root) |
| 0x24 | `int32` | 4 | `facemap_index` | Index into facemap array (`-1` if none) |
| 0x28 | `uint32` | 4 | `facemap_count` | Number of facemap entries from `facemap_index` |
| 0x2C | `uint32` | 4 | `facemap_start` | Starting facemap index |

> **Note:** The BVH structure is not fully understood. The export tool currently zeroes out `facemap` and `bvh_nodes` arrays when rebuilding collision from a mesh. The game may regenerate these at load time.

---

## PMD — Material Definition

**Extension:** `.pmd`  
**Purpose:** Text-based material script defining shader type, colours, texture references, and render properties.  
**Encoding:** ASCII, one key=value pair per line.  
**Referenced by:** D8M meshes via `mesh_name` — the engine looks for `<mesh_name>.pmd` alongside the model.

### PMD File Structure

PMD files are plain text with the following format:

```
Material Program = Standard Opaque
Double-sided = FALSE
Opaque Texture = car_body_diffuse.ptd
Z-Bias = 0.500000
```

**Parsing rules:**
- Each line contains `key = value` or `key= value` (whitespace around `=` varies)
- Split on first `=` character
- Key matching is case-insensitive with pattern matching
- Values are typed: string (texture filenames), float, boolean (`TRUE`/`FALSE`), or colour (`R G B` as 0–255 integers)
- The first line is always `Material Program = <shader_name>`

### PMD Shader Types

| Index | Shader Name | Description |
|---|---|---|
| 1 | `Car Body` | Vehicle body paint with metallic/pearlescent effects |
| 2 | `Car Glass` | Transparent glass with fresnel and fade |
| 3 | `Chrome` | Reflective chrome surface |
| 4 | `Coloured Spec ABlend` | Coloured specular with alpha blending |
| 5 | `Coloured Spec Opaque` | Coloured specular, fully opaque |
| 6 | `Shiny Opaque` | Opaque surface with fresnel shininess |
| 7 | `Specular Opaque` | Standard specular, opaque |
| 8 | `Standard Alpha Blend` | Standard material with alpha blending |
| 9 | `Standard Alpha Test` | Standard material with alpha test (cutout) |
| 10 | `Standard Opaque` | Basic opaque material (default/fallback) |
| 11 | `Unlit ABlend` | Unlit material with alpha blending (UI, particles) |

### PMD Shader Parameter Profiles

Each shader type only writes its relevant parameters. This table shows which properties appear for each shader:

| Property | Car Body | Car Glass | Chrome | CS ABlend | CS Opaque | Shiny Opaque | Spec Opaque | Std ABlend | Std ATest | Std Opaque | Unlit ABlend |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Car Colour | ✓ | | | | | | | | | | |
| Side Fresnel | ✓ | ✓ | | | | ✓ | | | | | |
| Front Fresnel | ✓ | ✓ | | | | ✓ | | | | | |
| Metallic Colour | ✓ | | | | | | | | | | |
| Pearlescent Colour | ✓ | | | | | | | | | | |
| Metallic Shininess | ✓ | | | | | | | | | | |
| Pearlescent Shininess | ✓ | | | | | | | | | | |
| Metallic | ✓ | | | | | | | | | | |
| Double-sided | ✓ | | | | | | ✓ | | | ✓ | |
| Paint Work | ✓ | | | | | | | | | | |
| Scratch & Reflect | ✓ | | | | | | | | | | |
| Base Opacity | | ✓ | | | | | | | | | |
| Start Fade | | ✓ | | | | | | | | | |
| End Fade | | ✓ | | | | | | | | | |
| Colour | | ✓ | ✓ | ✓ | ✓ | | | | | | |
| Texture | | ✓ | ✓ | ✓ | ✓ | ✓ | | | | | ✓ |
| Scratch | | ✓ | | | | | | | | | |
| Specular Colour | | | | ✓ | ✓ | | ✓ | | | | |
| Specular Highlight | | | | ✓ | ✓ | | ✓ | | | | |
| Shininess | | | | ✓ | ✓ | | ✓ | | | | |
| Additive | | | | ✓ | | | | | | | |
| Z-Write | | | | | | | | ✓ | | | |
| Disable Fog | | | | | | | | ✓ | | | ✓ |
| Alpha Texture | | | | | | | | ✓ | | | |
| Single-sided | | | | | | | | | ✓ | | |
| Alpha Test Texture | | | | | | | | | ✓ | | |
| Opaque Texture | | | | | | | ✓ | | | ✓ | |
| Z-Bias | ✓ | | opt | opt | opt | opt | opt | opt | opt | opt | |

> **opt** = Only written if value > 0.0

### PMD Property Reference

| Property | Type | Range / Default | Description |
|---|---|---|---|
| `Material Program` | string | shader name | Shader type (see table above) |
| `Additive` | bool | `FALSE` | Additive blending mode |
| `Alpha Test Texture` | string | `*.ptd` | Texture for alpha test cutout |
| `Alpha Texture` | string | `*.ptd` | Texture for alpha blending |
| `Base Opacity` | int | `0` | Base opacity level |
| `Car Colour` | colour | `128 128 128` | Car body base colour (R G B, 0–255) |
| `Colour` | colour | `0 0 0` | Diffuse colour (R G B, 0–255) |
| `Disable Fog` | bool | `FALSE` | Disables distance fog |
| `Double-sided` | bool | `FALSE` | Renders both sides of faces |
| `End Fade` | int | `3000`–`10000` | Distance at which alpha fade ends |
| `Front Fresnel` | int | `0` | Fresnel effect strength from front |
| `Metallic` | bool | `FALSE` | Enables metallic paint effect |
| `Metallic Colour` | colour | `0 0 0` | Metallic reflection colour |
| `Metallic Shininess` | int | `0`, `30`, `35` | Metallic specular exponent |
| `Opaque Texture` | string | `*.ptd` | Texture for opaque materials |
| `Paint Work` | string | `*.ptd` | Car paint detail texture |
| `Pearlescent Colour` | colour | `128 128 128` | Pearlescent shift colour |
| `Pearlescent Shininess` | float | `0.0` | Pearlescent specular exponent |
| `Scratch` | string | `*.ptd` | Scratch/wear texture |
| `Scratch & Reflect` | string | `*.ptd` | Combined scratch and reflection map |
| `Shininess` | float | `22.5`–`128.0` | Specular exponent |
| `Side Fresnel` | float | `0.0`–`1.0` | Fresnel effect strength from side |
| `Single-sided` | bool | `TRUE` | Only renders front faces |
| `Specular Colour` | colour | `255 255 255` | Specular highlight colour |
| `Specular Highlight` | float | `204`–`255` | Specular intensity |
| `Start Fade` | float | `0.0`–`1000.0` | Distance at which alpha fade begins |
| `Texture` | string | `*.ptd` | Primary diffuse texture |
| `Z-Bias` | float | `0.0`–`1.0` | Depth bias for co-planar faces |
| `Z-Write` | bool | `FALSE` | Enables depth buffer writing |

**PMD Texture Slots (7 total):**

| Slot | PMD Key | Usage |
|---|---|---|
| 1 | `Texture` | Primary diffuse / colour map |
| 2 | `Alpha Texture` | Alpha blending source |
| 3 | `Alpha Test Texture` | Alpha test cutout source |
| 4 | `Opaque Texture` | Opaque diffuse map |
| 5 | `Paint Work` | Car paint detail overlay |
| 6 | `Scratch` | Scratch/wear overlay |
| 7 | `Scratch & Reflect` | Combined scratch + reflection map |

> **Texture search:** The tool searches for textures recursively in the model's directory, checking extensions in order: `.dds`, `.tga`, `.png`, `.ptd`, `.ddt`.

---

## D8F — Font Atlas

**Extension:** `.d8f`  
**Purpose:** Bitmap font atlas with palette, glyph metrics, and image sheets.  
**Glyph table spec:** provided by SxnnyB.

### D8F File Structure

```
D8F File
├── Colour Palette (1024 bytes = 256 × RGBA)
├── Glyph Table Header (12 bytes)
├── Glyph Table Entry[table_count] × 48 bytes
├── image_count (uint32)
└── Image Sheet[image_count]
     ├── width (uint32)
     ├── height (uint32)
     └── pixel_data (width × height bytes, palettized)
```

**Top-level layout:**

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x000 | `uint8[1024]` | 1024 | `palette` | 256 × 4-byte RGBA colour table |
| 0x400 | `uint32` | 4 | `table_count` | Number of glyph entries |
| 0x404 | `uint32` | 4 | `table_count2` | Same as `image_count - 1` |
| 0x408 | `uint32` | 4 | `spacing` | Global character spacing value |
| 0x40C | `GlyphEntry[table_count]` | count × 48 | `glyphs` | Glyph metric table |
| — | `uint32` | 4 | `image_count` | Number of image sheets |
| — | `ImageSheet[image_count]` | variable | `images` | Palettized image sheets |

### D8F Glyph Table Entry

48 bytes per glyph.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint16` | 2 | `char_code` | Unicode/ASCII character code |
| 0x02 | `int16` | 2 | `unk1` | Unknown (observed: `0xFF` / `255`) |
| 0x04 | `int32` | 4 | `width` | Glyph width minus 1, in pixels |
| 0x08 | `int32` | 4 | `height` | Glyph height minus 1, in pixels |
| 0x0C | `int32` | 4 | `unk2` | Unknown |
| 0x10 | `int8` | 1 | `unk3` | Unknown |
| 0x11 | `int8` | 1 | `unk4` | Unknown |
| 0x12 | `int8` | 1 | `unk5` | Unknown |
| 0x13 | `int8` | 1 | `unk6` | Unknown |
| 0x14 | `int32` | 4 | `kerning` | Horizontal spacing to next glyph. Approximately `1.2381 × width` |
| 0x18 | `int32` | 4 | `unk7` | Unknown (observed: `0`) |
| 0x1C | `float32` | 4 | `rect_left` | UV rect left (0.0–1.0, multiply by sheet width for pixels) |
| 0x20 | `float32` | 4 | `rect_top` | UV rect top (0.0–1.0, multiply by sheet height for pixels) |
| 0x24 | `float32` | 4 | `rect_right` | UV rect right (0.0–1.0, multiply by sheet width for pixels) |
| 0x28 | `float32` | 4 | `rect_bottom` | UV rect bottom (0.0–1.0, multiply by sheet height for pixels) |
| 0x2C | `int32` | 4 | `image_index` | Index into the image sheet array |

### D8F Image Sheet

Each image sheet is a palettized bitmap. Variable size.

| Offset | Type | Bytes | Name | Description |
|---|---|---|---|---|
| 0x00 | `uint32` | 4 | `width` | Sheet width in pixels |
| 0x04 | `uint32` | 4 | `height` | Sheet height in pixels |
| 0x08 | `uint8[width × height]` | width × height | `pixels` | Palette indices (1 byte per pixel) |

Each pixel byte is an index into the 256-entry RGBA palette at the start of the file.

**Exporting to TGA:** The tool exports all sheets side-by-side into a single palettized TGA image (all sheets must have the same dimensions). The TGA uses the same 1024-byte palette, and the image is flipped vertically (TGA is bottom-up).

---

## LOD Distance Reference

D8M meshes use squared distance values for LOD fade-in/fade-out. The MaxScript tool provides these predefined LOD tiers:

**Mesh LOD Tiers:**

| Tier | Spawn Distance | Despawn Distance | Description |
|---|---|---|---|
| 0 | `0` | `1,000,000` | Highest detail (1 km²) |
| 1 | `1,000,000` | `4,000,000` | High detail (1–2 km) |
| 2 | `4,000,000` | `9,000,000` | Medium detail (2–3 km) |
| 3 | `9,000,000` | `25,000,000` | Low detail (3–5 km) |
| 4 | `25,000,000` | `100,000,000` | Very low detail (5–10 km) |

**Shadow LOD Tiers:**

| Tier | Spawn Distance | Despawn Distance |
|---|---|---|
| 5 | `100,000,000` | `1,000,000,000,000` |
| 6 | `1,000,000,000,000` | `4,000,000,000,000` |
| 7 | `4,000,000,000,000` | `9,000,000,000,000` |
| 8 | `9,000,000,000,000` | `2,500,000,000,000` |
| 9 | `2,500,000,000,000` | `10,000,000,000,000` |

**Always Visible:**

| Spawn | Despawn | Usage |
|---|---|---|
| `0` | `3.40282e+38` (FLT_MAX) | Never culled |

**Render Flag:**

| Value | Layer |
|---|---|
| `0` | Normal geometry |
| `1` | Unknown (possibly secondary pass) |
| `3` | Shadow caster |

---

## Appendix: Known File Types in DAT Archives

| Extension | Description | Format |
|---|---|---|
| `.d8m` | DirectX 8 Model (retail PC) | Binary |
| `.d7m` | DirectX 7 Model (older/alternate) | Binary |
| `.d6m` | DirectX 6 Model (legacy) | Binary |
| `.d8g` | Geometry container (scene) | Binary |
| `.d8f` | Font atlas | Binary |
| `.ocd` | Object Collision Data | Binary |
| `.ddt` | Direct Draw Texture | Binary (DXT/palettized) |
| `.ptd` | Packed Texture Data (same as DDT) | Binary |
| `.ttd` | Tiled Texture Data | Binary |
| `.pmd` | Material definition | Text (key=value) |
| `.pts` | Texture conversion script | Text (key=value) |
| `.mat` | Material script | Text |
| `.dds` | DirectDraw Surface | Standard DDS |
| `.cam` | Camera path | Binary |
| `.tda` | Track data (animation?) | Binary |
| `.ini` | Configuration | Text (INI format) |
| `.bat` | Batch script | Text |
| `.msg` | Message/localisation (BOM) | Unicode text |
| `.zlb` | Zlib-compressed data (nested) | zlib stream |
| `.lst` | List file (DXT references) | Text |
| `.bin` | Unknown / unidentified | Binary |