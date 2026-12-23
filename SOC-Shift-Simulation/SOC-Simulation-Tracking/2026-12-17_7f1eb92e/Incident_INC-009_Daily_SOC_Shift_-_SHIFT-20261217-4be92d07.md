# **Incident Report INC-009**

## **Index**

- **1. Restricted share access on CORP-SRV-APP01**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Escalation**
  - **3.3 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Containment**
  - **4.2 Eradication**
  - **4.3 Recovery**
- **5. Post-Incident Activity**

## **1. Restricted share access on CORP-SRV-APP01**

- **Incident Classification:** Medium
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:52:41 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** CORP-SRV-APP01
- **Impact on the device:** - Backup files accessed by the Developer Head.
- **Escalation Required:** Yes
- **Source IP:** 10.60.1.10
- **Destination:** 10.20.1.10

## **2. Timeline**

- **2026-12-17T06:22:41.773Z** | Medium | Restricted share access | CORP-SRV-APP01 | src 10.60.1.10
  - An account accessed the backup share.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**



### **3.2 Reason for Escalation**

- Accessing backup files by a Head of Department (HOD) is a major security red flag because a department head has no operational reason to touch raw system backups, which almost always signals either a compromised executive account or an insider threat.

### **3.3 Reason for Verdict**

- Backup files accessed by user. User privileges wrongly assigned to the HOD
![alt text](image-7.png)

Files Accessed: 
- nightly\index.txt
- nightly\restore-notes.txt
- nightly\job.log
- weekly\index.txt 



## **4. Remediation Phase**

### **4.1 Containment**

- Remove the HOD's access to the backup repository (NTFS / SMB permissions) so they cannot browse or copy any more files.
- Enable heightened SIEM/DLP monitoring on the user's account for USB mass storage writes, cloud uploads (Google Drive, OneDrive, personal email), large file archiving (.zip, .7z), and printing.


### **4.2 Eradication**

- Auditing files whether it is written downloaded or copied or moved should be mentioned clearly.
- Alert Escalated for further details

### **4.3 Recovery**

- Proper ACL should be checked, corrected for each user.

## **5. Post-Incident Activity**


