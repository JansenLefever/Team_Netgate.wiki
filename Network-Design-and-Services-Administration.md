## Purpose:

This purpose of this document is to provide critical information about the design and purpose of our network. It is written as if to familiarize a new staff member

How the core network services will be administered


[The purpose or rational for this document. If there are policies or standards which this procedure exists to meet, reference them here.]

## Scope:

This is primarily of concern to the IT Department, as they are the ones to administer network services, but it concerns the whole company insofar as they will need to access and use the network. 
Downtime will especially concern the entire company.
Any department that handles sensitive information (such as but not limited to HR) may be further concerned with the contents of this document that pertain to security as they may need to demonstrate compliance.

## Responsibilities:

The IT Department is responsible for implementing, following, reviewing, maintaining, and updating this policy.
All users are responsible for cooperating with the usage guidelines set by the IT Department with consideration to this document.

## Prerequisites:

IT staff must be granted administrative permissions to access or change some aspects of the network.
If you do not have the permissions required to complete an assigned task, speak to your supervisor and ask them to submit a ticket describing the needs requirements and scope of your work, and a network administrator will review the request.

## Body:

The new SunToWater network is built around two main infrastructure components:
1. A computer running pfSense which serves as:
  a) Router
  b) Firewall
  c) DHCP Server
  d) IPsec VPN gateway
  e) RADIUS controller/server
2. A Windows Server which serves as:
  a) Active Directory Domain Controller
  b) Domain Host

Network Details:
- CIDR Block:    10.10.1.0/24
- Subnet Mask:   255.255.255.0
- Gateway:       10.10.1.1
- DNS Server:    10.10.1.5
- DHCP Range:    10.10.1.50 - 10.10.1.100

The SunToWater network is connected to the GlobeX Corporate network by an IPsec VPN. 

The GlobeX Corporate network is fully documented elsewhere, but it may be relevant to the reader to know the following details about it:
- CIDR Block:    10.0.0.0/24
- Subnet Mask:   255.255.255.0
- Gateway:       10.0.0.1
- DHCP Range:    10.0.0.50 - 10.0.0.100

## References:

[[https://github.com/JansenLefever/Team_Netgate/blob/main/NetworkTopology.jpg]]

## Definitions:

[What words are used throughout this document and procedure which have specific meanings that must be respected.]

- __Policy__ -- "why?"; broad, overarching guidance
- __SOP__ -- "what, when, why"; could be multiple SOPs to support a specific policy
- __Work Instructions__ -- "how"; in-depth, step-by-step directions for a particular task

## Revision History:

- 3/25/2021 -- This document created by Ethan Denny