## Key

What follows is a hierarchy of elements that comprise a .tmap file.

Types are enclosed in brackets, e.g. (Int32) represents a 32-bit integer.

Values are enclosed in braces, e.g. (string) {"Hello"} represents a string with a value of "Hello".

## File Structure

* .tmap
    * `TMAP`
        * `TMAPHEADER`
        * `TMAPCONTENT`
            * `ENTITY[]`
                * `PROPERTY[]`

## Structures used in file

```C#
struct TMAP
{
    TMAPHEADER Header;
    TMAPCONTENT Content;
}

struct TMAPHEADER
{
    // this is the magic number
    char[] Signature = { 'T', 'O', 'R', 'I', 'I', 'M', 'A', 'P' };
    int Version = 0x1;
    string Name;
    string Author;
    int PreviewSize; // size in bytes of preview image
    byte[PreviewSize] Preview; // PNG preview image
}

struct TMAPCONTENT
{
    ENTITY[] Entities;
}

struct ENTITY
{
    string Classname; // entity type
    VEC3 Position;
    AXISANGLE Rotation;
    VEC3 Scale;
    int NumberOfProperties;
    PROPERTY[NumberOfProperties] Properties; // k-v pairs that contain entity config
    uint Spawnflags; // entity spawn settings
}

struct PROPERTY
{
    string Name;
    string Value;
}

// used to define a rotation
struct AXISANGLE
{
    VEC3 Axis;
    float Angle;
}

struct VEC3
{
    float X;
    float Y;
    float Z;
}
```