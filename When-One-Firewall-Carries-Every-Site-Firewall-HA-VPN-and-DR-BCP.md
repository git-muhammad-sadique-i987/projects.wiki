# When One Firewall Carries Every Site: Firewall High Availability, a VPN Hub and DR/BCP Testing

*Muhammad Sadique · Lead Infrastructure Engineer*

> [!NOTE]
> This case study describes production work in a large government network. Site names, addressing, device names, dates and production configuration are deliberately left out. The configuration examples are illustrative, written for this article in documentation address ranges, and are not taken from any production device.

## At a glance

| | |
|---|---|
| **Scope** | The aggregation firewall that terminates IPsec tunnels from more than a hundred customer sites, the clustered core firewall, and the perimeter firewall for disaster recovery exercises |
| **Platform** | Juniper SRX chassis clusters, route-based IPsec, a branch SRX as the DR/BCP perimeter firewall, a Juniper EX Virtual Chassis with GRES |
| **My part** | Clustered the aggregation firewall, operated the core cluster, moved site tunnels onto stronger proposals and longer keys, built a site-to-site VPN for a database link, and configured and tested the perimeter firewall for two DR/BCP exercises |
| **Outcome** | A single firewall failure no longer takes every site offline, tunnels keep their endpoint through a failover, and the disaster recovery path was proven with real user sessions |

## The problem worth solving

In a hub-and-spoke network the hub is the one part you cannot afford to lose. Here the hub was the aggregation firewall, which terminated the VPN tunnels from customer sites across the region.

A failed edge firewall takes down one site. A failed aggregation firewall takes down all of them at once. As a single unit, that is exactly what it was: one box standing between every site and the data centre.

Three questions followed from that. How does the hub survive a hardware failure? How do more than a hundred tunnels stay up while it does? And how do you know the disaster recovery plan works before the day you need it?

![Two chassis, one firewall: customer site tunnels terminate on a redundant interface shared by both cluster nodes, which are joined by control and fabric links, with the core firewall cluster and the data centre behind them](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/firewall-cluster-vpn-hub.png)

## 1. Two chassis, one firewall

A Juniper SRX chassis cluster joins two physical firewalls into one logical device. There is one configuration, one set of security policies, and one session table kept in step across both nodes. I clustered the aggregation firewall with redundant links, and operated the core firewall, which also ran as a cluster.

The cluster is only as good as the decisions inside it. These were the ones that mattered.

**Two redundancy groups.** Group 0 holds the routing engines, the control plane. Group 1 holds the data interfaces. Keeping them separate means the data plane can move to the other node when an uplink fails, without dragging the control plane along with it.

**A named primary.** Priorities of 254 and 200 make the intended primary explicit rather than leaving it to whichever node booted first. Preempt on the data group returns traffic to the primary once it has recovered.

**Redundant Ethernet interfaces.** Every data link is a `reth` interface with one physical member on each node. Addresses, zones and policies attach to the `reth`, not to a physical port, so when a node fails the interface keeps its address and the rest of the network barely notices.

**Fail over on the links that matter.** Interface monitoring covered the eight uplinks, each weighted at 255. A redundancy group fails over when the weights of its failed interfaces reach 255, so losing any one monitored uplink moves the data group to the other node. The alternative is a node that is healthy in every respect except that it can no longer forward traffic, and keeps all of it anyway.

**Fast relearning.** Five gratuitous ARPs after a failover, so switches and routers next to the cluster update their tables straight away.

**A patient heartbeat.** A heartbeat interval of 1,200 milliseconds with a threshold of five misses. That rides out a brief hiccup on the control link instead of flapping between nodes. Control-link recovery was enabled so a restored link rejoins without manual work.

**No single card isolates a node.** The fabric and control links were spread across two line cards, so one failed card cannot cut a node off from its partner.

## 2. A hub for more than a hundred tunnels

The aggregation cluster is the hub of a route-based VPN. Its configuration defines well over a hundred tunnels, most of them actively monitored, each with routes pointing into its tunnel interface.

**Route-based, not policy-based.** Each tunnel is bound to its own secure tunnel interface, and routing decides what goes into it. A tunnel interface can carry many prefixes, shows up in the routing table and can be monitored like any other interface. Adding a network behind an existing site becomes a route, not a rebuilt tunnel.

**Stronger proposals.** As part of the hardening programme the site tunnels moved to AES-256 encryption with SHA-256 and Diffie-Hellman group 14 in phase 1, and ESP with AES-256 and HMAC-SHA-256 in phase 2 with perfect forward secrecy enabled. Pre-shared keys were lengthened and stored under master-password encryption, so the configuration file alone does not give them away.

**Terminate on the redundant interface.** This is where clustering and VPN design meet. Every tunnel's local endpoint is a `reth` interface, so a node failover does not change the address a hundred remote sites are pointing at.

