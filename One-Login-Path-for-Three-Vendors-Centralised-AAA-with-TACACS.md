# One Login Path for Three Vendors: Centralised AAA with TACACS+ Across a Multi-Vendor Network

*Muhammad Sadique · Lead Infrastructure Engineer*

> [!NOTE]
> This case study describes production work in a large government network. Site names, addressing, device names, account names, dates and production configuration are deliberately left out. The configuration examples are illustrative, written for this article in documentation address ranges, and are not taken from any production device.

## At a glance

| | |
|---|---|
| **Scope** | Administrator access to every firewall and switch in the estate, from the 456 edge devices at customer sites to the clustered core firewalls |
| **Vendors** | Juniper SRX and EX, Huawei firewalls, third-party access switches with an IOS-style CLI |
| **Platform** | TACACS+ (`tac_plus`) on a Linux server, time-synchronised over NTP |
| **Delivery** | In phases: the new server first, then the Huawei devices, then the access switches |
| **My part** | Moved the service onto a new Linux server, configured its policy, integrated the Huawei and access-switch families, built the multi-vendor AAA baseline and managed the accounts |
| **Outcome** | One authentication service for three vendors, role-based access on every device, a record of who did what, and no lockout when the server is unreachable |

## The problem worth solving

The first case study in this series described a hardening programme across 456 edge devices. Every step of it rested on one assumption: that an administrator logging in to any device, from any vendor, is checked against the same central service, gets the access their role allows and no more, and leaves a record behind.

That assumption has to be built. Three things made it harder than it sounds.

**Three vendors, three dialects.** Juniper speaks TACACS+ and maps users to login classes. Huawei speaks its own HWTACACS variant and builds access from AAA schemes and privilege levels. The IOS-style access switches use yet another syntax with privilege levels of their own. The same intent had to be written three ways and still mean the same thing.

**Time.** Authentication, accounting records and log correlation all assume the clocks agree. A central AAA service with a drifting clock produces records nobody can line up with anything else.

**The service itself.** Central authentication concentrates risk. If every device depends on one server and that server stops answering, a security control turns into an outage for the very people who need to fix it.

## The design

![One login path for three vendors: administrators reach Juniper, Huawei and IOS-style devices over SSH, every device checks the TACACS+ server, logs go to the SIEM, and a local emergency account is used only when the server cannot be reached](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/centralised-aaa-tacacs.png)

### 1. One server, written as policy

The TACACS+ service moved onto a new Linux server, with its clock synchronised over NTP before it carried a single login.

When a further TACACS+ virtual machine was built later, its policy was already prepared, and the new machine went through the same checks before it carried production logins: time synchronisation and the `tac_plus` service itself.

### 2. Central first, local only as a fallback

Every device tries the TACACS+ server first and its own local account database second. On Junos that is `authentication-order [ tacplus password ]`. On Huawei it is an authentication scheme of `hwtacacs local`. The IOS-style switches use `tacacs+ local`.

The order is the whole point. With central authentication first, a server outage does not lock anyone out, because the device still admits its local emergency account. Reverse the order and the central server quietly becomes optional, because any local account that happens to exist is accepted without ever asking it.

The local fallback was kept small. On the core firewalls it was a short list of accounts, and Huawei devices kept a separate local-only scheme for exactly that emergency. Stale accounts were removed as part of the hardening pass.

### 3. Access by role, not by person

Each administrator's account on a device names a role, and the role carries the permissions. On Junos the roles are login classes with named permission sets. On Huawei and the IOS-style switches they are privilege levels.

Defining rights once per role, and assigning people to roles, means a change of duties is a change of role rather than a rewrite of individual permissions on hundreds of devices. The edge baseline needed only a few classes. The core firewalls, which more teams worked on with different responsibilities, carried a much finer set.

### 4. A record of every change

Logging in is only half the story. Juniper devices send accounting for logins, configuration changes and interactive commands to the TACACS+ server. The same three event types also go to the SIEM as syslog, together with authorisation events. Huawei devices run a HWTACACS accounting scheme, and the access switches log executed commands to syslog.

Between them, these answer the question every audit and every incident eventually asks: who changed this, and when.

### 5. Hardening the way in

The login path was tightened at the same time. Management over SSH version 2 only, with Telnet removed. Root login over SSH denied. Connection and rate limits on the SSH service. Login retry limits with a lockout period, and a login banner. Master-password encryption in the baseline, so stored secrets cannot be read back out of a configuration file.

## How it rolled out

| Stage | What happened |
|---|---|
| First | The clock on the new TACACS+ server was put right, then the server went into production. Work began on authenticating the Huawei devices |
| Next | A further TACACS+ virtual machine prepared and tested before production. The management VLAN pilot on the edge went live with TACACS+ and SIEM integration switched on |
| Then | The IOS-style access switches integrated with TACACS+ |
| After go-live | Devices started failing to authenticate. The host was up, and restarting the `tac_plus` service restored logins |
| Ongoing | Accounts created, changed and removed as people and responsibilities changed |

