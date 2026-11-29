# Baggage – Hack The Box Sherlock Write-up

**Platform:** Hack The Box  
**Challenge:** Baggage  
**Difficulty:** Very Easy  
**Category:** DFIR – Windows Forensics  
**Main Artifact:** Windows Shellbags

---

## 1. Introduction

Baggage is a Windows forensics challenge focused on analysing Shellbag artifacts stored in the Windows Registry.

The scenario involves a compromised Windows account. The investigation focuses on reconstructing the activity associated with that account, including browsing sensitive folders, accessing a network share, collecting files into a staging directory, and compressing the collected data.

The main objective was to use Registry artifacts to understand the sequence of activity and identify important files, directories, network locations, and timestamps.

## 2. Skills Practised

- Windows Registry forensics
- Shellbag analysis
- NTUSER.DAT and UsrClass.dat examination
- Timeline reconstruction
- Network share investigation
- Identifying suspicious file and folder activity
- Data staging analysis
- Understanding potential data exfiltration activity

## 3. Tools Used

| Tool | Purpose |
|---|---|
| KAPE | Collecting Windows forensic artifacts |
| SBECmd | Parsing Shellbag information |
| PowerShell | Searching and filtering parsed CSV files |
| Timeline analysis | Reviewing folder interaction timestamps |

**SBECmd version:** `2026.5.0`

## 4. Understanding Shellbags

Shellbags are Windows Registry artifacts created when a user browses folders through Windows Explorer.

They can retain information about previously browsed locations, including:

- Folder names and paths
- Network shares
- ZIP file contents
- Removable drive locations
- Folder interaction timestamps

Shellbags are useful in DFIR because they can help reconstruct folder-navigation activity, even when the original folder is no longer present.

However, a Shellbag entry should not automatically be treated as proof that a file was opened, read, copied, or transferred. It provides evidence of recorded folder or shell-item interaction.

### Important Registry Hives

**NTUSER.DAT**

Contains user-specific Registry information, including settings and activity-related artifacts.

**UsrClass.dat**

Contains Windows Explorer-related information. It is particularly useful for Shellbag analysis because it stores the `BagMRU` and `Bags` structures.

Typical location:

```text
C:\Users\<username>\AppData\Local\Microsoft\Windows\UsrClass.dat
```

## 5. Initial Investigation

The evidence included Registry artifacts for two users:

```text
C:\Users\admin
C:\Users\steve
```

The acquisition log showed that KAPE collected user Registry hives using:

```text
--target RegistryHivesUser
```

### Step 1 – Parsing the Admin Shellbags

I first parsed the admin user's Registry artifacts using SBECmd.

Created an output directory:

```powershell
mkdir C:\Temp\shellbags
```

Command:

```powershell
SBECmd.exe -d "C:\Users\g01d\Desktop\Sherlock HTB\Baggage\C\Users\admin\AppData\Local\Microsoft\Windows" --csv "C:\Temp\shellbags"
```

The output showed:

```text
Total ShellBags found: 18
```

Generated CSV:

```text
C:\Temp\shellbags\admin_UsrClass.csv
```

One interesting finding was navigation into:

```text
C:\Users\steve
```

This made Steve's Registry artifacts important for further investigation.

### Step 2 – Parsing Steve's Shellbags

I then parsed Steve's Registry files.

Command:

```powershell
.\SBECmd.exe -d "C:\Users\g01d\Desktop\Sherlock HTB\Baggage\C\Users\steve" --csv "C:\Temp\steve_shellbags" --nl
```

The results were:

| Registry hive | Shellbags found |
|---|---:|
| UsrClass.dat | 30 |
| NTUSER.DAT | 5 |
| **Total** | **35** |

Generated files:

```text
steve_UsrClass.csv
steve_NTUSER.csv
```

Most of the relevant findings came from Steve's Shellbag records.

---

## 6. Investigation Questions and Findings

### Q1 – What was the name of the archive file downloaded by the compromised account?

I searched the parsed Shellbag CSV files for archive extensions:

```powershell
Get-ChildItem "C:\Temp\steve_shellbags\*.csv" |
Select-String -Pattern '\.(zip|rar|7z)'
```

One of the results showed:

```text
Desktop\This PC\Downloads\1.zip
```

This identified the archive associated with the Downloads directory.

**Answer:**

`1.zip`

### Q2 – What utility did the attacker bring in to search for sensitive data?

During the Shellbag search, I found:

```text
Everything-1.4.1.1028.x64.zip
```

Path:

