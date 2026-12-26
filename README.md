# Ubuntu Server & SSH Remote Access

### Project Overview

This lab builds an **Ubuntu Server 26.04 LTS** VM in **VMware Workstation** on a Windows 11 laptop and establishes SSH access to it from a separate **Windows 11 Pro** desktop over a private LAN. Completed May 2026.

📄 [**Full lab report (PDF)**](https://acrobat.adobe.com/id/urn:aaid:sc:US:be759f0c-bedf-4c82-9232-d39c84abf90c)

```
Windows 11 desktop 192.168.1.168
      |  SSH to port 2222
      v
Windows 11 laptop 192.168.1.205   (firewall: TCP 2222, Private profile)
      |  VMware NAT: 2222 -> 22
      v
Ubuntu Server VM 192.168.219.129  (sshd on port 22)
```

### Goals

1. Deploy and configure an Ubuntu Server VM.
2. Establish SSH access from a second computer.
3. Forward SSH traffic through VMware NAT.
4. Resolve port, firewall and network profile issues.
5. Limit firewall rules to the Private profile.

### Task Summary

* **Task 1: Create the Virtual Machine.** 50 GB disk, 4 GB RAM, 2 CPU cores, NAT networking.

* **Task 2: Install Ubuntu Server.** LVM storage layout with OpenSSH enabled during setup.

* **Task 3: Update the System and Install Tailscale.** Packages upgraded and Tailscale installed for future remote access.

* **Task 4: Verify the SSH Service.** sshd active and listening on port 22.

* **Task 5: Troubleshoot the Connection.** Direct access timed out and port 22 on the host was in use.

* **Task 6: Configure NAT Port Forwarding.** Corrected the rule to forward host port 2222 to VM port 22.

* **Task 7: Configure the Firewall and Network Profile.** Allowed TCP 2222 and ICMPv4 on private networks only.

* **Task 8: Verify SSH Access.** Connected from the desktop with PuTTY.

---

### Step-by-Step

### Task 1: Create the Virtual Machine

Created a new VM in `VMware Workstation Pro 25H2` from the Ubuntu Server ISO.

![Figure 1: New virtual machine wizard](images/Figure01_New_virtual_machine_wizard.png)

![Figure 2: VM hardware summary](images/Figure02_VM_hardware_summary.png)

### Task 2: Install Ubuntu Server

Installed Ubuntu Server using the whole disk with an `LVM` group, and selected the OpenSSH server.

![Figure 3: Storage configuration](images/Figure03_Storage_configuration.png)

![Figure 4: OpenSSH server selected](images/Figure04_OpenSSH_server_selected.png)

![Figure 5: Kernel version and network interface](images/Figure05_Kernel_version_and_network_interface.png)

### Task 3: Update the System and Install Tailscale

```bash
sudo apt update
sudo apt dist-upgrade
curl -fsSL https://tailscale.com/install.sh | sh
```

Tailscale was installed as groundwork for access that does not depend on NAT forwarding.

![Figure 6: System update](images/Figure06_System_update.png)

![Figure 7: Tailscale installation](images/Figure07_Tailscale_installation.png)

### Task 4: Verify the SSH Service

```bash
sudo systemctl status ssh
ss -tlnp | grep 22
```

![Figure 8: NAT network and SSH service status](images/Figure08_NAT_network_and_SSH_service_status.png)

### Task 5: Troubleshoot the Connection

The desktop could not reach the VM's NAT address. On the laptop, `netstat` and `Get-Process` showed `vmnat`, VMware's NAT service, listening on port 22.

```powershell
netstat -ano | findstr :22
Get-Process -Id 5144
```

![Figure 9: Ping timeout and port 22 owner](images/Figure09_Ping_timeout_and_port_22_owner.png)

### Task 6: Configure NAT Port Forwarding

In `Virtual Network Editor` → `VMnet8` → `NAT Settings`, the first rule sent host port 22 to VM port 2222, where nothing was listening.

![Figure 10: Incorrect forwarding rule](images/Figure10_Incorrect_forwarding_rule.png)

The corrected rule forwards host port `2222` to `192.168.219.129` port `22`.

![Figure 11: Corrected forwarding rule](images/Figure11_Corrected_forwarding_rule.png)

### Task 7: Configure the Firewall and Network Profile

Created an inbound rule for TCP `2222`, limited to the Private profile.

![Figure 12: Rule limited to Private profile](images/Figure12_Rule_limited_to_Private_profile.png)

Ping still failed because the network was classified as `Public`. Group Policy blocked `Set-NetConnectionProfile`, so I changed the profile in Windows Settings.

![Figure 13: Public network profile and Group Policy error](images/Figure13_Public_network_profile_and_Group_Policy_error.png)

Added inbound `ICMPv4` rules on both computers, also limited to the Private profile.

![Figure 14: ICMPv4 custom rule](images/Figure14_ICMPv4_custom_rule.png)

### Task 8: Verify SSH Access

Connected to `192.168.1.205` on port `2222` and confirmed the VM's address with `hostname -I`.

![Figure 15: PuTTY session settings](images/Figure15_PuTTY_session_settings.png)

![Figure 16: Successful SSH session](images/Figure16_Successful_SSH_session.png)

---

### Next Steps

* Switch from password to key-based SSH authentication.
* Restrict SSH by source IP with UFW.
* Connect over Tailscale so access no longer depends on NAT forwarding.

---

[← Back to my profile](https://github.com/CAPR-A)
