# Day 17 – Unwrap the Evidence

## Overview

This challenge focused on digital forensics and file analysis. The investigation involved identifying a file with missing signature bytes, repairing it, examining image metadata, and recovering information hidden within the repaired file.

## Objectives

- Identify file types using their content and magic bytes rather than relying on file extensions.
- Repair a file with a damaged or missing signature.
- Inspect image metadata for potentially useful information.
- Locate and extract data embedded within another file.

## Investigation

### 1. File Identification and Repair

The initial evidence file, `grid_dump`, had no extension, and its file signature had been removed.

I first used the Linux `file` command to examine the original file and determine how it was being identified. I then opened the file in a hex editor to inspect its contents and restore the missing magic bytes.

After making the repair, I ran `file grid_dump` again. This time, the command correctly identified the file type. I then opened the repaired image to inspect its contents.

**Commands and tools:**
- `file grid_dump` – identify the original file and verify the repaired file.
- `hexedit grid_dump` – inspect and modify file contents at the hexadecimal level.

### 2. Image Metadata Analysis

I examined the repaired image's properties and Details information to identify metadata associated with the image.

The metadata included date/time and GPS information. I used the geographic coordinates with Google Maps to investigate the location associated with the image.

This demonstrated how metadata can provide useful investigative context that may not be visible in the image itself.

### 3. Hidden Data Discovery and Extraction

The investigation continued by looking for information embedded within the image.

I used the Linux `strings` command to search for readable text within the file. This revealed an encryption key near the end of the output.

I then used `binwalk` to identify an embedded archive within the image. After locating it, I extracted the archive. The extraction process requested a key, which I supplied using the value discovered with `strings`.

This demonstrated how multiple forensic tools can be used together to locate embedded data and recover protected files.

## Skills Demonstrated

- File signature and magic-byte analysis
- Hexadecimal file inspection and repair
- Linux command-line file identification
- Image metadata inspection
- EXIF and geolocation investigation
- String extraction from binary files
- Embedded file detection
- Password-protected archive extraction

## Tools Used

- Linux command line
- `file`
- `hexedit`
- `strings`
- `binwalk`
- `unzip`
- Image file properties / Details
- Google Maps

## Lessons Learned

- File extensions are not reliable indicators of file type; file signatures provide a more dependable way to identify files.
- A damaged file may still be recoverable when the missing information is limited to its signature.
- Image metadata can contain valuable investigative information, including timestamps and geographic coordinates.
- The `strings` command can reveal readable information embedded within otherwise binary files.
- Tools such as `binwalk` can help identify files embedded inside other files.
- Combining multiple forensic techniques can reveal information that would be difficult to discover using any single tool.

## Portfolio Notes

This writeup documents the investigation methodology and tools used without publishing challenge-specific answers, recovered secrets, or flags.
