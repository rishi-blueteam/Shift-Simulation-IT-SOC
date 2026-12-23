# **Incident Report INC-007**

## **Index**

- **1. Successful logon following failures on CORP-SRV-APP01**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Recovery**
- **5. Post-Incident Activity**

## **1. Successful logon following failures on CORP-SRV-APP01**

- **Incident Classification:** Medium
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:51:09 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** CORP-SRV-APP01, DEV-EMP01-D (Developer)
- **Impact on the device:** - Multiple failed authentication logs 4624 taking place for a user. No post mfa activity seen in the logs to show that the user login session is legitimate or no.
- **Escalation Required:** No
- **Source IP:** 10.60.1.30
- **Destination:** 10.20.1.10

## **2. Timeline**

- **2026-12-17T06:21:09.411Z** | Medium | Successful logon following failures | CORP-SRV-APP01 | src 10.60.1.30
  - A successful network logon followed several failures for the same account and source.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

N/A

### **3.2 Reason for Verdict**

- MFA not enabled, MFA must be enabled for all users upon failed authentication more than 3 times...to ensure user's authentication and access to the internal server. 

## **4. Remediation Phase**

### **4.1 Recovery**

- Ensure the MFA is enabled for every user out there, upon failed authentication taking more than 3 times specially when the request is being made to the internal server.

## **5. Post-Incident Activity**


