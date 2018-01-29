The LSD: Dream Emulator `.LBD` file format is used to store level layout, models, and animations.

What follows is a description of the file format based on my attempts at reverse engineering it, as well as a document obtained from elzo_d.

**Please note that my reverse engineering of this file format is not yet complete.**

### Basic layout
An `LBD` file starts with 32 byte header, then the tile layout of the level, then any extra tiles the level uses, then an embedded `TMD` (Playstation 3D model) file that contains the 3D models of all of the tiles. Finally, it contains a file of unknown type with magic number `"MML"`, which contains _another_ file of unknown type with magic number `"MOM"`. I believe the `MOM` file contains animation data in the `TOD` format (a standardised Playstation animation file format).

In terms of how levels are arranged, it's a little bit odd. Levels consist of multiple `LBD` files (`M000.LBD`, `M001.LBD` and so on...) tiled together, each one defines a 20x20 tile area of the level, and they can either be stacked vertically (0 is bottom, 1 is on top, then 2 etc.) or horizontally.

Horizontally tiled levels are tiled like so:
```
+---+---+---+
| 5 | 6 | 7 |
+-+-+-+-+-+-+
  | 3 | 4 |
+-+-+-+-+-+-+
| 0 | 1 | 2 |
+---+---+---+
```
But I could not find any difference between a vertical or a horizontal layout in the `LBD` files themselves which leads me to believe that it was hardcoded in the game.

Another interesting thing to note is that `LBD` files are sometimes placed in folders within the level, as a sort of overflow. Additionally, the biggest level is the Natural World, with exactly 255 `LBD` files.

Here is the layout of an `LBD` file:
```C
struct LBDFile
{
    LBDHeader Header;
    LBDTile TileLayout[Header.TileWidth * Header.TileHeight];
    LBDTile ExtraTiles[Header.NumberOfExtraTiles];
    TMDFile Tiles;
    MMLFile MML;
};
```
The `TMD` file format is well documented, so it won't be covered here.

### Header
The `LBD` header is 32 bytes long. The layout is as follows:
```C
struct LBDHeader
{
    uint16_t Version; // this is always 0x1
    uint16_t HasMML; // 1 if this LBD has an MML file, 0 otherwise
    uint32_t AddressOffset; // always 0x18, this gets added to some other memory offsets (not sure why)
    uint32_t TilesTMDOffset; // the offset to the tiles TMD (note: the actual offset is TilesTMDOffset + AddressOffset)
    uint32_t TilesTMDLength; // the length of the tiles TMD in bytes
    // the offset to the MML file (note: this one doesn't use AddressOffset, 
    // also note: if MML file not present then this points out of bounds)
    uint32_t MMLOffset; 
    uint32_t MMLLength; // length of the MML in bytes, 0 if MML not present
    uint16_t UnknownValue; // this is 0x4C in EVERY file, but it doesn't seem to do anything?
    uint16_t NumberOfExtraTiles;
    uint16_t TileWidth; // width of the LBD in tiles, it's 0x14 (20) for every LBD
    uint16_t TileHeight; // height of the LBD in tiles, again 0x14 for every LBD
};
```

### Tiles
It gets a bit fuzzy here... An `LBD` tile is 12 bytes long.
```C
struct LBDTile
{
    uint8_t DrawTile; // 1 makes tile visible, otherwise 0
    uint8_t UnknownFlag; // 0 or 1
    uint16_t TileType; // corresponds with objects in tile TMD
    uint8_t FootstepSoundAndCollision; // could be bitflags?
    uint8_t TileDirection; // 0 normal, 1 rot 90deg, 2 rot 180deg, 3 rot 270deg
    int16_t TileHeight; // signed 2s complement tile height value
    uint16_t ExtraTileOffset; // offset to extra tile to draw on this tile (don't forget to add AddressOffset)
    uint16_t AlwaysZero; // always 0x0 (?)
};
```

### `MML` file
```C
struct MMLFile
{
    uint32_t ID; // always 0x4D4D4C20, "MML "
    uint32_t NumberOfMOMs;
    uint32_t MOMOffsets[NumberOfMOMs]; // offsets to MOMs from top of MML
    MOMFile MOMs[NumberOfMOMs];
};
```

### `MOM` file
```C
struct MOMFile
{
    uint32_t ID; // always 0x4D4F4D20, "MOM "
    uint32_t MOMLength; // length of the file in bytes
    uint32_t TMDOffset; // offset to TMD from top of MOM
    MOSFile MOS;
    TMDFile TMD;
};
```

### `MOS` file
This is getting out of hand...
```C
struct MOSFile
{
    uint32_t ID; // always 0x4D4F5320, "MOS "
    uint32_t NumberOfTODs; // number of TOD animation files
    uint32_t TODOffsets[NumberOfTODs]; // offsets to TOD files (from top of MOS)
    TODFile TODs[NumberOfTODs];
};
```

### `TOD` file
I wish I were joking...
```C
struct TODFile
{
    
};
```