# **Incident Report INC-005**

## **Index**

- **1. High Member added to privileged group on CORP-SRV-APP01**
- **2. Timeline**
- **3. Detection and Analysis**
  - **3.1 Indicators of Compromise**
  - **3.2 Reason for Escalation**
  - **3.3 Reason for Verdict**
- **4. Remediation Phase**
  - **4.1 Recovery**
- **5. Post-Incident Activity**

## **1. High Member added to privileged group on CORP-SRV-APP01**

- **Incident Classification:** High
- **Incident Handler:** Rishab Shorey
- **Verdict:** True positive
- **Time of attack:** 17/12/2026, 11:52:47 am
- **Attack Type:** Daily SOC Shift - SHIFT-20261217-4be92d07
- **Infected device (who):** CORP-SRV-APP01
- **Impact on the device:** N/A
- **Escalation Required:** Yes

## **2. Timeline**

- **2026-12-17T06:22:47.821Z** | High | Member added to privileged group | CORP-SRV-APP01 | src -
  - An account was added to an administrative global group.

## **3. Detection and Analysis**

### **3.1 Indicators of Compromise**

- **Group Member added to the administrator privileged group by**: it2.net (Networking Department)
- **Username added**: GG-Server-Admins 

### **3.2 Reason for Escalation**

- IT Team Help desk has to ensure the account privileges for the user be set rightly for the networking guy.

### **3.3 Reason for Verdict**

The actual verdict shall be on hold. This activity can be confirmed from the HR and the IT team and can be resolved at their level. 

- Special privileges were assigned by a user internally by networking guy. As per privileges, networking guys doesn't have the required access to add or assign special privileges to any new user at all. 
![alt text](image-3.png)
- New user was assigned admin privileges, as seen in the alert.
![alt text](image-1.png)
- User was successfully added to the admin group eventually.
![alt text](image-2.png)


## **4. Remediation Phase**

### **4.1 Recovery**

- To ensure that the new user rights have been revoked, and networking guy has the right permissions to help to do their own respective task itself and no other extra It privileges 

## **5. Post-Incident Activity**

The conclusion would be that improper access control rights were given to the networking user which allowed him to take control of the situation and add his own desired user by giving privilege access as an admin to the other user. 
