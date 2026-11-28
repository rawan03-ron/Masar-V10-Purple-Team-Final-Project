# 🛡️ BAZAARJO — Purple Team Cyber Range Final Project (`Masar V10`)

**Lead Security Engineer & Author:** Rawan Nassef Samreen  
**Project Collaborator:** Fatema  
**Institution:** Tafila Technical University (TTU) / National Cyber Security Center (NCSC)  
**Program:** Masar V10 Cybersecurity Program (End-to-End Attack & Defense Lifecycle Simulation)  
**Target Environment:** 3-Tier Lab (`VM1 Target`, `VM2 Wazuh SIEM`, `VM3 Attacker` on Localhost `10.10.10.130`)  
**Classification:** `TLP:WHITE` — Comprehensive Cybersecurity Portfolio Case Study  

---

## 1. Executive Summary & Project Overview

This end-to-end **Purple Team** project demonstrates the complete lifecycle of **developing, attacking, defending, and patching** a custom PHP/Apache e-commerce web application (**"RAWAN & FATEMA"**) built from scratch inside an isolated 3-tier virtual lab:

1. **Full-Stack Development & SIEM Observability (Student 1):** Built a custom vulnerable PHP web application from scratch and configured centralized real-time log forwarding (`Filebeat` ➔ `Wazuh SIEM`) for Apache access and system audit logs.
2. **Offensive Penetration Testing (Student 2):** Conducted a black-box penetration test uncovering and exploiting four critical vulnerabilities (**SQL Injection**, **Arbitrary File Upload / RCE**, **OS Command Injection**, and **Stored XSS**).
3. **Incident Response & Detection Engineering (Student 3):** Reconstructed the full attack timeline in **Wazuh SIEM**, performed forensic containment by purging uploaded web shells, and engineered custom DQL detection queries.
4. **Code Remediation, Git Patching & Re-Testing (Student 4):** Refactored the vulnerable PHP source code under **Git** version control (`d715b36` ➔ `c978faa`) and verified patch effectiveness through re-exploitation testing.

---

## 2. Architecture, Visibility & Log Forwarding (Student 1)

The lab infrastructure was initialized with full observability. Wazuh SIEM was deployed on VM2 to ingest and index real-time security events originating from VM1 via Filebeat `filestream` inputs.

<p align="center">
  <img src="images/01-lab-architecture-diagram.png" alt="Lab Architecture Diagram for Masar V10 Final Project" width="850" />
</p>
<p align="center">
  <img src="images/02-filebeat-log-forwarding.png" alt="Filebeat Log Forwarding Configuration" width="850" />
</p>

---

## 3. Penetration Testing & Exploitation Report (Student 2)

Black-box testing against the **RAWAN & FATEMA** portal identified and weaponized four critical vulnerabilities to achieve remote code execution:

* **SQL Injection (`login.php`):** Bypassed authentication logic using `' OR '1'='1`.
* **Arbitrary File Upload (`profile.php`):** Uploaded an interactive PHP web shell (`uploads/exploit.php`) to execute system commands (`whoami`, `cat /etc/passwd`, `ls -la`).
* **OS Command Injection (`tracking.php`):** Chained commands (`127.0.0.1 ; whoami`) into the shipment tracking utility.
* **Stored Cross-Site Scripting (`feedback.php`):** Executed persistent JavaScript payloads (`<script>alert('Hacked by Rawan')</script>`).

<p align="center">
  <img src="images/03-vulnerable-ecommerce-home.png" alt="RAWAN & FATEMA Portal Homepage" width="850" />
</p>
<p align="center">
  <img src="images/04-sqli-auth-bypass.png" alt="SQL Injection Authentication Bypass" width="850" />
</p>
<p align="center">
  <img src="images/05-file-upload-webshell.png" alt="Arbitrary PHP File Upload Success" width="850" />
</p>
<p align="center">
  <img src="images/06-rce-webshell-etc-passwd.png" alt="Reading /etc/passwd via RCE Web Shell" width="850" />
</p>
<p align="center">
  <img src="images/07-cmdi-tracking-exploit.png" alt="OS Command Injection on Tracking Page" width="850" />
</p>
<p align="center">
  <img src="images/08-stored-xss-exploit.png" alt="Stored XSS Feedback Form Alert" width="850" />
</p>
---

## 4. Incident Response, Containment & SIEM Detection (Student 3)

### 4.1 Wazuh SIEM Timeline Reconstruction
The Blue Team analyzed 86 indexed security events and alert evolution in Wazuh SIEM to reconstruct the attacker's methodology and map events to MITRE ATT&CK.

<p align="center">
  <img src="images/09-wazuh-siem-dashboard.png" alt="Wazuh SIEM Security Events Dashboard" width="850" />
</p>

### 4.2 Forensic Containment & Artifact Purge
Conducted forensic artifact hunting on VM1, locating newly created PHP web shells (`/var/www/html/uploads/exploit.php`), verifying cron tabs for persistence, and safely purging the malicious files.

```bash
sudo find /var/www/html -name "*.php" -newer /var/www/html/index.php
sudo rm /var/www/html/masar/exploit.php
sudo rm /var/www/html/uploads/exploit.php
sudo crontab -l
```

<p align="center">
  <img src="images/10-ir-webshell-containment.png" alt="Purging Attacker Web Shell Artifacts" width="850" />
</p>

---

## 5. Code Remediation & Re-Exploitation Verification (Student 4)

To permanently resolve the identified vulnerabilities, the application codebase was refactored under Git version control (`d715b36` ➔ `c978faa`) and verified via re-exploitation testing:
* **`login.php`:** Replaced insecure comparisons with strict type-safe matching (`===`).
* **`tracking.php`:** Integrated `FILTER_VALIDATE_IP` and `escapeshellarg()` to neutralize OS command injection.
* **`feedback.php`:** Applied `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` to prevent Stored XSS.
* **`profile.php`:** Implemented strict MIME-type validation (`finfo_file`), extension allowlists (`JPG`, `PNG`, `PDF`), and randomized renaming (`uniqid()`).

<p align="center">
  <img src="images/11-git-remediation-commits.png" alt="Git Commit History and Diff Summary for Security Fixes" width="850" />
</p>
<p align="center">
  <img src="images/12-retest-patch-verification.png" alt="Re-Test Confirmation Blocking Unauthorized File Upload" width="850" />
</p>

---

## 6. Conclusion

The **Masar V10 Final Project** successfully fulfilled all multi-role objectives, demonstrating robust coordination between offensive penetration testing, defensive SIEM monitoring, incident containment, and secure software development lifecycle (SDLC) code patching.
