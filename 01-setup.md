# 01: Setup, VirtualBox and the Windows VM

This page covers how I built the lab machine. A virtual machine (VM) is a pretend computer running inside my real one. If an attack or a mistake wrecks it, my real PC is untouched, which is why security labs use VMs.

## 1. Enable CPU virtualization

VirtualBox needs the CPU's hardware virtualization feature (Intel VT-x) to run a 64-bit Windows VM at usable speed. Task Manager showed **Virtualization: Disabled**, so I enabled it in the BIOS (Advanced > CPU Setup > Intel Virtualization Technology > Enabled), then confirmed it showed **Enabled**.

![Task Manager showing virtualization enabled](screenshots/00-virtualization-enabled.png)

## 2. Install VirtualBox

I installed VirtualBox 7.2.22 from virtualbox.org.

I first tried to install it to a folder on my games drive and got "Invalid installation directory... does not meet the security requirements." VirtualBox runs some components with administrator privileges, so it only accepts folders that normal users cannot modify. Otherwise malware could replace those files and run with admin rights (privilege escalation). I installed it in the default location under `C:\Program Files` instead.

## 3. Get a Windows 10 ISO

An ISO is a disk image of the Windows installer, like a virtual install disc. I downloaded it from Microsoft's own site using the Media Creation Tool and saved it on my HDD, since it is only needed during installation. I downloaded only from microsoft.com, because an ISO from an unofficial source can contain malware.

## 4. Create the VM

| Setting | Value | Why |
|---|---|---|
| Name | `SOC-Lab-Win10` | Easy to recognize |
| Memory | 3072 MB | Enough for Windows 10, leaves about 5 GB for my host |
| Processors | 2 | Half my cores, so the host stays responsive |
| Disk | 40 GB, dynamically allocated | Only uses the space Windows actually fills |
| Video memory | 128 MB | Smoother desktop |
| Network | NAT | VM can reach the internet without being exposed to my network |
| Install | VirtualBox unattended install, with my own username and password | Installs Windows and Guest Additions automatically |

I kept the VM on my SSD, because a VM reads and writes its disk constantly and an HDD makes it painfully slow.

![VirtualBox VM settings](screenshots/01-vm-settings.png)

## 5. First boot

After the install finished, the VM booted to the Windows 10 desktop. Guest Additions (installed by the unattended setup) makes the screen resize and the mouse move freely between the VM and my host.

![Windows 10 desktop in the VM](screenshots/02-windows-desktop.png)

## 6. Check the system

In an administrator Command Prompt:

```
whoami
systeminfo | findstr /B /C:"OS Name"
```

`whoami` shows which account I'm using, and the second command shows the Windows edition. The edition matters because the Home edition has no Local Security Policy tool (`secpol.msc`), so I do the audit and lockout configuration from the command line.

![whoami and edition](screenshots/03-whoami-edition.png)

## Notes

- Shared clipboard: **Devices > Shared Clipboard > Bidirectional** lets me copy and paste between my host and the VM.
- Never delete or move files in the VM's folder by hand. Manage VMs only through VirtualBox.
