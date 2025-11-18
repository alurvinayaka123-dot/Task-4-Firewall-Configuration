# Task-4-Firewall-Configuration
# 🔥 Cyber Security Internship – Task 4  
## **Firewall Setup & Traffic Filtering (Windows/Linux)**

This repository contains the full submission for **Task 4: Setup and Use a Firewall** on Windows Firewall or Linux UFW.

---

## 📌 **Objective**
To configure, test, and document firewall rules such as:
- Blocking a specific port (e.g., 23 - Telnet)
- Allowing a safe port (e.g., 22 - SSH)
- Viewing and understanding inbound/outbound rules

---

## 🛠️ **Tools Used**
### Option A – Windows Firewall  
or  
### Option B – Linux UFW (Uncomplicated Firewall)

---

## 🧪 **Steps Performed**
### **1️⃣ Listed Current Firewall Rules**
- Viewed inbound/outbound rules  
- Took a screenshot of the firewall rule list

### **2️⃣ Blocked an Insecure Port (Telnet – Port 23)**  
For Linux:
```
sudo ufw deny 23
```

For Windows (PowerShell):
```
New-NetFirewallRule -DisplayName "Block Telnet 23" -Direction Inbound -LocalPort 23 -Protocol TCP -Action Block
```

### **3️⃣ Allowed SSH (Port 22)**
Linux:
```
sudo ufw allow 22
```

Windows:
```
New-NetFirewallRule -DisplayName "Allow SSH 22" -Direction Inbound -LocalPort 22 -Protocol TCP -Action Allow
```

### **4️⃣ Tested the Rules**
Used:
```
Test-NetConnection -Port 23 127.0.0.1
```
or
```
sudo ufw status
```

### **5️⃣ Removed Test Rule**
Restored firewall to original state after testing.

---

## 📄 **Files in This Repository**
```
README.md
firewall_report.md
commands.txt
screenshots/
    ├── ufw_status.png
    ├── windows_firewall_rule.png
```

---

## 📝 **Summary**
This task demonstrates:
- Basic firewall administration  
- Understanding traffic filtering  
- Knowledge of inbound/outbound rule differences  
- Blocking insecure protocols (e.g., Telnet)

---

## ✔️ **Submission Status**
This repository is ready to submit.
