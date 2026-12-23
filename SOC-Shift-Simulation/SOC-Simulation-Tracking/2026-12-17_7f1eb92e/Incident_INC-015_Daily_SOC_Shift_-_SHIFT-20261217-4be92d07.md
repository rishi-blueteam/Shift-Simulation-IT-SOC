# **Incident Report INC-015**

## **Index**

- **1. Daily SOC Shift - SHIFT-20261217-4be92d07 incident**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Containment**
  - **4.2 Eradication**
  - **4.3 Recovery**
- **5. Post-Incident Activity**

## **1. Daily SOC Shift - SHIFT-20261217-4be92d07 incident**

- **Incident Classification:** Medium
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:52:09 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** CORP-SRV-APP01
- **Escalation Required:** No
- **Source IP:** 10.40.1.20
- **Destination:** 10.20.1.10:443

## **2. Timeline**

- **2026-12-17T06:22:09.907Z** | Low | Repeated forbidden web requests | CORP-SRV-APP01 | src 10.40.1.20
  - Several requests from one client were refused by the intranet application.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

- Source IP & Port: 10.40.1.20:50359 (Internal Finance VLAN)
- Destination Host & IP: CORP-SRV-APP01 (10.20.1.10:443)
- User Account: CORP\f2.accountant
- Target URL Path: https://10.20.1
- HTTP Status Code: 403 (Forbidden — access denied by application RBAC)
- Request Burst Pattern: 5 hits in ~5.2 seconds (11:52:02.286 to 11:52:07.537), roughly 1 request per second (consistent with a user clicking a link or hitting F5 refresh multiple times, rather than an automated fuzzing tool like gobuster or ffuf which generates hundreds of requests per second).
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/131.0 Safari/537.36 Edg/131.0 (Standard Microsoft Edge browser)

### **3.2 Reason for Verdict**

- CORP-SRV-APP01 properly enforced role-based access control (RBAC) and rejected every request (403), preventing unauthorized administrative access.
- Zero impact; the accountant simply clicked or refreshed an admin URL they lack permissions to view.

![alt text](image-9.png)

## **4. Remediation Phase**

### **4.1 Containment**

- Do not isolate 10.40.1.20 immediately unless EDR shows suspicious child processes spawning from msedge.exe or the user denies making the requests. If denied, isolate the host and reset CORP\f2.accountant credentials.


### **4.2 Eradication**

- Review EDR process logs on 10.40.1.20 around 11:52:02 to confirm normal user-driven Edge activity with no automated directory brute-forcing tools or malicious browser extensions.
- Search Elastic logs across CORP-SRV-APP01 for any other 403 or 404 status codes from 10.40.1.20 to ensure the user wasn't manually enumerating other restricted endpoints.

### **4.3 Recovery**

- Document the 403 enforcement and user confirmation in the case notes.
- Recommend hiding the /portal/admin UI navigation link for non-admin roles to reduce unnecessary 403 alert noise.

## **5. Post-Incident Activity**


