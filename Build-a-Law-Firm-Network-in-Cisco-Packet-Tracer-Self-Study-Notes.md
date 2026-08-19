# Building a Segmented Network for a Small Law Office

## 📘 Overview

This guide walks through designing and configuring a professionally segmented network for a small law office. The environment supports attorneys handling confidential client information, a paralegal, a receptionist, shared office resources (including a network printer), Cisco IP phones, and guest Wi-Fi for clients waiting in the office.

The network is built around a **Cisco 3560 multilayer switch**, which performs two primary roles:

- **Inter-VLAN routing**
- **DHCP services**

A Layer 2 **access switch** connects end-user devices (computers, IP phones, the printer, and the wireless access point), and an **edge router** provides connectivity beyond the local network and basic Cisco IP telephony call processing.

> **Note**
> In many real-world small business deployments, organizations rely heavily on an ISP-provided router, particularly when networking requirements are basic. They may also engage an IT consultant or managed service provider (MSP) to configure network equipment. This guide treats the environment as a professionally managed small business network, built from the ground up.

### Devices in this design

| Device | Role |
|---|---|
| `L3-SW1` | Cisco 3560 multilayer switch — inter-VLAN routing and DHCP |
| Access switch | Layer 2 switch — connects endpoints (PCs, IP phones, printer, AP) |
| Edge router | Provides default route out of the network and Cisco IP telephony services |

---

## 📋 Prerequisites

Before starting this configuration, ensure you have:

- A Cisco 3560 (or comparable) multilayer switch capable of inter-VLAN routing
- A Layer 2 access switch
- A router capable of providing basic Cisco IP telephony (Call Manager Express–style) services
- Cisco IP phones with a PC pass-through port
- A wireless access point supporting VLAN-based SSID mapping (or a single SSID, as used in this lab)
- Console or remote access to all devices for configuration

---

## Network Requirements

The office requires segmentation for the following user and device groups:

- **Attorneys** (three) — each with a computer for data traffic and an IP phone for voice
- **Paralegal** — computer and IP phone, kept on a separate VLAN from the attorneys
- **Reception** — workstation and IP phone
- **Shared network printer** — isolated into its own VLAN with a static IP address
- **Guest Wi-Fi** — available in the conference room for clients and visitors
- **Management** — a dedicated VLAN reserved for administering network infrastructure (not used by regular end users)

> **Note**
> The printer is intentionally assigned a static IP address instead of using DHCP. A predictable, unchanging address prevents users, applications, and administrators from expecting the printer at one address while DHCP potentially assigns it a different one later.

---

## Architecture

### VLAN Plan

| VLAN ID | Name | Purpose |
|---|---|---|
| 10 | Attorneys | Attorney computer (data) traffic |
| 20 | Paralegal | Paralegal computer (data) traffic |
| 30 | Reception | Reception computer (data) traffic |
| 40 | Printer | Shared network printer (static IP) |
| 50 | Guest Wi-Fi | Guest wireless access |
| 60 | Voice | All Cisco IP phones (shared across departments) |
| 99 | Management | Infrastructure management only — no end users |

> **Tip**
> Descriptive VLAN names do not change how a VLAN operates — VLAN 10 still functions identically whether it is named or not — but they make ongoing administration significantly easier.

### IP Addressing Plan

The addressing scheme intentionally mirrors the VLAN ID in the third octet, so an administrator can identify a VLAN from its IP address at a glance (VLAN 10 → `.10`, VLAN 20 → `.20`, and so on).

| VLAN | Network | Gateway (SVI) |
|---|---|---|
| 10 – Attorneys | 192.168.10.0/24 | 192.168.10.1 |
| 20 – Paralegal | 192.168.20.0/24 | 192.168.20.1 |
| 30 – Reception | 192.168.30.0/24 | 192.168.30.1 |
| 40 – Printer | 192.168.40.0/24 | 192.168.40.1 |
| 50 – Guest Wi-Fi | 192.168.50.0/24 | 192.168.50.1 |
| 60 – Voice | 192.168.60.0/24 | 192.168.60.1 |
| 99 – Management | 192.168.99.0/24 | 192.168.99.1 |

> **Note**
> You are not required to design an addressing scheme this way. However, when the addressing plan allows it, aligning the subnet with the VLAN ID makes it much easier to identify which VLAN an IP address belongs to at a glance.

