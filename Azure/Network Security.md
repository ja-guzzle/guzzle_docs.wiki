## Table of Contents
* **[Securing PaaS Services](#securing-paas-services)**
* **[Dedicate the subnet for a service](#dedicate-the-subnet-for-a-service)**
* **[Service end point](#service-end-point)**
* **[Private link](#private-link)**



# Securing PaaS Services
Broadly there are three mechanisms which are available: 
https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-for-azure-services 

## Dedicate the subnet for a service

1. Dedicate instances of services running on specific subnet  - but this only works for selected pass services (you can upfront create this vnet for particular service types and then they can be used when creating those resources or I assume even on the fly it may work where it creates dedicate 

![image](https://guzzledevops.blob.core.windows.net/github/b9dd52d685a45bf2ec28b01931691951.png)


## Service end point

https://docs.microsoft.com/en-us/azure/virtual-network/virtual-network-service-endpoints-overview

Service end point - Here you mark a subnet to be available for specific service endpoint- and Azure ensures all the traffic goes via Azure backbone. This is two setps:
 - create subnet and ensure enable service endpoints

![image](https://guzzledevops.blob.core.windows.net/github/5c2fff7614e1261c5af56e50a973745c.png)

 - got to the resource and use those Vnet to access

![image](https://guzzledevops.blob.core.windows.net/github/5f05286ebd9f89f0108d701ed3208a4e.png)


## Private link
Private link - this is more sophisticated 

![image](https://guzzledevops.blob.core.windows.net/github/a61f925ef676d4ba0a0ebc158676ab06.png)

This explains how it works:
https://docs.microsoft.com/en-us/azure/private-link/private-link-overview

The subnet you chooose for private links cannot have service end point enabled 

Basically you are running a sort of end point  on your Vnet which has private link to a particular instance of Azure resource (to me  - it appears like NAT ing or port forwareding where you traffic will be tunned thru that private end point to the pass service)

Give more tighter control on which resources are included in the private network 

Once I did this I sort of got a private IP for my SQL Server (the private end points are supported for  Storate account and SQL server now) 

![image](https://guzzledevops.blob.core.windows.net/github/35e49321ad6d4335ff81526e0dfb240c.png)


For the new resources when you create SQL server DB (not server) it will ask you this:

![image](https://guzzledevops.blob.core.windows.net/github/f985efa60e3e1243babbde7426bf039a.png)

And then you can select Private link 