


# In This Doc
- basic info on company infrastructure & sites  
- current network (flat, etc - just high level description)  
- personnel - distribution & roles (admin, it, field etc)  
- current issues  
- future direction  


## Internal review  

According to the client report, they are experiencing congestion. This is likely due to the flat topology currently deployed. This topology implies there is a single broadcast domain, with 786 devices currently broadcasting on the same domain. 
The client has 2 locations currently - the head office and the mining site. The additional distance from the more remote mining site is adding additional latency to all data in transit. 

According to the company's internal review, the following was found:


- Flat topology - No segmentation or hierarchy  
- Components show risk of failure  
- Not capable of support future tech directions - Need to upgrade infrastructure to support next 5-7 yrs  

![image](https://github.com/user-attachments/assets/f4ca9d26-5f2b-40dd-b6f0-777caae7b055)


## Salto Canada
Salto Canada is a salt mining and marketing company based in Alberta, Canada, with its primary products being table salt, fine evaporated salt, water conditioning salt, agricultural salt, and highway deicing salt. Salto Head office is located in Calgary, AB and an active mine site is in Wynyard, SK. 
next t five to seven years. 


Currently, there is two locations:  


Head Office - Calgary, AB  
Mining Site - Wynyard, SK  

### Personnel by Department

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:dt="uuid:C2F41010-65B3-11d1-A29F-00AA00C14882"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=OneNote.File>
<meta name=Generator content="Microsoft OneNote 15">
</head>

<body lang=en-US style='font-family:Calibri;font-size:11.0pt'>
<!--StartFragment-->



<div style='direction:ltr'>


Administration | 075
-- | --
Research and   Development | 037
Sales and   Marketing | 102
Field Staff | 461
Engineering   Department | 083
Information   Technology | 028
Total: | 786



</div>

<!--EndFragment-->
</body>

</html>


### Role Duties by Department 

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

### Current Issues  
single broadcast domain, congestion, signs of failure  

- sales: payments – security – vpn  

- no network isolation – poor performance 

database reliability 

inventory management 

cameras for property management  

logistics and productivity tracking  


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
