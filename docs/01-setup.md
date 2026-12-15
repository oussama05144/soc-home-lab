# Setup

## Lab machines
| Machine | vCPU | RAM | Disk |
|---|---|---|---|
| Ubuntu Server 24.04 (Wazuh) | 4 | 8 GB | 50 GB |
| Windows 10/11 evaluation | 2 | 4 GB | 60 GB |

The Parrot host acts as the attacker. 16 GB of host RAM is comfortable.

## 1. Check the host (Parrot)
```bash
grep -Ec '(vmx|svm)' /proc/cpuinfo   # must be above 0
free -h
df -h ~
```

## 2. Install KVM
```bash
sudo apt update
sudo apt install qemu-system-x86 libvirt-daemon-system libvirt-clients virt-manager
sudo usermod -aG libvirt,kvm $USER    # then log out and back in
sudo virsh net-start default
sudo virsh net-autostart default
```

## 3. Create the VMs
Download the Ubuntu Server 24.04 ISO and a Windows evaluation ISO (Microsoft Evaluation Center).
Create both in virt-manager on the `default` NAT network.

## 4. Install Wazuh (inside the Ubuntu VM)
```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
Save the admin password somewhere outside this repository.
Open `https://<ubuntu-vm-ip>` from Parrot (`ip a` in the VM shows the IP).

## 5. Windows endpoint
1. Install Sysmon (Microsoft Sysinternals) with a community config such as SwiftOnSecurity's:
   `.\Sysmon64.exe -accepteula -i sysmonconfig-export.xml`
2. In the Wazuh dashboard, use **Deploy new agent** and run the generated command in an admin PowerShell.
3. Add the block from `configs/agent-sysmon.xml` to `C:\Program Files (x86)\ossec-agent\ossec.conf`.
4. `Restart-Service -Name wazuh`

## 6. Load the custom rules (Ubuntu VM)
Paste `rules/local_rules.xml` into `/var/ossec/etc/rules/local_rules.xml`, then:
```bash
sudo systemctl restart wazuh-manager
```

Take a VM snapshot of both machines once everything works.
