
## Purpose:

Network design
- ![top](https://github.com/JansenLefever/Team_Netgate/blob/main/Top3.png)
- Above is the topology for our network.
- Currently this network containts three different computers. If nessacary this could expaned.
- This document is designed to bring any newcomers up to speed on what our current network configuration is.

[The purpose or rational for this document. If there are policies or standards which this procedure exists to meet, reference them here.]

## Scope: 
This Network will affect our system Administrator and our daily users.


## Responsibilities: 
Our IT support and Sys Admin are responsible for mantaiting this network. This involes montioring network access thru AAA, mantaining VPN tunnel connectiveity and populate the actice directory with new users.


## Prerequisites: 
Whoever is responsible for this system will need to have premission to access and mantian the AD as well as have a working knowedlge of networking between two different routers.

[The information, resources, permissions, etc. required to execute this procedure (if any).]

## Procedure:

- Examine your routers firewall rules to allow ICMP and other traffic between the two or more routers. 
- Make sure routers are up and operational. Ping from the endpoints both the external network and the host network to find any gaps or connection losts. Another useful tool is tracert to see where your ping is going and where it might be getting stuck.
- Check your VPN connection. It's possible that your is active but not allowing any traffic throught. If this is the case, look into your firewall and NAT 1:1 rules to make sure the settings and parametters are correct.
- When needing to populate your CVS spreadsheet with new users before running the Voltron PowerShell script. This will also help keep a back up of user that can access when needed. 
- Check that the captive portal is up and running. If recently added user's credentials aren't showing up in the portal check with your sys admin to make sure the connection in up. If devices are on the network that are not allowed. See which user it is and ask them to remove it. If they are not the ones using said device, kick it off the network at speak the sys admin. 



## Definitions:

[What words are used throughout this document and procedure which have specific meanings that must be respected.]

- __Policy__ -- "why?"; broad, overarching guidance
- __SOP__ -- "what, when, why"; could be multiple SOPs to support a specific policy
- __Work Instructions__ -- "how"; in-depth, step-by-step directions for a particular task
- __VPN__ -- Virtual Private Network
- __AAA__ -- Authentication, Authorization, and Accounting
- __AD__ -- Active Directory 

## Revision History:

- 3/25/2021 -- This document created by Ethan Denny
- 3/26/2021 -- This document was edited by Jansen Lefever