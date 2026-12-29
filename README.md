# Digital Forensics Disk Image Investigation (`nps-2009-canon2-gen2.E01`)

> **Disclaimer:** For educational and testing purposes only. This analysis was performed on an authorized academic training image. Personal identifiers, student/staff details, local file paths, and raw evidence files have been removed.

## Overview & Problem
Examine a camera memory-card forensic image (`.E01`) to locate deleted JPEG entries, attempt file-system recovery and signature-based carving, verify file integrity with SHA-256 hashes, and document recovery limitations without over-claiming attribution.

- **Role:** Sole Technical Investigator & Report Author *(independently executed the full forensic examination, SHA-256 verification, carving comparison, and final report for a university group submission)*
- **Tools Used:** Autopsy `4.23.1`, Exterro FTK Imager `8.3.1.6`, PhotoRec `7.3-WIP`, Windows PowerShell `5.1` (`Get-FileHash`)

## Evidence Integrity & File-System Parameters
- **Evidence File:** `nps-2009-canon2-gen2.E01` (container file length: `30,497,697` bytes; Autopsy data-source size: `31,129,600` bytes / `60,800` sectors at `512` bytes/sector)
- **E01 SHA-256 (Working Copy = Original):** `C08F7F05086371E0533BFB716F91ECB16C3B35F7ECBB0ACAB029A2C3FA1A8C97`
- **FTK Imager Verification:** Computed MD5 matched stored MD5 (`008ad73c521161a38f4ec8609c6550d0`), SHA-1 `0e3cdef3b1a7d3762f9704bfd4349033fe808eda`, no bad blocks
- **File-System Label Difference:** Autopsy displayed `vol2` as `DOS FAT16 (0x04)`, while FTK Imager identified `CANON_DC [FAT12]` from the VBR
- **Derived Cluster Size (VBR BPB):** `512 bytes/sector × 32 sectors/cluster = 16,384 bytes/cluster` (`16 KiB`)
- **Directory Examined:** `DCIM/100CANON` (deleted FAT short entries show `0xE5` placeholder `_`)

## Methodology (How to Reproduce)
1. Verify the `.E01` working copy against the original copy with PowerShell `Get-FileHash -Algorithm SHA256` and confirm stored image hash and bad-block check in FTK Imager.
2. Add the `.E01` image to Autopsy as a disk-image data source (non-destructive examination), inspect `DCIM/100CANON` and `Deleted Files`, export deleted JPEG entries to a separate output folder, and inspect `istat` sector runs.
3. Run Autopsy's PhotoRec Carver ingest module and a separate standalone PhotoRec `7.3-WIP` run (`JPG` signature only, `Free`/unallocated space on `CANON_DC`).
4. Hash all exported and carved outputs using SHA-256 and check visual rendering in Windows Photos.

## Key Findings & SHA-256 Verification

| ID | File / Output | Method | Size (Logical → Export) | Outcome |
| --- | --- | --- | --- | --- |
| E-01 | `_MG_0025.JPG` | Autopsy File-System Export | 791,333 B → 16,384 B | Partial (32 sectors from `39,437`); did not render |
| E-02 | `_MG_0030.JPG` | Autopsy File-System Export | 867,833 B → 16,384 B | Partial (32 sectors from `47,469`); did not render |
| E-03 | `_MG_0035.JPG` | Autopsy File-System Export | 820,105 B → 820,105 B | Complete (1,602 sectors from `55,629`); matched carved outputs |
| E-04 | `f0000576.jpg` | Autopsy PhotoRec Carver | 820,105 B | 1 file carved, 0 errors; duplicate of E-03 |
| E-05 | `f0055629.jpg` | Standalone PhotoRec `7.3-WIP` | 820,105 B | Complete (`1600×1200`); duplicate of E-03 & E-04 |

