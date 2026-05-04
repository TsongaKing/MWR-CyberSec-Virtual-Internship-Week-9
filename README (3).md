# 🔐 MWR CyberSec Virtual Internship — Week 9
## File Upload Vulnerabilities & Remote Code Execution

![TryHackMe](https://img.shields.io/badge/Platform-TryHackMe-red?style=flat-square&logo=tryhackme)
![Difficulty](https://img.shields.io/badge/Difficulty-Medium-orange?style=flat-square)
![Progress](https://img.shields.io/badge/Completion-90%25-green?style=flat-square)
![Week](https://img.shields.io/badge/Week-9-blue?style=flat-square)

---

## 📋 Overview

This repository documents my Week 9 work for the **MWR CyberSec Virtual Internship**, completed on the TryHackMe platform. The focus of this week was **File Upload Vulnerabilities and Remote Code Execution (RCE)** — one of the most critical vulnerability classes in web application security.

The room covered a progressive set of challenges, starting from basic file overwriting and building up to bypassing multiple layers of server-side security controls, obtaining reverse shells, and escalating privileges to root.

---

## 🎯 Room Details

| Field | Details |
|---|---|
| **Room** | MWR CyberSec Week 9 — File Upload Vulnerabilities |
| **Platform** | TryHackMe |
| **Difficulty** | Medium |
| **Duration** | 90 minutes |
| **Tasks Completed** | 9 / 10 (90%) |
| **Flags Captured** | 7 |
| **Username** | KingTsonga |
| **Completion Count** | 9 (0 incomplete) |

---

## 📚 Topics Covered

- **File Upload Vulnerabilities** — What they are and why they're dangerous
- **Remote Code Execution (RCE)** — Achieving code execution via malicious uploads
- **Web Shells** — Uploading and activating PHP web shells
- **Reverse Shells** — Getting an interactive shell back to the attacker
- **Client-Side Filter Bypass** — Bypassing JavaScript-based upload filters
- **Server-Side Filter Bypass** — Bypassing extension blacklists using alternative extensions
- **Magic Number Spoofing** — Prepending file signatures to disguise malicious files
- **MIME Type Manipulation** — Changing Content-Type headers via Burp Suite
- **Post-Exploitation** — Privilege escalation from www-data to root
- **SUID Binary Exploitation** — Symlink attacks on SUID binaries

---

## 🗂️ Tasks Breakdown

### ✅ Task 1 — Introduction
Read through the room introduction and resources including OWASP File Upload Cheat Sheet and PortSwigger documentation.

---

### ✅ Task 2 — General Concepts
Studied the general methodology for exploiting file upload vulnerabilities including enumeration steps and how to identify server-side filters.

---

### ✅ Task 3 — File Overwriting
**Target:** `overwrite.uploadvulns.thm`

Identified the image filename from page source (`mountains.jpg`) and overwrote it by uploading a file with the same name. Demonstrated that servers without proper file naming protection are vulnerable to content replacement.

**Key Technique:** Viewing page source to identify existing file names, uploading files with matching names.

---

### ✅ Task 4 — Remote Code Execution via Shell Upload
**Target:** `shell.uploadvulns.thm`

Enumerated the server using Gobuster to find the `/resources/` upload directory. Uploaded a PHP reverse shell (Pentest Monkey php-reverse-shell.php), started a Netcat listener, and activated the shell by navigating to the uploaded file URL.

**Key Techniques:**
- Gobuster directory enumeration
- PHP reverse shell modification and upload
- Netcat listener (`nc -lvnp 1234`)

---

### ✅ Task 5 — Filter Theory
Studied the differences between client-side and server-side filtering, and the various types of filters including extension validation, MIME type checking, magic number validation, file length filtering, and file name filtering.

---

### ✅ Task 6 — Bypassing Client-Side Filtering
**Target:** `java.uploadvulns.thm`

Identified a JavaScript client-side filter in `client-side-filter.js`. Bypassed it entirely using `curl`, which does not execute JavaScript. This demonstrated that client-side-only validation provides zero real security.

**Key Technique:**
```bash
curl -X POST -F "fileToUpload=@/home/kali/Downloads/shell.php" -F "submit=Submit" http://java.uploadvulns.thm/
```

---

### ✅ Task 7 — Bypassing Server-Side Extension Blacklist
**Target:** `annex.uploadvulns.thm`

The server blocked `.php` and `.phtml` extensions. Enumerated alternative PHP extensions and found that `.php5` was accepted and executed by the server. The upload directory used timestamp-based random naming, requiring Gobuster to locate the uploaded file.

**Key Technique:** Using `.php5` extension to bypass a blacklist that only blocked `.php` and `.phtml`.

---

### ✅ Task 8 — Bypassing Magic Number Validation
**Target:** `magic.uploadvulns.thm`

The server validated uploads by checking magic bytes (first few bytes of the file). The server only accepted GIF files. By prepending `GIF89a` magic bytes to a PHP reverse shell, the magic number check was fooled into accepting the file, while Apache still executed it as PHP.

**Key Technique:**
```bash
printf 'GIF89a' | cat - shell.php > shell_magic.php
file shell_magic.php  # Returns: GIF image data
```

---

### ⏳ Task 9 — Final Challenge (Jewel)
**Target:** `jewel.uploadvulns.thm`

A Node.js-based application with multiple layers of filtering including client-side MIME/extension checks and server-side validation. The upload directory used 3-character random naming with no directory listing. File location proved difficult to determine within the session time due to high network latency (South Africa to Asia region).

**Status:** Partially completed — shell upload technique identified, file location enumeration ongoing.

---

### ✅ Task 10 — Real-World CTF: Plain CV Drop Application
**Target:** `10.113.183.73`

A realistic PHP CV upload application with multiple security controls: CSRF protection, extension whitelisting (PDF/DOC/DOCX/ODT/TXT), MIME type validation, and file content checking. Both a user flag and root flag were required.

**Phase 1 — Initial Access:**
- Enumerated the application with Gobuster — found `/uploads/`, `/admin/`, `review.php`
- Created a PHP webshell with PDF magic bytes prepended
- Used Burp Suite to intercept the upload and change the filename from `.pdf` to `.php`
- Confirmed RCE as `www-data`
- Obtained a reverse shell via mkfifo

**Phase 2 — Privilege Escalation:**
- Identified SUID binary `/usr/local/bin/patch_note` (owned by root)
- Analysed binary behaviour: appends user input to `/var/www/patch_history` if it exists
- Created a symlink from `/var/www/patch_history` to `/etc/sudoers`
- Ran the SUID binary and appended `www-data ALL=(ALL) NOPASSWD: ALL`
- Used `sudo` to read the root flag

**Key Techniques:**
- Combined bypass: PDF magic bytes + Burp Suite filename modification
- SUID binary exploitation via symlink attack on `/etc/sudoers`

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| **Gobuster** | Web directory and file enumeration |
| **Burp Suite** | HTTP request interception and modification |
| **Netcat** | Reverse shell listener |
| **curl** | Direct file upload, client-side filter bypass |
| **OpenVPN** | TryHackMe VPN connection |
| **Kali Linux** | Attacker operating system |
| **Firefox** | Browser with Burp proxy |
| **php-reverse-shell** | Pentest Monkey PHP reverse shell |
| **Python3** | Password hash generation for privesc |

---

## 🔑 Key Takeaways

- **Client-side validation is never enough** — any JavaScript filter can be bypassed with curl or Burp Suite
- **Extension blacklists are weaker than whitelists** — there are too many alternative extensions to block them all
- **Magic bytes can be spoofed** — prepending valid magic bytes fools basic content-type checks
- **Real security requires multiple layers** — combining extension + MIME + magic bytes + content scanning
- **SUID binaries are high-risk** — any SUID binary that writes to user-controlled paths can be exploited
- **Always enumerate first** — Gobuster is essential for finding upload directories and hidden pages
- **Files stored in the web root are dangerous** — uploads should always be stored outside the web root

---

## 📖 References

- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP Unrestricted File Upload](https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload)
- [PortSwigger File Upload Vulnerabilities](https://portswigger.net/web-security/file-upload)
- [TryHackMe Platform](https://tryhackme.com)
- [Pentest Monkey PHP Reverse Shell](https://pentestmonkey.net/tools/web-shells/php-reverse-shell)

---

## 👤 Author

**KingTsonga** — MWR CyberSec Virtual Internship Participant  
Week 9 | April–May 2026

---

*This write-up is for educational purposes only. All testing was performed on dedicated TryHackMe machines in a controlled environment.*
