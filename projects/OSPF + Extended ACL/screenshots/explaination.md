# Explanation of Screenshots

This folder contains screenshots showing the configuration and verification of the OSPF + Extended ACL lab.



# 1. Network Topology

File:
- topology.png

This topology consists of three LANs connected through three routers using OSPF dynamic routing.

LAN 1
- 192.168.1.0/24
- Web Server 1
- Clients

LAN 2
- 192.168.2.0/24
- Web Server 2
- Clients

LAN 3
- 192.168.3.0/24
- Web Server 3
- Clients

The routers exchange routing information using OSPF across multiple areas.



# 2. OSPF Neighbor Verification

Files:
- ospf-neighbor-router1.png
- ospf-neighbor-router2.png
- (other router screenshots)

Command used

show ip ospf neighbor

Purpose

This command verifies that neighboring routers have successfully formed OSPF adjacencies.

The output shows:

- Neighbor Router IDs
- State (FULL)
- Interface used
- Dead Timer

A FULL state confirms successful OSPF communication.



# 3. Routing Table Verification

Command

show ip route

Purpose

This command verifies that routers have learned remote networks through OSPF.

Routes marked with:

O

represent OSPF learned routes.

The routing table confirms that all LAN networks are reachable through dynamic routing instead of static routes.



# 4. Extended ACL Configuration

File:
- ext-acl-cmd.png

The following Extended ACL was created:

```
ip access-list extended BLOCK_WEB2_ACCESS

deny tcp 192.168.1.0 0.0.0.255 host 192.168.2.2 eq 80

deny tcp 192.168.1.0 0.0.0.255 host 192.168.2.2 eq 443

permit ip any any
```

Purpose

The ACL blocks HTTP (80) and HTTPS (443) traffic from LAN 1 to Web Server 2 while allowing all other traffic.

This demonstrates selective traffic filtering instead of blocking an entire network.



# 5. ACL Placement

The ACL was applied to the correct router interface using:

```
ip access-group BLOCK_WEB2_ACCESS out
```

Applying the ACL in the correct direction was important.

During troubleshooting, the ACL was initially applied inbound, preventing the intended filtering from working.

Changing it to outbound solved the issue.



# 6. Troubleshooting

Several issues were encountered while building the lab.

### Issue 1

LAN 3 clients could not access web servers.

Cause

The LAN 3 network was missing from the OSPF configuration.

Solution

Added the missing network statement to OSPF.



### Issue 2

ACL was not blocking web access.

Cause

The ACL was applied on the wrong interface direction.

Solution

Changed the ACL from inbound to outbound.



### Issue 3

Verified connectivity

After correcting OSPF and ACL configuration:

- OSPF neighbors reached FULL state
- Routing tables updated correctly
- HTTP/HTTPS traffic from LAN 1 to Web Server 2 was blocked
- Other traffic continued to work normally



# Key Concepts Demonstrated

- OSPF Dynamic Routing
- Multi-area routing
- Route advertisement
- Routing table verification
- OSPF neighbor relationships
- Extended ACL
- Traffic filtering
- HTTP/HTTPS blocking
- Interface ACL placement
- Network troubleshooting
