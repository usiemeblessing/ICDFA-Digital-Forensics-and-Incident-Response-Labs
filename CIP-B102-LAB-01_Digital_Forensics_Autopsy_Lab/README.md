## 👤 Author

**Blessing Usieme**  
Digital Forensics and Incident Response  
International Cybersecurity and Digital Forensics Academy  

# ICDFA Digital Forensics and Incident Response - Lab 01

**Introduction to Digital Forensics and Autopsy Image Examination (CIP-B102)**

This folder contains the laboratory work for Lab 01 of the Digital Forensics and Incident Response program at the International Cybersecurity and Digital Forensics Academy (ICDFA).

The lab uses Autopsy to examine a raw FAT12 training image, find deleted and relevant office documents, search for keywords, and recover files while keeping the original evidence unchanged.

## Tools

- Autopsy 4.23.1 on Windows 10
- Kali Linux (to set up the workspace, download the image and check it)
- `wget`, `file`, `sha256sum`, `md5sum`, `chmod`
- `certutil` (to check the exported files)

## What Was Done

- Set up the investigation folders and downloaded the evidence image (`Ch01InChap01.dd`, 1,474,560 bytes)
- Checked the image and made it read-only so it could not be changed
- Created an Autopsy case, added the image as a data source and ran the ingest
- Found deleted and relevant office documents in the Deleted Files and file-type views
- Tagged the relevant files with comments and exported them with Extract File(s)
- Ran three keyword searches: George, Laura and Billing
- Exported an HTML report from Autopsy

## Key Findings

- Autopsy listed 5 office documents, and I worked with 2 of them
- `Billing Letter.doc` is deleted (24,064 bytes)
- `Income.xls` is not deleted (13,824 bytes)
- Both files were tagged and exported
- All three keyword searches returned matches in the image, including in `Billing Letter.doc`
