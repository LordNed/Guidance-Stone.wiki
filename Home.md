File Format

All of the .sblwp files are compressed using standard yaz0 compression. Unknown values have been checked against all files contained in Breath of the Wild and they are unchanging. Once decompressed, the files have the following format:

Header

    /* 0x00 */ public string Magic; // PrOD
    /* 0x04 */ public int Unknown0; // Always 0x01000000 <- Version byte with 3 bytes padding?
    /* 0x08 */ public int Unknown1; // Always 0x00000001
    /* 0x0C */ public int Unknown2; // ThisVal + 0x10 = start of string data (not offset to string table, but to actual string data)
    /* 0x10 */ public int FileSize;
    /* 0x14 */ public int EntryCount; // Number of InstanceHeader entries in the file.
    /* 0x18 */ public int StringTableOffset;
    /* 0x1C */ public int Padding; 


An InstanceHeader immediately follows the header. Then the data for the instances, and then the next InstanceHeader. Repeat this as many times as Header::EntryCount specifies.

InstanceHeader

    /* 0x00 */ public int Size;
    /* 0x04 */ public int InstanceCount;
    /* 0x08 */ public int StringOffset; // Offset from SBLWPHeader.StringTableOffset
    /* 0x0C */ public int Padding;


Instance

    /* 0x00 */ public Vector3 Position;
    /* 0x0C */ public Vector3 Rotation; // In Degrees.
    /* 0x18 */ public float UniformScale;
    /* 0x1C */ public int Padding;


StringTable

    /* 0x00 */ public int StringCount; // Number of strings in the String Table
    /* 0x04 */ public int StringTableSize; // Size of string table that follows this header (does not include header). Each string is null terminated and then padded up to the next highest 4 byte alignment (even if null termination falls on 4 byte alignment)
    /* 0x08 */ Strings; // StringCount many null-terminated strings.