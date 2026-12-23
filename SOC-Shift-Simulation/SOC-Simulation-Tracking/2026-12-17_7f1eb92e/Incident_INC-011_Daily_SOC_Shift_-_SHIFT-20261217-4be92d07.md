# **Incident Report INC-011**

## **Index**

- **1. Repeated internal access denials on CORP-RTR-01**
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

## **1. Repeated internal access denials on CORP-RTR-01**

- **Incident Classification:** High
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:50:50 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** CORP-RTR-01
- **Impact on the device:** High-priority internal reconnaissance or lateral movement attempt. 
- **Escalation Required:** Yes
- **Source IP:** 10.60.1.20

## **2. Timeline**

- **2026-12-17T06:20:50.991Z** | Medium | Repeated internal access denials | CORP-RTR-01 | src 10.60.1.20
  - One internal source was repeatedly denied connections to another department subnet.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

- Internal access from Developer team to Finance team taking place via internal probing, which is targeting multiple destination IP Address.
- All of the probes were denied.
- Targeted IP were : 10.40.1.20, 10.40.1.10, 10.40.1.30


### **3.2 Reason for Escalation**

- No other malicious activity is to be seen, deeper investigation is supposed to be visible. 

### **3.3 Reason for Verdict**

- Internal Probing for possible lateral movement is detected. Less logs shown but a strong indicator especially due to an internal probing taking place is a high risk to be monitored properly.

## **4. Remediation Phase**

### **4.1 Containment**

- Use your EDR (e.g., Elastic Defend, Defender, CrowdStrike) to network-quarantine the internal source IP/hostname immediately so it can only communicate with your management console.
- Check who was logged into the source host at the time of the denied connections (User has to be messaged specifically for this particular activity.)
- Check internal firewall/router ACL logs to ensure 100% of connection attempts from that source IP to the target subnet


### **4.2 Eradication**

- No sign of infiltration of exfiltration taking place.

### **4.3 Recovery**

- Run an Antivirus check. 
- Release the host from EDR quarantine and place both the host and user account under heightened SIEM monitoring for 7–14 days.
- Ensure the internal firewall follows a strict Default Deny policy between department subnets

## **5. Post-Incident Activity**


