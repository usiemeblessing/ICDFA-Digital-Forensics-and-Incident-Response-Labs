## 👤 Author

**Blessing Usieme**  
Digital Forensics and Incident Response  
International Cybersecurity and Digital Forensics Academy  

# ICDFA Digital Forensics and Incident Response - Lab 02

**The Sleuth Kit: Command-Line Forensic Image Investigation (CIP-B102)**

This folder contains the laboratory work for Lab 02 of the Digital Forensics and Incident Response program at the International Cybersecurity and Digital Forensics Academy (ICDFA).

The lab uses The Sleuth Kit (TSK) command-line tools on Kali Linux to examine a raw FAT12 training image, identify deleted entries, recover files in more than one way, and compare the recovered files.

## Tools

- Kali Linux 2026.3
- The Sleuth Kit 4.15.0 (`img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat`, `tsk_recover`, `blkstat`)
- `cmp`, `file`, `stat`
- LibreOffice Calc (to open the recovered spreadsheet)

## What Was Done

- Recorded the evidence image (`Ch01InChap01.dd`): size 1,474,560 bytes
- Examined the image with `img_stat`, `mmls` and `fsstat`
- Listed files with `fls` and identified the deleted entries
- Recovered the deleted file `letter1.txt` with `icat` and examined it with `istat` and `blkcat`
- Recovered `INCOME.XLS` with `icat`, `blkcat` and `tsk_recover`
- Compared the three recovered copies and opened the file in LibreOffice
- Investigated one additional command, `blkstat`

## Key Findings

- The image is a raw FAT12 image with no partition table
- `fls` showed 4 deleted entries
- `letter1.txt` is deleted (121 bytes, stored in sector 312) and was recovered with `icat`
- `INCOME.XLS` is allocated (13,824 bytes, sectors 285 to 311) and the `icat`, `blkcat` and `tsk_recover` copies are identical
- `blkstat` confirmed that sector 312 is not allocated
