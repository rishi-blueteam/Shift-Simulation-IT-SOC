# **Incident Report INC-008**

## **Index**

- **1. Recurring outbound connections on MGMT-HOD-L**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Escalation**
  - **3.3 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Containment**
  - **4.2 Recovery**
- **5. Post-Incident Activity**

## **1. Recurring outbound connections on MGMT-HOD-L**

- **Incident Classification:** High
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:51:52 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** MGMT-HOD-L
- **Impact on the device:** - Outbound connection to a unknown IP Address
- **Escalation Required:** Yes
- **Source IP:** 10.30.1.12
- **Destination:** 198.51.100.230:443

## **2. Timeline**

- **2026-12-17T06:21:52.009Z** | Medium | Recurring outbound connections | MGMT-HOD-L | src 10.30.1.12
  - A workstation made repeated outbound connections to the same external address.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

- Destination IP Address: 198.51.100.230
-  Suspicious file activity from: C:\Program Files\VendorSync\syncagent.exe 

### **3.2 Reason for Escalation**

- **Outbound connection** made to an external IP address. No record of log for any script execution or any malicious file ran by the user, upon user activity. 
 

### **3.3 Reason for Verdict**

- Outbound connection to an external IP is a high risk for data exfiltration.
![alt text](image-4.png)
- Firewall rules and router rules have to be updated to block the egress connection, so that the outbound unverified destination IP address must not be accessed in any manner at all.
![alt text](image-5.png)

The theory is an executable file which is the syncaget.exe is giving such a verdict that it attempts to form a connection with the destination IP address for 6 particular times.
![alt text](image-6.png)

- No other suspicious activity detected from the source IP address or the user name at all. 

## **4. Remediation Phase**

### **4.1 Containment**

- Ensure to block the external IP address from the firewall and create the firewall rule that will block communication over port 443.
- Do a anti virus scan to check for any malicious file hash on the HOD system right away.

### **4.2 Recovery**

- Ensure no connection is taking place with the external IP address, block and test it via the firewall right away.

## **5. Post-Incident Activity**


