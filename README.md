# OpenPuff Steganography Lab

## Overview
Data Security Concepts (CIT245) course assignment from T.A. Marryshow Community College. Practical demonstration of steganography using OpenPuff software to hide and recover secret messages within image files.

## Lab Objectives
- Hide secret message within an image file using OpenPuff
- Configure three-layer password protection
- Recover hidden data using proper credentials
- Analyze visual and technical differences

## Process
### Data Hiding
1. **Password Setup**: Three unrelated passwords with cryptographic scrambling
2. **File Selection**: 
   - Data: `Message.zip` (contains "This is a secret message.")
   - Carrier: `OpenPuff_Screenshot.jpg` (104 KB)
3. **Embedding**: OpenPuff's hide function with layered security

### Data Recovery
1. **Authentication**: Three passwords required
2. **Extraction**: OpenPuff's unhide function
3. **Verification**: Original `Message.zip` recovered intact

## Technical Analysis
| Parameter | Original File | Modified File | Change |
|-----------|---------------|---------------|--------|
| **File Size** | 104 KB | 104 KB | 0 KB (0%) |
| **Visual Appearance** | Identical | Identical | No change |
| **File Functionality** | Full JPEG | Full JPEG | No change |

### Key Findings
- **Zero Size Overhead**: Hidden data embedded without file size increase
- **Visual Stealth**: No detectable image quality differences
- **Complete Recovery**: Message fully restored with correct passwords

## Testing Results
- **Visual Inspection**: Both files appear identical in Windows Photos
- **File Integrity**: Both open correctly as standard JPEGs
- **Size Consistency**: Exactly 104 KB before and after embedding

## Educational Value
Demonstrates practical skills in:
- Understanding steganography vs. cryptography
- Implementing covert data communication
- Analyzing file integrity and concealment
- Applying multi-layer security

## Tools Used
- **Steganography Software**: OpenPuff
- **Operating System**: Windows 10/11
- **File Format**: JPEG with embedded data
- **Analysis**: File properties, visual comparison

## License

<strong>[© 2026 Ahndre Walters](https://github.com/AhndreWalters/OpenPuff-Steganography-Lab-Analysis/blob/main/LICENSE) · OpenPuff Steganography Lab · TAMCC Data Security Concepts Course · College Course Assignment</strong>
