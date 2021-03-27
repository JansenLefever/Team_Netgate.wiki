## Purpose:

This document provides information on the hardware and software requirements of the network, as well as guidance on what aspects of the system would need to be prioritized or upgraded as the network scales.

## Minimum Requirements:

These are minimum hardware and software requirements needed to run the most simple version of the network.

The network prototype was created entirely virtually.

Physical hardware specifications:
- One Virtual Machine server, 16 GBs of RAM, 4 cores, 480 GB SSD on an Ubuntu distro.
- One Windows 2019 server, 6 GBs of RAM, 4 cores, 50 GBs VDI on virtual box.
- One Windows 10 endpoint, 4 GBs of RAM, 4 cores, 50 GBs VDI on virtual box.
- Two pfSense router, 1 GB of RAM, 1 core, 12 GBs VDI on virtual box.

Software Specifications:

- Windows 10 Pro, version 20H2
- Windows Server 2019 Standard Evaluation, version 1809
- pfSense, version 2.5.0

## Scaling Considerations:

As the your network grows you will need plan to ahead and have a understanding of you clients needs. This will determine what you will need to implement in your builds. If you need to create a new network for an office floor or separate branch of your company, setting up a new router along with a group in your AD DC helps create an easily monitored and controlled group. Sales and finance should be separated to that captive portals and GPOs can be established to help keep information safe. Hardware spec come down to what the client indents to use their system for. Someone in sales wouldn't need as much RAM as a video editor. If the system needs to be handling heavy systems, it'll need more cores. Do research into what your clients will be doing and what they need to do their job.    

## Revision History:

- 3/25/2021 -- This document created by Ethan Denny
- 3/26/2021 -- This document edited by Jansen Lefever
- 3/26/2021 -- This document edited by Ethan Denny