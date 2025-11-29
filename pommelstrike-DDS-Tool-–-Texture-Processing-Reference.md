# pommelstrike's DDS Tool – Texture Processing Reference

Input files can be either PNG or TGA format. **All suffixes are processed case-insensitively.**

## Which button to use?

| Your textures are…                                      | Use this button                  |
|----------------------------------------------------------|----------------------------------|
| Already named with BG3 suffixes **or** common alternatives (_Albedo → _BM, _Normal → _NM, _Physical → _PM, etc.) | **Compose DDS**                  |
| Unreal Engine packed textures (_orm, _arm, _m, _d, _n, _gm) | **UNREAL ENGINE SWIZZLER**       |
| Separate individual channel files (Substance Painter, Sketchfab, FAB, etc.) | **DDC – Document Channel Compose** |

## 1. Compose DDS Button (single-file direct conversion)

Supports standard BG3 suffixes as well as the most common alternative naming conventions from other software.  
_Albedo → _BM (alpha preserved) · _Normal → _NM (auto normal fix) · _Physical → _PM (swizzled + multipliers)

| Example Input Filename     | Accepted Input Suffix          | Output Filename Example      | Compression |
|----------------------------|--------------------------------|------------------------------|-------------|
| Farquaad_Head_CLEA         | _CLEA                          | Farquaad_Head_CLEA.DDS       | BC3_UNORM   |
| Farquaad_Head_HMVY         | _HMVY                          | Farquaad_Head_HMVY.DDS       | BC3_UNORM   |
| ShrekPants_Albedo          | _Albedo                        | ShrekPants_BM.DDS            | BC3_UNORM   |
| ShrekPants_BM              | _BM                            | ShrekPants_BM.DDS            | BC3_UNORM   |
| ShrekPants_BMA             | _BMA                           | ShrekPants_BMA.DDS           | BC3_UNORM   |
| ShrekPants_D               | _D                             | ShrekPants_D.DDS             | BC3_UNORM   |
| ShrekPants_GM              | _GM                            | ShrekPants_GM.DDS            | BC4_UNORM   |
| ShrekPants_MSK             | _MSK                           | ShrekPants_MSK.DDS           | BC1_UNORM   |
| ShrekPants_MSKCLOTH        | _MSKCLOTH                      | ShrekPants_MSKCLOTH.DDS      | BC1_UNORM   |
| ShrekPants_Normal          | _Normal                        | ShrekPants_NM.DDS            | BC3_UNORM   |
| ShrekPants_NM              | _NM, _N                        | ShrekPants_NM.DDS            | BC3_UNORM   |
| ShrekPants_Physical        | _Physical                      | ShrekPants_PM.DDS            | BC1_UNORM   |
| ShrekPants_PM              | _PM                            | ShrekPants_PM.DDS            | BC1_UNORM   |

## 2. UNREAL ENGINE SWIZZLER Button

Dedicated conversion path for Unreal Engine packed textures. Applies correct channel swizzling and user-defined multipliers.

| Example Input Filename | Accepted Input Suffix | Output Filename Example    | Compression |
|------------------------|-----------------------|----------------------------|-------------|
| ShrekPants_arm         | _arm                  | ShrekPants_ARM_PM.DDS      | BC1_UNORM   |
| ShrekPants_d           | _d                    | ShrekPants_BM.DDS          | BC3_UNORM   |
| ShrekPants_gm          | _gm                   | ShrekPants_GM.DDS          | BC4_UNORM   |
| ShrekPants_m           | _m                    | ShrekPants_PM.DDS          | BC1_UNORM   |
| ShrekPants_n           | _n                    | ShrekPants_NM.DDS          | BC3_UNORM   |
| ShrekPants_orm         | _orm                  | ShrekPants_ORM_PM.DDS      | BC1_UNORM   |

## 3. DDC – Document Channel Compose Button (loose separate channels)

Automatically combines individually exported channels that share the same base name into the correct BG3 DDS files.  
A _PM.DDS is only generated when Metallic + Roughness + AO are all present.

| Example Input Filename   | Alternative Input Suffix                                      | MaterialResource Group | Output Filename Example | Compression |
|--------------------------|---------------------------------------------------------------|------------------------|-------------------------|-------------|
| ShrekPants_BaseColor     | _albedo _basecolor _base_color _diffuse _Albedo               | Base Color             | ShrekPants_BM.DDS       | BC3_UNORM   |
| ShrekPants_Emissive      | _emissive _emission _emit                                     | Glow / Emissive        | ShrekPants_GM.DDS       | BC4_UNORM   |
| ShrekPants_Normal        | _normal _normal_opengl _nrm _normalmap _clearcoatnormalmap _Normal | Normal Map             | ShrekPants_NM.DDS       | BC3_UNORM   |
| ShrekPants_AO            | _ao _ambient_occlusion _ambientocclusion _occlusion _lightmap _diffuseintensity _mixed_ao | Physical Map           | ShrekPants_PM.DDS       | BC1_UNORM   |
| ShrekPants_Metallic      | _metallic _metalness _metal _m                                | Physical Map           | ShrekPants_PM.DDS       | BC1_UNORM   |
| ShrekPants_Roughness     | _roughness _rough _r                                          | Physical Map           | ShrekPants_PM.DDS       | BC1_UNORM   |