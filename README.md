# Web Application Security Assessment (DVWA Lab)

A beginner security assessment of Damn Vulnerable Web Application (DVWA), performed in an isolated, authorised VirtualBox lab.

**Tools:** Nmap, Gobuster, Burp Suite, Wireshark, Kali Linux

## Lab

| Machine | IP |
|---|---|
| Kali (assessment) | 10.0.2.15 |
| DVWA target | 10.0.2.3:4280 |

## Commands

```bash
nmap -p- 10.0.2.3
gobuster dir -u http://10.0.2.3:4280 -w /usr/share/wordlists/dirb/common.txt
```

## Key findings

| Finding | Risk |
|---|---|
| Unencrypted HTTP; session cookies readable on the network | High |
| `php.ini` accessible (200) | Medium |
| Configuration, database and test paths discoverable | Medium |
| Apache and PHP versions disclosed | Low |
| Security headers missing on the home page response | Low |

## Recommendations

1. Use HTTPS with HSTS and Secure cookies.
2. Block access to sensitive files and directories.
3. Set HttpOnly and SameSite on session cookies.
4. Hide version details.
5. Add security headers.

## Contents

- [Full report](Web%20Application%20Security%20Assessment%20Report.docx)
- [Screenshots](screenshots/)

> DVWA is intentionally vulnerable. Run these tools only on systems you are authorised to test.
