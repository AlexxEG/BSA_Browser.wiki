# v105
**Game(s): Skyrim Special Edition**

# v104
**Game(s): Fallout 3, Fallout New Vegas, Skyrim Legendary Edition**

# v103
**Game(s): Oblivion**

### Structure
|Name|Type|Required|Info|
|---|:---:|:---:|---|
|Magic|Int32|:heavy_check_mark:|0x00415342 ("BSA\0")|
|Version|Int32|:heavy_check_mark:|103|
|Folder Record Table Offset|UInt32|:heavy_check_mark:|Offset pointing to folder record table, usually equal to 36 (default header size).|
|Archive Flags|UInt32|:heavy_check_mark:|See the Flags section.|
|Folder Count|UInt32|:heavy_check_mark:|Number of folders inside archive (that contain files).|
|File Count|UInt32|:heavy_check_mark:|Number of files inside archive.|
|Total Folder Name Length|UInt32|:heavy_check_mark:|Total length of all folder names plus null terminators.|
|Total File Name Length|UInt32|:heavy_check_mark:|Total length of all file names plus null terminators.|
|Archive Content Flags|UInt16|:heavy_check_mark:|See the Flags section.|
|Unknown|UInt16|:heavy_check_mark:|PC: 0x0000<br/>XBox 360 (Sounds): 0x00F6<br/>XBox 360 (Textures): 0x96DE<br/>PS3: 0xCDCD|
|Folder Record Table|Folder Record[Folder Count]|:heavy_check_mark:|Folder Record:<br/>> UInt64 - Folder Name Hash<br/>> UInt32 - Folder File Count<br/>> UInt32 - File Record Offset (+ Total File Name Length)|
|File Record Table|File Record[Folder Count][Folder File Count]|:heavy_check_mark:|Byte - Folder Name Length (Plus Null Terminator)<br/>String - Folder Name<br/>Byte - Null Terminator<br/>_Above only included if Bit 1 of Archive Flags is set._<br/><br/>File Record:<br/>> UInt64 - File Name Hash<br/>> UInt32 - File Size (See Flags Section)<br/>> UInt32 - File Offset (Relative to Raw Data Start)|
|Name Table|String[File Count]|:x:|_Only included if Bit 2 of Archive Flags is set._<br/><br/>Array of strings representing file names (null-terminated), just file names no folder paths.|
|Data Record Table         |Data Record[File Count]     |:heavy_check_mark:|Data Record:<br/>> UInt32 - Uncompressed File Data Size (Only Exists if File is Compressed)<br/>> Byte[] - File Data|

### Flags

### Ordering

File Records and Names (from Name Table, if included) must be in the same order. The first File Record is associated with the first Name... and this continues for all other files.

|Section|Required|Ordering Scheme|
|---|:---:|---|
|Folder Record Table|:heavy_check_mark:|Hash of folder name; least to greatest.|
|File Record Table|:heavy_check_mark:|Hash of file name, only ordered within folder; least to greatest.|

### Hashing Algorithm

### Notes
* Although the 'Unkown' UInt16 in the BSA can be set to platform-specific values, that does not mean that those platforms _require_ that. For example, on PlayStation 3 the meshes BSA has 0x0000 for its 'Unknown' which matches with PC.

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