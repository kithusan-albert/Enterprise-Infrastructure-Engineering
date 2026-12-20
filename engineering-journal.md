# Engineering Journal

├── 01. [Business Requirements](#business-requirements)  
├── 02. [Infrastructure Discovery](#infrastructure-discovery)  
└── 03. [Network Design Validation](#network-design)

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
  Corporate network access restricted to authorised devices\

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

##  Network Design 

- **Action:** Review network requirements and apply IP addressing strategie to the network topology. 
- **Rationale:** A hierarchical addressing approach aids routing efficiency and future organisational growth. Best practice is to apply addressing to reflect how the network forwards traffic.
- **Principle:** Hierarchical addressing and route aggregation — “assigning addresses in a way that is sensitive to the tree topology saves state” (*TCP/IP Illustrated, Volume 1: The Protocols*, Section 2.4.2 — Aggregation, p. 49 -88).
- **Outcome:** Record network requirements and network segmentation, then apply hierarchical IP addressing strategy approach.

### 3.1 Network Requirements

Network device requirements calculated for both sites based on business requirements, allowing for 50% growth in device capacity.
```text
                CHCH                  TIMARU
NETWORK         Current    +50%       Current    +50%
-----------------------------------------------------
CLIENT          20         30         10         15
SERVER           6          9          2          3
CORP-WIFI       20         30         10         15
PRINT            3          5          1          2
MGMT             6          9          3          5
```

### 3.2 Network Segmentation

Network segmentation is designed around device function, trust boundaries and access requirements.
```text
VLAN    NETWORK     PURPOSE
-----------------------------------------------------
10      CLIENT      Corporate workstations
20      CORP-WIFI   Corporate wireless devices
30      GUEST       Guest devices (BYOD)
40      SERVER      Internal servers
50      PRINT       Network printers
99      MGMT        Infrastructure management
```
### 3.3 Network Access Control

VLAN segmentation alone does not prevent unauthorised devices from accessing the corporate network through active Ethernet ports or wireless access points.

IEEE 802.1X network access control is recommended for this enterprise infrastructure, using certificate-based machine authentication (EAP-TLS) to establish device identity before granting corporate network access.

```text
CONNECTION    DEVICE             ACCESS
------------------------------------------------------
Ethernet      Authenticated      CLIENT     VLAN 10
Wireless      Authenticated      CORP-WIFI  VLAN 20
Ethernet      Unauthenticated    GUEST      VLAN 30
Wireless      Guest              GUEST      VLAN 30
```
Guest devices will be isolated from corporate resources.

### 3.4 IP Addressing Strategy

#### Design Requirements

- Two geographical sites.
- Six network segments per site.
- Largest projected network accommodates 30 devices.
- 50% growth accounted for in network device requirements.
- Potential for additional sites and network segments.

#### Address Allocation

```text
IP ADDRESS ALLOCATION

Organisation      10.0.0.0/8
Christchurch      10.1.0.0/16
Timaru            10.2.0.0/16


VLAN    NETWORK     CHRISTCHURCH      TIMARU
----------------------------------------------------
10      CLIENT      10.1.10.0/24      10.2.10.0/24
20      CORP-WIFI   10.1.20.0/24      10.2.20.0/24
30      GUEST       10.1.30.0/24      10.2.30.0/24
40      SERVER      10.1.40.0/24      10.2.40.0/24
50      PRINT       10.1.50.0/24      10.2.50.0/24
99      MGMT        10.1.99.0/24      10.2.99.0/24
```
Although a /24 subnet exceeds current device requirements, the design prioritises operational simplicity, consistency and scalability over address utilisation.

### 3.5 Routing and Traffic Flow

Inter-VLAN routing will be handled by FW01 in Christchurch and FW02 in Timaru. The first usable IP address of each subnet
is allocated to its default gateway.
```text
VLAN    NETWORK     CHRISTCHURCH      TIMARU
-------------------------------------------------
10      CLIENT      10.1.10.1         10.2.10.1
20      CORP-WIFI   10.1.20.1         10.2.20.1
30      GUEST       10.1.30.1         10.2.30.1
40      SERVER      10.1.40.1         10.2.40.1
50      PRINT       10.1.50.1         10.2.50.1
99      MGMT        10.1.99.1         10.2.99.1
```

### 3.6 IP Address Assignment
```text
CHRISTCHURCH - SERVERS - VLAN 40 - 10.1.40.0/24 

DEVICE       ROLE                       STATIC IP ADDRESS
--------------------------------------------------
FW01         Default gateway            10.1.40.1
DC01         AD DS / DNS / DHCP         10.1.40.10
WEC01        Windows Event Collector    10.1.40.20
SYNC01       Entra ID sync server       10.1.40.30
FILE01       File server                10.1.40.40
```
```text
TIMARU - SERVER - VLAN 40 - 10.2.40.0/24

DEVICE       ROLE                       IP ADDRESS
--------------------------------------------------
FW02         Default gateway            10.2.40.1
DC02         AD DS / DNS / DHCP         10.2.40.10
```

```text
CHRISTCHURCH - MGMT - VLAN 99 - 10.1.99.0/24

DEVICE       ROLE                       IP ADDRESS
--------------------------------------------------
FW01         Default gateway            10.1.99.1
HOST01       Proxmox VE                 10.1.99.10
HOST02       Proxmox VE                 10.1.99.20
BACKUP01     Backup server              10.1.99.30
TOOLS01      Administration tools       10.1.99.240
SW01         Ubiquiti switch            10.1.99.200
AP01         Ubiquiti access point      10.1.99.220
```

```text
TRANSIT - 192.168.50.0/24
DHCP reservations will be configured on the ASUS router using the WAN MAC addresses of both virtual firewalls.

```text
DEVICE    INTERFACE    IP ADDRESS       ASSIGNMENT
-------------------------------------------------------
ASUS      LAN          192.168.50.1     Static
FW01      WAN          TBD              DHCP reservation
FW02      WAN          TBD              DHCP reservation
```

### 3.7 DHCP Scope Allocation
```text
VLAN    NETWORK       ASSIGNMENT          LEASE
--------------------------------------------------
10      CLIENT        Dynamic DHCP       8 days
20      CORP-WIFI     Dynamic DHCP       8 days
30      GUEST         Dynamic DHCP       24 hours
50      PRINT         DHCP reservation   Unlimited
```