### Point-to-Point Routed Link

The multilayer switch (`L3-SW1`) and the edge router are connected using a Layer 3 routed point-to-point link (not a VLAN trunk):

| Device | Interface Type | IP Address |
|---|---|---|
| `L3-SW1` | Routed port (`no switchport`) | 10.0.0.2/30 |
| Edge router | Routed interface | 10.0.0.1/30 |

> **Note**
> A `/30` subnet provides exactly two usable host addresses, which is ideal for a point-to-point link like this one.

---

## Configuration

### 1. Base Configuration — Multilayer Switch (`L3-SW1`)

Enter privileged EXEC mode, then global configuration mode:

```
Switch> enable
Switch# configure terminal
```

Set the hostname to avoid confusion about which device is being configured:

```
Switch(config)# hostname L3-SW1
```

Disable DNS lookups so mistyped commands are not interpreted as hostnames:

```
L3-SW1(config)# no ip domain-lookup
```

Enable Layer 3 routing on the multilayer switch. This is required so the switch can create virtual Layer 3 interfaces (SVIs) for each VLAN and route between them:

```
L3-SW1(config)# ip routing
```

### 2. Create VLANs

```
L3-SW1(config)# vlan 10
L3-SW1(config-vlan)# name Attorneys
L3-SW1(config-vlan)#exit

L3-SW1(config)# vlan 20
L3-SW1(config-vlan)# name Paralegal
L3-SW1(config-vlan)#exit

L3-SW1(config)# vlan 30
L3-SW1(config-vlan)# name Reception
L3-SW1(config-vlan)#exit

L3-SW1(config)# vlan 40
L3-SW1(config-vlan)# name Printer
L3-SW1(config-vlan)#exit

L3-SW1(config)# vlan 50
L3-SW1(config-vlan)# name Guest-WiFi
L3-SW1(config-vlan)#exit

L3-SW1(config)# vlan 60
L3-SW1(config-vlan)# name Voice
L3-SW1(config-vlan)#exit

L3-SW1(config)# vlan 99
L3-SW1(config-vlan)# name Management
L3-SW1(config-vlan)#exit
```

Verify the VLANs were created correctly:

```
L3-SW1(config)# do show vlan brief
```


| VLAN | Name | Status | Ports |
|---:|---|---|---|
| 1 | default | active | Fa0/1, Fa0/2, Fa0/3, Fa0/4<br>Fa0/5, Fa0/6, Fa0/7, Fa0/8<br>Fa0/9, Fa0/10, Fa0/11, Fa0/12<br>Fa0/13, Fa0/14, Fa0/15, Fa0/16<br>Fa0/17, Fa0/18, Fa0/19, Fa0/20<br>Fa0/21, Fa0/22, Fa0/23, Fa0/24<br>Gig0/1, Gig0/2 |
| 10 | ATTORNEYS | active | |
| 20 | PARALEGAL | active | |
| 30 | RECEPTION | active | |
| 40 | PRINTER | active | |
| 50 | GUEST-WIFI | active | |
| 60 | VOICE | active | |
| 99 | MANAGEMENT | active | |
| 1002 | fddi-default | active | |
| 1003 | token-ring-default | active | |
| 1004 | fddinet-default | active | |
| 1005 | trnet-default | active | |

> **Important**
> Always verify what you configure. Do not assume the switch applied a command correctly simply because it did not return an error.

### 3. Create Switch Virtual Interfaces (SVIs)

VLANs created above are still Layer 2-only at this point. SVIs provide the Layer 3 gateway for each VLAN and allow the multilayer switch to route between them.

### Attorneys VLAN
```
L3-SW1(config)# interface vlan 10
L3-SW1(config-if)# ip address 192.168.10.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```


### Paralegal VLAN
```
L3-SW1(config)# interface vlan 20
L3-SW1(config-if)# ip address 192.168.20.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```


### Reception VLAN
```
L3-SW1(config)# interface vlan 30
L3-SW1(config-if)# ip address 192.168.30.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```


### Printer VLAN
```
L3-SW1(config)# interface vlan 40
L3-SW1(config-if)# ip address 192.168.40.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```


### Guest Wi-Fi VLAN
```
L3-SW1(config)# interface vlan 50
L3-SW1(config-if)# ip address 192.168.50.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```


