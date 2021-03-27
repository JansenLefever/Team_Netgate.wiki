[[https://github.com/JansenLefever/Team_Netgate/blob/main/NetworkTopology.jpg]]

[Network Topology]

## Purpose:

This purpose of this document is to provide critical information about the design and purpose of our network. It is written as if to familiarize a new staff member.

## Scope: 

This is primarily of concern to the IT Department, as they are the ones to administer network services, but it concerns the whole company insofar as they will need to access and use the network. 
Downtime will especially concern the entire company.
Any department that handles sensitive information (such as but not limited to HR) may be further concerned with the contents of this document that pertain to security as they may need to demonstrate compliance.

## Responsibilities: 

The IT Department is responsible for implementing, following, reviewing, maintaining, and updating this policy.
IT Administrators are responsible for monitoring network access thru AAA, maintaining VPN Tunnel connectivity, and creating, servicing, and closing user accounts (in partnership with HR).
All users are responsible for cooperating with the usage guidelines set by the IT Department with consideration to this document.

## Prerequisites: 

IT staff must be granted administrative permissions to access or change some aspects of the network.
If you do not have the permissions required to complete an assigned task, speak to your supervisor and ask them to submit a ticket describing the needs requirements and scope of your work, and a network administrator will review the request.

## Technical Design and Details:

This network is designed to have many users with varying privileges and permissions, to use AAA protocols to secure the network internally, and to provide secure access to a remote network via VPN.

### Components:
The new SunToWater network is built around two main hardware components:
1. A computer running pfSense which serves as:
  a) Router
  b) Firewall
  c) DHCP Server
  d) IPsec VPN gateway
  e) RADIUS controller/server
2. A Windows Server which serves as:
  a) Active Directory Domain Controller
  b) Domain Host

### Explanation of Components and Design

The network consists of 3 main design components with different roles:
1. A DNS/AD DC server used to administer all users on the network.
2. A Network Access Controller authenticating, authorizing, and accounting for network traffic via a captive portal.
3. A VPN gateway connecting the SunToWater network to the GlobeX Corporate network via an IPsec VPN.

### Network Specs
SunToWater Network Details:
- CIDR Block:    10.10.1.0/24
- Subnet Mask:   255.255.255.0
- Gateway:       10.10.1.1
- DNS Server:    10.10.1.5
- DHCP Range:    10.10.1.50 - 10.10.1.100

The GlobeX Corporate network is fully documented elsewhere, but it may be relevant to the reader to know the following details about it:
- CIDR Block:    10.0.0.0/24
- Subnet Mask:   255.255.255.0
- Gateway:       10.0.0.1
- DHCP Range:    10.0.0.50 - 10.0.0.100

## VPN Maintenance Procedures:

If you are experiencing issues with the VPN connection, work through this list before bothering more senior administrators:
1. Examine your routers firewall rules to allow ICMP and other traffic between the two or more routers. 
2. Make sure routers are up and operational. Ping from the endpoints of both the external network and the host network to find any gaps or connections lost. Use tracert to see where your ping is going and where it might be getting stuck.
3. Check your VPN connection. It's possible that your VPN is active but not allowing any traffic through. If this is the case, look into your firewall and NAT 1:1 rules to make sure the settings and parameters are correct.
4. Check that the captive portal is up and running. If recently added user's credentials aren't showing up in the portal check with your sys admin to make sure the connection is up.
5. If devices are on the network that are not allowed. See which user it is and ask them to remove it. If they are not the ones using said device, kick it off the network at speak the sys admin. 

## Definitions:

- __VPN__ -- Virtual Private Network
- __AAA__ -- Authentication, Authorization, and Accounting
- __AD__ -- Active Directory 

## Revision History:

- 3/25/2021 -- This document created by Ethan Denny
- 3/26/2021 -- This document was edited by Jansen Lefever
- 3/26/2021 -- Contents of Network Services Administration folded into Network Design. Document renamed: Network Design and Services Administration.