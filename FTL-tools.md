A raw dump of flash memory used via **FTL** (_Flash Translation Layer_) cannot be interpreted as a normal file system as-is, because the data is not arranged in logical address order.  
To recover it, the dump must be reconstructed by extracting information such as the logical-to-physical mapping, valid/invalid states, and generation numbers from the metadata stored by the FTL, and using that information for reconstruction.  
(However, flash file systems that are specifically designed to operate directly on flash memory, such as YAFFS2 or JFFS2, are exceptions.)

This page introduces reconstruction tools and the magic signatures contained in metadata blocks.

## NAND
### Samsung SSR (Simple Sector Remapper)
- magic: `SSR200`
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_ssr200.py
- infomation: https://web.archive.org/web/20251107075509id_/https://koreascience.kr/article/CFKO200211921314925.pdf
> <img alt="image" src="https://github.com/user-attachments/assets/5f9bce8b-7fc8-4108-9588-d33bea0fdc74" />

- OOB
> <img alt="image" src="https://github.com/user-attachments/assets/04eb41a6-af5a-4a98-a4d4-a280b1143c0f" />

#### old flavor
> <img alt="image" src="https://github.com/user-attachments/assets/cc3dbab2-43bc-422e-9d22-99ef7f1bc743" />

### Samsung XSR (eXtended Sector Remapper)
#### Common: Partition Information Area (PIA)
- magic: `XSRPARTI`

<details>

from _XSR v1.5.1 Pre-programming Guide_, page 17
```c
struct PartitionInformation {
    char aSig[8];       // It is the signature of Partition Information. It contains ‘XSRPARTI’.
    unsigned int nVer;  // It is the version of Partition Information. It contains 0x00011000.
    unsigned int nNumOfPartEntry;  // It is the number of partition entry. The maximum number of nNumOfPartEntry is 31.
    struct PartitionEntry stPEntry[31];  // It is the data structure for partition entry.
};

struct PartitionEntry {
    unsigned int nID;      // It is Partition ID
    unsigned int nAttr;    // It is the attribute of Partition
    unsigned int n1stVbn;  // It is the first virtual block number of Partition
    unsigned int nNumOfBlks;  // It is the number of blocks in Partitions
};

// Partition ID from 0x00000000 to 0x0FFFFFFF is reserved in XSR. And a user can define the own Partition ID from 0x10000000.
enum PartitionID {
    PARTITION_ID_NBL1 = 0x00000000,  // NAND boot loader stage 1
    PARTITION_ID_NBL2 = 0x00000001,  // NAND boot loader stage 2
    PARTITION_ID_NBL3 = 0x00000002,  // NAND boot loader stage 3
    PARTITION_ID_COPIEDOS = 0x00000003,  // OS image copied from NAND/OneNAND device to RAM
    PARTITION_ID_DEMANDONOS = 0x00000004,  // OS image loaded on demand
    PARTITION_ID_FILESYSTEM = 0x00000008,  // file system
    PARTITION_ID_FILESYSTEM1 = 0x00000009  // file system
};

enum PartitionAttributes {
    FROZEN_RO = 0x00000022,  // It is Read-Only attribute basically. And this partition can be lock-tightened area by hardware (NAND/OneNAND device or NAND controller). Thus, this attribute can’t be changed in normal mode.
    RO = 0x00000002,         // It is Read-Only attribute. This attribute can be changed by software (BML API).
    RW = 0x00000001          // It is Read-Write attribute. This attribute can be changed by software (BML API).
};
```

</details>

> <img alt="image" src="https://github.com/user-attachments/assets/c6d244d9-0f37-4e8f-8039-fff4d9aa0e2a" />

#### Early XSR 
- magic: `\x91\x5A\x49\x2C`
- tool: https://github.com/usernameak/keitai_fs_tools/tree/master/xsr1
> <img alt="image" src="https://github.com/user-attachments/assets/b5d2e5d0-c5ba-4341-9571-1632f47af8b6" />

#### XSR1
- magic: `XSR1`
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_xsr1.py
> <img alt="image" src="https://github.com/user-attachments/assets/a3f58b94-017d-49ed-9990-daaaf11dc197" />

#### XSR2
- magic: `XSR2`
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_xsr2.py
- tool (emulator method): https://github.com/ktdumper/fs-tools/tree/main/xsr2
> <img alt="image" src="https://github.com/user-attachments/assets/b7bf6ab4-a940-4692-a441-c2b564532c3c" />

#### XSR3
- magic: `XSR3`
- tool: https://github.com/bkerler/xsr3_reconstruct
> <img alt="image" src="https://github.com/user-attachments/assets/1fa9bc10-58e4-446d-b0b4-889b86e84ec3" />

### Samsung FSR (Flex Sector Remapper)
#### Version 1.1.1
- tool: https://github.com/ktdumper/fs-tools/tree/main/fsr_f (Emulator method)
> <img alt="image" src="https://github.com/user-attachments/assets/e1fb4fdf-e018-4055-9c67-fcc54e38d0a3" />

#### Version 1.2.1
- tool: https://github.com/ktdumper/fs-tools/tree/main/fsr_ll (Emulator method)
> <img alt="image" src="https://github.com/user-attachments/assets/d15745a1-e637-4edc-b97f-79698f1660ee" />


### SH/D704i FTL
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_sh704i_d904i.py
> <img alt="image" src="https://github.com/user-attachments/assets/cc4b0025-181f-4456-a1c8-54387d437ffa" />


