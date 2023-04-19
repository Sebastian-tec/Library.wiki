# Host MSSQL locally:

## SSMS:
1. Create an user under security/logins
2. Right click on the connection, go under properties, Security and set 'Server authentication' to SQL Server and Windows Authentication mode

## Firewall:
Option 1. Disable the firewall completely
Option 2. Make a inbound rule

## SQL Server Configuration Manager:
1. Make sure these three are set to 'Automatic' ![image](https://user-images.githubusercontent.com/111432890/232990988-b0e8e5b2-e572-48e3-ae70-609fbd46bd73.png)
2. Go to SQL Server Network Configuration
3. Double click Protocols for MSSQLSERVER
4. Right click on TCP/IP and press 'Properties'
5. Click on 'Ip Address' in the top and check that the ip in ip2 and port matches your setup 
![image](https://user-images.githubusercontent.com/111432890/232991523-b7cdd065-56b9-4098-9916-e075afd47fe3.png)