### Voice VLAN
```
L3-SW1(config)# interface vlan 60
L3-SW1(config-if)# ip address 192.168.60.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```


### Management VLAN
```
L3-SW1(config)# interface vlan 99
L3-SW1(config-if)# ip address 192.168.99.1 255.255.255.0
L3-SW1(config-if)# no shutdown
L3-SW1(config-if)# exit
```

Verify the Layer 3 interfaces:

```
L3-SW1(config)# do show ip interface brief
```
| Interface | IP-Address | OK? | Method | Status | Protocol |
|---|---|---|---|---|---|
| FastEthernet0/1 | unassigned | YES | unset | down | down |
| FastEthernet0/2 | unassigned | YES | unset | down | down |
| FastEthernet0/3 | unassigned | YES | unset | down | down |
| FastEthernet0/4 | unassigned | YES | unset | down | down |
| FastEthernet0/5 | unassigned | YES | unset | down | down |
| FastEthernet0/6 | unassigned | YES | unset | down | down |
| FastEthernet0/7 | unassigned | YES | unset | down | down |
| FastEthernet0/8 | unassigned | YES | unset | down | down |
| FastEthernet0/9 | unassigned | YES | unset | down | down |
| FastEthernet0/10 | unassigned | YES | unset | down | down |
| FastEthernet0/11 | unassigned | YES | unset | down | down |
| FastEthernet0/12 | unassigned | YES | unset | down | down |
| FastEthernet0/13 | unassigned | YES | unset | down | down |
| FastEthernet0/14 | unassigned | YES | unset | down | down |
| FastEthernet0/15 | unassigned | YES | unset | down | down |
| FastEthernet0/16 | unassigned | YES | unset | down | down |
| FastEthernet0/17 | unassigned | YES | unset | down | down |
| FastEthernet0/18 | unassigned | YES | unset | down | down |
| FastEthernet0/19 | unassigned | YES | unset | down | down |
| FastEthernet0/20 | unassigned | YES | unset | down | down |
| FastEthernet0/21 | unassigned | YES | unset | down | down |
| FastEthernet0/22 | unassigned | YES | unset | down | down |
| FastEthernet0/23 | unassigned | YES | unset | down | down |
| FastEthernet0/24 | unassigned | YES | unset | down | down |
| GigabitEthernet0/1 | unassigned | YES | unset | down | down |
| GigabitEthernet0/2 | unassigned | YES | unset | down | down |
| Vlan1 | unassigned | YES | unset | administratively down | down |
| Vlan10 | 192.168.10.1 | YES | manual | up | down |
| Vlan20 | 192.168.20.1 | YES | manual | up | down |
| Vlan30 | 192.168.30.1 | YES | manual | up | down |
| Vlan40 | 192.168.40.1 | YES | manual | up | down |
| Vlan50 | 192.168.50.1 | YES | manual | up | down |
| Vlan60 | 192.168.60.1 | YES | manual | up | down |
| Vlan99 | 192.168.99.1 | YES | manual | up | down |

The output should confirm gateway addresses of `.10.1`, `.20.1`, `.30.1`, `.40.1`, `.50.1`, `.60.1`, and `.99.1` on their respective VLAN interfaces.

> **Note**
> VLAN 40 (Printer) and VLAN 99 (Management) still receive SVIs even though they do not use DHCP. The printer needs a gateway to communicate outside its subnet, and the management VLAN needs a gateway for remote administration traffic.

### 4. Configure DHCP

DHCP pools are created for the networks that use dynamic addressing: **Attorneys, Paralegal, Reception, Guest Wi-Fi, and Voice**. The **Printer** and **Management** VLANs use static addressing and do not receive DHCP pools.

#### Exclude infrastructure addresses

Before creating the pools, exclude the first 20 addresses in each dynamic network from the DHCP scope. At minimum, the gateway address in each subnet must be excluded; reserving additional addresses leaves room for infrastructure or manually addressed devices.

#### Reserve Infrastructure Addresses
```
L3-SW1(config)# ip dhcp excluded-address 192.168.10.1 192.168.10.20
L3-SW1(config)# ip dhcp excluded-address 192.168.20.1 192.168.20.20
L3-SW1(config)# ip dhcp excluded-address 192.168.30.1 192.168.30.20
L3-SW1(config)# ip dhcp excluded-address 192.168.50.1 192.168.50.20
L3-SW1(config)# ip dhcp excluded-address 192.168.60.1 192.168.60.20
```

