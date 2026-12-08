# Hardening 456 Edge Devices: A Layered Security Programme Across a Multi-Vendor Network

*Muhammad Sadique · Lead Infrastructure Engineer*

> [!NOTE]
> This case study describes production work in a large government network. Site names, addressing, device names, dates and production configuration are deliberately left out. The configuration examples are illustrative, written for this article in documentation address ranges, and are not taken from any production device.

## At a glance

| | |
|---|---|
| **Scope** | 456 edge firewalls and switches at customer sites across a region, plus the aggregation, core and virtual layers behind them |
| **Vendors** | Juniper SRX and EX, Huawei firewalls and switches, Cisco CLI access switches |
| **Delivery** | In phases: the management plane and a pilot first, then the edge site by site, then the aggregation, core and virtual layers |
| **My part** | Ran the rollout from the data centre, worked out the management network and filter design with the central core network team, and integrated every device with central authentication and logging |
| **Outcome** | One security baseline on every edge device, whichever vendor built it, verifiable from the centre rather than site by site |

## The network

The network served customer sites spread across a region, and followed a classic three-tier shape.

At the **edge**, every customer site had its own firewall and an uplink switch, connected back over IPsec tunnels, with a disaster recovery site reachable over the WAN. The **aggregation** layer was a clustered firewall that terminated the VPN tunnels from those sites. The **core** used separate firewalls for separate jobs, including a dedicated gateway to the management network. Underneath all of it, a **virtual network** carried the networking for the virtual servers.

![Defence in depth, a generic layered design: sites pass through the edge, aggregation and core firewalls into the virtual network, with a separate firewall gating the management plane](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/defence-in-depth-topology.png)

## The problem worth solving

The edge is where a network meets the people using it. Here that meant hundreds of devices at sites that mostly had no IT staff of their own, built on three vendors with three different command sets and three different names for the same feature.

The goal was not to fix one weakness. It was to arrive at a single, auditable baseline that every edge device met, and that could be checked centrally. A control that exists on 400 devices and quietly not on the 401st is the one that matters, and at this scale nobody finds that by logging into boxes one at a time.

## How the programme ran

### 1. Write the baseline as intent, then map it per vendor

The baseline started as a list of outcomes rather than a configuration file. "Administrators authenticate centrally." "No device accepts Telnet." "An access port cannot learn more MAC addresses than the endpoint behind it needs." Each outcome was then translated into Junos, Huawei and Cisco syntax.

Starting from intent is what kept three vendors consistent. Copying a configuration from one vendor to another gets you three almost-identical baselines, and the differences hide in the word "almost".

| Control intent | Juniper (Junos) | Huawei | Cisco |
|---|---|---|---|
| Central administrator authentication | `system tacplus-server` | `hwtacacs-server template` | `tacacs server` with `aaa` |
| Management over SSH only | `ssh protocol-version v2`, Telnet removed | `stelnet server enable`, `undo telnet server enable` | `transport input ssh` |
| Rogue DHCP servers blocked | `dhcp-security` | `dhcp snooping enable` | `ip dhcp snooping` |
| ARP spoofing blocked | `arp-inspection` | `arp anti-attack check user-bind enable` | `ip arp inspection` |
| IP spoofing blocked | `ip-source-guard` | `ip source check user-bind enable` | `ip verify source` |
| Unknown devices limited per port | `interface-mac-limit` | `mac-limit maximum` | `switchport port-security maximum` |

### 2. Build the management plane first

Before touching a single traffic policy, every device needed the same management foundation: an isolated management VLAN, SSH version 2 only, administrators authenticated against a central TACACS+ server, logs sent to the SIEM, and clocks synchronised over NTP.

This order matters. Everything that comes later depends on being able to log in centrally, see what changed, and trust the timestamps. Harden the traffic first and you end up verifying it the slow way.

### 3. Pilot on one device, with every integration switched on

The management VLAN was piloted on a single uplink switch, fully wired into central logging and into TACACS+. Only once that one switch authenticated, logged and kept time correctly did the configuration go anywhere else.

A pilot without its integrations proves very little. The failures that cost time at scale are the ones between systems: a log that never arrives, an authentication request that times out. Those show up on the first device or on the three-hundredth, and the first is much cheaper.

### 4. Replicate site by site, and count

With the pilot settled, the edge configuration was replicated site by site until the count read 456 of 456.

Progress was tracked as a number per site, not as a feeling. "Mostly done" is not a state an auditor accepts, and it is not one an operations team should accept either.

### 5. Work inward

Once the edge held a consistent baseline, the same review moved to the aggregation firewall, then the core, then the virtual network.

## The controls, layer by layer

![Layered security controls across a three-tier network](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/network-hardening-layers.png)

### Edge

- **Traffic policy.** Security policies that allow only authorised communication, with application ports on an allow list. Insecure management protocols such as HTTP and Telnet blocked.
- **Management plane.** An isolated management VLAN with its own firewall filters, designed together with the central core network team. TACACS+ for authentication, syslog to the SIEM, NTP for time.
- **Layer 2 protections.** DHCP snooping against rogue DHCP servers. Dynamic ARP inspection against ARP spoofing. IP source guard against address spoofing. MAC limiting on access ports, and MAC binding for fixed endpoints such as surveillance cameras.
- **Segmentation.** Separate VLANs for thin clients, printers and other endpoint classes.
- **Device hardening.** Security screens on edge firewalls, service and protocol exceptions defined per security zone, stronger VPN pre-shared keys, master-password encryption so stored secrets cannot be recovered from a configuration, console access restricted, stale accounts removed, and static routes narrowed to specific subnets.
- **Physical.** Network cabinets locked and tamper-sealed.

