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

```
struct TMAP
{
    TMAPHEADER Header;
    TMAPCONTENT Content;
}
```

* `struct TMAP`
    * `Header (TMAPHEADER)`
    * `Content (TMAPCONTENT)`
* `struct TMAPHEADER`
    * `Signature (char[]) { 'T', 'O', 'R', 'I', 'I', 'M', 'A', 'P' }`
    * `Version (Int32) {0x1}`
    * `Name (string)`
    * `Author (string)`
    * `PreviewSize (Int32) // length in bytes of the preview picture`
    * `Preview (byte[PreviewSize]) // a PNG image that is the level preview picture`
* `struct ENTITY`
    * `Classname (string) // the type of entity this is`
    * `Position (VEC3)`
    * `Rotation (AXISANGLE)`
    * `Scale (VEC3)`
    * `NumberOfProperties (Int32)`
    * `Properties (PROPERTY[NumberOfProperties]) // simple k-v pairs that define data about an entity`
    * `Spawnflags (UInt32) // a set of flags that change entity properties`
* `struct PROPERTY`
    * `Name (string)`
    * `Value (string)`
* `struct AXISANGLE // https://en.wikipedia.org/wiki/Axis–angle_representation`
    * `Axis (VEC3)`
    * `Angle (float)`
* `struct VEC3 // 3-dimensional vector`
    * `X (float)`
    * `Y (float)`
    * `Z (float)`