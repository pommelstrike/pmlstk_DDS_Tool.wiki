# Pommelstrike's DDS Tool User Documentation

**Author:** Pommelstrike  
**Version:** 3.6.42  
**Blender Compatibility:** 4.1.1  
**Description:** A Blender addon for decomposing DDS textures into TGA channels, composing TGA/PNG files into DDS formats, converting ORM/ARM/M textures to PM DDS with adjustments, and more. Supports various suffixes like _NM, _PM, _BM, _D, _GM, _BMA, _MSK, and _MSKcloth.  
**Download/Links:** [Patreon](https://www.patreon.com/pommelstrike), [DirectXTex GitHub](https://github.com/microsoft/DirectXTex/releases)

---

## Table of Contents

1. [Introduction](#1-introduction)
   1.1 [Overview](#11-overview)
   1.2 [Key Features](#12-key-features)
   1.3 [Supported File Types and Formats](#13-supported-file-types-and-formats)
2. [Installation and Setup](#2-installation-and-setup)
   2.1 [Installing the Addon](#21-installing-the-addon)
   2.2 [Dependencies](#22-dependencies)
   2.3 [Configuring Paths](#23-configuring-paths)
3. [User Interface Overview](#3-user-interface-overview)
   3.1 [Panels](#31-panels)
   3.2 [Buttons and Operators](#32-buttons-and-operators)
   3.3 [Properties and Adjustments](#33-properties-and-adjustments)
4. [Decompose DDS Channels to TGA](#4-decompose-dds-channels-to-tga)
   4.1 [Purpose](#41-purpose)
   4.2 [Inputs](#42-inputs)
   4.3 [Workflow](#43-workflow)
   4.4 [Outputs](#44-outputs)
   4.5 [Examples](#45-examples)
   4.6 [Troubleshooting](#46-troubleshooting)
5. [Compose DDS](#5-compose-dds)
   5.1 [Purpose](#51-purpose)
   5.2 [Inputs](#52-inputs)
   5.3 [Workflow](#53-workflow)
   5.4 [Outputs](#54-outputs)
   5.5 [Examples](#55-examples)
   5.6 [Troubleshooting](#56-troubleshooting)
6. [UNREAL ENGINE SWIZZLER (Convert ORM/ARM to PM)](#6-unreal-engine-swizler-convert-ormarm-to-pm)
   6.1 [Purpose](#61-purpose)
   6.2 [Inputs](#62-inputs)
   6.3 [Workflow](#63-workflow)
   6.4 [Outputs](#64-outputs)
   6.5 [Examples](#65-examples)
   6.6 [Troubleshooting](#66-troubleshooting)
7. [DDC - Document Channel Compose](#7-ddc---document-channel-compose)
   7.1 [Purpose](#71-purpose)
   7.2 [Inputs](#72-inputs)
   7.3 [Workflow](#73-workflow)
   7.4 [Outputs](#74-outputs)
   7.5 [Examples](#75-examples)
   7.6 [Troubleshooting](#76-troubleshooting)
8. [Channel Adjustments](#8-channel-adjustments)
   8.1 [Overview](#81-overview)
   8.2 [Metallic Adjust](#82-metallic-adjust)
   8.3 [Roughness Adjust](#83-roughness-adjust)
   8.4 [AO Adjust](#84-ao-adjust)
9. [Supported Features and Naming Conventions](#9-supported-features-and-naming-conventions)
   9.1 [Suffix Keywords](#91-suffix-keywords)
   9.2 [Compression Formats](#92-compression-formats)
   9.3 [Skin Textures Mapping](#93-skin-textures-mapping)
10. [Troubleshooting and Error Handling](#10-troubleshooting-and-error-handling)
    10.1 [Common Errors](#101-common-errors)
    10.2 [Debugging Tips](#102-debugging-tips)
    10.3 [Logs and Reports](#103-logs-and-reports)
11. [Advanced Usage and Tips](#11-advanced-usage-and-tips)
    11.1 [Progress Bars](#111-progress-bars)
    11.2 [Versioned Output Directories](#112-versioned-output-directories)
    11.3 [Best Practices](#113-best-practices)
12. [Frequently Asked Questions (FAQ)](#12-frequently-asked-questions-faq)
13. [Credits and Support](#13-credits-and-support)

---

## 1. Introduction

### 1.1 Overview
Pommelstrike's DDS Tool is a powerful Blender addon designed for texture artists and developers working with DDS (DirectDraw Surface) files, particularly in game development contexts like Baldur's Gate 3 or Unreal Engine workflows. It facilitates the decomposition of DDS textures into editable TGA channels, recomposition from TGA/PNG sources, and conversion between texture formats (e.g., ORM to PM) with customizable adjustments. The tool integrates seamlessly into Blender's Properties panels (Texture and Material contexts) and leverages external tools like texconv.exe for DDS conversion.

This addon emphasizes efficiency, with features like progress bars, automatic versioning of output directories, and detailed logging to a `report.txt` file for tracking operations.

### 1.2 Key Features
- **Decomposition:** Split DDS files into greyscale TGA files based on suffixes (e.g., _NM for normal maps).
- **Composition:** Convert TGA/PNG files back into DDS with appropriate compression (e.g., BC1_UNORM for _PM).
- **Swizzling:** Convert ORM/ARM/M textures to PM format with channel reordering and multipliers.
- **Channel-Based Compose:** Assemble textures from individual channel files (e.g., ao, metallic, roughness).
- **Adjustments:** Apply multipliers to metallic, roughness, and AO channels during composition.
- **Progress Tracking:** Real-time progress bars and error reporting.
- **Versioning:** Automatic creation of versioned output folders (e.g., split-output_V1).
- **Logging:** Generate `report.txt` in output directories for operation summaries.
- **UI Integration:** Accessible via dedicated panels in Blender's Properties window.

### 1.3 Supported File Types and Formats
- **Inputs:** DDS (for decomposition), TGA/PNG (for composition/swizzling).
- **Outputs:** TGA (decomposed channels), DDS (composed/swizzled), PNG (temporary intermediates).
- **Compression:** BC1_UNORM (for _PM, _MSK), BC3_UNORM (for _BM, _NM, etc.), handled via texconv.exe.
- **Resolutions:** Supports any resolution, but images must match within groups for composition.

| File Type | Usage | Notes |
|-----------|-------|-------|
| DDS | Input for decomposition; output for composition/swizzling. | Required for splitting channels. |
| TGA | Output for decomposed channels; input for composition. | Greyscale for single channels. |
| PNG | Input for composition/swizzling; temporary for processing. | Supports RGB/RGBA. |

---

## 2. Installation and Setup

### 2.1 Installing the Addon
1. Download the addon script (`__init__.py`).
2. In Blender, go to **Edit > Preferences > Add-ons**.
3. Click **Install...** and select the script.
4. Enable the addon: Search for "Pommelstrike's DDS Tool" and check the box.
5. Restart Blender if necessary. The panels will appear in the **Properties** window under Texture and Material contexts.

### 2.2 Dependencies
- **Blender:** Version 4.1.1 or compatible.
- **texconv.exe:** Required for DDS conversion. Download from [DirectXTex GitHub](https://github.com/microsoft/DirectXTex/releases). It's bundled with tools like the Baldur's Gate 3 Toolkit.
- **Python Modules:** Relies on Blender's built-in modules (e.g., `bpy`, `glob`, `subprocess`).

### 2.3 Configuring Paths
- **Texconv Path:** In the addon panel, set the path to `texconv.exe` (e.g., `C:\SteamLibrary\steamapps\common\Baldurs Gate 3 Toolkit\texconv.exe`). This is mandatory for composition and swizzling operations.
- **Input Folders:** Specify decompose/compose folders via the UI properties (e.g., `dds_decompose_folder` for source DDS files).

---

## 3. User Interface Overview

### 3.1 Panels
The addon adds two identical panels: **Pommelstrike DDS COMPOSE/DECOMPOSE TOOL** in the **Properties** window, under **Texture** and **Material** contexts. These contain all buttons, properties, and informational text.

### 3.2 Buttons and Operators
- **DDS Suffix Export Preset info:** Opens a popup with compression details for suffixes.
- **Decompose DDS Channels to TGA:** Splits DDS into TGA channels.
- **Compose DDS:** Converts TGA/PNG to DDS.
- **UNREAL ENGINE SWIZZLER:** Converts ORM/ARM/M to PM DDS.
- **ORM/ARM to PM Info:** Popup explaining the swizzling process.
- **DDC - Document Channel Compose:** Composes from channel files (e.g., ao.png, metallic.png).
- **View System Console:** Toggles Blender's console for debug output.
- Links to Patreon and GitHub.

### 3.3 Properties and Adjustments
- **Decompose Folder:** Directory containing DDS files to split.
- **Compose Folder:** Directory with TGA/PNG files to convert.
- **Channel Adjustments:** Sliders for Metallic, Roughness, and AO multipliers (0.0 to 2.0, default 1.0).

---

## 4. Decompose DDS Channels to TGA

### 4.1 Purpose
Decomposes DDS textures into individual greyscale TGA files for each channel, enabling manual editing. Supports custom naming based on suffixes (e.g., _NM splits into R, G, B, A as Nrm_R, etc.).

### 4.2 Inputs
- **Directory:** A folder with DDS files (e.g., `C:\Textures\Input\`).
- **Files:** DDS images with supported suffixes (see Table in Section 9.1).
- **Suffixes:** _NM/_N (normal maps), _PM (PBR metallic), _BM/_D (base color/opacity), _MSKcloth (mask), _GM (emissive), _CLEA/_HMVY (skin textures).

### 4.3 Workflow
1. Set the **Decompose Folder** path.
2. Click **Decompose DDS Channels to TGA**.
3. Monitor the progress bar and console for updates.
4. Operations are logged to `report.txt` in the output directory.

### 4.4 Outputs
- **Directory:** Versioned folder (e.g., `split-output_V1`) containing TGA files and `report.txt`.
- **Files:** Greyscale TGA per channel, named as `{base}_{channel}.tga` (e.g., `texture_NM_Nrm_R.tga`).
- **Formats:** TGA (TARGA) for all outputs.

### 4.5 Examples
- **Input:** `armor_NM.dds` (RGBA normal map).
- **Output:** `armor_NM_Nrm_R.tga`, `armor_NM_Nrm_G.tga`, `armor_NM_Nrm_B.tga`, `armor_NM_Nrm_A.tga`.
- **Skin Texture:** `skin_HMVY.dds` → `skin_L0_HMVY_Red_Hemo.tga`, etc. (based on MAPPING).

### 4.6 Troubleshooting
- **No DDS files:** Ensure the directory contains `.dds` files.
- **Unsupported suffix:** Check logs; only listed suffixes are processed.
- **Load errors:** Verify DDS integrity; Blender may fail on corrupted files.

---

## 5. Compose DDS

### 5.1 Purpose
Converts TGA/PNG files into DDS format using texconv.exe, applying adjustments for _PM textures and normal processing for _NM.

### 5.2 Inputs
- **Directory:** Folder with TGA/PNG files (e.g., `C:\Textures\Compose\`).
- **Files:** Images ending in supported suffixes (e.g., `texture_PM.png`).
- **Adjustments:** Metallic, Roughness, AO multipliers (applied to _PM).

### 5.3 Workflow
1. Set **Compose Folder** and **Texconv Path**.
2. Adjust sliders if needed.
3. Click **Compose DDS**.
4. View progress; outputs appear in versioned folder.

### 5.4 Outputs
- **Directory:** `composed-dds_V1` with DDS files and `report.txt`.
- **Files:** `{base}.DDS` (e.g., `texture_PM.DDS`).
- **Compression:** Based on suffix (e.g., BC1_UNORM for _PM).

### 5.5 Examples
- **Input:** `weapon_PM.png` (RGB: Metallic, Roughness, AO).
- **Output:** `weapon_PM.DDS` (with adjustments applied).

### 5.6 Troubleshooting
- **Texconv not found:** Verify path; download if needed.
- **Resolution mismatch:** Ensure all channels match.
- **No files:** Confirm TGA/PNG with correct suffixes.

---

## 6. UNREAL ENGINE SWIZZLER (Convert ORM/ARM to PM)

### 6.1 Purpose
Swizzles ORM/ARM/M textures (R=AO, G=Roughness, B=Metallic) to PM format (R=Metallic, G=Roughness, B=AO), applying adjustments.

### 6.2 Inputs
- **Directory:** Folder with TGA/PNG files (e.g., `texture_ORM.png`).
- **Suffixes:** _ORM, _ARM, _M, _D, _N.
- **Adjustments:** Sliders for multipliers.

### 6.3 Workflow
1. Set paths and adjustments.
2. Click **UNREAL ENGINE SWIZZLER**.
3. Process groups by base name.

### 6.4 Outputs
- **Directory:** `orm_to_pm_output_V1`.
- **Files:** `{base}_{suffix}_PM.DDS` (e.g., `texture_ORM_PM.DDS`).

### 6.5 Examples
- **Input:** `material_ORM.png` (R=AO, G=Roughness, B=Metallic).
- **Output:** `material_ORM_PM.DDS` (R=Metallic*adj, G=Roughness*adj, B=AO*adj).

### 6.6 Troubleshooting
- **No valid files:** Check suffixes.
- **Subprocess errors:** Ensure texconv.exe is accessible.

---

## 7. DDC - Document Channel Compose

### 7.1 Purpose
Assembles DDS from individual channel files (e.g., `ao.png`, `metallic.png`).

### 7.2 Inputs
- **Files:** Named like `texture_ao.png`, `texture_metallic.png`.
- **Mappings:** ao, metallic, roughness → _PM; normal → _NM; emissive → _GM; base_color → _BM.

### 7.3 Workflow
Similar to Compose DDS, but groups by base name.

### 7.4 Outputs
- **Directory:** `ddc_output_V1`.
- **Files:** `{base}_{type}.DDS` (e.g., `texture_PM.DDS`).

### 7.5 Examples
- **Inputs:** `sword_ao.png`, `sword_metallic.png`, `sword_roughness.png`.
- **Output:** `sword_PM.DDS`.

### 7.6 Troubleshooting
- **Missing channels:** _PM requires all three; logs will note skips.

---

## 8. Channel Adjustments

### 8.1 Overview
Multipliers (0.0-2.0) applied during composition/swizzling.

### 8.2 Metallic Adjust
Increases/decreases metallic intensity in _PM outputs.

### 8.3 Roughness Adjust
Adjusts surface roughness.

### 8.4 AO Adjust
Modifies ambient occlusion.

---

## 9. Supported Features and Naming Conventions

### 9.1 Suffix Keywords
| Suffix | Input Type | Output Type | Channels |
|--------|------------|-------------|----------|
| _NM/_N | DDS | TGA | R, G, B, A |
| _PM | TGA/PNG | DDS | Metallic, Roughness, AO |
| _BM/_D | DDS/TGA/PNG | DDS/TGA | Opacity/Base Color |
| _GM | DDS/TGA/PNG | DDS | R, G, B, A |

### 9.2 Compression Formats
- _PM, _MSK, _MSKcloth: BC1_UNORM
- _BM, _D, _NM, _N, etc.: BC3_UNORM

### 9.3 Skin Textures Mapping
HMVY: R=L0_HMVY_Red_Hemo, etc. (see script MAPPING).

---

## 10. Troubleshooting and Error Handling

### 10.1 Common Errors
- **Path issues:** Absolute paths required.
- **File not found:** Check directories and texconv.exe.

### 10.2 Debugging Tips
- Enable console; check `report.txt`.

### 10.3 Logs and Reports
Operations logged with timestamps.

---

## 11. Advanced Usage and Tips

### 11.1 Progress Bars
Monitor via Blender UI.

### 11.2 Versioned Output Directories
Prevents overwrites (e.g., _V1, _V2).

### 11.3 Best Practices
- Use consistent naming; backup originals.

---

## 12. Frequently Asked Questions (FAQ)
- **Q: Does it support virtual textures?** A: No, outputs are standard DDS.
- **Q: Can I edit TGA in external software?** A: Yes, then recompose.

---

## 13. Credits and Support
Created by Pommelstrike. Support via [Patreon](https://www.patreon.com/pommelstrike).