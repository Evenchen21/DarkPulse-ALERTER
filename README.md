# DarkPulse ALERTER

An interactive Bash honeypot and service-monitoring tool for Linux. ALERTER turns three common network services — SSH, FTP and SMB — into bait, watches their logs, and collects the IP addresses of hosts that interact with them for later investigation.

## Features

- **Menu-driven interface** — monitor SSH, FTP, SMB, all three at once, or reset everything back to defaults.
- **SSH monitoring** — installs and starts the OpenSSH server, lets you move SSH to a custom port by editing `sshd_config`, and extracts suspicious source IPs from `/var/log/auth.log` into a report file.
- **FTP honeypot** — installs vsftpd, enables anonymous login as bait, then tails `/var/log/vsftpd.log` live and records the IP behind every `FAIL`/`OK LOGIN` event.
- **SMB honeypot** — installs Samba and pins the protocol to legacy SMB1 (`client min/max protocol = SMB1`), then harvests unique IPs from `/var/log/samba/log.smbd`.
- **Attacker enrichment** — in "All" mode, collected IP addresses are enriched with `whois` lookups.
- **One-click reset** — restores SSH to port 22, disables anonymous FTP and removes the SMB1 settings from `smb.conf`.
- **Root check** — the script exits unless it is run as root.

## Requirements

- A Debian-based Linux system (developed on Kali Linux)
- Root / sudo privileges
- `bash`, `apt-get` and `figlet`
- `whois` (used for IP lookups in "All" mode)
- The following services are installed automatically by the script when needed: `openssh-server`, `vsftpd`, `samba`

## Installation

```bash
git clone https://github.com/Evenchen21/DarkPulse-ALERTER.git
cd DarkPulse-ALERTER
chmod +x DarkPulse_ALERTER.sh
```

## Usage

```bash
sudo ./DarkPulse_ALERTER.sh
```

Then choose a service from the menu:

```
[1] -> SSH
[2] -> FTP
[3] -> SMB
[4] -> All 3 Services
[5] -> Reset Ports to Default & Stop all Services
[6] -> Exit The Script
```

Collected addresses are written to files on the Desktop: `suspicious_ip_addresses_ssh.txt`, `suspicious_ip_addresses_ftp.txt` and `suspicious_ip_addresses_smb.txt`.

## How It Works

ALERTER deliberately exposes a service so that scanners and attackers interact with it, then mines the service's own log files for source IP addresses. SSH activity is parsed out of the authentication log, FTP logins are captured by tailing the vsftpd log as they happen, and SMB connections are extracted from the Samba daemon log with a regular expression. In "All" mode the three flows run back-to-back and each collected IP is looked up with `whois`. The reset option reverses the configuration changes the script made (SSH port, anonymous FTP, SMB1 settings).

## ⚠️ Legal & Ethical Use

This tool is intended **only** for authorized security testing, research and education, on systems and networks you own or have explicit written permission to test. Deliberately exposing services can attract real attacks — run it only in an isolated lab environment. Unauthorized use against systems you do not own may be illegal.

**כל הזכויות שמורות ל DarkPulse**
