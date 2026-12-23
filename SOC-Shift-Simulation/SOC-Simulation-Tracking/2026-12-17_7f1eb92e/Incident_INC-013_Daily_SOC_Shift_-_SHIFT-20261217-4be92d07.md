# **Incident Report INC-013**

## **Index**

- **1. PowerShell execution policy override on IT-SUP-D**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Recovery**
- **5. Post-Incident Activity**

## **1. PowerShell execution policy override on IT-SUP-D**

- **Incident Classification:** Low
- **Incident Handler:** Rishab Shorey
- **Verdict:** False positive
- **Time of attack:** 17/12/2026, 11:51:25 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** IT-SUP-D
- **Impact on the device:** - N/A Internal IT testing by the IT Team
- **Escalation Required:** No

## **2. Timeline**

- **2026-12-17T06:21:25.184Z** | Low | PowerShell execution policy override | IT-SUP-D | src - | `powershell.exe -ExecutionPolicy Bypass -File C:\Tools\Get-WorkstationInventory.ps1`
  - PowerShell was launched with an execution-policy override.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**



### **3.2 Reason for Verdict**

Harmless PowerShell execution taking place on the user endpoint

## **4. Remediation Phase**

### **4.1 Recovery**

N/A

## **5. Post-Incident Activity**