**Up before anyone needs it.** Tunnels are set to establish immediately rather than on the first packet, and each one has a VPN monitor that tests a real address on the far side. That proves traffic can cross the tunnel, not merely that the key exchange is alive. A site outage shows up in monitoring instead of in a phone call.

**A tunnel is not an allow.** Tunnel interfaces sit in their own security zone, so traffic from a site still crosses a zone pair and still needs a policy. A VPN never becomes a silent hole in the rule base.

**Readable failures.** Key-management logs go to their own file, because IKE and IPsec negotiation errors are unreadable when mixed into general messages. The order that resolved most faults was always the same: is phase 1 up, is phase 2 up, do the proposals match at both ends, does the route point into the tunnel, and only then, is a policy blocking it. Mismatched proposals and missing routes explain most tunnels that never come up.

The same pattern served a smaller job, when I built a site-to-site VPN to open a database link between two locations.

## 3. Two clusters, two shapes

The aggregation and core clusters do different jobs, and their configurations show it.

| | Aggregation cluster | Core cluster |
|---|---|---|
| Site-to-site IPsec VPNs | More than a hundred | A handful |
| Security zones | Very few | Many |
| Named security policies | Few | Many |
| Address-book entries | Very many | Fewer |
| Custom applications | Fewer | Very many |

The aggregation cluster is wide and shallow. It talks to a great many places, but sorts them into very few zones. The core is narrow and deep. Few tunnels, but many zones and a large rule base guarding the server tiers.

That difference decides where review effort goes. On the hub, the work is tunnel hygiene: consistent proposals, monitoring and routing. On the core, it is policy review: removing unused rules, putting applications on an allow list and narrowing what each zone pair permits. The first case study in this series covers that policy work in detail.

## 4. High availability below the firewalls

I installed a Juniper EX Virtual Chassis in an equipment room and enabled Graceful Routing Engine Switchover (GRES).

A Virtual Chassis cables several switches together and runs them as one logical switch, with one configuration and one management address. One member is the master and runs the control plane, another is the backup. Without GRES, losing the master restarts packet forwarding while the backup takes over, and traffic stops until the forwarding tables are rebuilt. With GRES, forwarding carries on through the switchover.

Three details made it dependable. The members were cabled in a ring, so one failed cable or member does not split the stack. Master and backup were given the same mastership priority, so after a failover the new master keeps the role instead of handing it back and causing a second disruption. And every commit is synchronised to the backup, because a backup with a stale configuration takes over with the wrong one.

GRES protects forwarding, not routing sessions. If routing adjacencies also need to survive a switchover, Nonstop Active Routing is the next layer, and Nonstop Bridging does the same for Layer 2 state.

## 5. Proving the disaster recovery plan

High availability handles a failed box. Disaster recovery handles a failed site. The only way to know a DR plan works is to run it, and we did.

![The DR/BCP exercise in five steps: build the perimeter firewall, bring up both WAN paths, coordinate with the network operations centre, prove the path with real thin-client sessions, then move the firewall and hand over to the systems teams](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/dr-bcp-exercise.png)

1. **Build the perimeter.** The firewall planned for the DR perimeter had connectivity problems, so I configured a smaller SRX for the role instead.
2. **Bring up both paths.** The primary and the second WAN link both came up on the new perimeter firewall.
3. **Coordinate the network.** Working with the central network operations centre, we configured the port the exercise needed and lifted port security on the provider-facing ports for the exercise.
4. **Prove it with users, not pings.** An edge firewall was tested in the DR scenario. Thin clients at the site opened desktop sessions against the virtual desktop servers at the DR site, which tested the whole path from a user's screen to a DR workload.
5. **Move and hand over.** The perimeter firewall moved to its permanent location, and testing passed to the systems teams.

This was one of two DR/BCP exercises for which I configured and tested the perimeter firewall.

## What the configuration looks like

These examples show the shape of the design. They are written for this article and use documentation addresses. Interface names for the second node vary by SRX model.

**The cluster: redundancy groups, monitoring and one redundant interface.**

```
# Run once on each node from operational mode, then each node reboots.
# Disruptive, so it belongs in a maintenance window.
set chassis cluster cluster-id 1 node 0 reboot

set interfaces fab0 fabric-options member-interfaces ge-0/0/1
set interfaces fab1 fabric-options member-interfaces ge-5/0/1

set chassis cluster reth-count 4
set chassis cluster redundancy-group 0 node 0 priority 254
set chassis cluster redundancy-group 0 node 1 priority 200
set chassis cluster redundancy-group 1 node 0 priority 254
set chassis cluster redundancy-group 1 node 1 priority 200
set chassis cluster redundancy-group 1 preempt
set chassis cluster redundancy-group 1 gratuitous-arp-count 5
set chassis cluster redundancy-group 1 interface-monitor ge-0/0/2 weight 255
set chassis cluster redundancy-group 1 interface-monitor ge-5/0/2 weight 255
set chassis cluster heartbeat-interval 1200
set chassis cluster heartbeat-threshold 5
set chassis cluster control-link-recovery

# The outside interface: one member on each node, one address
set interfaces ge-0/0/2 gigether-options redundant-parent reth0
set interfaces ge-5/0/2 gigether-options redundant-parent reth0
set interfaces reth0 redundant-ether-options redundancy-group 1
set interfaces reth0 unit 0 family inet address 198.51.100.1/24
```

