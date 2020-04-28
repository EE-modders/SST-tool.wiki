# The Empire Earth SST file format

by zocker_160 and the help of the EE Community; special thanks to @Skies

the SST file consists of a SST header followed by one or more image files

---

**everything is encoded in litte-endian**

the header of the SST is 15 bytes long

## The Header (revision 0)

| Type    | Name                  | Description                                                     |     |
|:-------:|:---------------------:|:---------------------------------------------------------------:|:---:|
| u8      | SST revision          | `0x00`                                                          |     |
| u8      | number of resolutions | some images are stored with multiple resolutions, when > `0x01` | (1) |
| u8      | number of TGA tiles   | number of TGA tiles stored in the SST data block                | (2) |
| 3 bytes | placeholder           | always `0x00 0x00 0x00`                                         |     |
| u32     | x-resolution          | x-res of one tile                                               |     |
| u32     | y-resolution          | y-res of one tile                                               |     |
| u8      | unknown               | always `0x00`                                                   |     |

## The Header (revision 1)

| Type    | Name                  | Description                                                     |     |
|:-------:|:---------------------:|:---------------------------------------------------------------:|:---:|
| u8      | SST revision          | `0x01`                                                          |     |
| u8      | number of resolutions | some images are stored with multiple resolutions, when > `0x01` | (1) |
| u8      | number of DDS tiles   | number of DDS tiles stored in the SST data block                | (2) |
| 3 bytes | placeholder           | always `0x00 0x00 0x00`                                         |     |
| u32     | x-resolution          | x-res of one tile                                               |     |
| u32     | y-resolution          | y-res of one tile                                               |     |
| u8      | unknown               | `0x00`\| `0x04`\| `0x05`\| `0x07` \|`0x09`                      |     |

(1) some texture files store multiple resolutions of the same texture - the purpose of that is unknown

(2) **important:** not all images are stored the same way, one SST file might contain one in 24bit and one with 32bit
