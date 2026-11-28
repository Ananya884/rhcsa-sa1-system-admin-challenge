# RHCSA SA1 System Administrator Challenge (Rocky Linux 9.8)

A hands-on Linux administration practical, done on a Rocky Linux virtual machine in VMware Workstation and managed from a Windows host. It covers networking, SSH, users and sudo, special directory permissions, logging, a graphical desktop and remote desktop access.

Every step below was done on a real VM. The screenshots are my own, and the full write-up is in [`docs/`](docs/SA1-System-Administrator-Challenge-Report.docx).

## What this project shows

| Skill | Where |
| --- | --- |
| Static IP with NetworkManager (`nmcli`), bridged networking | [Task 1](#1-network-static-ip-in-the-same-subnet-as-the-host) |
| SSH server setup, firewall check, login from PuTTY | [Task 2](#2-ssh-and-putty) |
| User creation, passwordless sudo, account expiry | [Task 3](#3-user-account-sudo-and-expiry) |
| Shared directory with the sticky bit | [Task 4](#4-the-astra-directory-and-the-sticky-bit) |
| Central logging with rsyslog | [Task 5](#5-monitoring-log-with-rsyslog) |
| GNOME desktop, display manager, memory sizing | [Task 6](#6-graphical-environment) |
| Remote desktop with XRDP, black-screen debugging | [Task 7](#7-remote-desktop-with-xrdp) |

## Environment

| Item | Value |
| --- | --- |
| VM operating system | Rocky Linux 9.8 (Blue Onyx), hostname `Astra` |
| Hypervisor | VMware Workstation on Windows |
| Windows host | `192.168.1.3` (Wi-Fi), gateway `192.168.1.1` |
| VM (static) | `192.168.1.210/24` on `ens160` |
| DNS | `8.8.8.8`, `1.1.1.1` |
| Tools | `nmcli`, `sshd`, PuTTY, `rsyslog`, GNOME, XRDP, Windows Remote Desktop |

## Setup and root login

The VM would not start at first because VMware reported that Intel VT-x was disabled. I turned on Intel Virtualization Technology in the BIOS and the VM then booted. I logged in as `root` and checked who I was and which OS I had:

```bash
whoami
hostname
cat /etc/os-release
```

![Root login in VMware](screenshots/01-root-login-vmware.jpeg)
![os-release output](screenshots/02-os-release.jpeg)

## 1. Network: static IP in the same subnet as the host

**Why:** A server should keep the same address, and the host and the VM must be on the same network to talk to each other.

The Windows host was on `192.168.1.3` (Wi-Fi, gateway `192.168.1.1`), but the VM had `192.168.146.128`, which is VMware's private NAT network. I changed the VM's network adapter to **Bridged**, so it joined my real network, and then set a fixed address that nothing else was using:

```bash
nmcli -f NAME,DEVICE connection show
nmcli connection modify ens160 ipv4.method manual \
  ipv4.addresses 192.168.1.210/24 ipv4.gateway 192.168.1.1 \
  ipv4.dns "8.8.8.8 1.1.1.1"
nmcli connection down ens160
nmcli connection up ens160
ip addr show ens160
ip route
```

![Windows ipconfig](screenshots/03-windows-ipconfig.jpeg)
*The Wi-Fi adapter is the real network. The VMnet adapters are VMware's virtual ones and are not used.*

![Static IP and route](screenshots/04-static-ip-and-route.jpeg)

I tested the connection both ways:

```bash
ping -c 4 192.168.1.1
ping -c 4 192.168.1.3
```

The ping to Windows failed at first because the Windows firewall blocks ping requests by default. I added an inbound rule in an administrator PowerShell window:

```powershell
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo In" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow -Profile Any
```

![Ping results](screenshots/05-ping-gateway-and-windows.jpeg)

## 2. SSH and PuTTY

**Why:** SSH lets me manage the server remotely over an encrypted connection.

```bash
rpm -q openssh-server
systemctl status sshd --no-pager
ss -tlnp | grep ':22'
firewall-cmd --list-services
```

The service is running, enabled, listening on port 22, and `ssh` is allowed through the firewall.

![sshd running on port 22](screenshots/06-sshd-running-port-22.jpeg)

From Windows I connected with PuTTY to `192.168.1.210`, port 22, connection type SSH.

![PuTTY configuration](screenshots/07-putty-configuration.jpeg)
![PuTTY login](screenshots/08-putty-login.jpeg)

## 3. User account, sudo and expiry

**Why:** Admins use their own named account and sudo instead of working as root all the time. The account was created for a practical, so it must expire on a fixed date.

```bash
useradd -m ananya
passwd ananya
echo 'ananya ALL=(ALL) NOPASSWD: ALL' | tee /etc/sudoers.d/ananya
chmod 440 /etc/sudoers.d/ananya
visudo -cf /etc/sudoers.d/ananya      # checks the file syntax
chage -E 2026-12-31 ananya            # account expires 31 December 2026
```

Verification:

```bash
id ananya
chage -l ananya
su - ananya
sudo whoami                            # prints "root" with no password prompt
```

![User, expiry and sudo](screenshots/09-user-sudo-expiry.jpeg)

## 4. The `/astra` directory and the sticky bit

**Why:** In a shared folder everyone should be able to add files, but nobody should be able to delete someone else's file. The sticky bit (the leading `1` in `1777`) does exactly that. `/tmp` works the same way.

```bash
mkdir /astra
chmod 1777 /astra
ls -ld /astra          # drwxrwxrwt, the final "t" is the sticky bit
```

Test with two users: `student` created a file, then `ananya` created a file and tried to delete the other user's file. The system answered `Operation not permitted`, while deleting her own file worked.

![Sticky bit test](screenshots/10-11-astra-sticky-bit-test.jpeg)

## 5. Monitoring log with rsyslog

**Why:** When something breaks, a log file shows what happened. I made rsyslog write general system messages to a file called `monitoring`.

```bash
touch /var/log/monitoring
chmod 640 /var/log/monitoring
echo '*.info;mail.none;authpriv.none;cron.none    /var/log/monitoring' | tee /etc/rsyslog.d/monitoring.conf
rsyslogd -N1                          # check the config
systemctl restart rsyslog
systemctl status rsyslog --no-pager
```

![rsyslog config and restart](screenshots/12-13-rsyslog-config-and-restart.jpeg)

Test: send two messages with `logger` and find them in the file.

```bash
logger "ASTRA monitoring test message"
logger "ASTRA second monitoring verification"
grep "ASTRA" /var/log/monitoring
tail -5 /var/log/monitoring
```

![logger, grep and tail](screenshots/14-logger-grep-tail.jpeg)

## 6. Graphical environment

**Why:** The VM started as a text-only server, and the task asked for a desktop.

```bash
dnf group install "Server with GUI"
systemctl set-default graphical.target
systemctl start gdm
systemctl get-default
systemctl status gdm --no-pager
free -h
```

GNOME first failed because the VM had only about 1.2 GiB of RAM and the system's out-of-memory killer stopped `gnome-shell`. I shut the VM down, gave it 4 GB, and the desktop started.

![graphical.target, gdm and memory](screenshots/15-graphical-target-gdm-memory.jpeg)
![GNOME desktop in VMware](screenshots/16-gnome-desktop-vmware.jpeg)

## 7. Remote desktop with XRDP

**Why:** Remote Desktop lets me use the Linux desktop from Windows.

```bash
dnf install epel-release
/usr/bin/crb enable
dnf install xrdp xorgxrdp
systemctl enable --now xrdp
firewall-cmd --permanent --add-service=rdp
firewall-cmd --reload
ss -tlnp | grep 3389
```

![XRDP services and port 3389](screenshots/17-xrdp-services-port-3389.jpeg)

**Problem:** I logged in from Windows Remote Desktop as `ananya` and got only a black screen.

**How I found the cause:** `/var/log/xrdp-sesman.log` showed the login worked and an Xorg display started, so XRDP itself was fine. `ps -u ananya` showed `gnome-session-failed` and no `gnome-shell`, so GNOME crashed inside the remote session, and the old session had been left running for hours.

**Fix:** I ended the stale session, told the session to start the lighter Xfce desktop, and restarted XRDP:

```bash
pkill -KILL -u ananya
echo 'exec startxfce4' > /home/ananya/.Xclients
chown ananya:ananya /home/ananya/.Xclients
chmod +x /home/ananya/.Xclients
systemctl restart xrdp xrdp-sesman
```

After that, the Linux desktop appeared in Windows Remote Desktop Connection (`192.168.1.210` in the title bar).

![Remote desktop session](screenshots/18-rdp-xfce-desktop.jpeg)

## Troubleshooting summary

| Problem | How I found it | Fix |
| --- | --- | --- |
| VM would not start | VMware error: Intel VT-x disabled | Enabled Intel Virtualization Technology in the BIOS |
| VM not in the host's subnet | `ipconfig` showed `192.168.1.3`, the VM had `192.168.146.128` (NAT) | Switched the adapter to Bridged and set a static IP with `nmcli` |
| SSH session dropped when changing IP | `client_loop: Connection reset` | Re-activated `ens160` from the VMware console and checked `ip addr` and `ip route` |
| Ping to Windows lost 100% | Gateway ping worked, Windows ping did not | Added an inbound ICMPv4 rule in the Windows firewall |
| Old entries in the monitoring log | `grep` showed lines from an earlier attempt | Emptied the file and generated fresh test messages |
| GNOME would not start | Logs showed the OOM killer ending `gnome-shell`; `free -h` showed about 1.2 GiB | Raised the VM memory to 4 GB |
| Black screen over RDP | `gnome-session-failed` in `ps`; sesman log showed a good login | Ended the stale session, switched `~/.Xclients` to Xfce, restarted XRDP |

## What I learned

- Check the network first. Most of my problems came from the VM and the host being on different networks.
- When something fails, work from the outside in: is the service running, is the port listening, does the firewall allow it, what do the logs say?
- A tool that works on its own (GNOME) can still fail in a different setting (inside XRDP), so test the real use case.

## Repository layout

```
.
├── README.md
├── docs/
│   └── SA1-System-Administrator-Challenge-Report.docx   # full write-up
└── screenshots/                                         # evidence for each task
```
