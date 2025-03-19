# On This Page
- Technical Details of Client's Requirements
- Installation Strategy  
- Future Implementation & Value  
- Hardware  
- Security   
- IP Allocation  

## Installation Strategy 
- Each site will initiate installing the RADIUS server and authentication server to ensure security of users is established from the start.  
- Once connectivity is established, initial authorization of trusted installation technicians will be confirmed  
- Then we transition to building the on-site, or on-prem network testing
- Communication throughout the site will be verified along with baselines before fully installing machines
- A test machine will be set up at each critical hop to ensure adherence to security protocols 
- Upon completion of the testing phase, full site staging can begin 

## Hardware 
See [[Hardware | https://github.com/jlCATstudent/test/wiki/Hardware]]   section for hardware selection. 
Currently available:
	- standard 110/220 AC power  
	- 19 inch racks  
	- edge nodes 802.3 + 802.3U for 10BaseT and 100BaseTX eth  
	- head office ethernet only  


## Security  
- 802.1X Authentication - RADIUS Server via Network Access Server: Ensures secure network access by authenticating devices through a centralized RADIUS server.  
- Auditing Software - Splunk  
- Intrusion Detection - PaesslerPRTG  
- VPN - Wireguard via Tailscale  

- Port Security: Protects against unauthorized access by limiting the devices that can connect to a network switch port.  
- IEEE 802.1Q VLAN: Enables network segmentation by tagging frames to identify and isolate virtual LANs.  


## Performance  
- 802.1r - Radio - Seamless Roaming - Field Techs: Facilitates uninterrupted connectivity by enabling smooth transitions between wireless access points.   
- 802.1k,v for AP Selection: Optimizes access point selection for improved network efficiency and user experience.  
- QoS (Quality of Service): Prioritizes specific types of network traffic to ensure optimal performance for critical applications.  
- Spanning Tree: Prevents network loops in Layer 2 networks by ensuring a single active path between network switches.  
- IGMP (Internet Group Management Protocol): Manages multicast group memberships for efficient data transmission to multiple devices.  
- Path Diversity: Enhances network reliability by using multiple redundant paths to prevent single points of failure.  
- Mirroring: Duplicates network traffic from one port to another for monitoring and analysis purposes.  

## Storage  
Network Attached Storage - fibre channel vs. Regular: Fibre Channel offers high-speed, low-latency data transfers compared to regular network protocols.  

## IP Allocation 

![image](https://github.com/user-attachments/assets/58f8ccb3-3ff9-4711-9068-d80370664d0e)