```text
C:\Users\steve\AppData\Local\Temp\Temp1_1.zip\1\Everything-1.4.1.1028.x64.zip
```

Another Registry reference showed:

```text
C:\Users\steve\AppData\Local\Temp\Temp1_Everything-1.4.1.1028.x64.zip\everything.exe
```

Everything is a Windows file-search utility that can quickly locate files by name.

It could be useful for searching for sensitive information, such as password files, VPN information, backups, or confidential documents.

**Answer:**

`Everything 1.4.1.1028`

### Q3 – When was the VPN folder accessed?

The relevant folder was:

```text
Desktop\This PC\Documents\OT Station 3 internal VPN
```

I used PowerShell to examine the available timestamps:

```powershell
Import-Csv "C:\Temp\steve_shellbags\steve_UsrClass.csv" |
Where-Object {$_.AbsolutePath -like '*OT Station 3 internal VPN*'} |
Select-Object AbsolutePath,ShellType,CreatedOn,ModifiedOn,AccessedOn,LastWriteTime,FirstInteracted,LastInteracted |
Format-List
```

The relevant output was:

```text
AbsolutePath    : Desktop\This PC\Documents\OT Station 3 internal VPN
ShellType       : Directory
CreatedOn       : 2025-09-03 07:10:58
ModifiedOn      : 2025-09-03 07:11:50
AccessedOn      : 2025-09-03 07:11:50
LastWriteTime   : 2025-09-03 07:31:05
FirstInteracted : 2025-09-03 07:31:05
LastInteracted  : 2025-09-03 07:31:05
```

The question specifically required the `LastInteracted` value.

This was a useful reminder that Shellbag records can contain several different timestamps. It is important to select the field requested rather than assuming all timestamps represent the same event.

**Answer:**

`2025-09-03 07:31:05`

### Q4 – What was the directory containing the victim's passwords?

While reviewing Steve's Documents directory, I identified:

```text
Desktop\This PC\Documents\OnePassword MasterPass
```

The directory name indicated that it was associated with password-related information.

**Answer:**

`OnePassword MasterPass`

### Q5 – What network share did the attacker access?

The parsed Shellbag data contained the following path:

```text
Desktop\Computers and Devices\Prod-ns-2\Prod-ns-2\prodshare
```

The corresponding UNC network path was:

```text
\\Prod-ns-2\prodshare
```

UNC stands for Universal Naming Convention. Windows uses this format to access network resources.

The path identifies:

- Server: `Prod-ns-2`
- Share: `prodshare`

**Answer:**

`\\Prod-ns-2\prodshare`

### Q6 – When is the dam construction planned?

After identifying the network share, I examined the folders accessed within it.

The relevant directory was:

```text
\\Prod-ns-2\prodshare\Construction 2027
```

The directory name provided the planned construction year.

**Answer:**

`2027`

### Q7 – What archive file was present on the network share?

Inside the Construction 2027 directory, the Shellbag data showed:

```text
\\Prod-ns-2\prodshare\Construction 2027\Dam Construction Engineer Plans.zip
```

This identified the archive present on the network share.

**Answer:**

`Dam Construction Engineer Plans.zip`

### Q8 – When was the archive from the network share accessed?

I examined the Shellbag entry for:

```text
Dam Construction Engineer Plans.zip
```

The relevant timestamp was:

```text
LastInteracted: 2025-09-03 07:34:04
```

**Answer:**

`2025-09-03 07:34:04`

### Q9 – What was the full path of the staging folder?

Further Shellbag analysis revealed a folder at:

```text
C:\Users\steve\Pictures\a
```

The folder contained references to copies of sensitive directories, including:

```text
Engineers Tab
OnePassword MasterPass
OT Station 3 internal VPN
```

This suggested that information from different locations had been gathered into one directory.

In an investigation, this type of activity is known as **data staging**: collecting files into a central location before a possible transfer or exfiltration.

**Answer:**

`C:\Users\steve\Pictures\a`

### Q10 – When was the exfiltration archive accessed?

After the staging directory was identified, I examined the archive created from it.

The Shellbag path showed:

```text
Desktop\This PC\Pictures\a.zip
```

The corresponding timestamp was:

```text
LastInteracted: 2025-09-03 07:34:30
```

This was the timestamp requested by the question.

**Answer:**

`2025-09-03 07:34:30`

---

## 7. Reconstructed Activity

Based on the Shellbag findings, the activity can be organised into the following sequence:

1. The investigation identified activity associated with Steve's account.
2. The archive `1.zip` appeared in the Downloads directory.
3. The Everything file-search utility appeared in the user's temporary directory.
4. Sensitive folders were present in the recorded browsing activity:
   - `Engineers Tab`
   - `OT Station 3 internal VPN`
   - `OnePassword MasterPass`
5. A network share was accessed:

   ```text
   \\Prod-ns-2\prodshare
   ```

6. The `Construction 2027` directory and its archive were identified.
7. A staging directory was identified:

   ```text
   C:\Users\steve\Pictures\a
   ```

8. The archive `a.zip` appeared under the Pictures directory.

### Activity Timeline

| Time (2025-09-03) | Finding |
|---|---|
| 07:31:05 | Last interaction with the VPN folder |
| 07:34:04 | Last interaction with the network archive |
| 07:34:30 | Last interaction with `a.zip` |

These timestamps come from the corresponding Shellbag `LastInteracted` fields.

**Important forensic limitation:** The Shellbag findings support a reconstruction of folder and shell-item navigation. They do not independently prove that every referenced file was read or copied, or that the archive was successfully transferred outside the environment. Additional evidence, such as file-system artifacts, process execution records, or network logs, would be needed to confirm those outcomes.

---

## 8. Useful Commands

### Parse Shellbags

```powershell
.\SBECmd.exe -d "PATH_TO_USER_DIRECTORY" --csv "C:\Temp\shellbags" --nl
```

### Search for ZIP, RAR, and 7z files

```powershell
Get-ChildItem "C:\Temp\steve_shellbags\*.csv" |
Select-String -Pattern '\.(zip|rar|7z)'
```

### Search for a particular folder path

```powershell
Import-Csv "C:\Temp\steve_shellbags\steve_UsrClass.csv" |
Where-Object {$_.AbsolutePath -like '*OT Station 3 internal VPN*'}
```

### Display important Shellbag timestamps

```powershell
Import-Csv "C:\Temp\steve_shellbags\steve_UsrClass.csv" |
Where-Object {$_.AbsolutePath -like '*OT Station 3 internal VPN*'} |
Select-Object AbsolutePath,ShellType,CreatedOn,ModifiedOn,AccessedOn,LastWriteTime,FirstInteracted,LastInteracted |
Format-List
```

### Search Registry files for archive extensions

```powershell
Get-ChildItem "C:\Users\g01d\Desktop\Sherlock HTB\Baggage\C\Users\steve" -Recurse -File |
Select-String -Pattern '\.(zip|rar|7z)' -ErrorAction SilentlyContinue
```

---

## 9. Final Answers

| Question | Answer |
|---|---|
| Q1 – Downloaded archive | `1.zip` |
| Q2 – Search utility | `Everything 1.4.1.1028` |
| Q3 – VPN folder LastInteracted | `2025-09-03 07:31:05` |
| Q4 – Password directory | `OnePassword MasterPass` |
| Q5 – Network share | `\\Prod-ns-2\prodshare` |
| Q6 – Dam construction year | `2027` |
| Q7 – Network archive | `Dam Construction Engineer Plans.zip` |
| Q8 – Network archive LastInteracted | `2025-09-03 07:34:04` |
| Q9 – Staging folder | `C:\Users\steve\Pictures\a` |
| Q10 – `a.zip` LastInteracted | `2025-09-03 07:34:30` |

---

## 10. Key Takeaways

This Sherlock helped me understand the forensic value of Windows Shellbag artifacts.

My main takeaways were:

- Shellbags can help reconstruct folder-navigation activity.
- `NTUSER.DAT` and `UsrClass.dat` are valuable sources for Windows Registry investigations.
- SBECmd makes Shellbag parsing and CSV analysis easier.
- Network share paths can reveal access to resources outside the local system.
- Timestamp fields such as `FirstInteracted` and `LastInteracted` need to be interpreted carefully.
- Data staging and archive creation can be identified as investigative leads, but should not automatically be treated as proof of successful exfiltration.

## 11. Conclusion

Baggage was a useful introduction to Windows Shellbag forensics.

By analysing Registry artifacts with SBECmd and PowerShell, I reconstructed a sequence of folder-navigation activity involving downloaded archives, a file-search utility, sensitive directories, a network share, and a staging folder.

The most important lesson was that even routine Windows Explorer activity can leave forensic artifacts that help investigators understand what happened on a system.

This challenge strengthened my practical understanding of Windows Registry analysis, Shellbags, timeline reconstruction, and evidence-based DFIR reporting.
