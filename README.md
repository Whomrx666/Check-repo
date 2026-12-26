# check-repo — GitHub Repository Security Analyzer
![check-repo preview](check-repo.jpg)

<p align="center">
  <strong>Overpower Edition – Deep Security Analysis for GitHub Repositories</strong><br>
  <em>"Thorough, ethical, powerful — safeguard your code supply chain." – Mr.X</em>
</p>

## Introduction
**check-repo** is a comprehensive **GitHub repository security analyzer** tool designed for ethical hackers, security researchers, and developers who want to audit GitHub projects before cloning or using them.
This tool uses GitHub's public API and raw file downloads to work swiftly without cloning entire repos. It includes a rich terminal interface powered by the **rich** Python library for interactive menus, progress spinners, and colorful output.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python -y
$ git clone https://github.com/Whomrx666/Check-repo.git
$ cd Check-repo
$ python3 install.py
```
## Run manually
```
$ python3 check-repo.py
```

## Usage Instructions
1. **Set Repository Target** – enter either a full GitHub URL or `owner/repo` format.
2. **Analyze Repository** – performs the overpower scan with deep security checks.
3. **Generate Report** – save results to your preferred format for documentation or sharing.
4. **View Last Analysis** – review previous results without re-running.
5. **Run All** – analyze and generate reports in one go.
6. **About** – view tool and author info.
7. **Exit** – quit the program gracefully.

Type `help` at any point on the main menu to get detailed option explanations.

## Features
- **Interactive Terminal UI:** Colorful banner, progress bars, tables, and panels.
- **Sensitive File Detection:** `.env`, credentials, secrets, keys, backups.
- **Dependency Lock Check:** Detect unlocked dependencies in package files.
- **Obfuscation Analysis:** Shannon entropy, patterns like `_0x...`, hex/unicode escapes, `eval`, `atob`/`btoa`.
- **Malware & Backdoor Detection:** Patterns for reverse shells, miners, downloads, keyloggers, ransomware.
- **Dangerous Commands Detection:** Identifies potentially destructive commands like `rm -rf /`, fork bombs, disabling firewall.
- **Deep Content Scan:** Finds URLs, IP addresses, emails, hashes, API keys (AWS, Google, GitHub, Stripe), tokens, SSH keys, DB URLs, suspicious malware-related strings.
- **Security Scoring:** Calculates an overall score (0-100) based on findings and metadata.
- **Detailed Reports:** Export findings as text summaries, structured JSON, or a styled HTML report.
- **Usage Advisory:** The tool includes a legal disclaimer emphasizing authorized and ethical use only.

## Modules Overview
| #  | Feature                         | Description                                     |
|----|--------------------------------|-------------------------------------------------|
| 01 | Sensitive Files Scanner         | Detect exposed environment or credential files |
| 02 | Dependency Analyzer             | Checks dependencies and version unlocks        |
| 03 | Obfuscation Detector            | Entropy and pattern-based obfuscation checks   |
| 04 | Malware/Backdoor Pattern Scan  | Regex matching for malicious code patterns     |
| 05 | Dangerous Command Detector      | Detects risky shell commands                     |
| 06 | Deep Content Scanner            | Extracts URLs, IPs, emails, API keys, tokens   |
| 07 | Metadata Gathering             | Star count, forks, contributors, releases info |
| 08 | Security Scoring Engine         | Heuristic calculation of security risk score   |
| 09 | Report Generation              | Output in text, JSON, or interactive HTML       |

## Legal Disclaimer
**check-repo is intended strictly for educational and authorized security auditing purposes. Unauthorized scanning or analysis of repositories without explicit permission is illegal and unethical. The author assumes no liability for misuse.**

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-Check%20Repo-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>

**Happy and ethical hacking!**  
— Mr.X