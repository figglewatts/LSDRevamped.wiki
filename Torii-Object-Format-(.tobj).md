## Key

What follows is a hierarchy of elements that comprise a .tobj file.

Types are enclosed in brackets, e.g. (Int32) represents a 32-bit integer.

Values are enclosed in braces, e.g. (string) {"Hello"} represents a string with a value of "Hello".


## File Structure

* .tobj
    * `TOBJHEADER`
    * `TOBJ`


## Structures used in file

```C#
* `Signature (char[]) {"TORIIOBJ"}`
        * `Version (Int32) {0x1}`

struct TOBJHEADER
{
    char[] Signature = "TORIIOBJ"; // magic number
    int Version = 0x1;
}

struct TOBJ
{
    string ObjectFile; // the full OBJ file
    string ObjectTexture; // path to model texture
    int NumberOfObjects;
    int MaxAnimationID; // highest animation ID (for creating new IDs)
    int NumberOfAnimations;
    TANIM[NumberOfAnimations] Animations;
}

struct TANIM
{
    string Name;
    int ID;
    float MaxValue; // length of anim in secs
    int MaxKeyframeID; // used for creating new IDs
    int NumberOfKeyframes;
    TKEYFRAME[NumberOfKeyframes] Keyframes;
}

struct TKEYFRAME
{
    int ID;
    float Value; // where on the timeline it is
    OBJSTATE[NumberOfObjects] ObjStates; // state of objects at this keyframe
}

struct OBJSTATE
{
    VEC3 Position;
    QUATERNION Rotation;
    VEC3 Scale;
}

struct QUATERNION
{
    float X;
    float Y;
    float Z;
    floaw W;
}

struct VEC3
{
    float X;
    float Y;
    float Z;
}
```