# BFT – Hack The Box Sherlock Write-up

**Prepared by:** Cyberjunkie & Sebh24  
**Sherlock Author:** Cyberjunkie  
**Difficulty:** Very Easy  
**Category:** DFIR – Windows Forensics

---

## 1. Scenario

In this Sherlock, the investigation focuses on Master File Table (MFT) forensics.

Simon Stark was targeted by attackers on 13 February 2024 after downloading a ZIP file from a link received through email.

The objective was to examine the provided MFT artifact, identify the downloaded file, trace the suspicious activity, recover the malicious stager, and identify its Command and Control (C2) address.

## 2. Skills Practised

- NTFS and MFT forensics
- Windows file-system analysis
- Timeline creation
- Identifying suspicious files
- Alternate Data Stream (ADS) analysis
- Recovering MFT-resident file contents
- Identifying Command and Control (C2) indicators

## 3. Tools Used

- **MFTeCMD:** Parsing the Master File Table.
- **Timeline Explorer:** Filtering and analysing parsed MFT records.
- **HxD:** Examining raw MFT data and recovering file contents.

## 4. Evidence Provided

**Artifact:** `2024-02-13T164623_MFT_TRIAGE.zip`

**SHA-1:**
`5A9BD3D02E0DC0732AAF882879FB6AF02795E1B9`

The provided artifact contained an MFT file for analysis.

---

## 5. Investigation

### Step 1 – Understanding the MFT

The Master File Table (MFT) is a core component of the NTFS file system. It maintains records containing metadata about files and directories on an NTFS volume.

For forensic investigations, MFT records can help identify:

- File names and directory paths
- File creation and modification timestamps
- File-system activity
- Deleted file records that may still be recoverable
- File contents stored directly inside an MFT record

Two useful MFT attributes are:

- `$STANDARD_INFORMATION`: Contains file-system timestamps and other metadata.
- `$FILE_NAME`: Contains the file name, parent directory reference, and additional timestamps.

The `$DATA` attribute can contain file content or information about where that content is stored.

### Step 2 – Parsing the MFT

Instead of opening the MFT directly in a graphical viewer, I used MFTeCMD to parse it into CSV format.

Command:

```powershell
MFTECMD.exe -f "C:\Your\Directory\$MFT" --csv "C:\Your\Output\Directory\" --csvf mft.csv
```

The resulting CSV was opened in Timeline Explorer for filtering and investigation.

### Step 3 – Identifying the Initially Downloaded ZIP File

The scenario stated that Simon Stark downloaded a ZIP file on 13 February 2024.

I used Timeline Explorer to narrow down the MFT records:

1. Filtered the relevant creation timestamp fields for 13 February 2024.
2. Filtered the file extension for `zip`.
3. Reviewed the resulting ZIP file records.
4. Excluded `KAPE.zip`, which was related to artifact collection.

The two relevant ZIP files were:

- `Stage-20240213T093324Z-001.zip`
- `invoices.zip`

Based on the parent-path references, the initial downloaded ZIP file was identified.

**Answer – Q1:**

`Stage-20240213T093324Z-001.zip`

### Step 4 – Identifying the Download Source

After identifying the ZIP file, I investigated its Zone Identifier information.

Windows can store download-related metadata in an Alternate Data Stream (ADS), including a `Zone.Identifier` stream. This can contain information about the source URL.

I located the corresponding identifier record in Timeline Explorer and examined its HostUrl value.

The URL indicated that Google Cloud Storage was used to host the downloaded ZIP file.

**Answer – Q2:**

```text
https[:]//storage.googleapis.com/drive-bulk-exportanonymous/20240213T093324.039Z/4133399871716478688/a40aecd0-1cf3-4f88-b55ae188d5c1c04f/1/c277a8b4-afa9-4d34-b8ca-e1eb5e5f983c?authuser
```

### Step 5 – Identifying the Suspicious Batch File

Next, I investigated files associated with the initially downloaded ZIP archive.

I removed the previous filename filter and searched for `stage` in the Parent Path column.

This revealed a suspicious batch file:

`invoice.bat`

Batch files can execute Windows commands and scripts, so this file required further examination.

The full path identified in the parsed MFT records was:

```text
C:\Users\simon.stark\Downloads\Stage-20240213T093324Z001\Stage\invoice\invoices\invoice.bat
```

**Answer – Q3:**

`C:\Users\simon.stark\Downloads\Stage-20240213T093324Z001\Stage\invoice\invoices\invoice.bat`

### Step 6 – Determining the File Creation Time

After identifying `invoice.bat`, I examined its `Created0x30` timestamp in Timeline Explorer.

This timestamp helped establish when the file was created on disk and place it within the investigation timeline.

**Answer – Q4:**

`2024-02-13 16:38:39`

### Step 7 – Calculating the MFT Record Offset

The next step was to locate the batch file's raw contents inside the MFT.

First, I identified the MFT Entry Number for `invoice.bat`:

`23436`

Each MFT record is 1024 bytes.

The offset was calculated using:

```text
MFT Entry Number × MFT Record Size

23436 × 1024 = 23998464 bytes
```

The decimal offset was then converted into hexadecimal.

**Hexadecimal offset:**

`16E3000`

**Answer – Q5:**

`16E3000`

### Step 8 – Recovering the Batch File Contents

The batch file was small enough to be stored directly inside its MFT record. This is known as an MFT-resident file.

I opened the original MFT file using HxD and used the Go To function to navigate to the calculated hexadecimal offset:

`16E3000`

I checked the surrounding data to confirm that I was examining the correct record, including the `invoice.bat` filename.

By examining the recovered batch file contents, I identified a PowerShell command containing the Command and Control server address.

**Answer – Q6:**

`43.204.110.203:6666`

---

## 6. Final Answers

| Question | Finding |
|---|---|
| Q1 – Initially downloaded ZIP file | `Stage-20240213T093324Z-001.zip` |
| Q2 – Download Host URL | `storage.googleapis.com` URL shown in Step 4 |
| Q3 – Suspicious batch file | `invoice.bat` – full path shown in Step 5 |
| Q4 – File creation time | `2024-02-13 16:38:39` |
| Q5 – MFT record offset | `16E3000` |
| Q6 – C2 IP and port | `43.204.110.203:6666` |

## 7. Key Takeaways

This investigation helped me understand how MFT artifacts can support a Windows forensic investigation.

The main lessons were:

- MFT timestamps can help reconstruct file-system activity.
- Parent directory references can help trace files extracted from downloaded archives.
- Zone Identifier ADS information can provide useful download-source evidence.
- Small files may be stored directly inside MFT records.
- Calculating an MFT record offset makes it possible to inspect raw file contents using a hex editor.
- Recovered script contents can reveal infrastructure associated with suspicious activity.

## 8. Conclusion

The BFT Sherlock provided practical experience in Windows file-system forensics, MFT parsing, timeline analysis, and file recovery.

By combining MFTeCMD, Timeline Explorer, and HxD, I was able to trace the downloaded ZIP file, identify the suspicious batch file, examine its creation time, and recover the C2 IP address and port from its contents.

This investigation strengthened my understanding of how file-system artifacts can help analysts reconstruct suspicious activity and identify indicators of compromise.

**Learning focus:** Windows Forensics | DFIR | NTFS | MFT Analysis | Timeline Analysis
