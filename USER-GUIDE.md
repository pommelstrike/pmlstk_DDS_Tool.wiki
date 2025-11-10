# User Guide for Pommelstrike's DDS Tool Blender Addon

This comprehensive guide provides detailed instructions for using the Pommelstrike's DDS Tool, a Blender addon designed for decomposing DDS textures into channel-specific TGA files and composing TGA/PNG files back into DDS formats. It supports various texture types, channel adjustments, and conversions, particularly for game development workflows like those in Baldur's Gate 3 or Unreal Engine. The addon is accessible via the Properties panel in both Texture and Material contexts.

## Table of Contents

1. [Introduction](#1-introduction)
   1.1 [Purpose and Key Features](#11-purpose-and-key-features)
   1.2 [Supported Formats and Dependencies](#12-supported-formats-and-dependencies)
2. [Installation](#2-installation)
   1.1 [Prerequisites](#21-prerequisites)
   1.2 [Addon Installation Steps](#22-addon-installation-steps)
3. [Overview of Panels](#3-overview-of-panels)
   1.1 [Panel Locations](#31-panel-locations)
   1.2 [UI Elements and Properties](#32-ui-elements-and-properties)
4. [Decompose DDS Channels to TGA](#4-decompose-dds-channels-to-tga)
   1.1 [Description and Purpose](#41-description-and-purpose)
   1.2 [Input Requirements](#42-input-requirements)
   1.3 [Usage Steps with Examples](#43-usage-steps-with-examples)
   1.4 [Output Details](#44-output-details)
   1.5 [Technical Notes](#45-technical-notes)
5. [Compose DDS](#5-compose-dds)
   1.1 [Description and Purpose](#51-description-and-purpose)
   1.2 [Input Requirements](#52-input-requirements)
   1.3 [Usage Steps with Examples](#53-usage-steps-with-examples)
   1.4 [Output Details](#54-output-details)
   1.5 [Technical Notes](#55-technical-notes)
6. [UNREAL ENGINE SWIZZLER (ORM/ARM to PM)](#6-unreal-engine-swizzler-ormarm-to-pm)
   1.1 [Description and Purpose](#61-description-and-purpose)
   1.2 [Input Requirements](#62-input-requirements)
   1.3 [Usage Steps with Examples](#63-usage-steps-with-examples)
   1.4 [Output Details](#64-output-details)
   1.5 [Technical Notes](#65-technical-notes)
   1.6 [Buttons and Popups Related](#66-buttons-and-popups-related)
7. [DDC - Document Channel Compose](#7-ddc---document-channel-compose)
   1.1 [Description and Purpose](#71-description-and-purpose)
   1.2 [Input Requirements](#72-input-requirements)
   1.3 [Usage Steps with Examples](#73-usage-steps-with-examples)
   1.4 [Output Details](#74-output-details)
   1.5 [Technical Notes](#75-technical-notes)
8. [Additional Features](#8-additional-features)
   1.1 [Info Popups](#81-info-popups)
   1.2 [Channel Adjustments](#82-channel-adjustments)
   1.3 [External Links and Console Access](#83-external-links-and-console-access)
9. [Troubleshooting and Support](#9-troubleshooting-and-support)
   1.1 [Common Issues and Solutions](#91-common-issues-and-solutions)
   1.2 [Best Practices](#92-best-practices)
   1.3 [Support Resources](#93-support-resources)

---

## 1. Introduction

### 1.1 Purpose and Key Features
Pommelstrike's DDS Tool is a powerful Blender addon tailored for texture artists and game developers working with DDS (DirectDraw Surface) files. It streamlines the process of breaking down complex DDS textures into individual greyscale TGA channels for editing and recombining them into optimized DDS formats. Key features include:
- **Decomposition**: Split DDS files into TGA channels, with custom naming for easy identification.
- **Composition**: Reassemble TGA/PNG files into DDS with appropriate compression (e.g., BC1_UNORM for _PM textures).
- **Conversions**: Swizzle ORM/ARM textures to PM format with adjustable multipliers for Metallic, Roughness, and Ambient Occlusion (AO).
- **Channel-Based Compose**: Automatically detect and compose textures from channel-specific files (e.g., _metallic.png, _roughness.png).
- **Progress Tracking**: Built-in progress bars for batch operations, with debug logging to a report.txt file.
- **Flexibility**: Supports various suffixes like _NM, _PM, _BM, _MSK, _GM, _BMA, _MSKcloth, _CLEA, _HMVY, _ORM, _ARM, and _M, with special handling for skin textures and normal maps.
- **No Internet Required**: Fully offline tool, relying on local files and texconv.exe.

This tool is ideal for workflows involving texture optimization, modding (e.g., for Baldur's Gate 3), or preparing assets for engines like Unreal Engine.

### 1.2 Supported Formats and Dependencies
- **Input Formats**: DDS for decomposition; TGA and PNG for composition and conversions.
- **Output Formats**: TGA (greyscale) for decomposition; DDS for composition and conversions.
- **Dependencies**:
  - **texconv.exe**: A command-line tool from Microsoft's DirectXTex for DDS conversion. Default path is set to the Baldur's Gate 3 Toolkit directory (e.g., `C:\SteamLibrary\steamapps\common\Baldurs Gate 3 Toolkit\texconv.exe`). Download from the [DirectXTex GitHub releases](https://github.com/microsoft/DirectXTex/releases) if needed.
  - **Blender**: Version 4.1.1 or compatible.
- **Compression Formats**: Automatically applies based on suffix (see Table 1).
- **File Naming Conventions**: Inputs must end with specific suffixes (e.g., _NM.dds). Outputs preserve base names with added suffixes (e.g., base_PM.DDS).

| Suffix       | Compression Format | Notes |
|--------------|--------------------|-------|
| _PM          | BC1_UNORM          | RGB channels; efficient for PBR maps. |
| _MSK         | BC1_UNORM          | Mask textures. |
| _MSKcloth    | BC1_UNORM          | Cloth-specific masks. |
| _BM / _D     | BC3_UNORM          | Allows alpha blending for diffuse/albedo. |
| _NM / _N     | BC3_UNORM          | Normal maps with optional OpenGL inversion. |
| _BMA         | BC3_UNORM          | With alpha. |
| _CLEA / _HMVY| BC3_UNORM          | Skin textures. |
| _GM          | BC3_UNORM          | Emissive/glow maps. |

---

## 2. Installation

### 2.1 Prerequisites
- **Blender**: Ensure you have Blender 4.1.1 installed. The addon is compatible with this version.
- **texconv.exe**: Locate or download texconv.exe. If using Baldur's Gate 3, it's included in the Toolkit.
- **Permissions**: Ensure write access to input/output directories to avoid path errors.
- **No Special Hardware**: Runs on standard PCs, but large batches may benefit from more RAM/CPU.

### 2.2 Addon Installation Steps
1. Download the addon's `__init__.py` file (provided as the script).
2. In Blender, go to **Edit > Preferences > Add-ons**.
3. Click **Install...** and select the `__init__.py` file.
4. Enable the addon by checking the box next to "Pommelstrike's DDS Tool".
5. Restart Blender if prompted.
6. The panels will appear in the Properties window under Texture and Material tabs.

**Tip**: If texconv.exe is not at the default path, update the "Texconv Path" property in the panel to your custom location.

---

## 3. Overview of Panels

### 3.1 Panel Locations
The addon adds panels to:
- **Properties > Texture**: For texture-related operations.
- **Properties > Material**: Identical layout for material-focused workflows.
Both panels share the same functionality and are titled "Pommelstrike DDS COMPOSE/DECOMPOSE TOOL".

### 3.2 UI Elements and Properties
- **Buttons**:
  - DDS Suffix Export Preset info: Opens a popup listing compression formats.
  - Decompose DDS Channels to TGA: Splits DDS into TGA channels.
  - Compose DDS: Converts TGA/PNG to DDS.
  - UNREAL ENGINE SWIZZLER: Converts ORM/ARM to PM with adjustments.
  - ORM/ARM to PM Info: Popup explaining conversion.
  - DDC - Document Channel Compose: Composes from channel files.
- **Folders**:
  - Decompose Folder: Directory containing DDS files for splitting.
  - Compose Folder: Directory with TGA/PNG files for composing.
- **Adjustments** (in a boxed sub-panel):
  - Metallic Adjust: Multiplier (0.0-2.0, default 1.0).
  - Roughness Adjust: Multiplier (0.0-2.0, default 1.0).
  - AO Adjust: Multiplier (0.0-2.0, default 1.0).
- **Texconv Path**: File path to texconv.exe.
- **Links**: DirectXTex GitHub and Patreon.
- **Console Toggle**: Opens Blender's system console for debug output.

The UI uses word-wrapping for long text and organizes elements logically for ease of use.

---

## 4. Decompose DDS Channels to TGA

### 4.1 Description and Purpose
This operator splits DDS textures into individual greyscale TGA files, one per channel (R, G, B, A). It's useful for editing specific channels (e.g., isolating roughness in a PM texture) and supports custom mappings for skin textures and other types.

### 4.2 Input Requirements
- **Folder**: "Decompose Folder" – A directory containing DDS files (e.g., `C:\Textures\Input\`).
- **File Types**: DDS files only (e.g., `character_NM.dds`).
- **Suffixes**: Supports _NM/_N, _PM, _BM/_D, _GM, _BMA, _MSK, _MSKcloth, _CLEA, _HMVY. Files without matching suffixes are skipped.
- **Naming**: Base name + suffix (e.g., `texture_NM.dds`).
- **Resolution**: Any, but must be loadable in Blender.

### 4.3 Usage Steps with Examples
1. Set the "Decompose Folder" to a directory with DDS files.
2. Click "Decompose DDS Channels to TGA".
3. Monitor progress in the progress bar and console.
4. **Example**: Input folder contains `skin_HMVY.dds` (RGBA skin texture).
   - Outputs: `skin_L0_HMVY_Red_Hemo.tga`, `skin_L1_HMVY_Grn_Mela.tga`, etc. (based on HMVY mapping).
5. **Another Example**: `material_PM.dds` (RGB PM texture).
   - Outputs: `material_PM_R_Metallic.tga`, `material_PM_G_Roughness.tga`, `material_PM_B_Ambient_Occlusion.tga`.

### 4.4 Output Details
- **Directory**: Versioned subfolder (e.g., `split-output_V1`) in the input directory.
- **Files**: Greyscale TGA files (e.g., 1024x1024 resolution preserved).
- **Naming**: Base name + channel description (e.g., `base_Nrm_R.tga` for _NM).
- **Report**: `report.txt` logs processing details, including timestamps and errors.

### 4.5 Technical Notes
- **Channel Mapping**: See Table 2 for skin textures. For _NM, rearranges to [0, G, B, R] with optional G inversion for OpenGL normals.
- **Compression**: None applied; outputs are uncompressed TGA.
- **Duplicates**: Skipped with logging.
- **Errors**: Logged if files can't load (e.g., corrupted DDS); images removed from Blender after processing.

| Skin Suffix | R Channel | G Channel | B Channel | A Channel |
|-------------|-----------|-----------|-----------|-----------|
| HMVY        | L0_HMVY_Red_Hemo | L1_HMVY_Grn_Mela | L2_HMVY_Blu_Vein | L3_HMVY_Alpha_Yellow |
| CLEA        | L4_CLEA_Red_Cavity | L5_CLEA_Grn_Brows | L6_CLEA_Blu_Lips | A0_CLEA_Alpha |
| MSK         | L7_MSK_Red_horns_nail | L8_MSK_Grn_Pigment | L9_MSK_Blu_TearLip | N/A |

---

## 5. Compose DDS

### 5.1 Description and Purpose
Recombines TGA or PNG files into DDS format using texconv.exe, applying compression based on suffix. Ideal for batch-converting edited channels back to optimized DDS.

### 5.2 Input Requirements
- **Folder**: "Compose Folder" – Directory with TGA/PNG files (e.g., `C:\Textures\Compose\`).
- **File Types**: TGA or PNG (e.g., `texture_PM_R_Metallic.tga`).
- **Suffixes**: _PM, _MSK, _MSKcloth, _BM, _D, _NM, _N, _BMA, _CLEA, _HMVY.
- **Naming**: Base name + suffix (e.g., `model_PM.png`).
- **Duplicates**: Only unique base names processed; extras logged as skipped.

### 5.3 Usage Steps with Examples
1. Set "Compose Folder" to a directory with TGA/PNG files.
2. Adjust multipliers if needed (for _PM/_NM).
3. Click "Compose DDS".
4. **Example**: Inputs `armor_PM_R_Metallic.png`, `armor_PM_G_Roughness.png`, `armor_PM_B_Ambient_Occlusion.png`.
   - Output: `armor_PM.DDS` with adjusted channels (Metallic * 1.0, etc.).
5. **Another Example**: `wall_NM.png` (normal map).
   - Output: `wall_NM.DDS` with processed normal channels.

### 5.4 Output Details
- **Directory**: Versioned subfolder (e.g., `composed-dds_V1`).
- **Files**: DDS with compression (e.g., BC1_UNORM for _PM).
- **Naming**: Base name + suffix (e.g., `base_PM.DDS`).
- **Adjustments**: Applied to _PM (R/G/B multipliers) and _NM (normal processing).

### 5.5 Technical Notes
- **Processing**: Loads images, applies adjustments/processes normals, saves temp PNG, runs texconv.exe.
- **Compression**: See Table 1.
- **Temp Files**: Automatically cleaned up.
- **Errors**: Logged if texconv fails or paths invalid.

---

## 6. UNREAL ENGINE SWIZZLER (ORM/ARM to PM)

### 6.1 Description and Purpose
Converts ORM/ARM/M textures (R=AO, G=Roughness, B=Metallic) to PM format (R=Metallic, G=Roughness, B=AO) with adjustable multipliers, outputting DDS files. Renamed for clarity in Unreal workflows.

### 6.2 Input Requirements
- **Folder**: "Compose Folder" (reused from compose).
- **File Types**: TGA/PNG.
- **Suffixes**: _ORM, _ARM, _M, _D, _N (for conversions to _BM.DDS, _NM.DDS, _PM.DDS).
- **Naming**: Base + suffix (e.g., `metal_M.png`).

### 6.3 Usage Steps with Examples
1. Set "Compose Folder" and adjust multipliers (e.g., Metallic 1.2, Roughness 0.8, AO 1.0).
2. Click "UNREAL ENGINE SWIZZLER".
3. **Example**: Input `sword_ORM.png` (R=AO, G=Roughness, B=Metallic).
   - Output: `sword_ORM_PM.DDS` with channels swizzled and adjusted.

### 6.4 Output Details
- **Directory**: Versioned subfolder (e.g., `orm_to_pm_output_V1`).
- **Files**: DDS (BC1_UNORM for PM).
- **Naming**: Base + original suffix + _PM (e.g., `base_ORM_PM.DDS`).
- **Adjustments**: Multipliers applied to channels.

### 6.5 Technical Notes
- **Swizzling**: Reorders pixels (Metallic=R, Roughness=G, AO=B).
- **Dependencies**: texconv.exe for DDS output.
- **Errors**: Logged for load/save issues.

### 6.6 Buttons and Popups Related
- **ORM/ARM to PM Info**: Popup explaining R=AO/G=Roughness/B=Metallic to R=Metallic/G=Roughness/B=AO.

---

## 7. DDC - Document Channel Compose

### 7.1 Description and Purpose
Composes DDS from channel-specific files (e.g., _metallic.png) without suffixes, detecting by filename keywords. Supports _PM, _NM, _GM, _BM.

### 7.2 Input Requirements
- **Folder**: "Compose Folder".
- **File Types**: TGA/PNG.
- **Channel Keywords**: ao, metallic, roughness (for _PM); normal (for _NM); emissive (for _GM); base_color/albedo/etc. (for _BM).
- **Naming**: Base + _ + channel (e.g., `car_metallic.png`).

### 7.3 Usage Steps with Examples
1. Place channel files in "Compose Folder".
2. Click "DDC - Document Channel Compose".
3. **Example**: `house_ao.png`, `house_metallic.png`, `house_roughness.png`.
   - Output: `house_PM.DDS`.

### 7.4 Output Details
- **Directory**: Versioned subfolder (e.g., `ddc_output_V1`).
- **Files**: DDS with appropriate compression.
- **Naming**: Base + suffix (e.g., `base_PM.DDS`).

### 7.5 Technical Notes
- **Detection**: Case-insensitive keywords.
- **Fallbacks**: Loads internal Blender images if file data missing.

---

## 8. Additional Features

### 8.1 Info Popups
- **DDS Suffix Export Preset info**: Lists compression formats (Table 1).
- **ORM/ARM to PM Info**: Explains conversion details.

### 8.2 Channel Adjustments
- Multipliers (0.0-2.0) for Metallic, Roughness, AO; applied in conversions.

### 8.3 External Links and Console Access
- Links to DirectXTex GitHub and Patreon.
- Console toggle for viewing debug logs.

---

## 9. Troubleshooting and Support

### 9.1 Common Issues and Solutions
- **Invalid Path**: Ensure folders exist and are writable. Check console for errors.
- **Texconv Errors**: Verify path; reinstall if corrupted.
- **No Files Processed**: Confirm suffixes match (case-insensitive).
- **Large Files**: Monitor RAM; process in batches.
- **Warnings**: E.g., stderr from texconv logged as warnings.

### 9.2 Best Practices
- Use versioned folders to avoid overwrites.
- Test with small batches first.
- Back up originals before editing.
- For custom textures, ensure channel keywords are unique.

### 9.3 Support Resources
- View console for detailed logs.
- Join the free Patreon for updates: [https://www.patreon.com/pommelstrike](https://www.patreon.com/pommelstrike).
- Report issues via Patreon or GitHub.