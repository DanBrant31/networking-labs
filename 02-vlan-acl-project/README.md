
# Lab 02: VLANs, Router-on-a-Stick, DHCP and ACL (Cisco Packet Tracer)

## Overview

This lab splits a small office network into two VLANs, Staff (VLAN 10) and Guest (VLAN 20), and routes between them with a router-on-a-stick setup. The router also hands out DHCP addresses. An extended access list (ACL) then limits Guest users to DNS and web access on the server, and blocks everything else.

## Skills demonstrated

- Creating and naming VLANs and assigning access ports
- 802.1Q trunking between a switch and a router
- Router subinterfaces (router-on-a-stick) for inter-VLAN routing
- DHCP pools and excluded addresses on a router
- DNS and HTTP services on a server
- Extended ACLs applied inbound on a subinterface
- Verification with show commands

## Topology

- Three PCs connect to Switch0 (two in Staff, one in Guest).
- Switch0 connects to the router on GigabitEthernet0/0 through a trunk.
- The router connects to Switch1 on GigabitEthernet0/1.
- Switch1 connects to Server0, which runs DNS and HTTP. Switch1 runs with default settings and needs no configuration.

![Network topology](topology.png)

## Addressing and VLAN plan

| Network | VLAN | Subnet | Router gateway | Router interface |
|---|---|---|---|---|
| Staff | 10 | 192.168.1.0/24 | 192.168.1.1 | Gi0/0.10 |
| Guest | 20 | 192.168.3.0/24 | 192.168.3.1 | Gi0/0.20 |
| Server | none | 192.168.2.0/24 | 192.168.2.1 | Gi0/1 |

Server address: 192.168.2.10 (also the DNS server handed out by DHCP).

| Switch0 port | Mode | VLAN |
|---|---|---|
| Fa0/1 | Trunk to router | all |
| Fa0/2, Fa0/3 | Access | 10 (STAFF) |
| Fa0/4 | Access | 20 (GUEST) |

## Step 1: Build and cable the network

1. Place three PCs, two 2960 switches, a 2911 router, and one server.
2. Connect the PCs to Switch0 on Fa0/2, Fa0/3, and Fa0/4 with straight-through cables.
3. Connect Switch0 Fa0/1 to the router's Gi0/0.
4. Connect the router's Gi0/1 to Switch1, and the server to Switch1.
5. Wait for the link lights to turn green.

## Step 2: Create the VLANs on Switch0

```
enable
configure terminal
vlan 10
 name STAFF
vlan 20
 name GUEST
exit
```

## Step 3: Assign the PC ports to VLANs

```
interface range fastEthernet 0/2 - 3
 switchport mode access
 switchport access vlan 10
interface fastEthernet 0/4
 switchport mode access
 switchport access vlan 20
end
```

Verify with `show vlan brief`. STAFF should list Fa0/2 and Fa0/3, and GUEST should list Fa0/4.

## Step 4: Configure the trunk to the router

```
configure terminal
interface fastEthernet 0/1
 switchport mode trunk
end
```

Verify with `show interfaces trunk`. Without the trunk, the VLANs cannot reach the router.

## Step 5: Configure the router subinterfaces (router-on-a-stick)

```
enable
configure terminal
hostname Router
interface gigabitEthernet 0/0
 no shutdown
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.3.1 255.255.255.0
exit
```

The physical port stays up with no IP address. Each VLAN gets its own subinterface, and each subinterface address is that VLAN's default gateway.

## Step 6: Address the server-side router port

```
interface gigabitEthernet 0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
end
```

Set the server's static address to 192.168.2.10 with mask 255.255.255.0 and default gateway 192.168.2.1.

## Step 7: Configure DHCP on the router

```
configure terminal
ip dhcp excluded-address 192.168.1.1 192.168.1.99
ip dhcp excluded-address 192.168.3.1 192.168.3.99
ip dhcp pool STAFF
 network 192.168.1.0 255.255.255.0
 default-router 192.168.1.1
 dns-server 192.168.2.10
ip dhcp pool GUEST
 network 192.168.3.0 255.255.255.0
 default-router 192.168.3.1
 dns-server 192.168.2.10
end
```

The excluded ranges keep the first 99 addresses of each subnet free, so DHCP hands out addresses starting at .100. Set each PC to DHCP and confirm it received an address from the correct pool.

## Step 8: Set up the server services

1. On Server0, open the Services tab.
2. In DNS, turn the service on and add an A record that points a name to 192.168.2.10.
3. In HTTP, make sure the service is on and the web page is available.

## Step 9: Test before adding the ACL

From a Staff PC and the Guest PC:

- Ping the gateway, the server, and a PC in the other VLAN. All should succeed.
- Open the server's web page in a browser.

This baseline matters because it proves any later failure is caused by the ACL.

## Step 10: Create the ACL

The goal is that Guest can use DNS and web on the server only, and nothing else.

```
configure terminal
ip access-list extended GUEST-IN
 permit udp any eq 68 any eq 67
 permit udp 192.168.3.0 0.0.0.255 host 192.168.2.10 eq 53
 permit tcp 192.168.3.0 0.0.0.255 host 192.168.2.10 eq 80
exit
interface gigabitEthernet 0/0.20
 ip access-group GUEST-IN in
end
write memory
```

What each line does:

- Line 10 lets Guest PCs keep getting DHCP addresses (DHCP requests arrive on the same interface the ACL filters).
- Line 20 allows DNS (UDP port 53) from Guest to the server only.
- Line 30 allows web traffic (TCP port 80) from Guest to the server only.
- Every ACL ends with an implicit deny, so anything not permitted, including pings to Staff and to the server, is dropped.

ACLs are read from top to bottom and the first match wins. Applying the ACL inbound on Gi0/0.20 filters Guest traffic as it enters the router.

## Step 11: Test the ACL

| Test | Expected result |
|---|---|
| Guest PC opens the server's web page | Works |
| Guest PC pings a Staff PC | Fails |
| Guest PC pings 192.168.2.10 | Fails |
| Staff PC pings 192.168.2.10 | Works |
| Staff PC opens the server's web page | Works |

Then check the ACL on the router:

```
show access-lists
```

```
Extended IP access list GUEST-IN
    10 permit udp any eq bootpc any eq bootps
    20 permit udp 192.168.3.0 0.0.0.255 host 192.168.2.10 eq domain (3 match(es))
    30 permit tcp 192.168.3.0 0.0.0.255 host 192.168.2.10 eq www (7 match(es))
```

The match counters show which rule handled the Guest traffic: 3 DNS lookups and 7 web requests were permitted.

## Verification commands used

```
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp binding
show access-lists
show ip interface gigabitEthernet 0/0.20
show running-config
```

`show ip interface gigabitEthernet 0/0.20` confirms the ACL is applied: it should say the inbound access list is GUEST-IN.

## What I learned

- A trunk port is required for several VLANs to share one router connection.
- Each VLAN's gateway lives on its own router subinterface.
- ACL order matters, and every ACL ends with an implicit deny.
- A DHCP permit line may be needed when an ACL filters the interface where clients request addresses.
- Testing before adding the ACL makes later failures easy to explain.

## Files in this folder

- `vlan to acl project.pkt`: the Packet Tracer file
- `topology.png`: network diagram screenshot
- `README.md`: this write-up
