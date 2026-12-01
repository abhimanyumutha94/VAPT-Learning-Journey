# Host, Port and Service Scanning

## Concepts
Host discovery identifies responsive systems. Port scanning identifies listening TCP/UDP ports. Service detection attempts to identify the service and version behind an open port.

## Nmap example for a local lab
```powershell
nmap -sV -p 3000 127.0.0.1
```

Use only the specific authorised host and ports. Do not scan public ranges without explicit permission.

## Interpretation
- `open`: a service accepted the probe.
- `closed`: host responded but no service is listening on that port.
- `filtered`: filtering prevented a clear determination.
- Version detection is an estimate and may be affected by banners, proxies or custom services.

## Record
Target, approved scope reference, date/time, command, tool version, port, state, service, version guess and validation notes.
