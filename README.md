# VPN & Router Security Walkthrough

Practical notes covering VPN protocols and network architectures, IPsec integrity checks, router attack surfaces, and vulnerability verification workflows in lab environments.

## Quick Steps
- **Pick the right VPN protocol & cipher:** Compare protocols like OpenVPN and WireGuard against legacy/risky options (such as PPTP), and match encryption ciphers (like AES-256 or ChaCha20) to your hardware capabilities.
- **Choose the matching VPN architecture:** Use Site-to-Site for gateways/branches, Client-to-Site for individual remote devices, Mesh for direct peer links, and Cloud/Hybrid to connect local networks with cloud VPCs.
- **Map router exposure & services:** Review management interfaces, firmware status, default credentials, and exposed services (like SNMP v1/v2 or unencrypted management ports) on the target device.
- **Verify vulnerabilities safely:** Run authorized checks using PoC scripts, RouterSploit (`rsf.py`), or Metasploit (including adding missing exploit modules under `/root/.msf4/modules/exploits/...` and running `reload_all`), then patch and close exposed weaknesses.

## Findings & Key Notes
- **VPN & IPsec fundamentals:** VPN tunnels carry encrypted traffic; IPsec uses Diffie-Hellman-derived shared keys for encryption and HMAC/ICV values to verify packet integrity and discard tampered packets.
- **Router & VPN flaws reviewed:** Covered checks and references around `CVE-2024-21762` (Ivanti Connect Secure), `CVE-2024-55591` (FortiOS), `CVE-2025-22457` (Ivanti gateways), `CVE-2023-46805` / `CVE-2024-21887` (Ivanti Connect Secure), `CVE-2024-47575` (FortiManager), `CVE-2024-29269`, `CVE-2024-23113`, `CVE-2024-48456` (Netis), and `CVE-2022-40684` (SonicWall SMA).
- **Corrections noted during review:** `CVE-2024-21762` applies to Ivanti Connect Secure rather than FortiGate, and `CVE-2022-40684` applies to SonicWall rather than Netgear.

## Disclaimer
This documentation is for educational and authorized lab practice purposes only.