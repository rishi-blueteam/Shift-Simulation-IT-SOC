# **Incident Report INC-012**

## **Index**

- **1. Daily SOC Shift - SHIFT-20261217-4be92d07 incident**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Recovery**
- **5. Post-Incident Activity**

## **1. Daily SOC Shift - SHIFT-20261217-4be92d07 incident**

- **Incident Classification:** Medium
- **Incident Handler:** Rishab Shorey
- **Verdict:** False positive
- **Time of attack:** 17/12/2026, 11:49:46 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** DEV-EMP01-D
- **Impact on the device:** - 
- **Escalation Required:** No

## **2. Timeline**

- **2026-12-17T06:19:46.427Z** | Low | Repeated failed logons | DEV-EMP01-D | src -
  - Several unsuccessful logons recorded for one account on a workstation.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

- Source IP: 10.60.1.30
- Failed Mistyped Password : Confirmed as the legitimate user's assigned workstation.
- No password spraying across other internal accounts occurred.

### **3.2 Reason for Verdict**

- No unauthorized access, credential compromise, or malware execution occurred.
- Minimal (potential temporary AD account lockout only if the organization's lockout threshold is set below 7 attempts).

![alt text](image-8.png)

## **4. Remediation Phase**

### **4.1 Recovery**

- Confirmed the user successfully authenticated and resumed normal operations.
- Documented the user verification and event timeline in the SIEM/SOAR case.
- Closed the ticket without modifying the detection rule (keeping the brute-force threshold active for future anomalies).


## **5. Post-Incident Activity**