#### Create the DHCP pools

#### Attorneys DHCP Pool
```
L3-SW1(config)# ip dhcp pool Attorneys
L3-SW1(dhcp-config)# network 192.168.10.0 255.255.255.0
L3-SW1(dhcp-config)# default-router 192.168.10.1
L3-SW1(dhcp-config)# dns-server 8.8.8.8
L3-SW1(dhcp-config)# exit
```
 
#### Paralegal DHCP Pool
```
L3-SW1(config)# ip dhcp pool Paralegal
L3-SW1(dhcp-config)# network 192.168.20.0 255.255.255.0
L3-SW1(dhcp-config)# default-router 192.168.20.1
L3-SW1(dhcp-config)# dns-server 8.8.8.8
L3-SW1(dhcp-config)# exit

```
 
#### Reception DHCP Pool
```
L3-SW1(config)# ip dhcp pool Reception
L3-SW1(dhcp-config)# network 192.168.30.0 255.255.255.0
L3-SW1(dhcp-config)# default-router 192.168.30.1
L3-SW1(dhcp-config)# dns-server 8.8.8.8
L3-SW1(dhcp-config)# exit
```
 
#### Guest Wi-Fi DHCP Pool
```
L3-SW1(config)# ip dhcp pool Guest-WiFi
L3-SW1(dhcp-config)# network 192.168.50.0 255.255.255.0
L3-SW1(dhcp-config)# default-router 192.168.50.1
L3-SW1(dhcp-config)# dns-server 8.8.8.8
L3-SW1(dhcp-config)# exit
```
 
#### Voice DHCP Pool
```
L3-SW1(config)# ip dhcp pool Voice
L3-SW1(dhcp-config)# network 192.168.60.0 255.255.255.0
L3-SW1(dhcp-config)# default-router 192.168.60.1
L3-SW1(dhcp-config)# option 150 ip 10.0.0.1
L3-SW1(dhcp-config)# exit
```

> **Important**
> The `option 150` command in the Voice pool tells Cisco IP phones where to retrieve their phone configuration after receiving basic network settings. In this design, `10.0.0.1` is the edge router, which is later configured to provide Cisco IP telephony services on port 2000 (SCCP — Skinny Client Control Protocol).

Verify each pool was created correctly:

```
L3-SW1(config)#do show ip dhcp pool
```

#### Expected Output

```
Pool ATTORNEYS
 Utilization mark (high/low)  : 100 / 0
 Subnet size (first/next)    : 0 / 0
 Total addresses             : 254
 Leased addresses            : 0
 Excluded addresses          : 5
 Pending event               : none

1 subnet is currently in the pool
Current index        IP address range                 Leased/Excluded/Total
192.168.10.1         192.168.10.1  - 192.168.10.254  0 / 5 / 254


Pool PARALEGAL
 Utilization mark (high/low)  : 100 / 0
 Subnet size (first/next)    : 0 / 0
 Total addresses             : 254
 Leased addresses            : 0
 Excluded addresses          : 5
 Pending event               : none

1 subnet is currently in the pool
Current index        IP address range                 Leased/Excluded/Total
192.168.20.1         192.168.20.1  - 192.168.20.254  0 / 5 / 254


Pool GUEST_WIFI :
 Utilization mark (high/low)  : 100 / 0
 Subnet size (first/next)    : 0 / 0
 Total addresses             : 254
 Leased addresses            : 0
 Excluded addresses          : 5
 Pending event               : none

1 subnet is currently in the pool

```

> **Warning**
> When first building this configuration, the Reception DHCP pool was accidentally omitted, and Reception workstations did not receive an IP address. Always verify every pool was created — do not assume a pool exists just because similar pools were configured successfully.

### 5. Secure Remote Management (SSH)

SSH is used instead of Telnet because SSH encrypts management sessions. This is configured on both the multilayer switch and the access switch.

```
L3-SW1(config)# ip domain-name lawoffice.local

L3-SW1(config)# username admin privilege 15 secret Cisco123!

L3-SW1(config)# crypto key generate rsa
The name for the key will be: L3-SW1.lawoffice.local
Choose the size of the key modulus in the range of 360 to 2048 for your
General Purpose keys. Choosing a key modulus greater than 512 may take
a few minutes.

How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable.....[OK]

L3-SW1(config)# ip ssh version 2

L3-SW1(config)# line vty 0 15
L3-SW1(config-line)# login local
L3-SW1(config-line)# transport input ssh 
```

