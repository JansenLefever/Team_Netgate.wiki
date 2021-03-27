## Purpose:

This document lays out how OS control will be handled.

It covers how updates will be centrally managed and disseminated from the Windows Server, and our ring deployment policy for what groups of users should get updates on what timeline.

How will OS version control be handled?
- Describe in detail how OS version control will be handled centrally from a server-based solution.

## Scope:

All users will be affected insofar as all systems will receive updates, but most users should not be concerned or even mostly notice updates.

IT staff are of course responsible for using and implementing these policies.

Technical users who have volunteered to be part of the 1st or 2nd Deployment Ring will receive updates sooner and be more likely to encounter bugs or system conflicts, and so will be more effected by this policy.

## Responsibilities:

The IT department is responsible for implementing, following, reviewing, maintaining, and updating this policy.
The IT department is also responsible for making exceptions to this policy, should they be deemed necessary.
Administrators pushing updates are responsible for alerting users in the 1st and 2nd Deployment Rings in advance of updates, as these users are at increased risk of finding their workflows disrupted.

## Prerequisites:

A user will need the appropriate administrative privileges to execute or change OS update policies.

## Procedure:

Administrators will the WSUS role on the Domain Controller to centrally administer updates to all computers on the network.

Updates will be rolled out according to 3 Deployment Rings:
- 1st Deployment Ring: technically adept staff willing to receive the first wave up updates and serve as canaries for issues.
- 2nd Deployment Ring: technically competent staff who volunteer to receive the second wave of updates, once updates have passed through the 1st ring. If major issues don't appear in the 1st ring then users in the 2nd ring will likely receive an update within a few days to a week.
- 3rd Deployment Ring: the general user base, who will receive updates a week after the 2nd ring, assuming no major problems appear.

Participation in the 1st and 2nd ring is voluntary, but IT staff are strongly encouraged to participate in the 1st ring and should have a reason why they do not. Other technical users, such as those in Security, are encouraged to join the 2nd ring.

Deployment Rings are organized into Groups within AD.

## References:

- https://docs.microsoft.com/en-us/azure/devops/migrate/phase-rollout-with-rings?view=azure-devops

- https://docs.microsoft.com/en-us/windows-server/administration/windows-server-update-services/get-started/windows-server-update-services-wsus

## Definitions:

[What words are used throughout this document and procedure which have specific meanings that must be respected.]

- __WSUS__ -- Windows Server Update Services, a Windows Server role used to manage and distribute updates through a management console.
- __Deployment Rings__ -- A model for deploying system updates in staged tiers of users so as to minimize disruption from inevitable bugs or conflicts. The model places highly technical "canaries" in the center to test new features, followed by technically competent "early adopters" to refine features and find bugs, and finally the regular user base in the outermost ring, who will only receive updates that have successfully passed through the two preceding rings. 

## Revision History:

- 3/25/2021 -- This document created by Ethan Denny
- 3/26/2021 -- Document populated by Ethan Denny