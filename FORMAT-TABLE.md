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
| ShrekPants_GM               | _GM                            | ShrekPants_GM.DDS           | BC4_UNORM     |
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

| Example Input Filename(s)                          | Alternative Input Suffix(es) (case-insensitive)                                                                                            | Output Filename Example   | Compression   |
|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|---------------|
| ShrekPants_Metallic<br>ShrekPants_Roughness<br>ShrekPants_AO | Metallic: _metallic, _metalness, _metal, _m; Roughness: _roughness, _rough, _r; AO: _ao, _ambient_occlusion, _ambientocclusion, _occlusion, _lightmap, _mixed_ao, _diffuseintensity | ShrekPants_PM.DDS         | BC1_UNORM     |
| ShrekPants_Normal                                  | _normal, _normal_opengl, _nrm, _normalmap, _clearcoatnormalmap                                                                          | ShrekPants_NM.DDS         | BC3_UNORM     |
| ShrekPants_Emissive                                | _emissive, _emission, _emit                                                                                                              | ShrekPants_GM.DDS         | BC4_UNORM     |
| ShrekPants_BaseColor                               | _albedo, _basecolor, _base_color, _diffuse                                                                                               | ShrekPants_BM.DDS         | BC3_UNORM     |

## Summary – Which button to use

- Files already ending in _PM, _NM, _BM, _MSK, _MSKCLOTH, _D, _N, _BMA, _GM, _CLEA, _HMVY → **Compose DDS**  
- Unreal packed files ending in _orm, _arm, _m, _d, _n → **UNREAL ENGINE SWIZZLER**  
- Separate individual channels (_Metallic, _Roughness, _AO, _Normal, _BaseColor, _Emissive, etc.) → **DDC – Document Channel Compose**