| Command | Purpose |
|---|---|
| `ip domain-name` | Establishes the domain name used to generate RSA keys |
| `username ... privilege 15 secret ...` | Creates a local administrative account with full privileges; `secret` stores the password in encrypted form rather than plain text |
| `crypto key generate rsa` | Generates the cryptographic keys SSH requires |
| `ip ssh version 2` | Enables SSH version 2 |
| `login local` | Authenticates remote sessions against the local username database |
| `transport input ssh` | Restricts incoming remote management sessions to SSH only (Telnet is not enabled) |

> **Warning**
> Do not use example or publicly demonstrated passwords (such as `Cisco123!`) in a production environment. Use a strong, unique administrative password.

### 6. Configure the Trunk Between the Multilayer Switch and Access Switch

Multiple VLANs need to travel between the two switches over a single physical connection. This requires a trunk link.

```
interface <trunk-interface>
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40,50,60,99
```

> **Note**
> On Cisco 3560 switches, the trunk encapsulation must be explicitly defined with `switchport trunk encapsulation dot1q` before `switchport mode trunk` will succeed. 802.1Q is the VLAN tagging method used to keep traffic from multiple VLANs logically separated across the same physical link.

Apply the matching trunk configuration on the access switch side of the same link, ensuring both switches agree on the trunk encapsulation and allowed VLAN list.

Verify the trunk is operational:

```
show interfaces trunk
```

### 7. Configure the Routed Link to the Edge Router

The connection between the multilayer switch and the edge router is a Layer 3 routed point-to-point link, not a VLAN trunk.

**On `L3-SW1`:**

```
interface <routed-interface>
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
```

**On the edge router:**

```
interface <router-interface>
 ip address 10.0.0.1 255.255.255.252
 no shutdown
```

### 8. Configure Default Routing

**On `L3-SW1`** — send any traffic not already in the routing table toward the edge router:

```
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

Verify the route:

```
show ip route
```

**On the edge router** — rather than creating a separate static route for every internal `/24` VLAN, use a single summary route back to the internal address space:

```
ip route 192.168.0.0 255.255.0.0 10.0.0.2
```

### 9. Base Configuration — Access Switch

```
enable
configure terminal
hostname ACCESS-SW1
no ip domain-lookup
```

Recreate the same VLAN IDs and names used on `L3-SW1`. Creating a VLAN on one switch does not automatically create it on another switch — each switch must independently know about the VLANs it will carry.

```
vlan 10
 name Attorneys
vlan 20
 name Paralegal
vlan 30
 name Reception
vlan 40
 name Printer
vlan 50
 name Guest_WiFi
vlan 60
 name Voice
vlan 99
 name Management
```

Assign the access switch a management address on VLAN 99 and configure its default gateway (as a Layer 2 switch, this determines where it sends management traffic destined outside its local subnet):

```
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown

ip default-gateway 192.168.99.1
```

Apply the same SSH-based secure management configuration described in [Secure Remote Management (SSH)](#5-secure-remote-management-ssh).

### 10. Configure Endpoint-Facing Access Ports

The IP phone connects to the access switch. The computer then connects to the PC pass-through port on the back of the phone, allowing both devices to share a single physical switch port while remaining on separate VLANs.

#### Attorney ports (ports 1–3)

Because all three attorney offices use an identical configuration, `interface range` is used to apply the configuration to all three ports at once.

```
interface range fastethernet0/1 - 3
 switchport mode access
 switchport access vlan 10
 switchport voice vlan 60
 spanning-tree portfast
```

| Command | Purpose |
|---|---|
| `switchport access vlan 10` | Places the computer's normal data traffic into the Attorneys VLAN |
| `switchport voice vlan 60` | Places the IP phone's voice traffic into the shared Voice VLAN |
| `spanning-tree portfast` | Bypasses the normal Spanning Tree listening/learning delay on endpoint-facing ports |

> **Warning**
> `spanning-tree portfast` should only be enabled on ports connecting to end devices (PCs, phones), never on ports connecting to other switches. Spanning Tree Protocol (STP) protects the network from Layer 2 loops, and disabling its normal process on an inter-switch link can create a loop.

#### Paralegal port

Identical configuration, with the data VLAN changed to VLAN 20. The phone remains on the shared Voice VLAN.

```
interface <paralegal-port>
 switchport mode access
 switchport access vlan 20
 switchport voice vlan 60
 spanning-tree portfast
