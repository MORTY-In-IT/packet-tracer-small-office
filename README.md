# Small-Office Network: Cisco Packet Tracer

A segmented small-office network I designed, configured and tested in Cisco Packet Tracer. It covers VLANs, inter-VLAN routing, DHCP, NAT/PAT, ACLs and device hardening, built as CCNA practice and a portfolio project.

![Topology](screenshots/00-topology.png)

---

## Overview

The office has four separate networks (VLANs) connected by one router using router-on-a-stick:

- **Staff** and **Guest** PCs get addresses automatically from DHCP on the router.
- **Servers** and **Management** use static addresses.
- All VLANs reach the internet through **PAT** on one public IP.
- An **extended ACL** stops guests from reaching Staff, Servers or Management while still allowing internet access.
- Network devices are hardened with **SSH v2**, ACL-restricted remote access, **port security**, login banners and disabled unused ports.

**Tools:** Cisco Packet Tracer · Cisco 2911 routers · Cisco 2960 switches

---

## Addressing

| VLAN | Name | Network | Gateway | Addressing |
|---|---|---|---|---|
| 10 | STAFF | 192.168.10.0/24 | 192.168.10.1 | DHCP (.11 to .254) |
| 20 | GUEST | 192.168.20.0/24 | 192.168.20.1 | DHCP (.11 to .254) |
| 30 | SERVERS | 192.168.30.0/24 | 192.168.30.1 | Static (Server1 = .10) |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Static (PC-Admin = .10, SW1 = .2, SW2 = .3) |
| 999 | NATIVE | none | none | Unused native VLAN on trunks |

**Internet link:** R1 G0/1 = 203.0.113.1/30 · ISP G0/0 = 203.0.113.2/30 · ISP loopback 8.8.8.8 simulates the internet.

### Devices and cabling

| From | To | Cable |
|---|---|---|
| ISP G0/0 | R1 G0/1 | Cross-over |
| R1 G0/0 | SW1 G0/1 (trunk) | Straight-through |
| SW1 G0/2 | SW2 G0/2 (trunk) | Cross-over |
| PC-Staff1 / PC-Staff2 | SW1 Fa0/1 / Fa0/2 (VLAN 10) | Straight-through |
| PC-Guest1 | SW1 Fa0/11 (VLAN 20) | Straight-through |
| Server1 | SW1 Fa0/21 (VLAN 30) | Straight-through |
| PC-Staff3 | SW2 Fa0/1 (VLAN 10) | Straight-through |
| PC-Guest2 / PC-Guest3 | SW2 Fa0/11 / Fa0/12 (VLAN 20) | Straight-through |
| PC-Admin | SW2 Fa0/24 (VLAN 99) | Straight-through |

---

## What I configured

### 1. VLANs and trunks (SW1, SW2)
Created VLANs 10, 20, 30, 99 and 999, assigned access ports, and built 802.1Q trunks with DTP disabled and an unused native VLAN to prevent VLAN-hopping attacks.
```
interface range g0/1 - 2
 switchport mode trunk
 switchport nonegotiate
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,99
```

### 2. Router-on-a-stick (R1)
One physical link to SW1, split into one 802.1Q sub-interface per VLAN, each acting as that VLAN's gateway.
```
interface g0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
```

### 3. DHCP (R1)
DHCP pools for Staff and Guest, with .1 to .10 excluded for the gateway and future static devices such as printers.
```
ip dhcp excluded-address 192.168.10.1 192.168.10.10
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 8.8.8.8
```

### 4. NAT/PAT (R1)
All internal VLANs share R1's single public address to reach the internet.
```
interface g0/1
 ip nat outside
interface g0/0.10
 ip nat inside           (same on g0/0.20, g0/0.30 and g0/0.99)
ip route 0.0.0.0 0.0.0.0 203.0.113.2
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface g0/1 overload
```

### 5. Guest isolation ACL (R1)
An extended ACL applied inbound on the Guest sub-interface, as close to the source as possible.
```
ip access-list extended GUEST_IN
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
 permit ip any any
interface g0/0.20
 ip access-group GUEST_IN in
```

### 6. Device hardening (R1, SW1, SW2)
SSH v2 only, local login, passwords stored as secrets, a login banner, and remote access limited to the Management VLAN.
```
ip domain-name office.local
crypto key generate rsa        (1024 bits)
ip ssh version 2
username admin secret <password>
enable secret <password>
service password-encryption
banner motd #Authorised Access Only#
access-list 10 permit 192.168.99.0 0.0.0.255
line vty 0 4                   (0 15 on switches)
 transport input ssh
 login local
 access-class 10 in
```
Port security on every used access port, and all unused ports shut down:
```
interface range fa0/1 - 2 , fa0/11 , fa0/21
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
interface range fa0/3 - 10 , fa0/12 - 20 , fa0/22 - 24
 shutdown
```

---

## Test results

