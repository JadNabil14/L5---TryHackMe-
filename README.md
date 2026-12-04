# Pickle Rick - TryHackMe 

* **Name:** Jad Nabil bin Jefri
* **Student ID:** 52215226019
* **Class:** L01=B01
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

**Procedure:** Accessed the target website at `http://10.49.147.231` and viewed the page source (`Ctrl + U`). 

**Findings:**
A hidden HTML comment revealing a username:
```html
<!-- Username: R1ckRul3s -->
```

* **Evidence:** `Username: R1ckRul3s`
  
  <img width="1917" height="662" alt="image" src="https://github.com/user-attachments/assets/fb4bcbe9-b74c-497e-81be-c24eb81fb5d4" />

  <img width="1376" height="578" alt="image" src="https://github.com/user-attachments/assets/5523afd8-b9ac-4f7c-89c0-e340ac3f7a91" />

**Analysis:**

This represents an **Information Disclosure** vulnerability. Developers often leave comments in the source code containing sensitive data. In this case, it leaked a valid username.

### `robots.txt` Enumeration

**Procedure:** Navigated to `http://10.49.147.231/robots.txt`, which returned a single string:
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
The `robot.txt` file is intended to instruct search engine crawlers, but it often hides sensitive directories. Here, it leaked a potential password.

### 3. Directory Enumeration (Gobuster)

**Command:**
```bash
gobuster dir -u http://10.49.147.231 -w /usr/share/wordlists/dirb/common.txt
```

**Evidence:**

  <img width="777" height="447" alt="image" src="https://github.com/user-attachments/assets/8535d220-f90e-4409-8274-6a53a65dbf06" />

**Findings:**
Discovered `/assets` and /`robot.txt`.

**Analysis:**
> The `/assets` directory contained several files, including `portal.jpg`, providing a clue that a hidden login portal existed.

---

## 3. Exploitation & Initial Access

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
By combining the username found in the source code and the password found in `robot.txt`, authenticated was bypassed. This highlight the danger of poor credential management and information leakage.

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

## 4. Post-Exploitation & Flag Retrieval

### Ingredient #1
Notice that standard commands like `cat` may be disabled on the portal, so `less` was used to read the file:
```bash
less Sup3rS3cretPickl3Ingred.txt
```
```text
mr. meeseek hair
```
**Evidence:** 
<img width="957" height="386" alt="image png (2)" src="https://github.com/user-attachments/assets/46884bae-baec-4a51-9f18-c58b7f4fcbdd" />

**Findings:** 
`mr.meeseek hair`


### Ingredient #2

**Command:**

```bash
ls /home
less /home/rick/"second ingredients"
```

**Findings:**
`1 jerry tear`


---

## 5. Privilege Escalation

### Sudo Misconfiguration

**Command:**
```bash
sudo -l
```
**Findings:**
The output revealed that `www.data` can run **ALL** commands as `root` without a password

**Analysis:**
This is critical **Sudo Misconfiguration**. Allowing a low-privileged web user to execute any command as root without a password is a severe vulnerability. It completely undetermines the operating system's access controls.

### Ingredient #3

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
` fleeb juice`

---

## Final Answers

| Ingredient | Answer |
| :--- | :--- |
| **Ingredient #1** | `mr. meeseek hair` |
| **Ingredient #2** | `1 jerry tear` |
| **Ingredient #3** | `fleeb juice` |

---

## Conclusion 
All three secret ingredients were successfully recovered. This room demonstrated:
1. **Information Disclosure** (Source code comments and `robots.txt`).
2. **Remote Code Execution** (Web portal command injection)
3. **Sudo Misconfigurations** (Passwordless root execution)
