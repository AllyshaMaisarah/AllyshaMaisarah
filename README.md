<div align="center">

<img src="./banner.svg" alt="Allysha Maisarah, cybersecurity student" width="100%">

<img src="https://img.shields.io/badge/Student-Cybersecurity-8a73d6?style=flat-square&labelColor=1f1940" alt="Student: Cybersecurity"> <img src="https://img.shields.io/badge/Focus-Web_Security-8a73d6?style=flat-square&labelColor=1f1940" alt="Focus: Web Security"> <img src="https://img.shields.io/badge/Mindset-Break_%E2%80%A2_Learn_%E2%80%A2_Write-8a73d6?style=flat-square&labelColor=1f1940" alt="Mindset: Break • Learn • Write">

</div>

## ✦ About Me

I'm **Allysha Maisarah**, a cybersecurity student who learns by **breaking deliberately vulnerable machines** and writing up what I tried, what worked and why.

My labs so far cover **web security, enumeration, privilege escalation and packet analysis**. Each write-up shows the steps, the evidence and what I took away from it.

## 🛠️ Toolbox

<img src="./toolbox.svg" alt="Kali Linux, Nmap, Wireshark, Burp Suite, Metasploit, Nessus, Gobuster, Hydra and Docker" width="100%">

**Also used:** `enum4linux` · `dig` · `CyberChef`<br>
**Practised:** `SQL injection` · `XSS` · `JWT tampering` · `Service enumeration` · `Privilege escalation`

## 📂 Featured Write-ups

<div align="center">

<a href="https://github.com/AllyshaMaisarah/doomsday-1-walkthrough"><img src="./card-doomsday.svg" alt="Read the Doomsday: 1 write-up" width="48%"></a>
<a href="https://github.com/AllyshaMaisarah/Vulnerable-Machine-Bluemoon"><img src="./card-bluemoon.svg" alt="Read the BlueMoon write-up" width="48%"></a>
<a href="https://github.com/AllyshaMaisarah/owasp-juice-shop-walkthrough"><img src="./card-juiceshop.svg" alt="Read the OWASP Juice Shop write-up" width="48%"></a>
<a href="https://github.com/AllyshaMaisarah/TryHackMe-Walkthrough-TryHeartMe"><img src="./card-tryheartme.svg" alt="Read the TryHeartMe write-up" width="48%"></a>

</div>

<details>
<summary><b>✦ Doomsday 1: what I found and learned</b></summary>

- SQL injection in the employee portal login
- Command injection in the developer environment
- Insecure search-path handling in a privileged program
- **Lesson:** getting root wasn't enough. I had to read the specifications closely and test each idea against a baseline.

</details>

<details>
<summary><b>✦ BlueMoon: the path to root</b></summary>

- Found a hidden page with Gobuster, then a QR code holding FTP credentials
- Used a wordlist from the FTP server with Hydra to get SSH access
- Moved to a second user through an unsafe `sudo` script
- Reached root through `docker` group access

</details>

<details>
<summary><b>✦ OWASP Juice Shop: the five findings</b></summary>

- DOM-based cross-site scripting in the search bar
- Weak administrator credentials
- SQL injection login bypass
- Account takeover using information from a public page
- Password brute force with Burp Suite Intruder

</details>

<details>
<summary><b>✦ TryHeartMe: how the token trick worked</b></summary>

- The shop stored role and credits inside a JWT cookie
- Changing those values gave me admin access and enough credits
- **Lesson:** a server should never trust values that the user can edit

</details>

## 🌙 More Labs

- [Enumeration](https://github.com/AllyshaMaisarah/Lab---C5-Enumeration): NetBIOS, DNS, SMTP, FTP, SMB, SNMP and more
- [Scanning, packet analysis and vulnerability assessment](https://github.com/AllyshaMaisarah/Lab-6-Network-Scanning-Packet-Analysis-Vulnerability-Assessment)
- [Threats vs. vulnerabilities](https://github.com/AllyshaMaisarah/Threat-Vs-Vulnerability): ten worked scenarios

<div align="center">
<sub>Everything here was done in isolated labs or on platforms built for practice.</sub>
</div>
