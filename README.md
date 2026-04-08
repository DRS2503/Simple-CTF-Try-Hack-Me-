# Simple-CTF-Try-Hack-Me-
First CTF 

## Overview
A walkthrough of a Linux-based CTF machine involving FTP enumeration, credential discovery, SSH access, and privilege escalation via a sudo misconfiguration.

## Enumeration
Nmap
Initial Nmap scan revealed three open ports:

Port 21 — FTP (vsftpd 3.0.3)
Port 80 — HTTP
Port 2222 — SSH

A vulnerability scan using --script vuln identified a denial-of-service vulnerability on the HTTP server. This was noted but not useful for gaining access.
Running a full service scan with -sV -sC.

## FTP — Anonymous Login
vsftpd 3.0.3 has no known default credentials. It authenticates against system users, meaning any valid FTP login corresponds to a real user on the machine. However, anonymous login is a common misconfiguration worth checking immediately.
nmap -p 21 --script ftp-anon <target>
The scan confirmed anonymous login was enabled.

FTP — File Discovery
Logged in via anonymous FTP:
Username: anonymous
Password: (blank)
Used ls -la to reveal all files including hidden ones. Found a single file:
ForMitch.txt
The contents of the file revealed that a system user named mitch had set a weak password that had already been cracked by whoever left the note. The password was also described as being reused across services.
SSH — Brute Force
With a known username and the knowledge that the password was weak, the attack surface narrowed significantly. Rather than using a large wordlist like rockyou.txt, a smaller focused list was used first.
hydra -l mitch -P /usr/share/wordlists/fasttrack.txt ssh://<target>:2222
The password secret was found quickly.
Logged in via SSH:
bashssh mitch@<target> -p 2222

## Privilege Escalation
Sudo Enumeration
After gaining access as mitch, checked sudo permissions:
sudo -l
The output showed that mitch could run vim as root without a password.
Vim Shell Escape
Vim has a built-in feature that allows executing shell commands from within the editor using :!. Because vim was launched as root via sudo, any shell spawned from within it inherits root privileges.
bashsudo vim -c ':!/bin/bash'
The -c flag tells vim to execute a command immediately on startup. The command :!/bin/bash shells out to bash. Since vim is running as root, the resulting shell is a root shell.
Root access confirmed.

## Vulnerability Summary
VulnerabilityDetailAnonymous FTP enabledAllowed unauthenticated access to the filesystem Sensitive file exposed via FTPUsername leaked in a plaintext noteWeak passwordCracked using a small common password listPassword reuseSame credentials used across FTP and SSHSudo misconfigurationvim granted sudo access, enabling shell escape to root

## Lessons and Mitigations
Anonymous FTP
Disable anonymous FTP unless explicitly required. In vsftpd, set:
anonymous_enable=NO
Weak and Reused Passwords
Enforce strong password policies and ensure passwords are not reused across services. A password cracked from one service should never grant access to another.
Sudo Misconfiguration
Granting sudo access to any binary that can spawn a shell or execute external commands is effectively equivalent to granting unrestricted root access. This includes editors like vim, pagers like less and man, and scripting languages like python.
The correct approach for allowing a user to edit files as root is to use sudoedit, which is specifically designed to prevent shell escape:
mitch ALL=(root) sudoedit /specific/file.txt
Any binary that appears in a user's sudo permissions should be checked against GTFOBins, which documents known shell escape and privilege escalation techniques for common Unix binaries.

## Tools Used
Nmap
Hydra
Standard FTP client
