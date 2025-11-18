# Firewall Configuration Report (Sample)

**Platform tested:** Ubuntu 20.04 (example) / Windows 10 (instructions provided)

## Actions performed (example)
1. Enabled UFW (Ubuntu)
   - `sudo ufw enable`

2. Blocked Telnet (port 23)
   - `sudo ufw deny 23`
   - **Verification:** `sudo ufw status` shows port 23 as DENY.

3. Allowed SSH (port 22)
   - `sudo ufw allow 22`
   - **Verification:** `sudo ufw status` shows port 22 as ALLOW.

4. Tested connectivity
   - Used `nc` or `telnet` locally to verify port behavior (telnet to port 23 failed).

## Screenshots
- Include UFW status output or Windows Firewall inbound rules screenshot showing the block on port 23 and allow on port 22.

## Notes
- If using Windows, create an inbound rule in Windows Defender Firewall to block TCP port 23 (Telnet) and test with `Test-NetConnection -Port 23 127.0.0.1`.
