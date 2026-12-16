# Materials (`MARE`)

Part of the [file format reference](../REFERENCE.md): [4.8 Materials (`MARE`)](../REFERENCE.md#48-materials-mare).

```
u32 0x33, u32 0, u32 count, u32 3, u32 n
n x 1028-byte blocks (256 x (u16, u16) facing-ratio curve samples after a table hash)
count x [u32 material hash][u32 len][len bytes]
```

Furniture material records take 342 bytes, with texture hashes at +12/+16/+20 (colour, normal, metal). The material
hash matches the h31 of no known name. Packages share materials, and `misc\common.asr` holds 962. A `MARE` with
`n = 0` is valid. Albedo alpha is roughness. Body +16/+20 are transparency and self-illumination; +44 render pass
(0 opaque, 1/2 transparent); +48 material model 0-5; +76 water; +286 flags (`0x1` decal, `0x8`/`0x20` graphs,
`0x40` slope).
