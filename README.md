# LAB-001 – Ubuntu Server Security Hardening

## 1. System Environment & Command Verification

### Command Environment

```bash
echo "$USER"
echo "$PATH"
type whoami
command -v whoami
```

### CPU Verification

```bash
lscpu
```

### Storage Verification

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

---

## 2. LAB-001 – User & System Baseline

### User Identification

```bash
whoami
id
groups
getent passwd
sudo -l
groups user
```

### System Resources

```bash
lscpu
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

### Create Evidence Directory

```bash
mkdir -p ~/security-plus-labs/unit-01/evidence/phase-2
```

---

## 3. LAB-001 – Network Verification

### Network Interfaces

```bash
ip -br addr
```

### Routing Table

```bash
ip route
```

### Internet Connectivity

```bash
ping -c 4 1.1.1.1
```

### DNS Connectivity

```bash
ping -c 4 ubuntu.com
```

---

## 4. LAB-001 – DNS Troubleshooting

### DNS Resolver Status

```bash
resolvectl status
```

### Resolver Configuration

```bash
cat /etc/resolv.conf
```

### DNS Service Status

```bash
systemctl status systemd-resolved --no-pager
```

### DNS Query

```bash
resolvectl query ubuntu.com
```

### Repeat DNS Verification

```bash
resolvectl status
resolvectl query ubuntu.com
```

---

## 5. LAB-001 – Storage & LVM Verification

### Physical Volumes

```bash
sudo pvs
```

### Volume Groups

```bash
sudo vgs
```

### Logical Volumes

```bash
sudo lvs
```

---

## 6. LAB-001 – Task 03: Running Services

### Running Services

```bash
systemctl --type=service --state=running --no-pager
```

### Installed Service Units

```bash
systemctl list-unit-files --type=service
```

### Listening Network Ports

```bash
sudo ss -tulpen
```

### Firewall Status

```bash
sudo ufw status verbose
```

---

## 7. LAB-001 – SSH Service Assessment

### SSH Socket and Service Status

```bash
systemctl status ssh.socket ssh.service --no-pager
```

### SSH Effective Configuration

```bash
sudo sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication'
```

```bash
sudo sshd -T | grep -Ei '^(permitrootlogin|passwordauthentication|pubkeyauthentication) '
```

### SSH Authentication Assessment

```bash
sudo sshd -T | grep -i passwordauthentication
```

```bash
sudo sshd -T | grep -i kbdinteractiveauthentication
```

```bash
sudo sshd -T | grep -i permitrootlogin
```

```bash
sudo sshd -T | grep -i '^kbdinteractiveauthentication'
```

```bash
sudo sshd -T | grep -i kbdinteractive
```

---

## 8. LAB-001 – SSH Key Authentication

### Generate Ed25519 SSH Key

Run on Windows PowerShell:

```powershell
ssh-keygen -t ed25519 -a 100 -C "lab001-windows-client"
```

### Display Public Key

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

### SSH Public Key Connection

```powershell
ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -i "$env:USERPROFILE\.ssh\id_ed25519" user@192.168.139.137
```

### SSH Password Authentication Test

```powershell
ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no user@192.168.139.137
```

---

## 9. LAB-001 – SSH Hardening Configuration

### Create SSH Hardening Configuration

```bash
sudo nano /etc/ssh/sshd_config.d/00-lab001-hardening.conf
```

### Security Configuration

```text
PermitRootLogin prohibit-password
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
```

### Validate SSH Configuration

```bash
sudo sshd -t
```

### Verify Effective Configuration

```bash
sudo sshd -T | grep -Ei '^(passwordauthentication|kbdinteractiveauthentication|pubkeyauthentication|permitrootlogin) '
```

### Expected Result

```text
permitrootlogin prohibit-password
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
```

### SSH Service Verification

```bash
sudo systemctl show ssh.service -p ActiveState -p SubState -p CanReload
```

### Reload SSH Service

```bash
sudo systemctl reload ssh.service
```

---

## 10. LAB-001 – Task 05: Firewall Assessment

### Check UFW Status

```bash
sudo ufw status verbose
```

### Configure Default Incoming Policy

```bash
sudo ufw default deny incoming
```

### Configure Default Outgoing Policy

```bash
sudo ufw default allow outgoing
```

### Allow SSH Traffic

```bash
sudo ufw allow 22/tcp
```

### Review Added Rules

```bash
sudo ufw show added
```

### Verify Firewall Defaults

```bash
sudo ufw default
```

### Enable Firewall

```bash
sudo ufw enable
```

### Verify Firewall Status

```bash
sudo ufw status verbose
```

### Verify Numbered Rules

```bash
sudo ufw status numbered
```

---

## 11. LAB-001 – Firewall Network Testing

### Inspect Listening Ports

```bash
sudo ss -tulpen
```

### Verify Firewall Rules

```bash
sudo ufw status numbered
```

### Windows PowerShell – SSH Port Test

```powershell
Test-NetConnection 192.168.139.137 -Port 22
```

### Windows PowerShell – HTTP Port Test

```powershell
Test-NetConnection 192.168.139.137 -Port 80
```

### Windows PowerShell – HTTPS Port Test

```powershell
Test-NetConnection 192.168.139.137 -Port 443
```

---

## 12. LAB-001 – Firewall Logging & Audit

### UFW Service Logs

```bash
sudo journalctl -u ufw --no-pager -n 30
```

### Check UFW Log File

```bash
sudo ls -lh /var/log/ufw*
```

### Search Firewall Kernel Events

```bash
sudo journalctl -k --no-pager | grep -i UFW | tail -20
```

### Read Recent Firewall Logs

```bash
sudo tail -n 20 /var/log/ufw.log
```

### Important Log Fields

| Field | Description |
|---|---|
| UFW BLOCK | Blocked network traffic |
| UFW ALLOW | Allowed network traffic |
| IN | Incoming network interface |
| SRC | Source IP address |
| DPT | Destination port |
| PROTO | Network protocol |
| SYN | TCP connection initiation flag |

---

## 13. LAB-001 – Shutdown

### Safely Shut Down Ubuntu Server

```bash
sudo poweroff
```

---

## 14. LAB-001 – Final Results

| Task | Status |
|---|---|
| Command Environment Verification | Completed |
| CPU Verification | Completed |
| Storage Verification | Completed |
| User & Permission Assessment | Completed |
| Network Verification | Completed |
| DNS Troubleshooting | Completed |
| Running Services Audit | Completed |
| SSH Key Authentication | Passed |
| SSH Password Authentication Restriction | Passed |
| SSH Configuration Validation | Passed |
| UFW Firewall Configuration | Passed |
| Network Port Testing | Passed |
| Firewall Logging & Audit | Completed |
| VMware Snapshot | Completed |

---

## 15. Learning Methodology

This laboratory was completed through self-directed learning and hands-on practice.

ChatGPT was used as an educational assistant to explain technical concepts, clarify Linux commands, analyze errors, and support troubleshooting.

All practical commands, system configurations, and verification tests were performed by the learner.

## 16. Project Information

**Project:** LAB-001 – Ubuntu Server Security Hardening

**Certification Track:** CompTIA Security+ SY0-701

**Virtualization:** VMware Workstation

**Operating System:** Ubuntu Server

**Host OS:** Windows 11

**Documentation:** GitHub README.md

**Learning Approach:** Self-Directed Learning + AI-Assisted Guidance
