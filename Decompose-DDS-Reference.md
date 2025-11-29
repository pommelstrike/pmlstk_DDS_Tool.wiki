```markdown
# pommelstrike's DDS Tool – Decompose DDS Reference

**Decompose DDS Channels to TGA** button  
Processes every `.DDS` file in the selected folder and splits it into editable grayscale TGA files according to its suffix.

- Outputs go into a safe versioned subfolder: `split-output_V1`, `split-output_V2`, etc. (never overwrites)
- A detailed `report.txt` is created in the output folder containing:
  - Full DDS header metadata for every file (compression format, resolution, mipmap count, DX10 header yes/no)
  - Processing decisions (e.g. normal map OpenGL/DirectX auto-detection result)
  - Success / skip / error log

All suffixes are detected **case-insensitively**.

## Decompose Output Reference Table

| Example Input Filename       | Detected Suffix/Key | Material Resource Group | Output TGA Files                                                                                  | Notes                                                                                  |
|------------------------------|---------------------|-------------------------|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| Character_Body_PM.DDS        | _PM                 | Physical Map            | `{base}_PM_R_Metallic.tga`<br>`{base}_PM_G_Roughness.tga`<br>`{base}_PM_B_Ambient_Occlusion.tga`<br>`{base}_PM_A_Alpha.tga` | Alpha channel is now exported (new in v3.6+)                                           |
| Character_Body_NM.DDS        | _NM or _N           | Normal Map              | `{base}_Nrm_R.tga`<br>`{base}_Nrm_G.tga`<br>`{base}_Nrm_B.tga`<br>`{base}_Nrm_A.tga`             |                                                                                        |
| Character_Body_BM.DDS        | _BM or _D           | Base Color / Opacity    | `{base}_BM_A_Opacity.tga`                                                                         | Only alpha channel → grayscale opacity map                                             |
| Character_Body_GM.DDS        | _GM                 | Glow / Emissive         | `{base}_GM_Intensity.tga`                                                                         | BC4 single-channel → red only (correct intensity map)                                  |
| Character_Cloth_MSKCLOTH.DDS | _MSKCLOTH           | Tint Mask (Cloth)       | `{base}_MSKcloth_R.tga`<br>`{base}_MSKcloth_G.tga`<br>`{base}_MSKcloth_B.tga`                     |                                                                                        |
| Head_HMVY.DDS                | HMVY                | Character Skin          | `{base}_L0_HMVY_Red_Hemo.tga`<br>`{base}_L1_HMVY_Grn_Mela.tga`<br>`{base}_L2_HMVY_Blu_Vein.tga`<br>`{base}_L3_HMVY_Alpha_Yellow.tga` | Standard BG3 skin mapping                                                              |
| Head_CLEA.DDS                | CLEA                | Character Skin          | `{base}_L4_CLEA_Red_Cavity.tga`<br>`{base}_L5_CLEA_Grn_Brows.tga`<br>`{base}_L6_CLEA_Blu_Lips.tga`<br>`{base}_A0_CLEA_Alpha.tga`       | Standard BG3 skin mapping                                                              |
| Head_MSK.DDS                 | MSK                 | Tint Mask (Skin)        | `{base}_L7_MSK_Red_horns_nail.tga`<br>`{base}_L8_MSK_Grn_Pigment.tga`<br>`{base}_L9_MSK_Blu_TearLip.tga` | Standard BG3 skin mask mapping                                                         |
| Anything_BMA.DDS             | _BMA                | Blend Mask              | Falls back to generic R/G/B/A split (rarely used)                                                 | No custom naming — will create generic channel files if needed                         |
| Anything_MSK.DDS             | _MSK (non-cloth)    | Tint Mask               | Treated as generic (or skipped if no mapping)                                                     | Usually cloth uses _MSKCLOTH — non-cloth _MSK is rare                                   |

### Generic / Unknown Suffix Behavior
If the file has no recognized suffix, it is **skipped** and logged in `report.txt` with:
```
Skipped {base}: No naming mapping defined
```
This prevents accidental processing of non-texture DDS files (cubemaps, etc.).

### Example report.txt entry (real output)
```
Decompose started at 2025-11-28 14:22:37
File: Character_Body_PM.DDS | Format: BC1_UNORM | Resolution: 4096x4096 | MipMaps: 13 | DX10 Header: No
Processed Character_Body_PM: Decomposed PM channels + Alpha
File: Character_Body_NM.DDS | Format: BC3_UNORM | Resolution: 4096x4096 | MipMaps: 13 | DX10 Header: No
Character_Body_NM.DDS: OpenGL auto-detected (avg green 0.678) - green channel inverted
Processed Character_Body_NM: Decomposed NM channels
```

Ready to copy-paste as a new wiki page (e.g. **Decompose-Reference.md**) alongside your main Texture Processing Reference.
```

Perfect standalone page — clean, professional, and matches the exact style/tone of your compose wiki page.