```

#### Reception port

```
interface <reception-port>
 switchport mode access
 switchport access vlan 30
 switchport voice vlan 60
 spanning-tree portfast
```

> **Note**
> With this configuration, all five IP phones (three attorneys, one paralegal, one receptionist) share the same dedicated Voice VLAN, while each department's computer data traffic remains separated at Layer 2.

### 11. Configure the Printer Port

```
interface fastethernet0/6
 switchport mode access
 switchport access vlan 40
```

The printer itself is assigned a static IP address rather than using DHCP:

- **Printer IP address:** 192.168.40.10
- **Subnet mask:** 255.255.255.0
- **Default gateway:** 192.168.40.1

### 12. Configure the Wireless Access Point Port (Guest Wi-Fi)

```
interface <ap-port>
 switchport mode access
 switchport access vlan 50
```

> **Note**
> In this lab, the port connecting the wireless access point is placed directly into VLAN 50 (Guest Wi-Fi). In a real-world deployment, a business-grade access point can typically broadcast multiple SSIDs and map each one to a different VLAN — for example, a secured internal SSID for employees and a separate guest SSID for visitors — from a single physical access point.

### 13. Verify the Access Switch Configuration

```
show vlan brief
show interfaces trunk
show interfaces switchport
```

| Command | Verifies |
|---|---|
| `show vlan brief` | VLANs and port membership |
| `show interfaces trunk` | Uplink trunk status |
| `show interfaces switchport` | Detailed port information, including access and voice VLAN assignments |

### 14. Base Configuration — Edge Router

```
enable
configure terminal
hostname EDGE-RTR
no ip domain-lookup
```

Verify the routed interface configured in [Configure the Routed Link to the Edge Router](#7-configure-the-routed-link-to-the-edge-router):

```
show ip route
```

At this stage, the router will show directly connected networks but will not yet have a route back to the internal `192.168.0.0/16` address space until the summary static route from step 8 is applied.

### 15. Configure Cisco IP Telephony Services on the Edge Router

For this small office, the edge router provides basic Cisco IP telephony call-processing functionality directly (rather than a dedicated call processing platform such as Cisco Unified Communications Manager).

```
telephony-service
 max-ephones 5
 max-dn 5
 ip source-address 10.0.0.1 port 2000
 auto assign 1 to 5
```

| Command | Purpose |
|---|---|
| `telephony-service` | Enters Cisco router telephony configuration mode |
| `max-ephones 5` | Supports up to five IP phones (three attorneys, one paralegal, one reception) |
| `max-dn 5` | Allows up to five directory numbers (extensions) |
| `ip source-address 10.0.0.1 port 2000` | Ties the service to the address supplied via DHCP option 150; port 2000 is used by SCCP (Skinny Client Control Protocol) |
| `auto assign 1 to 5` | Automatically associates directory numbers with phones as they register |

Create the directory numbers (extensions) for each phone:

```
ephone-dn 1
 number 101

ephone-dn 2
 number 102

ephone-dn 3
 number 103

ephone-dn 4
 number 104

ephone-dn 5
 number 105
```

> **Note**
> The source material confirms extension `101` explicitly and states the same command pattern is repeated for all five phones. Extensions `102`–`105` are shown here following that same numbering pattern; verify the exact extension numbers against your own deployment records.

Verify phone registration:

```
show ephone
show telephony-service
```

Each phone should appear as registered with its assigned extension.

---

## Validation

Perform the following checks to confirm the network is functioning as designed:

1. **DHCP addressing** — Set client PCs to obtain an address automatically and confirm each receives an IP address, default gateway, and DNS server appropriate to its VLAN.
2. **DHCP leases** — Review active leases on `L3-SW1`:
   ```
   show ip dhcp binding
   ```
3. **Inter-VLAN routing**
   - Ping the local default gateway from a client PC.
   - Ping a PC on a different VLAN to confirm the multilayer switch is routing between networks.
   - Ping the printer's static address (192.168.40.10) to confirm reachability.
4. **Voice services** — Confirm phones register with the router and place a test call between two extensions to confirm end-to-end call setup.

---

## Security Considerations

### Guest Wi-Fi Isolation

By default, VLANs provide segmentation, but the multilayer switch is configured to route between all VLANs — including the Guest Wi-Fi VLAN. Without additional restrictions, a device on Guest Wi-Fi (VLAN 50) can reach internal resources such as attorney workstations and the office printer. This is not acceptable for a law office handling confidential client information.

Create an extended access control list (ACL) to deny guest traffic from reaching internal networks while still permitting general outbound connectivity:

```
ip access-list extended GUEST-RESTRICTIONS
 deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255
 permit ip any any