| # | Test | From | To | Expected | Result |
|---|---|---|---|---|---|
| 1 | Inter-VLAN routing | PC-Staff1 | Server1 (192.168.30.10) | Reply | Pass |
| 2 | DHCP (Staff) | PC-Staff1 | R1 | 192.168.10.x | Pass (192.168.10.13) |
| 3 | DHCP (Guest) | PC-Guest1 | R1 | 192.168.20.x | Pass (192.168.20.11) |
| 4 | Internet via PAT | PC-Staff1 | 8.8.8.8 | Reply | Pass |
| 5 | Internet via PAT | PC-Guest1 | 8.8.8.8 | Reply | Pass |
| 6 | Guest isolation | PC-Guest1 | Staff PC (192.168.10.11) | Blocked | Pass |
| 7 | Guest isolation | PC-Guest3 | Server1 | Blocked | Pass |
| 8 | SSH from Management | PC-Admin | R1, SW1, SW2 | Login + banner | Pass |
| 9 | SSH from Staff | PC-Staff1 | R1, SW2 | Refused | Pass |
| 10 | Port security | Rogue PC on SW1 Fa0/1 | SW1 | Port err-disabled | Pass |

### Test 1 and 2: Inter-VLAN routing and Staff DHCP
PC-Staff1 reaches Server1 in another VLAN through R1, and receives 192.168.10.13 from the STAFF DHCP pool. (The first ping timeout is normal ARP resolution.)

![Inter-VLAN routing and Staff DHCP](screenshots/test01-02-staff-intervlan-dhcp.png)

### Test 3 and 5: Guest DHCP and internet access
PC-Guest1 receives 192.168.20.11 from the GUEST pool and reaches the internet (8.8.8.8).

![Guest DHCP and internet](screenshots/test03-05-guest-dhcp-internet.png)

### Test 4: Staff internet access through PAT
![Staff internet](screenshots/test04-staff-internet.png)

### Test 6: Guest blocked from Staff
R1 (192.168.20.1) answers "Destination host unreachable": the GUEST_IN ACL dropped the traffic.

![Guest to Staff blocked](screenshots/test06-guest-to-staff-blocked.png)

### Test 7: Guest blocked from Server1
![Guest to Server blocked](screenshots/test07-guest-to-server-blocked.png)

### Test 8: SSH from the Management VLAN
PC-Admin logs in to SW1 and R1 over SSH, sees the login banner, and enters privileged mode with the enable secret.

![SSH from PC-Admin](screenshots/test08-ssh-admin.png)

### Test 9: SSH refused from the Staff VLAN
The VTY access-class rejects PC-Staff1 before a password prompt appears, on both SW2 and R1.

![SSH to SW2 refused](screenshots/test09a-ssh-blocked-sw2.png)

![SSH to R1 refused](screenshots/test09b-ssh-blocked-r1.png)

### Test 10: Port security
A rogue PC ("HACKER") replaced PC-Staff1 on SW1 Fa0/1. Its pings fail, the link goes down, and SW1 logs a security violation and puts the port into err-disable.

![Rogue PC ping fails](screenshots/test10a-rogue-pc-ping.png)

![Rogue PC link down](screenshots/test10b-rogue-pc-link-down.png)

![Port security violation log](screenshots/test10c-port-security-log.png)

### Verification: ACL matches and NAT translations
`show access-lists` shows GUEST_IN deny matches from the guest tests and access-list 10 matches from the admin SSH logins. `show ip nat translations` shows inside local 192.168.10.13 translated to inside global 203.0.113.1.

![ACL matches and NAT translations](screenshots/verify-acl-nat.png)

---

## What I learned

- **VLANs alone aren't security.** Router-on-a-stick joins the VLANs back together, so the ACL is what actually isolates guests.
- **Rule order matters in ACLs.** The first match wins and there's a hidden "deny all" at the end, so `permit ip any any` has to come last.
- **Check, don't assume.** My first trunk config was accidentally in access mode. `show interfaces trunk` caught it.
- **Defense in depth.** SSH, the VTY access-class, passwords, port security and shut-down ports each cover gaps the others leave.

### Limitations and what I'd add in production
- Guests can still reach each other inside VLAN 20. I'd add wireless client isolation or protected ports / private VLANs.
- The console port has no login. I'd add a console password and rely on a locked network closet.
- Port security can be bypassed by MAC spoofing, so it's one layer, not a complete fix.
- The VTY ACL allows the whole Management subnet. It could be tightened to specific admin hosts (`permit host 192.168.99.10`).
- In production I'd use long, unique passwords for the login and enable secrets.
- I used 1024-bit RSA keys for SSH, which is fine for a lab. In production I'd use at least 2048-bit keys.

---

## Files
- `small-office-network.pkt`: the Packet Tracer file (open with Cisco Packet Tracer 8.x)
- `screenshots/`: test evidence
