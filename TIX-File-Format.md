The LSD: Dream Emulator `.TIX` file format appears to be some kind of archive for Playstation texture files (`.TIM`).

What follows is a a description of the file format based on my attempts at reverse engineering it.

### Basic Layout
A `TIX` file appears to be divided into chunks containing a number of embedded `TIM` files. The chunks don't appear to have any limits on length (number of `TIM` files) but they do seem to be aligned somehow, as at the end of a chunk there is empty data until the next chunk. Each 'stage' (Bright Moon Cottage, Kyoto, Violence District etc) has 4 `TIX` files, (`TEXA.TIX` through `TEXD.TIX`) for all of the different texture sets.

```C
struct TIXFile
{
    TIXHeader Header;
    TIXChunk Chunks[Header.NumberOfChunks];
};
```

### Header
The `TIX` header is 2048 bytes long, and has the following format:
```C
struct TIXHeader
{
    uint32_t NumberOfChunks; // number of chunks in the file
    uint32_t ChunkOffsets[NumberOfChunks]; // chunk offsets from file start
    uint32_t ChunkLengths[NumberOfChunks]; // chunk lengths (in bytes)
};
```
Any remaining space of the 2048 bytes is filled with empty data (zeros). There were no `TIX` files with headers anywhere near the full 2048 bytes so I'm not sure what would happen if the header overflowed.
Due to the length of the header, the first chunk will always be at offset `0x800`.

### Chunks
I couldn't figure out a pattern for the length of a `TIX` chunk, and chunks that do not fill their allocated 'space' leave the rest empty, so when reading the file it would probably be best to jump to the `TIM` offset, read a `TIM`, then jump to the next offset, until you reach the given number of `TIM`s -- then jump to the next chunk without dealing with the empty data.
```C
struct TIXChunk
{
    uint32_t NumberOfTIMs; // the number of TIMs in this chunk
    uint32_t TIMOffsets[NumberOfTIMs]; // TIM offsets from the top of this chunk
    TIM TIMs[NumberOfTIMs];
};
```
The `TIM` file format is well documented, so loading it is left as an exercise to the reader.