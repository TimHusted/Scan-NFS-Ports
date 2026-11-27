# Scan NFS Ports

**Version:** 1.0.0

Scan authorized network ranges for hosts with TCP port 2049 open, commonly used
by NFS. This can help identify systems to investigate in relation to
CVE-2026-99362 (reported CVSS score: 9.8).

> **Important:** This script only discovers hosts with TCP port 2049 open. It
> does not test for or confirm CVE-2026-99362. An open port alone does not mean
> a system is vulnerable. Confirm exposure and remediation requirements using
> trusted vendor security advisories. Only scan networks you own or have
> explicit permission to assess.

## Requirements

- Bash
- [Nmap](https://nmap.org/download.html)
- Git, to clone the project

## Download

```bash
git clone https://github.com/TimHusted/Scan-NFS-Ports.git
cd Scan-NFS-Ports
```

## Set scan targets

Edit `networks.txt` and add one authorized IP address or CIDR range per line.
Lines beginning with `#` are comments.

```text
# Examples
192.168.1.12
192.168.1.0/24
```

For example, edit the file from Bash with:

```bash
nano networks.txt
```

Remove or replace the example range in the distributed file before scanning
unless it is within your authorized scope.

## Run the scan

From the project directory, run (with sudo unless your user has access to raw network sockets - kinda a bad idea):

```bash
sudo bash scan-nfs
```

The script uses Nmap to check TCP port 2049 in the ranges listed in
`networks.txt`. Hosts where the port is open are written to `nfs_hosts.txt`
in the project directory. The terminal reports the number of hosts found.

## Changelog

### 1.0.0

- Initial release.
- Documented scanning authorized IP addresses and CIDR ranges for open TCP
  port 2049.
