# Ubuntu Server & SSH Remote Access

### Project Overview

This lab sets up secure remote administration of an **Ubuntu Server 22.04** VM, hosted in **VMware Workstation** on a Windows 11 laptop, from a separate **Windows 11 Pro** desktop on a private LAN. Completed May 2026.

📄 [**Full lab report (PDF)**](https://acrobat.adobe.com/id/urn:aaid:sc:US:be759f0c-bedf-4c82-9232-d39c84abf90c)

### Goals

1. Deploy an Ubuntu Server VM.
2. Establish SSH access from a second computer.
3. Forward SSH traffic through VMware NAT.
4. Resolve port, firewall and network profile issues.
5. Scope firewall rules to protect the host.

### Task Summary

* **Task 1: Test SSH and Find the Port Conflict.** Port 22 was already in use on the host.

* **Task 2: Configure NAT Port Forwarding.** Host port 2222 forwarded to VM port 22.

* **Task 3: Create the Firewall Rule.** Inbound TCP 2222 allowed.

* **Task 4: Fix the Network Profile.** Network was misclassified as Public.

* **Task 5: Allow Ping and Verify SSH.** ICMPv4 allowed and SSH connection confirmed.

---

### Step-by-Step

### Task 1: Test SSH and Find the Port Conflict

1. SSH from the desktop to the VM's NAT address `192.168.219.129` timed out, because the desktop had to target the laptop's LAN IP.
2. Port usage on the laptop was checked:

```powershell
netstat -ano | findstr :22
```

3. Windows OpenSSH Server was already listening on port 22.

### Task 2: Configure NAT Port Forwarding

1. In `VMware Virtual Network Editor`, open `vmnet8` → `NAT Settings` → `Port Forwarding`.
2. Add the rule: Host port `2222` → VM `192.168.219.129`, port `22` (TCP).
3. An initial mistake set the VM port to `2222`, which was corrected to `22`.

### Task 3: Create the Firewall Rule

1. Port 2222 was blocked by Windows Defender Firewall, so an inbound rule was added:

```powershell
New-NetFirewallRule -DisplayName "VMware SSH Forwarding 2222" -Direction Inbound -Protocol TCP -LocalPort 2222 -Action Allow -Profile Private
```

### Task 4: Fix the Network Profile

1. `Get-NetConnectionProfile` showed the network as `Public`, so Private-profile rules did not apply.
2. Group Policy blocked `Set-NetConnectionProfile`.
3. The profile's `Category` value was set to `1` (Private) under:

```
HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles\{GUID}
```

This was my own lab machine. On a managed work device, the change would need approval.

### Task 5: Allow Ping and Verify SSH

1. An ICMPv4 rule was added on both Windows devices:

```powershell
netsh advfirewall firewall add rule name="Allow ICMPv4 Private" protocol=icmpv4:8,any dir=in action=allow profile=private
```

2. SSH was tested locally on the laptop, then from the desktop:

```powershell
ssh -p 2222 <user>@127.0.0.1
ssh -p 2222 <user>@192.168.1.205
```

---

### Next Steps

* Restrict SSH by source IP with UFW on the VM.
* Evaluate Tailscale for access that does not depend on NAT forwarding.

---

[← Back to my profile](https://github.com/CAPR-A)
