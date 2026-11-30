# Task 04 – Windows Server Backup & Recovery

## Project Overview
This project demonstrates how to configure and perform file-level backups using Windows Server Backup, simulate an accidental file deletion incident, and recover the deleted file.

The goal was to understand the backup and recovery process and verify that business data can be restored successfully after accidental deletion.

## Lab Environment
- **Operating System:** Windows Server
- **Backup Tool:** Windows Server Backup
- **Source Location:** `C:\CompanyData`
- **Backup Destination:** `E:\` (Recovery E)
- **Virtualization:** Virtual Machine

## Scenario
An IT employee accidentally deleted an important network configuration file from the company's shared data folder.

As a Junior System Administrator, I was responsible for:
- Configuring a backup for company data.
- Performing a backup operation.
- Simulating accidental file deletion.
- Recovering the deleted file.
- Verifying the restored data.

## Folder Structure

```text
C:\CompanyData
│
├── IT
│   ├── Network-Configuration.txt
│   └── Server-Inventory.txt
│
└── HR
    └── Employee-Policy.txt
```

## Implementation Steps

### 1. Installing Windows Server Backup
Installed the Windows Server Backup feature through Server Manager.

### 2. Preparing the Backup Destination
Created a volume named `Recovery E` and assigned it drive letter `E:` to store backup data.

### 3. Configuring and Performing Backup
Used Windows Server Backup to configure a custom backup and selected the `C:\CompanyData` folder.

The backup was stored on the `E:` volume.

![Backup Completed](Screenshots/01-Backup-Completed.png)

*Figure 1: Successful backup operation.*

### 4. Simulating an Accidental File Deletion
Deleted `Network-Configuration.txt` from:

`C:\CompanyData\IT`

This simulated a common data-loss incident.

![Deleted File Incident](Screenshots/02-Deleted-File-Incident.png)

*Figure 2: IT folder after the accidental file deletion.*

### 5. Recovering the Deleted File
Used the Recover option in Windows Server Backup to locate the previous backup and restore the deleted file.

The recovery process was tested using:
- Another location (`E:`).
- Original location (`C:\CompanyData\IT`).

![Restore Process](Screenshots/03-Restore-Process.png)

*Figure 3: File recovery process.*

### 6. Verifying the Recovery
Verified that `Network-Configuration.txt` was successfully restored to its original location and that its contents were intact.

![File Restored](Screenshots/04-File-Restored.png)

*Figure 4: Successfully restored file.*

## Results
- Successfully configured Windows Server Backup.
- Performed a custom file-level backup.
- Simulated an accidental file deletion incident.
- Successfully restored the deleted file.
- Verified the restored file and its contents.

## Skills Practiced
- Windows Server Administration
- Windows Server Backup
- File-Level Backup and Recovery
- Data Recovery
- Incident Simulation
- Backup Verification
- Basic Disaster Recovery Concepts

## Important Note
The `E:` volume was created by shrinking the existing virtual disk. Therefore, it was used as a separate volume for this lab exercise, but it is not an independent physical backup device.

In a production environment, backups should be stored on separate storage or another protected location to reduce the risk of losing both the original data and its backup.

## Conclusion
This lab provided practical experience in protecting company data, handling accidental file deletion, and performing file-level recovery using Windows Server Backup.

It also demonstrated the importance of verifying backup and recovery operations rather than assuming that a completed backup guarantees successful recovery.