### Verified SHA-256 Hashes
```text
E-01 (_MG_0025.JPG) : 7624F7917323C073C3E93DA6BD0EA1270696E3F89EEE35D220FDE5957D5A69DC
E-02 (_MG_0030.JPG) : FD17E77CA8C7DCF45467C725F961BD541013F3123E303E292CAF2C3BBDDDB99E
E-03 (_MG_0035.JPG) : 0E604139F0D5C7369656904CB5C4AC4E9CD02EA9FE71C4487E32F8E3D613D035
E-04 (f0000576.jpg) : 0E604139F0D5C7369656904CB5C4AC4E9CD02EA9FE71C4487E32F8E3D613D035
E-05 (f0055629.jpg) : 0E604139F0D5C7369656904CB5C4AC4E9CD02EA9FE71C4487E32F8E3D613D035
Thumbnail (t0055629.jpg, 160×120) : 1329EFBC7137F5D55EDF146D1018BC16E5812ADFA34B0B5BFB037EC7EEE4B258
```
*Note:* Standalone PhotoRec also saved a resized thumbnail `t0055629.jpg` (`160×120`, SHA-256: `1329EFBC7137F5D55EDF146D1018BC16E5812ADFA34B0B5BFB037EC7EEE4B258`).

## Recorded Timestamps (Autopsy Display)
- `_MG_0025.JPG` — Modified/Created: `2008-12-23 14:14:40 IST` | Accessed: `2008-12-23 00:00:00 IST` | Changed: `0000-00-00 00:00:00` (unset)
- `_MG_0030.JPG` — Modified/Created: `2008-12-23 14:15:02 IST` | Accessed: `2008-12-23 00:00:00 IST` | Changed: `0000-00-00 00:00:00` (unset)
- `_MG_0035.JPG` — Modified/Created: `2008-12-23 14:15:28 IST` | Accessed: `2008-12-23 00:00:00 IST` | Changed: `0000-00-00 00:00:00` (unset)
- `f0000576.jpg` — All timestamps displayed as `0000-00-00 00:00:00`

## Method Comparison
| Method | Metadata & Naming Retained | Result Summary |
| --- | --- | --- |
| Autopsy File-System Recovery | Original displayed filenames, path, timestamps, flags, hashes | 3 deleted entries listed/exported (2 partial at 16 KiB, 1 complete) |
| Autopsy PhotoRec Carver | Generic name (`f0000576.jpg`), no path/timestamps | Reported 1 carved file, 0 errors (3 repeated rows in `$CarvedFiles` counted as 1 unique file) |
| Standalone PhotoRec `7.3-WIP` | Sector-derived name (`f0055629.jpg`), no original path/timestamps | 1 full image (`1600×1200`) + thumbnail (`160×120`), SHA-256 matched `_MG_0035.JPG` |

## Limitations & Key Takeaways
- **No Over-Claiming:** The examination does not establish who deleted the files, why they were deleted, or the exact moment of deletion.
- **Incomplete Sector Runs:** Only the first `32` sectors (`16,384` bytes = 1 cluster) were captured for `_MG_0025.JPG` and `_MG_0030.JPG`, so fragmentation or overwrite causes remain undetermined.
- **Duplicate Row Handling:** Repeated `f0000576.jpg` entries in `$CarvedFiles` were validated against the tool summary (`1` file carved) and not miscounted as three distinct photos.
- **Integrity Scope:** No separate acquisition log was provided; hash checks confirm consistency with available working/stored digests but do not prove acquisition conditions or chain of custody.

## Screenshots
**1. Recovered _MG_0035.JPG Preview in Autopsy**
<img width="1232" height="1058" alt="deleted files(3) photo" src="https://github.com/user-attachments/assets/94bfc418-9a14-4365-817e-bd05bb4d6f54" />
**2. File Metadata, SHA-256 & istat Sector Run**
<img width="1600" height="899" alt="_MG_0035 JPG — Figure 11  Autopsy metadata and sector allocation details for deleted file _MG_0035 JPG (starting address 55629; length 1602 sectors)" src="https://github.com/user-attachments/assets/074dabea-8230-47c5-9c10-9d3c7e8954f9" />
**3. Autopsy PhotoRec Carver Summary (1 File Carved, 0 Errors)**
<img width="1471" height="581" alt="image" src="https://github.com/user-attachments/assets/55361649-c5fd-40e1-a518-053b4f393a13" />


