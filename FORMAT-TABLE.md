# pommelstrike's DDS Tool – Texture Processing Reference

Input files can be either PNG or TGA format. All suffixes are processed case-insensitively.
## Which button to use?

- You already have final BG3 suffixes (_PM _NM _BM _MSK _GM _CLEA _HMVY etc.) → **Compose DDS**  
- You have Unreal packed files (_orm _arm _m _d _n _gm) → **UNREAL ENGINE SWIZZLER**  
- You have separate loose channels ( SKETCHFAB, Substance Painter, FAB.com, etc) (_Metallic _Roughness _AO _Normal _BaseColor _Emissive etc.) → **DDC – Document Channel Compose**

## 1. Compose DDS Button (single-file direct conversion)

This button directly converts any single TGA/PNG file that ends with one of the supported BG3 suffixes into the corresponding DDS file using the correct compression preset.

| Example Input Filename      | Accepted Input Suffix          | Output Filename Example     | Compression   |
|-----------------------------|--------------------------------|-----------------------------|---------------|
| ShrekPants_PM               | _PM                            | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_MSK              | _MSK                           | ShrekPants_MSK.DDS          | BC1_UNORM     |
| ShrekPants_MSKCLOTH         | _MSKCLOTH                      | ShrekPants_MSKCLOTH.DDS     | BC1_UNORM     |
| ShrekPants_BM               | _BM                            | ShrekPants_BM.DDS           | BC3_UNORM     |
| ShrekPants_D                | _D                             | ShrekPants_D.DDS            | BC3_UNORM     |
| ShrekPants_NM               | _NM or _N                      | ShrekPants_NM.DDS           | BC3_UNORM     |
| ShrekPants_BMA              | _BMA                           | ShrekPants_BMA.DDS          | BC3_UNORM     |
| ShrekPants_GM               | _GM                            | ShrekPants_GM.DDS           | BC4_UNORM     |
| Farquaad_Head_CLEA          | _CLEA                          | Farquaad_Head_CLEA.DDS      | BC3_UNORM     |
| Farquaad_Head_HMVY          | _HMVY                          | Farquaad_Head_HMVY.DDS      | BC3_UNORM     |

## 2. UNREAL ENGINE SWIZZLER Button

This button is designed for Unreal Engine exports. It automatically swizzles channels and applies Metallic/Roughness/AO multipliers where required.

| Example Input Filename      | Accepted Input Suffix          | Output Filename Example     | Compression   |
|-----------------------------|--------------------------------|-----------------------------|---------------|
| ShrekPants_orm              | _orm                           | ShrekPants_ORM_PM.DDS       | BC1_UNORM     |
| ShrekPants_arm              | _arm                           | ShrekPants_ARM_PM.DDS       | BC1_UNORM     |
| ShrekPants_m                | _m                             | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_d                | _d                             | ShrekPants_BM.DDS           | BC3_UNORM     |
| ShrekPants_n                | _n                             | ShrekPants_NM.DDS           | BC3_UNORM     |
| ShrekPants_gm               | _gm                            | ShrekPants_GM.DDS           | BC4_UNORM     |

## 3. DDC – Document Channel Compose Button (loose separate channels)

This button groups all files that share the same base name and automatically packs them into the correct BG3 DDS files.  
A _PM.DDS file is only created when Metallic + Roughness + AO channels are all present.

| Example Input Filename      | Alternative Input Suffix                                                  | MaterialResource Group | Output Filename Example     | Compression   |
|-----------------------------|---------------------------------------------------------------------------|------------------------|-----------------------------|---------------|
| ShrekPants_BaseColor        | _albedo _basecolor _base_color _diffuse                                   | basecolor              | ShrekPants_BM.DDS           | BC3_UNORM     |
| ShrekPants_Metallic         | _metallic _metalness _metal _m                                            | physical map           | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_Roughness        | _roughness _rough _r                                                      | physical map           | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_AO               | _ao _ambient_occlusion _ambientocclusion _occlusion _lightmap _diffuseintensity _mixed_ao | physical map           | ShrekPants_PM.DDS           | BC1_UNORM     |
| ShrekPants_Normal           | _normal _normal_opengl _nrm _normalmap _clearcoatnormalmap                 | normal map             | ShrekPants_NM.DDS           | BC3_UNORM     |
| ShrekPants_Emissive         | _emissive _emission _emit                                                 | glow map               | ShrekPants_GM.DDS           | BC4_UNORM     |

