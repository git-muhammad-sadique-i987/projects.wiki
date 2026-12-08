# UET Peshawar: Secure Remote Lab Access, Two Designs Built and Tested

*Muhammad Sadique · Lead Infrastructure Engineer*

> [!NOTE]
> A consultancy for the University of Engineering and Technology Peshawar (UET Peshawar). I built and tested both designs myself as proofs of concept in VMware Workstation. Lab addresses are shown in documentation ranges. The production design near the end is my proposal to the university, not a system in service.

## At a glance

| | |
|---|---|
| **Client** | University of Engineering and Technology Peshawar (UET Peshawar) |
| **Brief** | Let students reach Windows lab workstations, physical or virtual, from home, using open-source and low-cost tools, without putting the university network at risk |
| **Constraint** | Student devices are personal and unmanaged, so the design treats every one of them as compromised |
| **My part** | Designed two approaches, built and tested each one as a proof of concept, compared them, and proposed a production design |
| **Approach A** | Apache Guacamole, an application-layer gateway. The student needs only a browser |
| **Approach B** | pfSense with OpenVPN, a network-layer gateway. The student installs a VPN client |
| **Licence cost** | None for either |

## The brief, and the question behind it

UET Peshawar wanted students to use the university's Windows lab workstations from home. The tools had to be open source and cheap to run. And the arrangement could not become a way into the university network.

The last condition decides almost everything. A student's laptop is not managed by the university. It may be shared, out of date or already infected. Any design that lets it in has to assume the worst about it.

So the real design question is simple to state: **what does a student's device receive?** There are two honest answers, and each became a proof of concept.

![Two ways in: with Guacamole the student's browser receives only a desktop picture over HTTPS and the gateway makes the RDP connection inside, while with OpenVPN the student's laptop joins the lab network through a tunnel and the firewall decides what it can reach](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/uet-two-ways-in.png)

**Approach A gives the device a picture.** The student opens a web page and sees a Windows desktop. Keystrokes and mouse movements go in, screen updates come out. The device never holds an address or a route inside the university.

**Approach B gives the device a place on the network.** The student's laptop joins the lab network through an encrypted tunnel, and from then on it is a routed peer. Firewall rules decide what it can reach.

## Approach A: Apache Guacamole

Apache Guacamole is a clientless remote desktop gateway. It has two parts. The web application serves the portal, the user accounts and the list of connections. The `guacd` daemon behind it speaks RDP, VNC or SSH to the target machine and translates the session into Guacamole's own protocol, which the browser draws on an HTML5 canvas over a WebSocket. Nothing is installed on the student's device.

### The lab build

![The two labs as built: Lab A puts a browser on the host, an Ubuntu Server running guacamole, guacd and MySQL in Docker, and a Windows VM on one NAT network, while Lab B puts the host with OpenVPN Connect on the NAT network, a pfSense VM across the NAT and host-only networks, and a Windows 11 VM on the protected host-only network](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/uet-lab-builds.png)

Two virtual machines on VMware Workstation's NAT network, with the laptop's own browser playing the student:

| Machine | Role | Specification |
|---|---|---|
| Ubuntu Server | The gateway, running Guacamole in Docker | 2 vCPU, 2 GB RAM, `192.0.2.141` |
| Windows VM | The lab workstation, with Remote Desktop enabled | `192.0.2.145` |
| Windows host | The student, using an ordinary browser | VMware NAT adapter |

### Blueprint

**1. Install Docker** on the Ubuntu server, with the Compose plugin.

**2. Generate the database schema.** The Guacamole image ships a script that writes the schema for the database you choose.

```bash
docker run --rm guacamole/guacamole /opt/guacamole/bin/initdb.sh --mysql > initdb.sql
```

**3. Describe the stack.** A compose file of this shape runs the whole gateway: `guacd`, the web application and MySQL for users, connections and history. The database password comes from a `.env` file that stays on the server.

