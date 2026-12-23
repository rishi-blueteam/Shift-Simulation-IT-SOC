# **Incident Report INC-016**

## **Index**

- **1. Run key points to unusual path on FIN-ACCT-L**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Recovery**
- **5. Post-Incident Activity**

## **1. Run key points to unusual path on FIN-ACCT-L**

- **Incident Classification:** Low
- **Incident Handler:** Rishab Shorey
- **Verdict:** False positive
- **Time of attack:** 17/12/2026, 11:51:40 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** FIN-ACCT-L
- **Impact on the device:** N/A
- **Escalation Required:** No

## **2. Timeline**

- **2026-12-17T06:21:40.547Z** | Low | Run key points to unusual path | FIN-ACCT-L | src -
  - A startup registry value was written and flagged for its target path.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

N/A

### **3.2 Reason for Verdict**

Endpoint registry telemetry on FIN-ACCT-L (10.40.1.20) confirmed CORP\f2.accountant launched legitimate msedge.exe (PID 4268) at 06:21:39Z, triggering Edge's standard Startup Boost registry entry (MicrosoftEdgeAutoLaunch --no-startup-window). Seconds later (06:22:02Z), the user attempted to access /portal/admin on CORP-SRV-APP01 (10.20.1.10:443) five times and was successfully blocked (HTTP 403)

## **4. Remediation Phase**

### **4.1 Recovery**

N/A

## **5. Post-Incident Activity**

Confirmed benign endpoint behavior and closed alert with no host isolation required.
