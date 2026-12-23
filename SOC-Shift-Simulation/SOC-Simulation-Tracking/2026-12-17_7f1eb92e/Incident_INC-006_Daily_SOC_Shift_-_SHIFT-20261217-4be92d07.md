# **Incident Report INC-006**

## **Index**

- **1. High Script interpreter spawned by Office application on MGMT-EXEC-L**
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

## **1. High Script interpreter spawned by Office application on MGMT-EXEC-L**

- **Incident Classification:** High
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:52:22 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** Executive - MGMT-EXEC-L
- **Impact on the device:** - PowerShell script process was created and initiated as soon as a file was created, and then the file was opened by the user.
- **Escalation Required:** Yes

## **2. Timeline**

- **2026-12-17T06:22:22.176Z** | High | Script interpreter spawned by Office application | MGMT-EXEC-L | src - | `powershell.exe -NoProfile -WindowStyle Hidden -EncodedCommand INERT_LAB_PLACEHOLDER`
  - PowerShell was started by an Office application with an encoded argument.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

- File Hash: not given, but as per the EDR we can get the file hash...and file process was running successfully, and the command line code which was ran initially was : powershell.exe -NoProfile -WindowStyle Hidden -EncodedCommand INERT_LAB_PLACEHOLDER 
- This shows that the document file had a macro sitting inside of it. To understand the root cause of the file, we need to understand from where exactly this file was delivered. 


### **3.2 Reason for Escalation**

- Actual file location for the "Q4_review.docm" doesn't show any kind of path actually created. Seems like an activity taken place on the user's device. 
- Since the file was created, an understanding and investigation needs to be taken place. 

### **3.3 Reason for Verdict**

- File macro ran on the Executive's system, upon creating and running the **'Q4_review.docm'.**.
- This command launches Windows PowerShell silently in the background, skips user startup scripts, and runs a Base64-encoded string—here represented by the safe placeholder INERT_LAB_PLACEHOLDER

## **4. Remediation Phase**

### **4.1 Containment**

- Ensure the document file is blocked across all shared endpoint who has the local access to the file, and it is not uploaded to the servers internally.
- Remove the file from the executive's system

### **4.2 Eradication**

- All files that contain macros embedded inside the file shall not be run and blocked by default.
- Script execution shall not be taking place by any of the non-privilege user who do not belong to the IT or the SOC Team.

### **4.3 Recovery**

- No recovery needed, just ensure the script didn't have any long-lasting effect on the system. Run a virus scan and ensure all the system files are safe.

## **5. Post-Incident Activity**


