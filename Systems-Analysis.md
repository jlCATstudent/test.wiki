
---------------------------

basic info on sites  
network (flat, etc - just high level description)  
personnel who and what (admin, it, field etc)  
current issues  
future direction  



-----------------------

Salto Canada is a salt mining and marketing company based in Alberta, Canada, with its primary products being table salt, fine evaporated salt, water conditioning salt, agricultural salt, and highway deicing salt. Salto Head office is located in Calgary, AB and an active mine site is in Wynyard, SK. 
next t five to seven years. 

Internal review  
	- Flat topology  
	- Components sign risk of failure  
	- Not capable of support future tech directions  
	- Upgrade infrastructure to support next 5-7 yrs  

Continue from 1.1 'summary of design'
	


2 locations:  
Head Office - Calgary, AB  
Mining Site - Wynyard, SK  



Personnel by Department  
Administration 	075   
Research and Development 	037  
Sales and Marketing 	102  
Field Staff	461  
Engineering Department	083  
Information Technology	028  
Total:	786  

admin:  
	- operational management (payroll, logistics, scheduling), compliance  
	- HR (recruitment, employee relations, safety)  
	- Financial admin (invoicing, expenses, tax, audits  
	- support (meetings, event management, supplies)  
IT:   
	- infrastructure managment (mainenance, uptime reliability)   
	- support troubleshooting (tech suport, softw, netw, helpdesk)  
	- system admin (accounts, permissions, access control, email servers, ERP)  
	- cybersecurity (firewalls, antivirus, best practices communication)  
	- development (custom software tools, scripts, automation)  
	- upgrades  



![image](https://github.com/user-attachments/assets/f4ca9d26-5f2b-40dd-b6f0-777caae7b055)


-----------------------------
basic info
2.1
	- standard 110/220 AC power
	- 19 inch racks
	- edge nodes 802.3 + 802.3U for 10BaseT and 100BaseTX eth
	- head office eth only

2.2.3 IEEE 802.1Q vlan
current environment each site is a single broadcast domain, with the exception of 
areas where a certain number of ports are separated by a firewall. 


-----------------------------------


According to the client report, they are experiencing congestion. This is likely due to the flat topology currently deployed. This topology implies there is a single broadcast domain, with 786 devices currently broadcasting on the same domain. 
The client has 2 locations currently - the head office and the mining site. The additional distance from the more remote mining site is adding additional latency to all data in transit. 















































































































