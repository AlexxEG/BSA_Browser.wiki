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
|-----------------|-----------------------|------------------|-------------------------------------------------------------------------|
|Magic/Version    |Int32                  |:heavy_check_mark:|0x00000100 (Version 100)                                                 |
|Hash Table Offset|UInt32                 |:heavy_check_mark:|Offset to hash table start relative to end of header.                    |
|File Count       |UInt32                 |:heavy_check_mark:|Number of files inside archive.                                          |
|File Record Table|File Record[File Count]|:heavy_check_mark:|File Record:<br />> UInt32 - File Size<br />> UInt32 - File Offset (Relative to Raw Data Start)|
|Name Offset Table|UInt32[File Count]     |:x:               |Array of offsets pointing to file names, relative to start of name table.|
|Name Table       |String[File Count]     |:x:               |Array of strings representing file names.                                |
|Hash Table       |UInt64[File Count]     |:heavy_check_mark:|Array of unsigned 64-bit integers representing hashed file names.        |
|Raw Data         |byte[File Count][]     |:heavy_check_mark:|All file data stored.                                                    |

### Notes
* If Bloodmoon BSA is left with Name Offset Table and Name Table but any of the other BSAs lack them Morrowind PC returns the error "Failed to load snowflake: Meshes\BM_Snow_01.nif"; therefore Name Offset Table and Name Table must be removed from Bloodmoon BSA if it is removed from any others on PC.
* PC Morrowind uses Name Offset Table and Name Table by default.
* XBox Morrowind does not use Name Offset Table or Name Table by default.