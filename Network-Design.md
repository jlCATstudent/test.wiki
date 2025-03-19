# In This Doc  

- Future Network 1 - Proposal diagram for network design 
- Future Network 2 - alternative option 
- Current Network - The setup as it is currently.
- The network design framework used

## Future Network 1   
Proposed Network Solution #1  

This solution utilizes the 3-Tier network design (see design framework section) for best security and performance. Traffic flow starts from the cloud at the top which could be an external connection from the internet. The user request is load balanced for an available web server that serves the company portal access to users. Once authenticated, the user can connect to the VOIP services for work communications, or to their workstations or to backend databases. 

The diagram is organized into 3 sections: Access (light blue), Distribution (Yellow), and Core (red). Between each section is a security boundary, meaning additional authentication is required and robust firewall filtering is applied to ensure only certain users and resources can traverse the boundary. 

The "sites" section can be replicated for each additional individual site premises. The data warehouse does not have an open WiFi access point as it is not necessary for site duties. 

![image](https://github.com/user-attachments/assets/483fccb9-a0fc-4b6b-953d-051c314e72ad)


## Future Network 2  
Proposed Network Solution #2  

With this design, the modularity is highlighted while really only exhibiting a 2-Tier structure. All traffic originates through the top "web access" layer, is then routed to the relevant destination. In this sense, the database warehouse is structured as if it were just an additional "site". Sites will have their own subnetworks to maintain segmentation of network traffic. 

![image](https://github.com/user-attachments/assets/c3fc6813-e84c-4f93-8deb-7ec6258043f2)

## Old Network  
The 'flat' network currently in use. That poor VPN and that unfortunate firewall bearing all the connections at once. Everyone is communicating through the same data path, including those at the second site who have to traverse the same network as the head office, just to get access to their own data. 

![image](https://github.com/user-attachments/assets/238c29f9-e858-4f2a-8adc-02f73e8f5e33)


### Network Design Framework


There are proposals provided for two major differences in the architecture used. One proposal uses a 3-tier design, the other is 2-tier. The 3 tier will slightly improve security but will guarantee the greatest reliability and performance. The additional tier (known as the 'core' layer) is a powerful and high performant server networking cluster.  Data flow is guided through powerful switches such as in the Cisco Catalyst line with extremely high bandwidth and throughput. Hierarchical architectures such as this provides a optimization and greater control over the direct path for data transport which can also be monitoried for performance metrics and security. Having an additional layer of networking also provides an additional layer of security, further isolating critical infrastructure from external threats. 

These benefits are still available for the 3-tier design to a lesser degree. There is still network segmentation between the first two layers and even subnetworks within the layers. Optimal network paths still improve performance by separating the external users and web services at the 'access' layer from the databases and security services in the internal 'distribution' layer. 

Access Layer  
This is where the user portal is located. It will need a load balancer that can spin up additional web-access servers to ensure availability during traffic spikes in activity and to reduce resource usage during quiet times. As this is mostly an internal network of resources for employees and company data, not public services, the busy times can easily be forecasted by testing and gathering usage data for baseline analytics. There will be expected spikes during shift start times and predictable quiet times during off hours. 

Also, situated at the externally facing access layer will need to be strict security measures for credentials and authentication. MFA will be enforced to only spend resources on valid, authorized, legitimate users. For some services, short idle times will be used to ensure the number of connections stays relevant to the number of users needing immediate access to resources. 

Distribution Layer  
Once a user is authenticated and has access to their authorized account services, they will be funnelled through the VPN gateway to the relevant requested internal resources such as databases & storage, CRM, documents, etc. These resources are located in the Distribution Layer.

Gateways, load balancers, network & resource monitors will be put in place to ensure traffic is going where it needs to go only while maintaining intercommunicability between the services as well. For example, someone from head office might need the most up-to-date information and does not want to wait until the scheduled update interval, so (if authorized) may want to log into a remote mining site's resources to get an update on the day's activity instead of waiting. Having the networks segmented but with VPN and gateways connected ensures that different sites and users can gain access when requested. 



