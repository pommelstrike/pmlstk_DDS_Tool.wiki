---

# Pommelstrike's DDS Tool Documentation Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Installation and Setup](#installation-and-setup)
3. [UI Overview](#ui-overview)
4. [Core Features](#core-features)
   1. [Decompose DDS Channels to TGA](#decompose-dds-channels-to-tga)
   2. [Compose DDS](#compose-dds)
   3. [ORM/ARM to PM Conversion (Unreal Engine Swizzler)](#ormarm-to-pm-conversion-unreal-engine-swizzler)
   4. [DDC - Document Channel Compose](#ddc---document-channel-compose)
5. [Channel Adjustments](#channel-adjustments)
6. [Supported File Types and Naming Conventions](#supported-file-types-and-naming-conventions)
7. [Popups and Info Buttons](#popups-and-info-buttons)
8. [External Dependencies](#external-dependencies)
9. [Examples and Workflows](#examples-and-workflows)
10. [Troubleshooting and Best Practices](#troubleshooting-and-best-practices)
11. [Additional Resources](#additional-resources)
12. [Appendix: Technical Details](#appendix-technical-details)

---

## Introduction

**Pommelstrike's DDS Tool** is a Blender addon designed for game modders and texture artists to manipulate DDS (DirectDraw Surface) texture files efficiently. It provides tools to **decompose** DDS channels into editable TGA files, **compose** TGA/PNG files back into DDS, and **convert** Unreal Engine-style ORM/ARM/M textures to PM format with customizable adjustments. The addon supports various texture suffixes common in game development (e.g., _NM for normals, _PM for PBR materials) and automates compression using external tools.

### Key Highlights
- **Version**: 3.6.42 (incremented for dependency removal and Blender refactor).
- **Author**: pommelstrike.
- **Blender Compatibility**: Requires Blender 4.1.1 or later (tested on 4.1.1).
- **Purpose**: Streamline texture workflows for modding games like Baldur's Gate 3, where DDS files are prevalent. It handles channel splitting/combining, format conversions, and adjustments to save time on repetitive tasks.
- **Features Overview**: Decompose channels from DDS to greyscale TGA files; compose TGA/PNG to DDS with compression; swizzle ORM/ARM/M to PM with multipliers; and compose from channel-named files (e.g., "metallic.png" to "_PM.DDS").
- **Why Use It?**: Manual pixel manipulation in Blender is tedious— this addon automates it, supports batch processing, and integrates with progress bars for large folders. It's free and open-source, with Patreon support for updates.
- **Limitations**: Requires Windows (due to texconv.exe); no built-in DDS viewer; assumes RGBA pixel data.

For modders, this tool bridges the gap between high-level texture editing (e.g., in Substance Painter) and game-ready DDS formats.

---

## Installation and Setup

### Step-by-Step Installation
1. **Download the Addon**: Obtain the Python script (e.g., `pommelstrike_dds_tool.py`) from the author's Patreon or a trusted source. Ensure it's the latest version (3.6.42).
2. **Install in Blender**:
   - Open Blender (4.1.1+).
   - Go to **Edit > Preferences > Add-ons**.
   - Click **Install...** and select the `.py` file.
   - Enable the addon by checking the box next to "Pommelstrike DDS Tool".
   - Restart Blender if prompted.
3. **Verify Installation**: In the Properties panel (Texture or Material tab), look for the "Pommelstrike DDS COMPOSE/DECOMPOSE TOOL" panel. If visible, installation succeeded.
4. **Uninstallation**: Disable in Preferences, or delete the script file from your Blender addons directory.

### Setting Up External Dependencies
- **Texconv.exe**: This is required for DDS compression/decompression. It's a command-line tool from Microsoft's DirectXTex library.
  - **Default Path**: The addon pre-configures `C:\SteamLibrary\steamapps\common\Baldurs Gate 3 Toolkit\texconv.exe` (common for BG3 modders).
  - **Manual Setup**:
    - Download from the [DirectXTex GitHub releases](https://github.com/microsoft/DirectXTex/releases) (look for `texconv.exe` in the latest release).
    - Place it in a directory (e.g., your BG3 Toolkit folder).
    - In the addon UI, set the "Texconv Path" field to the full path (e.g., `C:\Path\To\texconv.exe`).
  - **Why Needed?**: Handles DDS format conversions (e.g., PNG to DDS with BC1/BC3 compression). Without it, compose operations will fail.
- **No Alternatives**: Texconv is essential; no built-in replacements in Blender.

### Initial Configuration
- Set folder paths in the UI (see [UI Overview](#ui-overview)).
- Adjust channel multipliers if needed (defaults are 1.0 for no change).
- Test with sample files: Create a small DDS file and try decomposing it.

**Tip for Beginners**: Back up your texture folders before processing— the addon overwrites files in versioned output directories. For advanced users, integrate this into scripts using Blender's Python API.

---

## UI Overview

The addon's interface appears in **Properties > Texture** and **Properties > Material** tabs (two identical panels for convenience). It uses Blender's standard layout with buttons, text fields, and sub-panels.

### Main Layout
- **Header Buttons**:
  - "DDS Suffix Export Preset info": Opens a popup explaining compression formats for suffixes.
- **Decompose Section**:
  - "Decompose Folder" (text field): Select a directory containing DDS files.
  - "Decompose DDS Channels to TGA" (button): Splits DDS channels.
- **Compose Section**:
  - Info text: Reminds that only PNG/TGA inputs are supported; DDS outputs are non-virtual.
  - "Compose Folder" (text field): Select a directory with TGA/PNG files.
  - "Compose DDS" (button): Converts to DDS.
  - "UNREAL ENGINE SWIZZLER" (button): Converts ORM/ARM/M to PM.
  - "ORM/ARM to PM Info" (button): Opens a popup with conversion details.
  - "DDC - Document Channel Compose" (button): Composes from channel-named files.
- **Adjustments Sub-Panel** (boxed):
  - Sliders for Metallic Adjust, Roughness Adjust, AO Adjust (0.0–2.0, default 1.0).
- **Supported Suffixes Sub-Panel** (boxed): Lists suffixes for each operator.
- **Texconv Path** (text field): File path to texconv.exe.
- **Footer**:
  - Links to GitHub (texconv), Patreon, and "View System Console" (for debugging).

**UI Tips**: Use word-wrapped text for long descriptions. Panels are identical—use whichever tab you're in. For mobile/resized windows, text wraps automatically based on region width.

---

## Core Features

The addon has four main operators, each handling batch processing with progress bars and logging to `report.txt` in output directories.

### Decompose DDS Channels to TGA

**Purpose**: Splits RGBA channels from DDS files into greyscale TGA files for editing (e.g., in image editors like GIMP). Outputs are versioned directories (e.g., `split-output_V1`).

**Supported Inputs**: DDS files with specific suffixes (case-insensitive). Files without mappings are skipped.
- **Suffix Mappings** (from code's `MAPPING` and key checks):
  | Suffix | Channels Split | Output Naming Example | Notes |
  |--------|----------------|-----------------------|-------|
  | _NM or _N | R, G, B, A | `base_Nrm_R.tga`, `base_Nrm_G.tga`, etc. | Normal maps; no rearrangement. |
  | _PM | R (Metallic), G (Roughness), B (AO) | `base_PM_R_Metallic.tga`, etc. | PBR material. |
  | _BM or _D | A (Opacity) | `base_BM_A_Opacity.tga` | Albedo/diffuse with alpha. |
  | _MSKCLOTH | R, G, B | `base_MSKcloth_R.tga`, etc. | Cloth masks. |
  | _GM | R, G, B, A | `base_GM_R.tga`, etc. | Glow/emissive. |
  | _HMVY (Skin) | R (Hemo), G (Mela), B (Vein), A (Yellow) | `base_L0_HMVY_Red_Hemo.tga`, etc. | Specialized for skin textures. |
  | _CLEA (Skin) | R (Cavity), G (Brows), B (Lips), A (Alpha) | `base_L4_CLEA_Red_Cavity.tga`, etc. | Specialized for skin. |
  | _MSK (Skin) | R (Horns/Nail), G (Pigment), B (TearLip) | `base_L7_MSK_Red_horns_nail.tga`, etc. | Specialized for skin. |

**Process**: Loads DDS, extracts pixels, creates greyscale TGAs per channel, saves to output folder. Logs progress and errors.

**Example Workflow**:
- Input: `character_head_HMVY.DDS` (skin texture).
- Output: `character_head_L0_HMVY_Red_Hemo.tga`, etc.
- Folder: `split-output_V1/`.

**Tip**: For large batches, monitor the progress bar. Edit TGAs, then recompose.

### Compose DDS

**Purpose**: Converts TGA/PNG files to DDS with suffix-based compression. Handles special cases like normal map rearrangement.

**Supported Inputs**: TGA/PNG files ending with supported suffixes (case-insensitive). Duplicates are skipped.
- **Compression Formats** (from code):
  | Suffix | Format | Notes |
  |--------|--------|-------|
  | _PM, _MSK, _MSKCLOTH | BC1_UNORM | Lossy, for opaque textures. |
  | _BM, _D, _NM, _N, _BMA, _CLEA, _HMVY | BC3_UNORM | Supports alpha blending. |
- **Special Handling**: For _NM/_N, rearranges pixels to [0.0, G, B, R] (DirectX normals); inverts G if "opengl" in filename.

**Process**: Applies adjustments (for _PM), saves temp PNG, runs texconv, renames output DDS.

**Example Workflow**:
- Input: `texture_PM.png` (RGB: Metallic/Roughness/AO).
- Output: `texture_PM.DDS` (compressed BC1).
- Folder: `composed-dds_V1/`.

**Tip**: Use for finalizing edited textures. For normals, name files with "opengl" if from OpenGL sources.

### ORM/ARM to PM Conversion (Unreal Engine Swizzler)

**Purpose**: Converts Unreal Engine ORM/ARM/M textures to PM format (swizzles channels: R=Metallic, G=Roughness, B=AO) with adjustments.

**Supported Inputs**: TGA/PNG files with _ORM, _ARM, or _M suffixes (case-insensitive).
- **Channel Mapping**: Input R=AO, G=Roughness, B=Metallic → Output R=Metallic, G=Roughness, B=AO.
- **Additional Handling**: Converts _D to _BM.DDS, _N to _NM.DDS (with normal processing), _M to _PM.DDS.

**Process**: Groups by base name, applies multipliers, saves temp PNG, compresses to DDS with _PM suffix.

**Example Workflow**:
- Input: `material_ORM.png` (R=AO, G=Roughness, B=Metallic), Metallic Adjust=1.2.
- Output: `material_ORM_PM.DDS` (R=Metallic*1.2, G=Roughness, B=AO).
- Folder: `orm_to_pm_output_V1/`.

**Tip**: Great for Unity/Unreal to custom game formats. Test adjustments on a sample.

### DDC - Document Channel Compose

**Purpose**: Composes DDS from channel-named files (e.g., `metallic.png` + `roughness.png` → `_PM.DDS`). Fallbacks to Blender's internal images.

**Supported Inputs**: TGA/PNG files with channel keywords in filename (case-insensitive, after last `_`).
- **Channel Mappings**:
  | Keyword Variants | Output Suffix | Notes |
  |------------------|---------------|-------|
  | ao, ambient_occlusion, occlusion, etc. | _PM (if with metallic/roughness) | Combines to PM with adjustments. |
  | metallic, metalness, m | _PM | |
  | roughness, rough, r | _PM | |
  | normal, normal_opengl, nrm | _NM | Rearranges pixels; inverts G for OpenGL. |
  | emissive, emission, emit | _GM | Glow map. |
  | base_color, albedo, diffuse, bm | _BM | Albedo. |
- **Process**: Groups by base name, loads images, combines pixels, compresses.

**Example Workflow**:
- Inputs: `sword_metallic.png`, `sword_roughness.png`, `sword_ao.png`.
- Output: `sword_PM.DDS`.
- Folder: `ddc_output_V1/`.

**Tip**: Ideal for exporting from tools like Substance Painter. Use for flexible, non-suffix-based workflows.

---

## Core features share batch processing: versioned outputs, progress bars, and `report.txt` logs (e.g., timestamps, errors).

## Channel Adjustments

These multipliers scale channel values before output (applied in Compose DDS, ORM/ARM to PM, and DDC for _PM).
- **Metallic Adjust**: Scales the Metallic channel (default 1.0, range 0.0–2.0). Higher values increase reflectivity.
- **Roughness Adjust**: Scales Roughness (1.0 = no change). Lower values make surfaces smoother.
- **AO Adjust**: Scales Ambient Occlusion (1.0 = no change). Higher values darken crevices.

**Impact Example**: For a _PM texture, input Metallic=0.5, Roughness=0.8, AO=0.9; with Metallic=1.5, Roughness=0.5, AO=1.0 → Output Metallic=0.75, Roughness=0.4, AO=0.9. Use for balancing game lighting.

**Best Practice**: Preview in Blender's Shader Editor before applying.

---

## Supported File Types and Naming Conventions

- **Inputs**: DDS (decompose only), TGA, PNG (compose/convert). Case-insensitive suffixes.
- **Outputs**: TGA (decompose), DDS (compose/convert). DDS uses non-virtual formats.
- **Naming**: Suffix after last `_` (e.g., `file_PM.png`). Base name shared across channels.
- **Handling**: Duplicates skipped; resolutions must match for combines; versioned dirs (e.g., `_V1`) avoid overwrites.

**Table: Full Suffix Support** (from code):
| Operator | Suffixes | File Types | Outputs |
|----------|----------|------------|---------|
| Decompose | _NM, _N, _PM, _BM, _D, _MSKCLOTH, _GM, _HMVY, _CLEA, _MSK | DDS | TGA (greyscale) |
| Compose DDS | _PM, _MSK, _MSKCLOTH, _BM, _D, _NM, _N, _BMA, _CLEA, _HMVY | TGA/PNG | DDS (compressed) |
| ORM/ARM to PM | _ORM, _ARM, _M, _D, _N | TGA/PNG | DDS (_PM variants) |
| DDC | Channel keywords (e.g., metallic) | TGA/PNG | DDS (_PM, _NM, etc.) |

---

## Popups and Info Buttons

- **DDS Suffix Export Preset Info**: Lists compression formats (e.g., _PM: BC1_UNORM).
- **ORM/ARM to PM Info**: Explains conversion (R=AO→B=AO, etc.).
- **Usage**: Click for quick reference; close with "OK".

---

## External Dependencies

- **Texconv.exe**: Essential for DDS operations (see Setup). Logs errors if missing.
- **No Texconv?**: Operations fail—download from GitHub.

---

## Examples and Workflows

1. **Decomposing Skin Textures**: Input `face_HMVY.DDS` → Outputs `face_L0_HMVY_Red_Hemo.tga`, etc. Edit hemo channel in GIMP, recompose later.
2. **Composing Normals**: Input `wall_normal_opengl.png` → `wall_NM.DDS` (G inverted, rearranged).
3. **ORM Conversion with Adjustments**: Input `armor_ORM.png`, set AO Adjust=1.5 → `armor_ORM_PM.DDS` (darker AO).
4. **Full Modding Workflow**: Decompose BG3 DDS → Edit TGAs in Photoshop → DDC compose → Test in game. Hypothetical: For a weapon, adjust roughness down for sharper reflections.
5. **Channel-Based Compose**: Inputs `car_metallic.png`, `car_roughness.png` → `car_PM.DDS`. Fallback if internal images exist.

---

## Troubleshooting and Best Practices

- **Common Errors**: "Invalid directory" (check paths); "texconv.exe not found" (set path); "No files found" (verify suffixes); resolution mismatches (ensure same size).
- **Debugging**: View System Console for logs; check `report.txt` for details.
- **Performance**: Process in batches; large files may slow down.
- **Best Practices**: Organize folders by asset; back up originals; test on small samples. For advanced: Automate with Python scripts.

---

## Additional Resources

- [Patreon](https://www.patreon.com/pommelstrike): Support and updates.
- [DirectXTex GitHub](https://github.com/microsoft/DirectXTex/releases): Texconv downloads.
- Blender Docs: For general texture workflows.

---

## Appendix: Technical Details

- **Pixel Manipulation**: Uses `img.pixels` for RGBA; processes in loops (e.g., normal rearrangement).
- **Progress Bars**: Via `wm.progress_*`; cancellable.
- **Logging**: Appends to `report.txt`; timestamps via `time`.
- **Subprocess**: Runs texconv with `subprocess.run` (Windows-only).

---