```yaml
services:
  guacd:
    image: guacamole/guacd
    restart: unless-stopped

  mysql:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: guacamole_db
      MYSQL_USER: guacamole_user
      MYSQL_PASSWORD: ${GUAC_DB_PASSWORD}
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
    volumes:
      - ./initdb.sql:/docker-entrypoint-initdb.d/initdb.sql:ro
      - dbdata:/var/lib/mysql

  guacamole:
    image: guacamole/guacamole
    restart: unless-stopped
    depends_on: [guacd, mysql]
    environment:
      GUACD_HOSTNAME: guacd
      MYSQL_HOSTNAME: mysql
      MYSQL_DATABASE: guacamole_db
      MYSQL_USER: guacamole_user
      MYSQL_PASSWORD: ${GUAC_DB_PASSWORD}
    ports:
      - "8080:8080"    # lab only. In production only the reverse proxy is published

volumes:
  dbdata:
```

**4. Start it and sign in.**

```bash
docker compose up -d
docker compose ps
```

Browse to `http://192.0.2.141:8080/guacamole` and sign in with the default administrator account. Replace that account straight away. Its credentials are public knowledge.

**5. Add the connection.** Under **Settings**, then **Connections**, create a new RDP connection with the workstation's address `192.0.2.145`, port `3389` and NLA as the security mode. Accepting the workstation's self-signed certificate is fine in a lab. In production it is not.

**6. Test it.** Open the connection from the portal's home page. The Windows desktop renders inside the browser tab, with nothing installed on the machine doing the browsing.

That last step is the whole proof. Browser to gateway, gateway to `guacd`, `guacd` to RDP, RDP to Windows: the complete chain worked from a plain browser.

### From lab to production

The lab ran on one flat network over plain HTTP, with local Guacamole accounts. Production changes four things.

**TLS in front, port 8080 closed.** A reverse proxy terminates HTTPS and passes the WebSocket through. Guacamole needs buffering off, or the desktop stutters.

