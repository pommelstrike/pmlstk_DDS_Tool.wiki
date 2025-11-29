# Pommelstrike's DDS Tool: User Documentation Guide

**Version:** 3.6.42  
**Blender Compatibility:** 4.1.1  
**Author:** pommelstrike  
**Description:** A Blender addon for decomposing DDS channels into TGA files, composing TGA/PNG files back into DDS, and converting ORM/ARM/M textures to PM DDS format with adjustable multipliers. Supports various suffixes for game textures (e.g., _NM for normals, _PM for PBR maps).  
**Dependencies:** Requires `texconv.exe` (from DirectXTex toolkit) for DDS conversion.  
**Links:** [Patreon](https://www.patreon.com/pommelstrike) | [DirectXTex GitHub](https://github.com/microsoft/DirectXTex/releases)  

## Table of Contents (TOC)

1. [Introduction](#1-introduction)
   1.1 [Overview and Purpose](#11-overview-and-purpose)  
   1.2 [Key Features](#12-key-features)  
   1.3 [Supported File Types and Formats](#13-supported-file-types-and-formats)  
   1.4 [Naming Conventions and Suffixes](#14-naming-conventions-and-suffixes)  
   1.5 [Channel Adjustments Overview](#15-channel-adjustments-overview)  
2. [Installation and Setup](#2-installation-and-setup)  
   2.1 [Prerequisites](#21-prerequisites)  
   2.2 [Addon Installation](#22-addon-installation)  
   2.3 [UI Panels](#23-ui-panels)  
   2.4 [Configuring texconv.exe Path](#24-configuring-texconvexe-path)  
3. [Decompose DDS Channels to TGA](#3-decompose-dds-channels-to-tga)  
   3.1 [Overview](#31-overview)  
   3.2 [Inputs](#32-inputs)  
   3.3 [Workflow](#33-workflow)  
   3.4 [Outputs](#34-outputs)  
   3.5 [Examples](#35-examples)  
   3.6 [Troubleshooting](#36-troubleshooting)  
4. [Compose DDS](#4-compose-dds)  
   4.1 [Overview](#41-overview)  
   4.2 [Inputs](#42-inputs)  
   4.3 [Workflow](#43-workflow)  
   4.4 [Outputs](#44-outputs)  
   4.5 [Examples](#45-examples)  
   4.6 [Troubleshooting](#46-troubleshooting)  
5. [UNREAL ENGINE SWIZZLER (ORM/ARM to PM Conversion)](#5-unreal-engine-swizzler-ormarm-to-pm-conversion)  
   5.1 [Overview](#51-overview)  
   5.2 [Inputs](#52-inputs)  
   5.3 [Workflow](#53-workflow)  
   5.4 [Outputs](#54-outputs)  
   5.5 [Examples](#55-examples)  
   5.6 [Troubleshooting](#56-troubleshooting)  
6. [DDC - Document Channel Compose](#6-ddc---document-channel-compose)  
   6.1 [Overview](#61-overview)  
   6.2 [Inputs](#62-inputs)  
   6.3 [Workflow](#63-workflow)  
   6.4 [Outputs](#64-outputs)  
   6.5 [Examples](#65-examples)  
   6.6 [Troubleshooting](#66-troubleshooting)  
7. [Additional UI Elements and Info Popups](#7-additional-ui-elements-and-info-popups)  
   7.1 [DDS Suffix Export Preset Info Popup](#71-dds-suffix-export-preset-info-popup)  
   7.2 [ORM/ARM to PM Conversion Info Popup](#72-ormarm-to-pm-conversion-info-popup)  
   7.3 [Close Popup Button](#73-close-popup-button)  
8. [Troubleshooting and Best Practices](#8-troubleshooting-and-best-practices)  
   8.1 [Common Errors](#81-common-errors)  
   8.2 [Performance Tips](#82-performance-tips)  
   8.3 [Versioned Output Directories](#83-versioned-output-directories)  
   8.4 [Logging and Reports](#84-logging-and-reports)  
9. [Appendix](#9-appendix)  
   9.1 [Full List of Supported Suffixes](#91-full-list-of-supported-suffixes)  
   9.2 [Compression Formats Table](#92-compression-formats-table)  
   9.3 [Channel Mappings](#93-channel-mappings)  
   9.4 [Changelog](#94-changelog)  

---

## 1. Introduction

### 1.1 Overview and Purpose
Pommelstrike's DDS Tool is a Blender addon designed for texture artists and game developers working with DDS (DirectDraw Surface) files, particularly for engines like Unreal Engine or Baldur's Gate 3. It enables **decomposition** (splitting DDS channels into editable TGA greyscale files), **composition** (recombining TGA/PNG into DDS), and **conversion** (swizzling ORM/ARM/M maps to PM format with adjustments). This tool streamlines workflows for PBR (Physically Based Rendering) textures, normal maps, and skin maps, ensuring compatibility with game-specific suffixes.

Key goals:
- Handle channel splitting/recombination without data loss.
- Apply real-time adjustments (e.g., multipliers for metallic/roughness/AO).
- Automate DDS conversion using external tools.
- Provide user-friendly UI in Blender's Properties panels.

### 1.2 Key Features
- **Decomposition:** Split DDS files into individual channel TGA files for editing.
- **Composition:** Rebuild DDS from TGA/PNG inputs with suffix-based compression.
- **Swizzling:** Convert ORM/ARM/M to PM format, reordering channels (e.g., R=Metallic, G=Roughness, B=AO).
- **Channel Adjustments:** Apply multipliers (0.0–2.0) to metallic, roughness, and AO channels.
- **Progress Bars:** Visual feedback during batch processing.
- **Error Handling:** Logs errors to `report.txt` in output directories.
- **Versioned Outputs:** Automatically creates numbered subdirectories (e.g., `output_V1`) to avoid overwrites.
- **Skin Texture Support:** Special handling for HMVY, CLEA, and MSK suffixes (e.g., for skin/hair textures).

### 1.3 Supported File Types and Formats
### pommelstrike's DDS Tool – Which Button Processes Which Textures?

The tool has **three different composition buttons**.  
Each button only accepts specific filename suffixes.  
If your file does not match the exact suffixes listed below, it will be ignored by that button.
# pommelstrike's DDS Tool – Texture Processing Reference

The tool supports both .png and .tga input files for all composition buttons. All suffixes are case-insensitive.

## 1. Compose DDS Button (single-file direct conversion)

This button performs direct conversion of correctly suffixed files to DDS. No channel repacking or multipliers are applied except for normal map processing on _NM/_N.

| Example Input Filename      | Accepted Input Suffix          | Output Filename Example     | Compression   |
|-----------------------------|--------------------------------|-----------------------------|---------------|
| ShrekPants_PM               | _PM                            | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_MSK              | _MSK                           | ShrekPants_MSK.DDS          | BC1_UNORM     |
| ShrekPants_MSKCLOTH         | _MSKCLOTH                      | ShrekPants_MSKCLOTH.DDS     | BC1_UNORM     |
| ShrekPants_BM               | _BM                            | ShrekPants_BM.DDS           | BC3_UNORM     |
| ShrekPants_D                | _D                             | ShrekPants_D.DDS            | BC3_UNORM     |
| ShrekPants_NM               | _NM or _N                      | ShrekPants_NM.DDS           | BC3_UNORM     |
| ShrekPants_BMA              | _BMA                           | ShrekPants_BMA.DDS          | BC3_UNORM     |
| ShrekPants_GM               | _GM                            | ShrekPants_GM.DDS           | BC3_UNORM     |
| Farquaad_Head_CLEA          | _CLEA                          | Farquaad_Head_CLEA.DDS      | BC3_UNORM     |
| Farquaad_Head_HMVY          | _HMVY                          | Farquaad_Head_HMVY.DDS      | BC3_UNORM     |

## 2. UNREAL ENGINE SWIZZLER Button

This button converts Unreal Engine packed textures to BG3 format with channel swizzling and Metallic/Roughness/AO multipliers applied.

| Example Input Filename      | Accepted Input Suffix          | Output Filename Example     | Compression   |
|-----------------------------|--------------------------------|-----------------------------|---------------|
| ShrekPants_orm              | _orm                           | ShrekPants_ORM_PM.DDS       | BC1_UNORM     |
| ShrekPants_arm              | _arm                           | ShrekPants_ARM_PM.DDS       | BC1_UNORM     |
| ShrekPants_m                | _m                             | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_d                | _d                             | ShrekPants_BM.DDS           | BC3_UNORM     |
| ShrekPants_n                | _n                             | ShrekPants_NM.DDS           | BC3_UNORM     |

## 3. DDC – Document Channel Compose Button (loose separate channels)

This button groups files that share the same base name and composes them into packed DDS files. All required channels must be present for the output to be created. Metallic/Roughness/AO multipliers and normal map processing are applied where relevant.

| Example Input Filename(s)                          | Accepted Input Suffix(es) (case-insensitive)                                                                                            | Output Filename Example   | Compression   |
|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|---------------|
| ShrekPants_Metallic<br>ShrekPants_Roughness<br>ShrekPants_AO | Metallic: _metallic, _metalness, _metal, _m; Roughness: _roughness, _rough, _r; AO: _ao, _ambient_occlusion, _ambientocclusion, _occlusion, _lightmap, _mixed_ao, _diffuseintensity | ShrekPants_PM.DDS         | BC1_UNORM     |
| ShrekPants_Normal                                  | _normal, _normal_opengl, _nrm, _normalmap, _clearcoatnormalmap                                                                          | ShrekPants_NM.DDS         | BC3_UNORM     |
| ShrekPants_Emissive                                | _emissive, _emission, _emit                                                                                                              | ShrekPants_GM.DDS         | BC3_UNORM     |
| ShrekPants_BaseColor                               | _albedo, _basecolor, _base_color, _diffuse                                                                                               | ShrekPants_BM.DDS         | BC3_UNORM     |

## Summary – Which button to use

- Files already ending in _PM, _NM, _BM, _MSK, _MSKCLOTH, _D, _N, _BMA, _GM, _CLEA, _HMVY → **Compose DDS**  
- Unreal packed files ending in _orm, _arm, _m, _d, _n → **UNREAL ENGINE SWIZZLER**  
- Separate individual channels (_Metallic, _Roughness, _AO, _Normal, _BaseColor, _Emissive, etc.) → **DDC – Document Channel Compose**

All operations use Blender's image API for pixel manipulation. Outputs are non-virtual DDS for game compatibility.

### 1.4 Naming Conventions and Suffixes
Files must follow `base_suffix.ext` naming (e.g., `texture_NM.dds`). Suffixes determine processing (case-insensitive). See [Appendix 9.1](#91-full-list-of-supported-suffixes) for the complete list. Examples:
- `_NM`: Normal Map (DirectX; R=X, G=Y inverted, B=Z).
- `_PM`: PBR Map (R=Metallic, G=Roughness, B=AO).
- Hypothetical extensions (grounded in logic): `_N` as alias for `_NM`; `_D` as alias for `_BM`.

### 1.5 Channel Adjustments Overview
Adjustable multipliers (default 1.0) for PM/ORM conversions:
- **Metallic Adjust:** Scales R channel (metallic intensity).
- **Roughness Adjust:** Scales G channel (surface smoothness).
- **AO Adjust:** Scales B channel (ambient occlusion).

These apply during composition/swizzling, allowing fine-tuning without re-editing images.

---

## 2. Installation and Setup

### 2.1 Prerequisites
- **Blender:** Version 4.1.1 or compatible.
- **texconv.exe:** From DirectXTex (e.g., Baldur's Gate 3 Toolkit or GitHub release). Handles DDS compression.
- **Python Modules:** Built-in (sys, os, bpy, etc.).
- **System:** Windows (due to texconv subprocess calls).

### 2.2 Addon Installation
1. Download `__init__.py`.
2. In Blender: Edit > Preferences > Add-ons > Install... > Select file > Enable "Pommelstrike's DDS Tool".
3. Restart Blender if needed.

### 2.3 UI Panels
Accessible in Properties > Texture or Material tabs. Panels include buttons, path fields, and adjustment sliders.

### 2.4 Configuring texconv.exe Path
- Default: `C:\SteamLibrary\steamapps\common\Baldurs Gate 3 Toolkit\texconv.exe`.
- Update via UI field if needed (e.g., after downloading from GitHub).
- **Why?** Converts PNG/TGA to DDS with compression (e.g., BC1_UNORM).

---

## 3. Decompose DDS Channels to TGA

### 3.1 Overview
Splits DDS files into greyscale TGA files per channel, enabling per-channel editing (e.g., adjust normals or AO separately).

### 3.2 Inputs
- **Directory:** Path to folder containing DDS files (e.g., `C:\Textures\Input\`).
- **Files:** DDS with supported suffixes (see [9.1](#91-full-list-of-supported-suffixes)). Must be RGBA.

### 3.3 Workflow
1. Set "Decompose Folder" path.
2. Click "Decompose DDS Channels to TGA".
3. Progress bar shows batch processing; console logs details.

### 3.4 Outputs
- **Directory:** Versioned subfolder (e.g., `split-output_V1`) with `report.txt`.
- **Files:** Greyscale TGA per channel (e.g., 4 for _NM).
- **Formats:** TARGA; filenames include base + channel (e.g., `texture_NM_Nrm_R.tga`).

### 3.5 Examples
- Input: `skin_HMVY.dds` (RGBA skin map).  
  Output: `skin_HMVY_L0_HMVY_Red_Hemo.tga`, `skin_HMVY_L1_HMVY_Grn_Mela.tga`, etc.  
- Input: `material_NM.dds` (normal map).  
  Output: `material_NM_Nrm_R.tga` (X), `material_NM_Nrm_G.tga` (inverted Y), `material_NM_Nrm_B.tga` (Z), `material_NM_Nrm_A.tga` (alpha).

### 3.6 Troubleshooting
- **No files:** Ensure DDS are in folder and have suffixes.
- **Pixel errors:** Check DDS is RGBA; log in `report.txt`.

---

## 4. Compose DDS

### 4.1 Overview
Recombines TGA/PNG into DDS using suffix-based compression, with optional adjustments for _PM/_NM.

### 4.2 Inputs
- **Directory:** Folder with TGA/PNG (e.g., `compose_V1`).
- **Files:** TGA/PNG with suffixes like `_PM.tga` (see [9.1](#91-full-list-of-supported-suffixes)).
- **Adjustments:** Sliders for _PM channels.

### 4.3 Workflow
1. Set "Compose Folder" path.
2. Adjust sliders if needed.
3. Click "Compose DDS"; texconv processes to DDS.

### 4.4 Outputs
- **Directory:** Versioned (e.g., `composed-dds_V1`) with `report.txt`.
- **Files:** DDS with compression (e.g., BC1_UNORM for _PM).
- **Formats:** DDS; temp PNG cleaned up.

### 4.5 Examples
- Input: `texture_PM.tga` (RGB: Met/Rough/AO).  
  Output: `texture_PM.DDS` (adjusted channels; BC1_UNORM).
- Input: `model_NM.tga` (normal).  
  Output: `model_NM.DDS` (processed for DirectX; BC3_UNORM).

### 4.6 Troubleshooting
- **Texconv errors:** Verify path and permissions.
- **Resolution mismatch:** Ensure inputs match.

---

## 5. UNREAL ENGINE SWIZZLER (ORM/ARM to PM Conversion)

### 5.1 Overview
Swizzles ORM/ARM/M to PM format (reorders channels: AO→Metallic, Roughness→Roughness, Metallic→AO), applies adjustments, and converts to DDS.

### 5.2 Inputs
- **Directory:** Folder with TGA/PNG (e.g., `_ORM.png`).
- **Files:** Suffixes: `_ORM`, `_ARM`, `_M`.
- **Adjustments:** Multipliers for channels.

### 5.3 Workflow
1. Set folder path.
2. Adjust sliders.
3. Click button; processes and converts.

### 5.4 Outputs
- **Directory:** Versioned (e.g., `orm_to_pm_output_V1`) with `report.txt`.
- **Files:** DDS like `_ORM_PM.DDS`.
- **Formats:** DDS (BC1_UNORM).

### 5.5 Examples
- Input: `metal_ORM.png` (R=AO, G=Rough, B=Met).  
  Output: `metal_ORM_PM.DDS` (R=Met, G=Rough, B=AO; adjusted).

### 5.6 Troubleshooting
- **Channel order:** Ensure input is ORM (AO/Rough/Met).
- **Adjustments not applying:** Check values >0.

---

## 6. DDC - Document Channel Compose

### 6.1 Overview
Composes DDS from channel-named files (e.g., `metallic.png` → _PM).

### 6.2 Inputs
- **Directory:** Folder with channel files (e.g., `ao.png`, `normal.png`).
- **Files:** Named by channel (see [9.3](#93-channel-mappings)).

### 6.3 Workflow
1. Set path.
2. Click; groups and composes.

### 6.4 Outputs
- **Directory:** Versioned (e.g., `ddc_output_V1`).
- **Files:** DDS per group (e.g., _PM.DDS).

### 6.5 Examples
- Inputs: `base_ao.png`, `base_metallic.png`, `base_roughness.png`.  
  Output: `base_PM.DDS`.

### 6.6 Troubleshooting
- **Missing channels:** Ensure all required for type (e.g., ao/metallic/roughness for _PM).

---

## 7. Additional UI Elements and Info Popups

### 7.1 DDS Suffix Export Preset Info Popup
- **Button:** "DDS Suffix Export Preset info".
- **Purpose:** Lists compression per suffix (e.g., _PM: BC1_UNORM).
- **Usage:** Click for quick reference.

### 7.2 ORM/ARM to PM Conversion Info Popup
- **Button:** "ORM/ARM to PM Info".
- **Purpose:** Explains swizzling (R=AO→Met, etc.).
- **Usage:** Click for details.

### 7.3 Close Popup Button
- **Button:** "OK" in popups.
- **Purpose:** Closes dialogs.

---

## 8. Troubleshooting and Best Practices

### 8.1 Common Errors
- **Invalid paths:** Use absolute paths.
- **Texconv fails:** Download latest version.
- **Image load errors:** Ensure files are valid TGA/PNG/DDS.

### 8.2 Performance Tips
- Process in batches; monitor console.
- Use PNG for inputs (faster than TGA).

### 8.3 Versioned Output Directories
- Prevents overwrites; increments (V1, V2, etc.).

### 8.4 Logging and Reports
- `report.txt` logs actions/errors per run.

---

## 9. Appendix

### 9.1 Full List of Supported Suffixes
| Suffix | Type | Input Context | Output Context | Notes |
|--------|------|--------------|---------------|-------|
| _NM | Normal Map | DDS decompose | DDS compose | DirectX normals; splits to R/G/B/A |
| _N | Normal Map (alias) | DDS decompose | DDS compose | Same as _NM |
| _PM | PBR Map | DDS decompose/compose | DDS compose | R=Met, G=Rough, B=AO; BC1_UNORM |
| _BM / _D | Base/Albedo Map | DDS decompose/compose | DDS compose | Alpha for opacity; BC3_UNORM |
| _MSK / _MSKCLOTH | Mask Map | DDS decompose/compose | DDS compose | RGB masks; BC1_UNORM |
| _GM | Emissive/Glow Map | DDS decompose | DDS compose (DDC) | RGBA emissive; BC3_UNORM |
| _BMA | Base with Alpha | DDS compose | DDS compose | Alphablending; BC3_UNORM |
| _CLEA | Skin Cleavage Map | DDS decompose | DDS compose | Special skin channels |
| _HMVY | Skin Hemovariant Map | DDS decompose | DDS compose | Special skin channels |
| _ORM | ORM Map | ORM conversion | _ORM_PM output | R=AO, G=Rough, B=Met |
| _ARM | ARM Map (alias) | ORM conversion | _ARM_PM output | Same as _ORM |
| _M | Metallic Map | ORM conversion | _M_PM output | Single metallic channel |

### 9.2 Compression Formats Table
| Format | Associated Suffixes | Notes |
|--------|---------------------|-------|
| BC1_UNORM | _PM, _MSK, _MSKCLOTH | Lossy; for PBR/masks |
| BC3_UNORM | _BM, _D, _NM, _N, _BMA, _CLEA, _HMVY, _GM | Allows alpha |

### 9.3 Channel Mappings
- _NM: R=X, G=Y (inverted for OpenGL), B=Z, A=Alpha.
- _PM: R=Metallic, G=Roughness, B=AO.
- DDC: ao → AO, metallic → Met, roughness → Rough, normal → _NM, emissive → _GM, base_color → _BM.

### 9.4 Changelog
- v3.6.42: Added OpenGL normal processing, channel adjustments, DDC operator.