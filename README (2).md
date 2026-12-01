# Tools and Commands

| Tool | Typical use |
|---|---|
| Amass | Asset and subdomain enumeration |
| Subfinder | Passive subdomain discovery |
| Nmap | Host, port and service discovery |
| WhatWeb | Web technology fingerprinting |
| Burp Suite Professional | Web request inspection and manual testing |
| Postman | API request construction and testing |
| Nikto | Web server checks |
| SQLMap | SQL injection validation in approved environments |
| Wireshark | Network traffic analysis |
| PowerShell `Resolve-DnsName` | DNS queries on Windows |

## Safe local-lab examples
```powershell
# DNS lookup for a domain you are authorised to assess
Resolve-DnsName example.com

# Inspect the local Juice Shop lab only
nmap -sV -p 3000 127.0.0.1
curl.exe -I http://127.0.0.1:3000
```

Use placeholders carefully and replace them only with approved targets. Do not run broad scans or exploit tools against systems without explicit authorisation.