```

Apply the ACL inbound on the Guest Wi-Fi VLAN interface, so guest traffic is filtered as it enters the multilayer switch before being routed elsewhere:

```
interface vlan 50
 ip access-group GUEST-RESTRICTIONS in
```

| ACL Statement | Effect |
|---|---|
| `deny ip 192.168.50.0 0.0.0.255 192.168.0.0 0.0.255.255` | Blocks traffic from the Guest Wi-Fi network to any internal `192.168.0.0/16` network |
| `permit ip any any` | Allows guest traffic to reach all other destinations (for example, the internet) |

> **Important**
> This ACL is not intended to make Guest Wi-Fi unusable. The goal is to allow guests to reach external resources (such as the internet) while blocking access to internal, private office resources.

Verify the ACL is functioning:

```
show access-lists GUEST-RESTRICTIONS
```

The match counters next to the `deny` statement should increment as guest devices attempt to reach internal resources, confirming the ACL is actively filtering traffic rather than simply being present in the configuration.

### Management Plane Security

- The Management VLAN (99) is reserved exclusively for infrastructure management and is not assigned to end users.
- Remote administration uses **SSH version 2** only; **Telnet is disabled** (`transport input ssh`).
- Administrative accounts use `secret` (encrypted) rather than plain-text passwords, with `privilege 15` reserved for full administrative access.

> **Warning**
> Any password shown in example configuration commands throughout this guide is for demonstration purposes only. Always use a strong, unique password for production administrative accounts.

---

## Best Practices

- Align subnet numbering with VLAN IDs where possible, to make IP addresses immediately identifiable by VLAN.
- Exclude gateway and infrastructure addresses from DHCP scopes before creating DHCP pools.
- Use static addressing for shared infrastructure devices (such as network printers) rather than DHCP, to ensure predictable addressing.
- Enable `spanning-tree portfast` only on access ports connecting to end devices, never on inter-switch links.
- Always verify configuration changes with the appropriate `show` command rather than assuming a command succeeded.
- Apply guest network ACLs inbound on the guest VLAN interface to prevent guest traffic from ever being routed toward internal resources.
- Save the running configuration to the startup configuration after validating the network is functioning correctly:
  ```
  copy running-config startup-config
  ```

---

## Troubleshooting

| Symptom | Likely Cause | Resolution |
|---|---|---|
| A department's PCs do not receive an IP address | Missing or incomplete DHCP pool for that VLAN | Verify with `show ip dhcp pool`; create or correct the missing pool |
| `switchport mode trunk` command is rejected | Trunk encapsulation not defined first | Run `switchport trunk encapsulation dot1q` before `switchport mode trunk` |
| IP phone does not retrieve its configuration | DHCP option 150 not configured, or `telephony-service ip source-address` mismatch | Confirm `option 150 ip 10.0.0.1` in the Voice DHCP pool matches the router's `telephony-service ip source-address` |
| Guest device can reach internal resources | ACL not applied, or applied in the wrong direction/interface | Confirm `ip access-group GUEST-RESTRICTIONS in` is applied on `interface vlan 50` |
| Cannot establish SSH session to a switch | SSH/RSA keys not generated, or Telnet-only transport configured | Confirm `crypto key generate rsa` was run and `transport input ssh` is set under `line vty` |

---

## References

- Cisco IOS DHCP option 150 — used to direct Cisco IP phones to their telephony configuration source
- SCCP (Skinny Client Control Protocol) — port 2000, used between Cisco IP phones and router-based call processing
- 802.1Q — IEEE standard for VLAN tagging on trunk links

## Additional Resources

- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [Configuration](#configuration)
- [Validation](#validation)
- [Security Considerations](#security-considerations)
- [Troubleshooting](#troubleshooting)
