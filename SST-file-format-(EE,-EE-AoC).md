# The Empire Earth SST file format

by zocker_160 and the help of the EE Community; special thanks to @Skies


the SST file consists of a SST header followed by one or more TGA encoded files

the header of the SST is 15 bytes long

the header of the TGA is 18 bytes long

---

**everything is encoded in litte-endian**
 
## The Header

| Type | Name | Description ||
| :---: | :---: | :---: | :-: |
| u8 | delimiter | always `0x00` |
| u8 | number of resolutions | some images are stored with multiple resolutions, when > `0x01` | (1)
| u8 | number of tga images | number of tga images stored in the SST data block | (2)
| 3 bytes | placeholder | always `0x00 0x00 0x00` |
| u32 | x-resolution | x-res of one tile |
| u32 | y-resolution | y-res of one tile |
| u8 | delimiter | always `0x00` |

(1) some texture files store multiple resolutions of the same texture - the purpose of that unknown

(2) **important:** not all images are stored the same way, one SST file might contain one TGA in 24bit and one with 32bit