```nginx
server {
    listen 443 ssl http2;
    server_name remotelab.example.org;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://guacamole:8080/guacamole/;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

**University identities, with MFA.** Students sign in with their existing directory accounts through Guacamole's LDAP extension. A second factor comes either from Guacamole's TOTP extension, which is the simpler route, or from an identity provider such as Keycloak over OpenID Connect, which gives one MFA policy for future services too. Directory groups map to connection groups, so each student sees only the machines assigned to their course.

**RDP accepted from the gateway only.** Every workstation refuses Remote Desktop from anything except the `guacd` nodes. Pushed by Group Policy in production, or set directly while testing:

```powershell
Set-NetFirewallRule -DisplayGroup "Remote Desktop" -RemoteAddress 192.0.2.21,192.0.2.22
```

**Sessions locked down.** Clipboard, drive redirection and printing off on every connection, so nothing moves between a student's device and a lab machine except what is on screen. Session recording on, and one concurrent session per user.

## Approach B: pfSense and OpenVPN

The second design is the familiar one. A pfSense firewall runs an OpenVPN server. Each student has an account and a certificate issued by the firewall's own certificate authority, imports a profile into the OpenVPN client, and connects. Once the tunnel is up, the laptop is routed into the protected lab network, and firewall rules on the OpenVPN interface decide which machines and ports it can reach.

### The lab build

| Machine | Role | Specification |
|---|---|---|
| pfSense VM | Firewall and OpenVPN server | 1 to 2 GB RAM, 20 GB disk, 1 to 2 vCPU, two network adapters |
| WAN adapter `em0` | Faces the lab's stand-in for the internet, VMware NAT | `192.0.2.150` |
| LAN adapter `em1` | Faces the protected lab network, a host-only network | `198.51.100.1/24` |
| Windows 11 VM | The lab workstation, on the protected network only | `198.51.100.145` |
| Windows host | The student at home, running OpenVPN Connect | VMware NAT adapter |
| Windows client VM | A second "student", added later to isolate a fault | VMware NAT, `192.0.2.152` |
| Fresh Windows VM | A clean workstation built for the final test | `198.51.100.100` |

### Blueprint

**1. Build the protected network.** In VMware's Virtual Network Editor, add a host-only network for the lab LAN and switch off VMware's DHCP on it, so pfSense is the only DHCP server there.

**2. Create the firewall VM** from the Netgate installer image as a 64-bit FreeBSD guest. Adapter 1 goes on the NAT network and becomes the WAN. Adapter 2 goes on the host-only network and becomes the LAN.

**3. Install and assign interfaces** at the console: no VLANs, `em0` as WAN, `em1` as LAN.

**4. Move the workstation behind the firewall.** Put the Windows 11 VM's adapter on the host-only network and renew its address from pfSense.

**5. Finish the setup from inside.** From the workstation's browser, open the pfSense web interface, run the setup wizard, replace the default administrator password, and re-address the LAN to `198.51.100.1/24`.

**6. Run the OpenVPN wizard** under **VPN**, then **OpenVPN**, then **Wizards**:

| Setting | Value |
|---|---|
| Server type | Local User Access |
| Certificate authority | A new lab CA, plus a server certificate signed by it |
| Interface, protocol, port | WAN, UDP on IPv4, 1194 |
| IPv4 Tunnel Network | `203.0.113.0/24` |
| IPv4 Local Network(s) | `198.51.100.0/24` **and nothing else**. The next section explains why |
| Firewall rules | Let the wizard add the WAN rule and the OpenVPN interface rule |

**7. Create a student.** Under **System**, then **User Manager**, add a user and issue a user certificate from the lab CA.

**8. Export the profile.** Install the `openvpn-client-export` package, then download the user's **Most Clients (inline configuration)** profile from **VPN**, **OpenVPN**, **Client Export**.

**9. Connect and verify** from the host. Import the profile into OpenVPN Connect, connect, then:

```powershell
route print -4                                             # one route for 198.51.100.0/24, via the tunnel
Test-NetConnection -ComputerName 198.51.100.145 -Port 3389  # RDP reachable through the tunnel
```

With the tunnel up, a Remote Desktop session to `198.51.100.145` reached the workstation on the protected network.

### What the VPN lab taught

The tunnel came up, certificate authentication worked and RDP crossed the tunnel. Then the client began restarting itself every ten to fifteen seconds.

**The first cause was a configuration mistake worth knowing about.** The client's log showed what the server pushed at connection time: two routes, not one. One was the protected lab network, which is correct. The other was the lab's outside network, `192.0.2.0/24`, which is where the firewall's WAN address `192.0.2.150` lives.

That second route creates a recursive routing loop. Windows is told to send everything for `192.0.2.0/24` into the tunnel, and the tunnel's own encrypted packets are addressed to `192.0.2.150`, inside that range. So the VPN starts routing its own transport into itself. Keepalives stop arriving, the client times out and tears the adapter down, which deletes the route, which lets it reconnect, which pushes the route again.

The fix is the line in the wizard table above: **IPv4 Local Network(s) must list only the networks behind the firewall, never the network the client reaches the firewall through.** Two details matter when applying it. The client caches its profile, so the old profile has to be deleted and a fresh one exported and imported. And resetting pfSense's states clears out flows left over from the broken configuration.

**The rest came from where the client sat.** With the loop gone, the tunnel still restarted. I worked through the usual suspects first: the Wintun driver with data channel offload off, a fixed interface metric on the VMware adapter, MTU and MSS clamping, pfSense gateway monitoring off, hardware checksum offload off, TCP instead of UDP, and rebuilding the protected network as a VMware LAN segment. None of them held the tunnel steady.

The test that settled it changed one thing only. I imported the same profile into a Windows VM on the same VMware NAT network and connected from there. Same firewall, same certificate, same network. From the VM the tunnel held. From the laptop itself it kept restarting.

![The test that isolated the flapping: the same OpenVPN profile restarted every 10 to 15 seconds when run on the hypervisor host, and held steady when run from a Windows VM on the same VMware NAT network against the same firewall](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/uet-isolating-the-flap.png)

That put the fault in the laptop, not in pfSense. It came from an interaction between the host's own network stack, its VMware virtual adapter and the VPN client, which is also why no change on the firewall had helped. In this lab the "student" was the same machine as the hypervisor, and no real student is. The lesson I took from it is to give a VPN lab a client that is a separate machine from the start, so that a fault in the lab's plumbing cannot pass for a fault in the design.

**A second fault was hiding behind the first.** While the tunnel was being fixed, Remote Desktop to the original workstation also stopped working, which looked like part of the same problem. It was not. On the workstation itself the Remote Desktop service was running and enabled, yet only UDP 3389 was listening and there was no TCP listener at all, so no connection from anywhere could have succeeded. That VM had been through many rounds of network adapters being removed and added during the VPN work, and a clone of it had failed Sysprep's generalise step. Rather than repair a Remote Desktop stack I no longer trusted, I built a fresh Windows VM, and Remote Desktop worked on it straight away.

```powershell
netstat -ano | findstr :3389   # a healthy workstation shows TCP 0.0.0.0:3389 LISTENING
qwinsta                        # the rdp-tcp listener should appear in the list
```

Checking the listener on the target first would have told the two faults apart much sooner.

**The result.** With both faults dealt with, the proof of concept was complete. Running from the client VM, the tunnel stayed up with both OpenVPN Connect and the community OpenVPN client, and Remote Desktop reached the new workstation at `198.51.100.100` through it.

## Side by side

| | A · Guacamole | B · pfSense and OpenVPN |
|---|---|---|
| **Layer** | Application, a desktop stream | Network, a routed tunnel |
| **What the student's device gets** | Screen updates out, keystrokes in, no route | An address and routes into the lab network |
| **Software on the device** | A web browser | OpenVPN client and a certificate profile |
| **Exposed to the internet** | HTTPS on the gateway | The OpenVPN port on the firewall |
| **If the device is compromised** | Malware sees a picture of a desktop | Malware can reach whatever the firewall rules allow |
| **Identity** | Directory accounts through LDAP, MFA through TOTP or OpenID Connect | A certificate per user, plus an account |
| **Visibility** | Connection history per user, optional session recording | Connection and firewall logs |
| **Student experience** | Works in any browser, clipboard and drives deliberately off | Native Remote Desktop with every feature |
| **Lab setup** | One flat network, a single compose file | Two networks, a firewall VM and a VPN client |
| **Lab result** | Full chain worked from a plain browser | Stable tunnel with two different clients, RDP to the workstation through it |

## What the university still has to answer

Both designs work, so the choice rests on the university's priorities rather than on the technology. Two things are already given. The deployment has to be simple and on time, and nothing may carry a recurring licence cost, which is why both designs are open source. The rest I would settle with a short questionnaire. Every question is yes or no, or a choice from a short list, because a long or open-ended questionnaire slows a decision more than it informs it.

| Question | Choices | What the answer decides |
|---|---|---|
| Is there a central directory, such as Active Directory or LDAP? | Yes · No · Not sure | Sign-in with university accounts, or separate accounts with their own MFA |
| May students connect from their own devices? | Yes · No | Whether every connecting device has to be treated as untrusted |
| Should students reach only a lab desktop, or other internal services too? | Desktop only · Selected services · Full network | The biggest single factor. Desktop only favours Guacamole, wider access favours the VPN |
| Should files move between a student's device and the lab machine? | Yes · No · Download only | Clipboard and drive redirection, weighed against the risk of data leaving |
| Does each student get a set workstation, or any free one? | Set workstation · Any free one | One connection per student, or a shared pool per course |
| Which matters most? | Security · A balance · Ease of use | How tightly sessions are locked down, and where MFA applies |
| How many students at once? | Under 50 · 50 to 200 · 200 to 500 · More | How many gateway or VPN nodes, and how large |

## Recommendation

**For students, Approach A.** On the brief as it stands, student devices are treated as hostile, and Guacamole is the only one of the two that never gives such a device a route into the university. Even a fully compromised laptop can do nothing more than look at a desktop and type into it. It also asks nothing of the student but a browser, which matters when hundreds of personal devices are involved.

**Keep Approach B for staff on managed devices,** if the university wants a VPN at all. A network-layer tunnel is the right tool when the device at the far end is one the university controls.

**The answers can change this.** If students will use only university-managed devices, or need more than a desktop, the VPN becomes the better fit, and the production design below would change with it.

## Proposed production design

![Proposed production design: student devices on the internet reach only HTTPS on a DMZ that holds the reverse proxy, the Guacamole web nodes, the guacd nodes and the identity provider, the remote lab VLAN accepts RDP only from guacd, and the lab can reach the campus network only for directory authentication](https://raw.githubusercontent.com/wiki/git-muhammad-sadique-i987/projects/case-study-diagrams/uet-production-design.png)

Sized for about 50 lab workstations, every component open source.

**Four zones.** Student devices sit on the internet and are trusted with nothing. A DMZ holds the reverse proxy, two Guacamole web nodes, two `guacd` nodes and the identity provider. A remote lab VLAN holds the workstations. The campus network holds Active Directory and everything else.

| From | To | Policy |
|---|---|---|
| Internet | DMZ reverse proxy | Allow HTTPS 443 only |
| Internet | Workstations | Deny |
| DMZ `guacd` nodes | Workstations | Allow RDP 3389 |
| Workstations | Domain controllers | Allow directory authentication only |
| Workstations | Rest of the campus network | Deny |
| Campus IT jump hosts | Workstations | Allow, for administration |

**Two of everything that carries sessions.** Two web nodes behind the proxy and two `guacd` nodes, so one failure does not end every session. Both scale sideways as student numbers grow.

**Courses, not machines.** Connection groups per course, mapped to directory groups. Fifty connections are not typed in by hand: Guacamole's REST API creates them from a list.

**A rollout in six steps.** Build the VLANs and firewall rules and prove a lab machine cannot reach campus file servers. Harden the workstations and scope RDP to the gateway. Deploy the gateway behind TLS. Connect identity and enforce MFA. Load the connection catalogue and pilot with a small group. Then go live with monitoring, after a test that confirms RDP is unreachable from outside and nothing pivots into the campus network.

## What the labs proved, and what they did not

**Proved in the lab:**

- A Windows desktop delivered to a plain browser through Guacamole and `guacd`, with nothing installed on the viewing machine.
- A pfSense OpenVPN server issuing per-user certificates, with RDP reaching a workstation on a protected network through the tunnel.
- A steady tunnel with both OpenVPN Connect and the community OpenVPN client.
- The routing rule that keeps a VPN from looping on itself: push only the protected networks.
- That the remaining instability came from the lab layout, a VPN client on the hypervisor host, and not from pfSense or the server configuration.

**Not yet proved, and named as such in the proposal:**

- TLS, directory sign-in and MFA in front of Guacamole.
- Segmentation between real VLANs. Lab A ran on one flat network.
- Concurrency at the scale of a class, which decides the size of each `guacd` node.
- The VPN from real home connections, over sessions as long as a full class.

## Skills

Apache Guacamole and `guacd` · Docker Compose · MySQL · Nginx reverse proxy with WebSockets · pfSense · OpenVPN and certificate-based authentication · VPN routing and fault isolation · Windows Remote Desktop hardening · network segmentation design · zero-trust access for unmanaged devices · VMware Workstation lab design
