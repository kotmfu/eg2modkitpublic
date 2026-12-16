# Islands (`envs\<lair>.pc`)

Part of the [file format reference](../REFERENCE.md): [4.23 Islands (`envs\<lair>.pc`)](../REFERENCE.md#423-islands-envslairpc).

A compressed container. Its `RSFL` lists build sections (`.sky`, `.asr` physics, `.lit`, `.snd`, `.nav`, `.cut`,
`.ent`, `.pfx` effects, `VehiclesData.asr`). These offsets don't index the payload, so chunks can change size.

`INST` (version 18):

```
[18][0][n]  n x 64-byte instances: f32 position x3, 3x3 rotation*scale as 12 half floats (pad per row),
  u32 tag @60 (bits 0-23 mesh-row index, bits 27-31 layer class)
u32 mesh-row count + 64-byte mesh rows ([instance count][draw count][first draw]...)
u32 draw-row count + 64-byte draw rows ([material hash]..., lod_from/lod_to as distance×128,
  decode_min @40, decode_scale @52)
culling trees: u32 tree count; tree 0 = u32 nodes, u32 internal-node count, 128-byte nodes
  (6 x 4 f32 child boxes, 4 refs index<<8|kind (0 node, 1 instance, 0 = empty), 16 zero bytes)
```

Each instance is one leaf. Instanced geometry lives in the embedded file `inst (static)`: `[u32 verts][u32
indices][u32 instances]`, 24-byte vertices (u16 x3 position = decode_min + q/65535 x decode_scale, half2 UV @8,
UV2 @12, normal 10:10:10 @16), u16 indices. `NAV1` holds no navmesh (constant 21-byte stub); the real mesh is `ARNM`.

The sky uses ordinary textures (`specialfx\skybox\skybox_island_1.tga`, `specialfx\fog\fog_island_1.tga`). `FOG `
(183 bytes) holds f32 tint RGBA @21, start @37, end @41, haze RGB @126 (the blue over the island) and scatter RGB
@150, plus the fog texture path and its KeyHash (`Fog_Arctic_1` / `Fog_Island_1`). `PHEN` is a standalone physics
mesh for ragdolls; minions walk on the lair grid.
