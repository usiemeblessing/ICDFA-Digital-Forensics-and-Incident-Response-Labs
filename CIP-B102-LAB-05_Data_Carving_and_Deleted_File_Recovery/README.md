## 👤 Author

**Blessing Usieme**  
Digital Forensics and Incident Response  
International Cybersecurity and Digital Forensics Academy  

# ICDFA Digital Forensics and Incident Response - Data Carving and Deleted File Recovery

**Data Carving and Deleted File Recovery (DFI102)**

This folder contains the laboratory work for the Data Carving and Deleted File Recovery lab of the Digital Forensics and Incident Response program at the International Cybersecurity and Digital Forensics Academy (ICDFA).

The lab uses Kali Linux to look at file signatures in a JPEG image, get an image out of a Word document, check a forensic USB image with hashes, and recover deleted JPEG files with Scalpel, while keeping the original evidence unchanged.

## Tools

- Kali Linux 2026.3 in VirtualBox
- `xxd`, `file`, `dd`, `binwalk`, `hashdeep`, `7z`, `tree`
- The Sleuth Kit (`fdisk`, `fls`)
- Scalpel 1.60
- ImageMagick (`display`)

## What Was Done

- Set up the `carvingLab` folder and downloaded the sample JPEG (`J_ub_law.jpg`, 1,692,150 bytes)
- Identified the JPEG and read its header, footer, first 120 bytes and metadata with `xxd`
- Converted the image to plain hex, removed the new lines, saved it to a text file and rebuilt the image with `xxd -r -p`
- Checked the rebuilt image against the original using file sizes, MD5 and SHA-1
- Found the embedded image in `File_carving.docx` with Binwalk and extracted it with `dd` and with `binwalk -e`
- Downloaded the forensic USB image archive (`120M.7z`), calculated its hashes and extracted it with 7-Zip
- Checked the disk image against the supplied checksums and made a working copy
- Examined the partition with `fdisk` and listed the deleted files with `fls`
- Turned on the JPEG signatures in the Scalpel configuration and carved the working copy
- Checked the output folder and the Scalpel audit log, and opened two recovered images

## Key Findings

- The JPEG starts with `ffd8` and ends with `ffd9`, and the metadata shows Adobe Photoshop 21.1, the date 2020:08:20 and the name HOWARD KORN
- The rebuilt image has the same size, MD5 and SHA-1 as the original
- The Word file holds `word/media/image1.jpeg` at offset 3882 (85,046 bytes), and `dd` and Binwalk gave the same image
- The archive `120M.7z` is 36,720,470 bytes, and the disk image `usb_fat_carving.001` (124,780,544 bytes) matched its checksums
- The disk image has one FAT16 partition that starts at sector 128, and many files are deleted
- Scalpel carved 17 JPEG files, with start offsets and lengths in `audit.txt`
- The original file names and dates were not recovered
