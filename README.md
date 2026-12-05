# Pickle Rick - TryHackMe 

* **Name:** Jad Nabil bin Jefri
* **Student ID:** 52215226019
* **Class:** L01-B01
* **Lab:** 5

---

## Objective
Help Rick recover the three secret ingredients required to create his potion by identifying and exploiting vulnerabilities in the target machine.


## Introduction
This lab focuses on performing a vulnerability assessment and penetration test against the Pickle Rick vulnerable machine from TryHackMe. 

---

## 1. Reconnaissance
### Nmap Scan

**Command:**

```bash
nmap -sC -sV 10.49.147.231
```

**Evidence:**

<img width="972" height="317" alt="image" src="https://github.com/user-attachments/assets/a6ba30f8-cdc8-43b0-aad7-e0976322e407" />


**Findings:**

* `22/tcp` — `open` — `ssh` (OpenSSH
* `80/tcp` — `open` — `http` (Apache Web Server)
* Website title: `"Rick is sup4r cool"`

**Analysis:**

The target exposes an SSH service and a web server. Since no credentials were provided, the web server on port 80 is the primary attack surface.


---

## 2. Web Enumeration & Information Disclosure

### Source Code Analysis

**Procedure:** 

Accessed the target website at `http://10.49.147.231` and viewed the page source (`Ctrl + U`). 

**Findings:**

A hidden HTML comment revealing a username:
```html
<!-- Username: R1ckRul3s -->
```

* **Evidence:** `
  
  <img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/fb4bcbe9-b74c-497e-81be-c24eb81fb5d4" />

  <img width="1376" height="578" alt="image" src="https://github.com/user-attachments/assets/5523afd8-b9ac-4f7c-89c0-e340ac3f7a91" />

**Analysis:**

This represents an **Information Disclosure** vulnerability. Developers often leave comments in the source code containing sensitive data. In this case, it leaked a valid username.

### `robots.txt` Enumeration

**Procedure:** 

Navigated to `http://10.49.147.231/robots.txt`, which returned a single string:
```text
Wubbalubbadubdub
```
**Evidence:**

<img width="920" height="127" alt="image" src="https://github.com/user-attachments/assets/6d085620-cfb9-48cf-8da9-9f6f8826b1fd" />

**Findings:** 

The file returned a single string:
```text
wubbalubbadubdub
```

**Analysis:**

The `robots.txt` file is intended to instruct search engine crawlers, but it often hides sensitive directories. Here, it leaked a potential password.

### 3. Directory Enumeration (Gobuster)

**Command:**

```bash
gobuster dir -u http://10.49.147.231 -w /usr/share/wordlists/dirb/common.txt
```

**Evidence:**

  <img width="777" height="447" alt="image" src="https://github.com/user-attachments/assets/8535d220-f90e-4409-8274-6a53a65dbf06" />

**Findings:**

Discovered `/assets` and /`robots.txt`.

**Analysis:**

> The `/assets` directory contained several files, including `portal.jpg`, providing a clue that a hidden login portal existed.

---

## Vulnerability Analysis

During enumeration, several security weaknesses were identified which could be chained together to compromise the target machine.

| Vulnerability | Severity | Description |
|--------------|-----------|-------------|
| Information Disclosure (HTML Comments) | Medium | The website source code exposed a valid username (R1ckRul3s). |
| Information Disclosure (robots.txt) | Medium | The robots.txt file revealed a string that was later used as a password. |
| Weak Credential Exposure | High | Valid login credentials were exposed through publicly accessible resources. |
| Command Execution Functionality | Critical | The Rick Portal allowed commands to be executed directly on the server. |
| Sudo Misconfiguration | Critical | The www-data user was allowed to execute commands as root without a password. |

**Analysis:**

Individually, each vulnerability presents a security risk. However, when combined, they enabled a complete compromise of the system. Information disclosure led to credential discovery, which allowed access to the administrative portal. The portal exposed command execution functionality, and a sudo misconfiguration ultimately provided root-level access.


## 4. Exploitation & Initial Access

## Authentication

**Procedure:** Accessed the login portal at `http://10.49.147.231/login.php` and authenticated using the discovered credentials:

**Credentials Used:**

* **Username:** `R1ckRul3s`
* **Password:** `Wubbalubbadubdub`

**Evidence:** 

<img width="957" height="691" alt="image png" src="https://github.com/user-attachments/assets/ffd9b308-8e7d-43de-be85-9087ce6dfb20" />

**Findings:**

Successfully authenticated to the Rick Portal (`portal.php`)

**Analysis:**

By combining the username found in the source code and the password found in `robots.txt`, authenticated was bypassed. This highlights the danger of poor credential management and information leakage.

---

## Command Execution & Enumeration

**Evidence:**

<img width="1631" height="436" alt="image" src="https://github.com/user-attachments/assets/a690c525-a703-4835-89ce-4956d1a86ba6" />

**Findings:**

The portal provided a web-based command execution interface. Running basic commands confirmed we were executing commands as the web server user.

### Verify Current User & Directory

```bash
whoami
```
```text
www-data

```bash
pwd
```
```text
/var/www/html
```

---

## 5. Post-Exploitation & Flag Retrieval

### Ingredient #1 Retrieval

After gaining access to the command execution portal, file enumeration was performed to identify the first ingredient.

**Command:**

```bash
less Sup3rS3cretPickl3Ingred.txt
```

**Evidence:** 

<img width="957" height="386" alt="image png (2)" src="https://github.com/user-attachments/assets/46884bae-baec-4a51-9f18-c58b7f4fcbdd" />

**Findings:**

The first ingredient was:
`mr.meeseek hair`

**Analysis:**

The command execution functionality enabled direct interaction with files stored on the target system. This confirmed that user input submitted through the portal was executed by the underlying operating system.

### Ingredient #2 Retrieval

**Purpose:**

User directories were enumerated to identify additional ingredient files.

**Command:**

```bash
ls /home
less /home/rick/"second ingredients"
```
**Evidence:**

<img width="960" height="496" alt="Screenshot 2026-11-21 153034" src="https://github.com/user-attachments/assets/58adc8f3-64e5-41e1-964e-9dfab5ec8416" />

**Findings:**

The second ingredient was:
`1 jerry tear`

**Analysis:**

The ability to browse user directories demonstrated the severity of the command execution vulnerability. Sensitive files belonging to other users were accessible through the portal.

---

## 6. Privilege Escalation

### Sudo Misconfiguration

**Purpose:**

Privilege escalation opportunities were investigated after obtaining command execution.

**Command:**

```bash
sudo -l
```

**Evidence:**

<img width="958" height="427" alt="Screenshot 2026-11-21 152425" src="https://github.com/user-attachments/assets/df9a23ac-1058-4b46-a9d9-ceca3d2f3770" />

**Findings:**

The output revealed that `www.data` can run **ALL** commands as `root` without a password

**Analysis:**

This is critical **Sudo Misconfiguration**. Allowing a low-privileged web user to execute any command as root without a password is a severe vulnerability. It completely undermines the operating system's access controls.

### Ingredient #3 Retrieval

**Purpose:**

After obtaining root privileges, the root directory was investigated for the final ingredient.

**Command:**
```bash
sudo ls /root
```
```text
3rd.txt
snap
```

Read the final ingredient file:
```bash
sudo less /root/3rd.txt
```
```text
fleeb juice
```
* **Evidence:**
   
  <img width="961" height="431" alt="image png (4)" src="https://github.com/user-attachments/assets/c2b7ce7b-a350-4168-a829-c7a9299a803e" />

**Findings:**

The final ingredient was:

` fleeb juice`

**Analysis:**

Access to the root directory confirmed that full administrative privileges had been obtained. This represents a complete compromise of the target machine.

---

# Conclusion

The Pickle Rick machine was successfully compromised through a chain of vulnerabilities. Information disclosed within the website source code and robots.txt file exposed valid credentials that enabled access to the administrative portal. The portal contained a command execution feature which allowed direct interaction with the operating system.

Further investigation revealed a critical sudo misconfiguration that allowed commands to be executed as root without requiring authentication. This ultimately resulted in complete system compromise and retrieval of all three ingredients required for the challenge.

This lab demonstrates the risks associated with information disclosure, weak credential management, insecure command execution functionality, and improper privilege management. Even seemingly minor security weaknesses can be combined to achieve full administrative access.