### Fugue FAT FTL (NAND flavor)
- tool: https://github.com/irdkwia/fugue-tools
- tool: https://gitlab.com/usernameak/fugue-dumper
> <img alt="image" src="https://github.com/user-attachments/assets/b652d00b-2fec-42f2-9117-1b339bd55b1e" />

<details>

- BLOCKS_PER_TABLE: 166
- metadata block size: 0x200 bytes

| Start Offset (hex) | Name             | Type                     | Description                         |
|------------------|-----------------|-------------------------|-------------------------------------|
| 0x0              | magic0          | uint8_t                 | Magic byte 0 (0x04)                 |
| 0x1              | magic1          | uint8_t                 | Magic byte 1 (0x19)                 |
| 0x2              | reserved1       | uint8_t[2]              | Unused / padding                    |
| 0x4              | generation      | uint32_t                | Block generation number             |
| 0x8              | blockIndex      | uint16_t                | Block index                          |
| 0xA              | magic2          | uint8_t                 | Magic byte 2 (0x55)                 |
| 0xB              | magic3          | uint8_t                 | Magic byte 3 (0xAA)                 |
| 0xC              | reserved2       | uint8_t[2]              | Unused / padding                    |
| 0xE              | remappedBlocks  | uint8_t[BLOCKS_PER_TABLE][3] | Remapped blocks (3 bytes per block) |

</details>


### B4B4 FTL (NAND Flavor) (Intel MMM / Sand Creek)
- tool: https://github.com/irdkwia/b4-ftl-extract/
> <img alt="image" src="https://github.com/user-attachments/assets/de03c330-cfab-4a4f-bff9-13e96450c22b" />

### Toshiba FTL
- tool: https://github.com/usernameak/keitai_fs_tools/tree/master/toshiba

### Old Toshiba FTL
- tool: https://github.com/ZiplineGun/k/blob/main/remap_SO505i.py

### F900i FTL (M-Systems TrueFFS INFTL?)
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_f900i.py
> <img alt="image" src="https://github.com/user-attachments/assets/cd071ceb-6e37-49bd-b73a-08aa8ffd02e0" />

### FlashFX 4.00 (NAND flavor)
> <img alt="image" src="https://github.com/user-attachments/assets/d3485de5-c40c-48e8-bfd9-f2bfba7a31d1" />

### Qualcomm Partition
- tool: https://github.com/Crawlerop/dumpefs2/blob/main/partsplitter.py
> <img alt="image" src="https://github.com/user-attachments/assets/f9ab2cb6-e1b0-4ca0-8380-f2b70d15437f" />

### Qualcomm EFS2
- tool: https://github.com/Crawlerop/dumpefs2
> <img alt="image" src="https://github.com/user-attachments/assets/f80cb3b6-ac8f-411e-b89c-8120b1feacda" />

### YAFFS2
- tool: https://github.com/irdkwia/yaffs-tools

## NOR
### V501T FTL
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_v501t.py
> <img alt="image" src="https://github.com/user-attachments/assets/55a5efa8-a8f7-4b86-b8e6-29fbe6619d20" />

### V601SH SuperAND FTL
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_vsh.py

### Fujitsu SoFFS
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_soffs.py
> <img alt="image" src="https://github.com/user-attachments/assets/e47db527-b271-4e0e-b839-974e2a72c7f3" />

### PCMCIA basic FTL
- tool: https://github.com/leommxj/ftl_extractor

### 00F0F0 FTL
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_f0.py
> <img alt="image" src="https://github.com/user-attachments/assets/d45df3ae-0eff-47be-9bf9-4721d6811fde" />

### SH900i FTL (Simplified version Intel FDI?)
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_sh900i.py
- tool: https://github.com/erithion/old_junk/tree/master/Motorola/iDENFSParser
> <img alt="image" src="https://github.com/user-attachments/assets/613e4c50-f4d4-4f39-9cfa-39c8198421fd" />

### SH902i FS
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_sh902i.py

### D505i FTL
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_d505i.py

### FlashFX 3.00 (NOR Flavor)
- tool: https://github.com/irdkwia/flash-ftl
> <img alt="image" src="https://github.com/user-attachments/assets/762bb92f-ad46-457f-a5be-bfb5ed73066b" />

### C5A3 FTL
- tool: https://github.com/irdkwia/c5a3-assemble
> <img alt="image" src="https://github.com/user-attachments/assets/7abb8ac8-4d7d-443a-a874-69d390473924" />

### M4 FTL
- tool: https://github.com/ZiplineGun/k/blob/main/assemble_m4.py

### DATA FTL
- tool: https://github.com/irdkwia/various-keitai-assemble/blob/main/assemble_d900i.py

<details>

#### Block Header
Start Offset (hex) | Name | Type | Description
-- | -- | -- | --
0x00 | magic | uint32_t | `DATA` (0x41544144)
0x04 | reserved | uint32_t[3] | Padding / Reserved (0x00)
0x10 | entry | Entry[n] | Array of Entry structures


#### Entry
Start Offset (hex) | Name | Type | Description
-- | -- | -- | --
0x00 | blockID | uint16_t | Block identifier. Entries with value 0xFFFF are ignored.
0x02 | subBlockID | uint16_t | Sub-block identifier within a block.
0x04 | blockSize | uint32_t | Total size of the reconstructed block.
0x08 | blockNumber | uint32_t | Sequence number used to select the latest version of a block/sub-block.
0x0C | unknown | uint16_t | 
0x0E | unknown2 | uint16_t | 

</details>

> <img alt="image" src="https://github.com/user-attachments/assets/04a3cd30-cce3-43a1-bcdb-4753a3768add" />
