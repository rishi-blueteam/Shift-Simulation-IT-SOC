# **Incident Report INC-010**

## **Index**

- **1.  Multiple service probes at perimeter on CORP-FW-01**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Containment**
  - **4.2 Eradication**
  - **4.3 Recovery**
- **5. Post-Incident Activity**

## **1.  Multiple service probes at perimeter on CORP-FW-01**

- **Incident Classification:** Medium
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:50:24 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** CORP-FW-01
- **Impact on the device:** No impact detected
- **Escalation Required:** No
- **Source IP:** 198.51.100.200
- **Destination:** 203.0.113.5

## **2. Timeline**

- **2026-12-17T06:20:24.902Z** | Medium | Multiple service probes at perimeter | CORP-FW-01 | src 198.51.100.200
  - One external source attempted connections to multiple service ports on a public address.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

NMAP Scan detected targeting multiple ports over short period of time which are: 21,22,23, 25, 152, 135, 445, 1433, 1512, 3389, 5900, 8080.

- Un-verified Source IP Address: 198.51.100.200

### **3.2 Reason for Verdict**

- Multiple ports targeted for a port scan probably an NMAP Scan taking place to view an open port. 

## **4. Remediation Phase**

### **4.1 Containment**

- Ensure to block the IP Address right away which is scanning multiple ports. Add the scanning IP address (and its /24 subnet if the scan is distributed across multiple adjacent IPs) to your perimeter firewall's Block/Deny list and WAF.
- Run through the TI to ensure it is malicious or sagfe

### **4.2 Eradication**

- All probes were denied.
- Ensure unnecessary management ports (RDP, SMB, WinRM, database ports) are completely closed externally.

### **4.3 Recovery**

- Configure the Intrusion Prevention System (IPS) or firewall rate-limiting rules to automatically shun/blacklist IPs that exceed a threshold of port connection attempts within a short window.
- 

## **5. Post-Incident Activity**


