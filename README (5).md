# Module 2 – Scanning and Enumeration

## Objective
Identify reachable hosts, exposed services, technologies and potential weaknesses within an approved scope. Scanner output must be manually reviewed.

## Topic checklist

1. [ ] Host discovery and reachability
2. [ ] TCP port scanning and scan selection
3. [ ] Service/version detection
4. [ ] Operating-system fingerprinting and its limitations
5. [ ] Web-server and technology fingerprinting
6. [ ] HTTP methods, headers and security-header review
7. [ ] TLS/SSL configuration review
8. [ ] Directory and file discovery (authorised scope only)
9. [ ] CMS and framework identification
10. [ ] Automated vulnerability scanning
11. [ ] Manual verification and false-positive reduction
12. [ ] Risk rating, evidence capture and reporting

## Safe lab examples
```powershell
# Scan a local lab host only
nmap -sV -p 3000 127.0.0.1

# Check HTTP response headers for a local lab
curl.exe -I http://127.0.0.1:3000
```

Do not broaden scan targets or increase scan intensity unless the written scope permits it.

## Validation principles
- Confirm the affected service and version.
- Check whether the reported condition is actually reachable and exploitable.
- Consider compensating controls and environmental context.
- Separate scanner observations from confirmed vulnerabilities.
- Record tool/version, command, timestamp, target and manual validation result.