The authentication fault is the most useful line in that table. The machine was fine and the fault was one layer up, in the daemon, so a check that watched only the host would have seen nothing wrong. That is the difference between monitoring a server and monitoring a service.

## Three vendors, side by side

| Concern | Juniper (Junos) | Huawei | IOS-style access switches |
|---|---|---|---|
| Define the server | `system tacplus-server` | `hwtacacs-server template` | `tacacs-server host` |
| Central first, local fallback | `authentication-order [ tacplus password ]` | `authentication-mode hwtacacs local` | `aaa authentication login default tacacs+ local` |
| Role | Login class with permission sets | Privilege level | Privilege level |
| Record of activity | TACACS+ accounting, plus syslog to the SIEM | HWTACACS accounting scheme | Executed commands to syslog |
| Management access | SSH v2 only | STelnet, Telnet disabled | SSH only |

## What the configuration looks like

These examples show the shape of the baseline. They are written for this article and use documentation addresses. Shared secrets and emergency account credentials are configured separately and never appear here.

**Juniper.** Central authentication with local fallback, accounting, and two example roles.

```
set system authentication-order [ tacplus password ]
set system tacplus-server 192.0.2.40 source-address 192.0.2.10
set system accounting events [ login change-log interactive-commands ]
set system accounting destination tacplus

# Roles: rights belong to the class, people are assigned to a class
set system login class noc-read permissions [ view view-configuration ]
set system login class net-ops permissions [ view view-configuration configure interface network routing ]
set system login user operator1 class noc-read
```

**Huawei.** The same intent as authentication, authorisation and accounting schemes, plus a local-only scheme kept for emergencies.

```
hwtacacs-server template TAC
 hwtacacs-server authentication 192.0.2.40
 hwtacacs-server authorization 192.0.2.40
 hwtacacs-server accounting 192.0.2.40
 hwtacacs-server source-ip 192.0.2.11
#
aaa
 authentication-scheme TAC-THEN-LOCAL
  authentication-mode hwtacacs local
 authorization-scheme TAC-THEN-LOCAL
  authorization-mode hwtacacs local
 accounting-scheme TAC-ACCT
  accounting-mode hwtacacs
 authentication-scheme LOCAL-ONLY
  authentication-mode local
```

**IOS-style access switch.** Keywords vary slightly between vendors that copy this CLI.

```
tacacs-server host 192.0.2.40
aaa authentication login default tacacs+ local
line vty 0 4
 transport input ssh
```

**On the Linux server.** The checks that tell you whether the service, not just the host, is healthy.

```
systemctl status tac_plus           # is the daemon running
ss -tlnp | grep ':49 '              # is it listening on the TACACS+ port
chronyc tracking                    # is the clock synchronised, and how far off
journalctl -u tac_plus --since "1 hour ago"
```

## Results

- **One authentication service** for Juniper, Huawei and IOS-style devices, instead of one per vendor or none at all.
- **No lockout by design.** A TACACS+ outage leaves administrators with a small, controlled emergency path rather than no path.
- **Access by role** on every device, with the finest-grained roles at the core, where the most teams worked.
- **An answer to "who changed this"** from accounting and syslog, with timestamps that line up across devices.
- **SSH only, Telnet gone**, and retry limits on every login path.

## What I would tell someone doing the same

**Get the order right before anything else.** Central first, local second. It is one line of configuration and it decides whether central authentication is a control or a suggestion.

**Keep the fallback small and boring.** A few emergency accounts, documented and rarely used. A fallback that holds a copy of every administrator is a second, unaudited login system.

**Monitor the service, not the host.** The authentication fault happened with the server up. A synthetic login against the TACACS+ service every few minutes catches that kind of fault before the first administrator does.

**Treat time as part of AAA.** The new server went into production only after its clock was put right. Accounting records and SIEM correlation are only as good as the clocks behind them.

**Write the intent once, then translate it.** "Central first, local fallback, rights by role, record every change" read the same on all three vendors, even though the syntax never did.

**Prepare the policy before the server.** When the next TACACS+ machine arrived, its policy was already written, so going live was a matter of testing rather than building.

## Skills

TACACS+ and HWTACACS · `tac_plus` on Linux · AAA design with local fallback · Junos login classes · Huawei AAA schemes · IOS-style switch AAA · command accounting · SSH hardening · NTP time synchronisation · multi-vendor configuration baselines

*Part 2 of a three-part series on network security work in a large government network. [Part 1](Hardening-456-Edge-Devices-A-Layered-Security-Programme) covers the edge hardening programme. [Part 3](When-One-Firewall-Carries-Every-Site-Firewall-HA-VPN-and-DR-BCP) covers firewall high availability, the VPN hub and DR/BCP exercises.*
