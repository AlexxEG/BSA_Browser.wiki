# v105
**Game(s): Skyrim Special Edition**

# v104
**Game(s): Fallout 3, Fallout New Vegas, Skyrim Legendary Edition**

# v103
**Game(s): Oblivion**

# v100
**Game(s): Morrowind**

### Structure
|Name             |Type                   |Required          |Info                                                                     |
|-----------------|:---------------------:|:----------------:|-------------------------------------------------------------------------|
|Magic/Version    |Int32                  |:heavy_check_mark:|0x00000100 (Version 100)                                                 |
|Hash Table Offset|UInt32                 |:heavy_check_mark:|Offset to hash table start relative to end of header.                    |
|File Count       |UInt32                 |:heavy_check_mark:|Number of files inside archive.                                          |
|File Record Table|File Record[File Count]|:heavy_check_mark:|File Record:<br/>> UInt32 - File Size<br/>> UInt32 - File Offset (Relative to Raw Data Start)|
|Name Offset Table|UInt32[File Count]     |:x:               |Array of offsets pointing to file names, relative to start of name table.|
|Name Table       |String[File Count]     |:x:               |Array of strings representing file names.                                |
|Hash Table       |UInt64[File Count]     |:heavy_check_mark:|Array of unsigned 64-bit integers representing hashed file names.        |
|Raw Data         |Byte[File Count][]     |:heavy_check_mark:|All file data stored.                                                    |

### Ordering

File Records, Name Offsets, and Hashes must be in the same order. The first File Record is associated with the first Name Offset which is associated with the first Hash... and this continues for all other assets.

|Section                                               |Required          |Ordering Scheme                                            |
|------------------------------------------------------|:----------------:|-----------------------------------------------------------|
|File Record Table<br/>Name Offset Table<br/>Hash Table|:heavy_check_mark:|First four bytes of the hash, then last four bytes of the hash; all least to greatest.|
|Raw Data                                              |:x:               |Alphanumerically (a-z) based on file name (including path).|

### Hashing Algorithm

Courtesy of [RobinHood](https://en.uesp.net/wiki/User:RobinHood70) from the [UESP Wiki](https://en.uesp.net/wiki/Morrowind_Mod:BSA_File_Format#C.23).
```csharp
using System;

...

private static uint RotateRight(uint value, int numBits) => value << (32 - numBits) | value >> numBits;

public static ulong GetHash(string name)
{
    name = name.ToLowerInvariant();
    int midPoint = name.Length >> 1;

    var low = new byte[4];
    for (int i = 0; i < midPoint; i++)
    {
        low[i & 3] ^= (byte)name[i];
    }

    uint high = 0;
    for (int i = midPoint; i < name.Length; i++)
    {
        var temp = (uint)name[i] << (((i - midPoint) & 3) << 3);
        high = RotateRight(high ^ temp, (int)(temp & 0x1F));
    }

    return BitConverter.ToUInt32(low, 0) | (ulong)high << 32;
}
```

### Notes
* If Bloodmoon BSA is left with Name Offset Table and Name Table but any of the other BSAs lack them Morrowind PC returns the error "Failed to load snowflake: Meshes\BM_Snow_01.nif"; therefore Name Offset Table and Name Table must be removed from Bloodmoon BSA if it is removed from any others on PC.
* PC Morrowind uses Name Offset Table and Name Table by default.
* XBox Morrowind does not use Name Offset Table or Name Table by default.
* XBox Morrowind uses alphanumeric ordering for Raw Data, but it does not include ordering the parent folder.