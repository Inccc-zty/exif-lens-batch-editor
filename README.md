# EXIF Lens Batch Editor

A tool for batch editing EXIF lens metadata in photos, primarily designed to fix lens identification errors when using adapted lenses.

## Background

This tool was originally created to solve EXIF lens identification errors when adapting **Sony E-mount lenses to Nikon Z-mount cameras**.

### Typical Use Case

When using **Viltrox** (唯卓仕) or **Megadap** (迦百列) adapter rings to mount Sony E-mount lenses on Nikon Z8/Z9 cameras:
- Sony FE 16-35mm F2.8 GM II → Camera identifies as **VR 16-35mm f/2.8G**
- Tamron 24mm F/2.8 Di III OSD M1:2 → Camera identifies as **VR 24mm f/2.8G**

These incorrect lens identifications affect:
- Lightroom's automatic lens profile matching
- Lens-based photo filtering and organization
- Lens watermarking on export

### Supported Scenarios

While originally developed for Sony→Nikon adaptation, this tool supports **any scenario causing lens identification errors**:
- Canon EF → Sony E adaptation
- Nikon F → Sony E adaptation
- Leica M → Other mount adaptation
- Any third-party adapter causing misidentification

## Features

- ⚡ **Fast Batch Processing**: Uses ExifTool batch commands, processes 111 photos in 10-20 seconds
- 📝 **Auto-generated Logs**: Includes complete rollback commands for recovery
- 🗂️ **Lens Mapping Table**: Saves common mappings for one-click batch application
- 🔄 **Safe & Recoverable**: All operations are logged and can be undone

## Installation

### Requirements

1. **ExifTool** (included in the skill)
   - Located at: `exiftool/exiftool.exe`
   - Version: 11.24+

2. **Python 3.6+** (for helper scripts)

### Setup

1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/exif-lens-batch-editor.git
   ```

2. Ensure ExifTool is available in the `exiftool/` directory

## Usage

### Method 1: Apply All Saved Mappings (Recommended)

```
User: Help me fix lens info

AI: ================================================================================
                    Saved Lens Mappings
================================================================================
No.  | Detected (Wrong)          | Correct Lens Model
-----|---------------------------|--------------------------------
1    | VR 16-35mm f/2.8G         | Sony FE 16-35mm F2.8 GM II
2    | VR 24mm f/2.8G            | Tamron 24mm F/2.8 Di III OSD M1:2
================================================================================

Select [1-5]:

User: 1
AI: Selected: Apply all saved mappings
     Please provide the folder path:

User: K:\Photos\2026.4.4 Beijing Shidu
AI: Scanning folder...
     
     Found the following lenses to fix:
     - VR 16-35mm f/2.8G → Sony FE 16-35mm F2.8 GM II: 111 files
     - VR 24mm f/2.8G → Tamron 24mm F/2.8 Di III OSD M1:2: 24 files
     
     Modify all?

User: Yes
AI: Processing...
     Done!
```

### Method 2: Add New Lens Mapping

```
User: Help me fix lens info

AI: Select [1-5]:

User: 4
AI: Please provide a sample photo path:

User: K:\Photos\Sample\DSC_0001.NEF
AI: Detected lens: VR 50mm f/1.8G
     Please provide the correct lens model:

User: Sony 50 1.2 gm
AI: Found: Sony FE 50mm F1.2 GM
     Confirm?

User: Yes
AI: Please provide the folder path:
...
```

## Workflow

1. **Display Saved Mappings**: Shows all previously saved lens mappings
2. **Quick Scan**: Uses ExifTool to scan folder and count matching files
3. **Batch Modify**: Single ExifTool command processes all matching files
4. **Generate Log**: Creates operation log with rollback commands
5. **Update Mapping Table**: Saves new mapping for future use

## Operation Log Format

Log file: `lens_edit_log_YYYYMMDD_HHMMSS.txt`

```
================================================================================
                    EXIF Lens Edit Operation Log
================================================================================
Operation Time: 2026-04-05 20:26:55
Source Lens: VR 16-35mm f/2.8G
Target Lens: Sony FE 16-35mm F2.8 GM II
Folder Path: K:\Photos\2026.4.4 Beijing Shidu
Files Modified: 111
================================================================================

Modified Files:
1. Z02_1498.NEF
2. Z02_1499.NEF
...
111. Z02_1608.NEF

================================================================================
                              Rollback Commands
================================================================================
To restore original lens info, run:

exiftool -LensModel="VR 16-35mm f/2.8G" -overwrite_original -if '$LensModel eq "Sony FE 16-35mm F2.8 GM II"' "K:\Photos\2026.4.4 Beijing Shidu"

================================================================================
```

## Rollback

### Rollback Entire Folder
```bash
exiftool -LensModel="VR 16-35mm f/2.8G" -overwrite_original -if '$LensModel eq "Sony FE 16-35mm F2.8 GM II"' "K:\Photos\2026.4.4 Beijing Shidu"
```

### Rollback Another Folder
```bash
exiftool -LensModel="VR 24mm f/2.8G" -overwrite_original -if '$LensModel eq "Tamron 24mm F/2.8 Di III OSD M1:2"' "K:\Photos\2026.3.22 Beijing Huyu"
```

## Supported File Formats

- Nikon NEF
- Canon CR2/CR3
- Sony ARW
- Fujifilm RAF
- Other RAW formats supported by ExifTool
- JPEG, TIFF

## Notes

1. **No File Backup**: Uses `-overwrite_original` to modify directly without creating backups
2. **Rollback Depends on Logs**: Must use rollback commands from logs to restore
3. **Lightroom Sync**: After modification, re-read metadata in Lightroom (Right-click → Metadata → Read Metadata from File)
4. **File Permissions**: Ensure write permissions for target files

## FAQ

### Q: Lightroom doesn't show updated lens info?
**A**: In Lightroom, right-click photo → Metadata → Read Metadata from File

### Q: How to restore original lens info?
**A**: Use the rollback command from the operation log, or manually run ExifTool command

### Q: Does it support other adaptation scenarios?
**A**: Yes! Any scenario causing lens misidentification is supported. Just add a new mapping.

## License

MIT License

## Acknowledgments

- [ExifTool](https://exiftool.org/) by Phil Harvey
- Originally developed for Sony E-mount to Nikon Z-mount adaptation