**One site tunnel, route-based and terminated on the redundant interface.**

```
set security ike proposal P1-AES256 authentication-method pre-shared-keys
set security ike proposal P1-AES256 dh-group group14
set security ike proposal P1-AES256 authentication-algorithm sha-256
set security ike proposal P1-AES256 encryption-algorithm aes-256-cbc
set security ike policy SITE-IKE mode main
set security ike policy SITE-IKE proposals P1-AES256
# The pre-shared key is configured separately and not shown

set security ike gateway SITE-101 ike-policy SITE-IKE
set security ike gateway SITE-101 address 203.0.113.101
set security ike gateway SITE-101 external-interface reth0.0
set security ike gateway SITE-101 dead-peer-detection

set security ipsec proposal P2-AES256 protocol esp
set security ipsec proposal P2-AES256 authentication-algorithm hmac-sha-256-128
set security ipsec proposal P2-AES256 encryption-algorithm aes-256-cbc
set security ipsec policy SITE-IPSEC perfect-forward-secrecy keys group14
set security ipsec policy SITE-IPSEC proposals P2-AES256

set interfaces st0 unit 101 family inet
set security zones security-zone VPN interfaces st0.101
set security ipsec vpn SITE-101 bind-interface st0.101
set security ipsec vpn SITE-101 ike gateway SITE-101
set security ipsec vpn SITE-101 ike ipsec-policy SITE-IPSEC
set security ipsec vpn SITE-101 establish-tunnels immediately
set security ipsec vpn SITE-101 vpn-monitor destination-ip 192.0.2.65
set routing-options static route 192.0.2.64/26 next-hop st0.101
```

**Checking both.**

```
show chassis cluster status
show chassis cluster interfaces
show security ike security-associations
show security ipsec security-associations
show interfaces st0.101 terse
```

## Results

- **The hub stopped being a single point of failure.** One firewall failing no longer means every site losing the data centre at once.
- **Tunnels survive a node failure.** Endpoints sit on redundant interfaces, so more than a hundred sites keep pointing at the same address.
- **Stronger cryptography** across the site tunnels, with AES-256, SHA-256, Diffie-Hellman group 14 and longer pre-shared keys.
- **Tunnel health is visible.** Tunnels are up before they are needed, and monitored against real addresses on the far side.
- **The DR path was proven end to end**, with thin clients opening real desktop sessions at the DR site.
- **A switching stack** that keeps forwarding through a routing-engine switchover.

## What I would tell someone doing the same

**A cluster that has never failed over is a theory.** Test the failover deliberately, in a window, before the day it happens on its own.

**Monitoring weights are a budget.** Every monitored interface takes its weight from the group's threshold. Weights that do not add up give you either a failover on a trivial link or no failover at all.

**Terminate tunnels on the redundant interface.** Otherwise a failover that works perfectly inside the cluster still breaks every tunnel outside it.

**One commit reaches both nodes.** That is the convenience of a cluster, and it is also the risk, because one mistake reaches both nodes too. Review cluster changes as carefully as you would review two.

**Some changes need a window, even on a cluster.** Enabling clustering itself, and some hardening changes, force a reboot or a failover. Plan them as changes, not as quick fixes.

**Prove disaster recovery with real users.** A ping across the DR link proves very little. A thin client opening a desktop session on a DR server proves the whole chain.

**Have a fallback for the hardware too.** The planned DR firewall did not cooperate, and the exercise went ahead because another model could be configured for the role.

**Treat an exercise as a change.** Temporary changes such as lifting port security are part of the exercise plan, and so is putting them back afterwards.

## Skills

Juniper SRX chassis clusters (redundancy groups, `reth` interfaces, interface monitoring) · route-based IPsec at hub scale · IKE and IPsec proposal design · VPN monitoring and dead-peer detection · security zones and policy design · Juniper EX Virtual Chassis and GRES · DR/BCP planning and testing · cross-team coordination with network operations and systems teams

*Part 3 of a three-part series on network security work in a large government network. [Part 1](Hardening-456-Edge-Devices-A-Layered-Security-Programme) covers the edge hardening programme. [Part 2](One-Login-Path-for-Three-Vendors-Centralised-AAA-with-TACACS) covers centralised AAA with TACACS+.*
