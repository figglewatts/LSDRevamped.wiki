## Key

What follows is a hierarchy of elements that comprise a .tobj file.

Types are enclosed in brackets, e.g. (Int32) represents a 32-bit integer.

Values are enclosed in braces, e.g. (string) {"Hello"} represents a string with a value of "Hello".


## File Structure

* .tobj
    * Header
        * `Signature (char[]) {"TORIIOBJ"}`
        * `Version (Int32) {0x1}`
    * Content
        * `ToriiObject (TOBJ)`


## Structures used in file

* `struct TOBJ`
    * `ObjectFile (string)`
    * `ObjectTexture (string)`
    * `NumberOfObjects (Int32)`
    * `MaxAnimationID (Int32) // the highest animation ID (for creating new animation IDs)`
    * `NumberOfAnimations (Int32)`
    * `Animations (TANIM[])`
* `struct TANIM`
    * `Name (string)`
    * `ID (Int32)`
    * `MaxValue (float) // the length of the animation in seconds`
    * `MaxKeyframeID (Int32) // see MaxAnimationID, but for keyframes instead`
    * `NumberOfKeyframes (Int32)`
    * `Keyframes (TKEYFRAME[])`
* `struct TKEYFRAME`
    * `ID (Int32)`
    * `Value (float)`
    * `ObjStates (OBJSTATE[])`
* `struct OBJSTATE`
    * `Position (Vector3)`
    * `Rotation (Quaternion)`
    * `Scale (Vector3)`
* `struct Vector3`
    * `X (float)`
    * `Y (float)`
    * `Z (float)`
* `struct Quaternion`
    * `X (float)`
    * `Y (float)`
    * `Z (float)`
    * `W (float)`