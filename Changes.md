# On This Page
- Changes 
- Security Improvements   
- Speed Improvements  
- Reliability Improvements  

## Changes According to Client's Requests  

Client expressed that the performance and security of the current system are not satisfactory. Changes made will reflect this in the new system. Features such as port mirroring, IGMP, multipath routing, port security, IPS with graphing features using SNMP monitoring will be utilized. 

We will be moving away from the current flat design of the network where all devices are competing to talk over the same lines. We will be isolating devices so that services that do not need to cross-talk will not be sharing the same lines. As we segment the networks we will also introduce hierarchy to the infrastructure -- ensuring that there is a prioritization on certain data over others. For example, you don't want an important phone call from the head office phone lines to drop when a field technician is trying to update their logs. 

A VPN connection will be used for all communications. Clients will login to a web portal to access company resources. The Web portal will load-balance and determine which server to authenticate them with and connect them to depending on their site location and department. In other words, the traffic from field technicians logging in will not go anywhere near the head office communications. Keeping things isolated as such keeps things secure and avoids unnecessary slow-down. 

All services using large amounts of data and processing for databases and servers will be networked straight to the backbone, ensuring things remain fast and are isolated from the noise of personal computers and communications. WiFi for using personal devices on site will never reach the core networking. It will be isolated to a DMZ (De-Militarized Zone) which will have much lower priority as it is for convenience and not work requirements. 

Having networks separated this way also improves the modularity of the infrastructure. When an additional, entirely new site is built, the infrastructure of a previous site can be copied for easy replication. This also improves resiliency, as if one site gets hit with an unnavoidable threat of a natural storm that takes the building out, it will have absolutely no effect on the availability and performance of other sites. 


A server database will be provisioned for log aggregation and auditing.  

Strict password requirements will be enforced and all users' accounts and activity will be accounted for.  
MFA will be enforced. This is just one extra step an individual has to take to login that greatly improves security.  

In order to ensure security requests, compliance with 802.1X will be required on all devices. Any devices which currently do not support this standard will be decommissioned and removed from use. 

IGMP and SNMP protocols will need to be allowed through the firewall with additional rules to ensure these protocols are only accepted from trusted and authenticated devices.

A centralized server will aggregate and ingest all log data for easy auditing. 
 