### Aggregation

Every security policy was reviewed and unused ones removed. Insecure protocols were blocked, screens enforced and application ports placed on an allow list. Site traffic ran over IPsec with strong proposals. The aggregation firewall was clustered so that it stopped being a single point of failure for every site at once. That work is the subject of the [third case study](When-One-Firewall-Carries-Every-Site-Firewall-HA-VPN-and-DR-BCP) in this series.

### Core

The core firewalls went through the same policy review and allow-listing, with static routes narrowed to the subnets that genuinely needed them. The TACACS+ service behind the whole programme moved onto a new Linux server.

### Virtual network

In the virtual network, distributed firewall rules introduced micro-segmentation. Virtual machines could talk to one another only where an application needed it, which closes off the lateral movement that flat east-west traffic otherwise allows.

## What the configuration looks like

These examples show the shape of the baseline. They are written for this article and use documentation addresses.

**Management plane, common to Juniper SRX and EX.**

```
# SSH only, central authentication, logging and time
set system services ssh protocol-version v2
delete system services telnet
set system authentication-order [ tacplus password ]
set system tacplus-server 192.0.2.40 source-address 192.0.2.10
set system syslog host 192.0.2.50 any info
set system ntp server 192.0.2.60
set system login retry-options tries-before-disconnect 3
set system login retry-options lockout-period 10
set system login message "Authorised access only. Activity is logged."
# The TACACS+ shared secret is configured separately and not shown
```

**Access-layer protections on an EX switch.**

```
# DHCP snooping, ARP inspection and IP source guard on the user VLAN
set vlans USERS vlan-id 20
set vlans USERS forwarding-options dhcp-security arp-inspection
set vlans USERS forwarding-options dhcp-security ip-source-guard
set vlans USERS forwarding-options dhcp-security group UPLINK overrides trusted
set vlans USERS forwarding-options dhcp-security group UPLINK interface ge-0/0/47.0

# An access port that will not learn more than two MAC addresses
set interfaces ge-0/0/10 unit 0 family ethernet-switching interface-mode access
set interfaces ge-0/0/10 unit 0 family ethernet-switching vlan members USERS
set switch-options interface ge-0/0/10.0 interface-mac-limit 2 packet-action drop

# A fixed endpoint, such as a camera, pinned to its port
set vlans CAMERAS vlan-id 40
set vlans CAMERAS switch-options interface ge-0/0/12.0 static-mac 00:00:5e:00:53:10
```

**Screens on the untrusted zone of an edge firewall.**

```
set security screen ids-option EDGE-SCREEN icmp ping-death
set security screen ids-option EDGE-SCREEN ip source-route-option
set security screen ids-option EDGE-SCREEN ip spoofing
set security screen ids-option EDGE-SCREEN tcp land
set security screen ids-option EDGE-SCREEN tcp syn-flood
set security zones security-zone untrust screen EDGE-SCREEN
```

## Results

- **456 of 456 edge devices** on one baseline, across three vendors.
- **Every administrator login** on the edge authenticated centrally, and every device logging to the SIEM with synchronised time, so an event on one site could be correlated with an event on another.
- **The management plane separated** from user traffic on every edge device.
- **Layer 2 attacks addressed where they start**, at the access port.
- **East-west traffic controlled** inside the virtual network, not just at its perimeter.
- **A baseline an auditor can check** rather than one that has to be taken on trust.

## What I would tell someone starting the same programme

**Build the management plane first.** Central authentication, central logging and reliable time are the tools you verify everything else with. Without them, hardening is a set of changes you hope were made.

**Time synchronisation is load-bearing.** It is easy to treat NTP as housekeeping. But authentication, log correlation and certificate checks all assume the clocks agree. Watch the time source as closely as the authentication server.

**Pilot with the integrations on.** The expensive failures live between systems, and one fully integrated device surfaces them before they are replicated to hundreds.

**Write the baseline as intent.** A list of outcomes, mapped per vendor, keeps a multi-vendor estate consistent in a way that copied configuration never does.

**Pair every removal with its replacement.** When a legacy desktop route was switched off on the edge firewalls, the purpose was to move users onto security-profiled thin clients. A block holds when people have a sanctioned way to do the same job. Without one, it becomes a workaround waiting to happen.

**Count.** A number per site turns "we are hardening the edge" into "we are at 235 of 456", and that is what gets a programme finished.

## Skills

Juniper SRX and EX (Junos) · Huawei firewalls and switches · IOS-style access switching · firewall policy design · Layer 2 security · TACACS+ on Linux · SIEM integration · IPsec · VMware NSX distributed firewall · security baselining and rollout at scale

*Part 1 of a three-part series on network security work in a large government network. [Part 2](One-Login-Path-for-Three-Vendors-Centralised-AAA-with-TACACS) covers centralised AAA with TACACS+. [Part 3](When-One-Firewall-Carries-Every-Site-Firewall-HA-VPN-and-DR-BCP) covers firewall high availability, the VPN hub and DR/BCP exercises.*
