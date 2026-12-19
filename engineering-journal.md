# Engineering Journal

├── 01. [Business Requirements](#business-requirements)  
├── 02. [Infrastructure Discovery](#infrastructure-discovery)  
└── 03. [Network Design](#network-design)

## Business Requirements

- **Action:** Identified organisational structure, service requirements, access controls and service recovery targets.
- **Reasoning:** Infrastructure design should be driven by business needs rather than technology  selection
- **Principle:** Systems thinking - understanding system purpose (*Thinking in Systems*, Donella Meadows, Chapter 1 — The Basics, p. 26–27).
- **Outcomes:** Established the initial business requirements, departmental access requirements and service recovery objectives to guide infrastructure design and implementation
```text
Organisation:
  Christchurch Branch: 20 employees
  Timaru Branch:   10 employees
  Departments:     Finance, Operations, Engineering, IT

Access:
  Role-based departmental access
  Restricted access to confidential information

Services:
  Departmental file sharing
  Cross-site operational file access
  Microsoft 365 collaboration

Resilience:
  Service:         Dispatch files
  Downtime budget: 60 minutes/month (business hours)
  RTO:             45 minutes
  RPO:             24 hours
  ```


## Infrastructure Discovery

- **Action:** Perform discovery of existing infrastructure relevant to the proposed change. In this journal task, the scope is a full infrastructure deployment. This same practice applies to changes of any scale, with the depth of discovery proportionate to their complexity and risk.
- **Rationale:** Establish am understanding of the existing environment, its dependencies and operational baseline before introducing changes. This is a critical engineering practice to minimise downtime, prevent unintended disruption and reduce implementation risks.
- **Principle:** Systems thinking - understanding system behaviour before intervention (*Thinking in Systems*, Donella Meadows, Chapter 7 - Get the Beat of the System, p. 201).
- **Outcome:** Understanding of the existing network. Im able to reach the host devices from the Administration PC, No configuration issues identified. Given the simplicity of the existing host network configurations, the captured discovery output provides a sufficient reference for manual restoration if required. Due to this a backup is not being made. 
```text

Host 1
root@host1:~# ip -br link
ip -br address
bridge link
ip route
cat /etc/network/interfaces
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
nic0             UP             04:7c:16:29:66:c5 <BROADCAST,MULTICAST,UP,LOWER_UP> 
vmbr0            UP             04:7c:16:29:66:c5 <BROADCAST,MULTICAST,UP,LOWER_UP> 
lo               UNKNOWN        127.0.0.1/8 ::1/128 
nic0             UP             
vmbr0            UP             192.168.50.250/24 fe80::67c:16ff:fe29:66c5/64 
2: nic0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master vmbr0 state forwarding priority 32 cost 5 
default via 192.168.50.1 dev vmbr0 proto kernel onlink 
192.168.50.0/24 dev vmbr0 proto kernel scope link src 192.168.50.250 
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.50.250/24
        gateway 192.168.50.1
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0


source /etc/network/interfaces.d/*

Host 2

root@host2:~# ip -br link
ip -br address
bridge link
ip route
cat /etc/network/interfaces
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP> 
nic0             UP             e0:d5:5e:6f:8c:62 <BROADCAST,MULTICAST,UP,LOWER_UP> 
vmbr0            UP             e0:d5:5e:6f:8c:62 <BROADCAST,MULTICAST,UP,LOWER_UP> 
lo               UNKNOWN        127.0.0.1/8 ::1/128 
nic0             UP             
vmbr0            UP             192.168.50.146/24 fe80::e2d5:5eff:fe6f:8c62/64 
2: nic0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master vmbr0 state forwarding priority 32 cost 5 
default via 192.168.50.1 dev vmbr0 proto kernel onlink 
192.168.50.0/24 dev vmbr0 proto kernel scope link src 192.168.50.146 
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
        address 192.168.50.146/24
        gateway 192.168.50.1
        bridge-ports nic0
        bridge-stp off
        bridge-fd 0


source /etc/network/interfaces.d/*

HP EliteBook:

Existing subnet: 192.168.50.0/24
Gateway / DHCP / DNS: 192.168.50.1

PS C:\WINDOWS\system32> Test-NetConnection 192.168.50.250
ComputerName           : 192.168.50.250
RemoteAddress          : 192.168.50.250
InterfaceAlias         : Wi-Fi
SourceAddress          : 192.168.50.27
PingSucceeded          : True
PingReplyDetails (RTT) : 2 ms

PS C:\WINDOWS\system32> Test-NetConnection 192.168.50.146
ComputerName           : 192.168.50.146
RemoteAddress          : 192.168.50.146
InterfaceAlias         : Wi-Fi
SourceAddress          : 192.168.50.27
PingSucceeded          : True
PingReplyDetails (RTT) : 2 ms
  ```
