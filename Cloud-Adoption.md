# On This Page
- Cloud Value, Adoption & Migration Strategy  
- Milestones to Cloud Project Completion  
- AWS Services Used   

## Cloud Value   
Cloud value: elasticity, flexibility, high availability.  
We will be utilizing Amazon Web Services (AWS) for potentially migrating all services to the cloud. The cloud offers us most of the features of on premises infrastructure but with additional benefits. It is very adaptable to changes, meaning that if there are times when things need to be scaled up or down, it can be done with the press of a button. To do this on a locally hosted server would require purchasing and installing all new hardware. Additionally because of this feature, if something causes a server to go down, it can be set up to automatically spin up a new one. This allows the service to have an almost 100% uptime guarantee. AWS calls it Nine-9's or 99.9999999% uptime, because 100% perfection would be unrealistic.

## Cloud Adoption strategy   
In order to migrate to the cloud, it is best to do it in stages.  
First, we will build the user and group hierarchical infrastructure through IAM to ensure all service activity is appropriately authorized and can be accounted for through log history. To ensure the reliability of the services provided, we will project milestones with testing of availability of data and service.  

Initially we will set up some cloud networks through AWS VPC and test connectivity and user access from each site location. Next, we will begin to migrate data to the cloud. When ready to fully transfer data to the cloud the AWS Snowball is an effective mechanism for transferring large amounts of data.  

## Migration Milestones

### 1. Pilot - Initial Administration 
- User Accounts  
- Permissions  

### 2. Network Connectivity & Testing
- Baselining Connectivity Speeds
- Confirming Permission Access Restrictions  

### 3. Site-by-Site Replication  
- Core network replication of on prem to cloud
- Site-to-Site integration & inter-service communication
- Entire network structure implementation w/o all services

### 4. Full Feature Implementation & Testing
- Launch all AWS Services for full functionality  
- Testing of services integrations 

### 5. Full Migration & Pre-Launch Testing
- Mass upload of all local data to cloud storage
- Final testing of infrastructure full functionality
- Stress testing of availability and scaling elasticity

### 6. Final Launch Roll-Out Delivered
- Full system launched publicly online 
- Public feedback & user troubleshooting

### 7. Hand-off to Client 
- Sign off documentation 
- Establish future communications

## AWS Cloud Diagram 

![image](https://github.com/user-attachments/assets/0a1147a9-c274-4534-acd2-493f9f61ab40)

## AWS Services 

### Compute
- EC2 - Compute Processing
- Lambda - Serverless activation of services on demand

### Network
- VPC - Virtual Container for organizing networks
- Transit Gateway - Single service for interconnectivity of services routing
- VPN - Peer-to-Peer connections 

### Storage
- S3 - Expandable single point of storage
- Snowball - storage migration
- Glacier - long term, low cost storage 

### Security  
- IAM Security Policies  
- Firewall Rules - Secure ports and authorize IP requests
- Security Groups - Security at the device level   
- NACL - Network Access Control Lists - Security at the network level   

### Monitoring System 
- Cloudwatch - Monitoring and alerting  
- Cloudtrail - Logging and Auditing   
