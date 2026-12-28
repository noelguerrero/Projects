
---
## Installing Windows Server

**Installing windows 2025 server**
- Go to this link
  link: https://www.microsoft.com/en-us/evalcenter/download-windows-server-2025
- Download: English 64 bit edition


**Setup windows server in VM**
- Create a new vm
- Put an 2GB ram, 2 CPU cores, and 50GB storage
- Enable EFI
- Finish
- Then boot

Note: Select the image "Windows Server 2025 Standard Evaluation (Desktop Experience)"

---
## Windows Server 2025 Set up and Static IP configuration

**Set up host name**
- Local server
- Click the name on Computer name
- On Computer name tab Click change
- Change it to `Server2025-DC01`

**Set the timezone**
- open date and time setting
- and select the specific timezone base on your country
In this case i use `(UTC+08:00) Kuala Lumpur, Singapore`

**Set to static IP address**
to make sure the network i configured base on the desired network population
- Local server
- Click the Ethernet
- Properties
- Select the IPv4
- Input the following network credentials
	- IP address: `192.168.1.10`
	- Subnet Mask: `255.255.255.0`
	- Default Gateway: `192.168.1.1`
	- Preferred DNS Server: `127.0.0.1
- type `ipconfig` or `ipconfig /all` in cmd to check if its updated 

---
## Install Active Directory in Windows Server 2025

**Domain Controller (DC)** 
is a server that runs the AD DS role and serves as the backbone of your network's identity and access management system.

It does: 
- **Authentication** - it validates user when the log into domain.
- **Authorization** - after the user is authenticated, DC checks their permission to determine what resources (files, printers, applications) they can access.
- **Directory Management** - it maintains a hierarchical database of all users, computers, and devices in the domain.
- **Policy Enforcement** - Applies security settings, user restrictions, and resource access rules through Group Policy.

**Active Directory (AD)** 
is a directory service provided by Microsoft that organizes and secures network resources. 

It allows administrators to:
- **Centralize management** - AD reduces the complexity of managing a network by storing and controlling user data in one place.
- **Secure access** - AD uses protocols like Kerbelos for authentication, ensuring only authorized users and device can connect.
- **Simplify resource sharing** - Files, printers, and applications can be easily shared wiht the domain using AD.

Key features of Active Directory:
- **Scalability** - AD can manage thousands of objects, making it suitable for both small businesses and large enterprises.
- **Flexibility** - It organizes resources into domains, organizational units (OUs), and forests, giving administrators control over structure and policies.
- **Centralize Control** - Administrators can enforce consistent security settings, password, policies, and more across the network.

**Why promote a Server to a Domain Controller**
Promoting a server to a Domain controller is a pivotal step because:
- It transforms the server into the central authority for identity and access management.
- It allows you to create a domain, a logical grouping of resources, that provides a secure and centralized environment for managing users and devices.
- It lays the foundation for advanced feature like DNS integration, Group Policy, and Active Directory Federations Services (AD FS).

**Note:** By creating a new domain, you also establish the first domain in a forest. A forest represents the top-level structure in Active Directory, which can include multiple domains connected by trust relationships.

#### 1. Installing the Active Directory Domain Services (AD DS) role
- Dashboard -> add roles and features
- Next
- Select `Role-based or feature-based installation` then next
- Select the server then next
- Select `Active Directory Domain Services` then next
- Next then install

#### 2. Promoting the server to a Domain Controller (DC) and creating a new domain
- Click the notification button on the top nav bar
- Click promote this server to the domain controller
- Select add a new forest to create a forest
- Then put the name in the Root domain name (usually it is company name). for this instances it will be: `mydomain.com` 
- then next.
- Select the preferred forest and Domain functional level. In this case i used the default.
- Configure the Directory Services Restore Mode (DSRM) password. in this case i use `serverAdmin123` . then next
- leave blank the create DNS delegation then next
- Specify the NetBIOS domain name, it is base on the root domain name so leave it as it is, then next.
- Leave the Database, Log files, and SYSVOL folders by default directory, then next.
- Next then install

**Check:**
- You can see AD DS, and DNS in the dashboard
- if you have Active Directory Users and Computer, DNS, and Group Policy Management (found in tools).

**Test DNS resolution**
- cmd
- type `nslookup yourDomainName`, in this case: `nslookup mydomain.com`
- there should show the correct IP address

---
## Active Directory Organization Units (OUs) & Group Tutorial

**Organization Units (OUs)**
are containers or top level categories in Active Directory used for oranizinig objects such as:
- Users (employees)
- Groups (IT Department, Sales Department and other department within the organization)
- Computers (laptops, desktops)

**Example:** You are managing company called `company.local`

**This is the structure:**
```
My.company
- IT Department (OU)
  John (User)
  IT-Computer01 (Computer)
  
- HR Department (OU)
  Sarah (User)
  HR-Computer01 (Computer)
  
- Finance Department (OU)
  Michael (User)
  FIN-Computer01 (Computer)
```

**Or this  structure**
```
OU:
- Employee (OU)
  Groups:
	- IT Department (Security Group)
	- HR Department (Security Group)
	- Finance Department (Security Group)
```

**OUs are primarily used for**
1. **Administrative Organization** - Heps manage AD objects logically (by department or location)
2. **Applying Group Policies (GPOs)** - Policies can be applied to all objects within an OU (like restrict USB usage, restrict downloads, restrict access or allow something to one object and restrict to others).
3. **Delegating Control** - You can assign administrators to specific OU (like Sales Department manager can manage users in the Sales OU only). And when you delegate this control to managers they can do this managing from their own computer and to manage AD from their computers they need to install **Remote Server Administration Tools (RSAT)**.

**Groups** - are collections of objects (users, computers) used to:
- **Grant Permissions** - Control access to shared resources like files, printers, and applications.
- **Simplify Management** - Instead of assigning permissions to individual users, assign them to a group.

**Type of Groups in AD**
- **Security Groups** - Used to grant permissions to resources (like folder access).
- **Distribution Groups** - Used for email distribution (eg. all sales staff receive the same email).

**Note:** Even the users is in different OUs, they can be in the same group

**Example**
```
Company.local
- IT Department (OU)
  John (User)
  
- HR Department (OU)
  Sarah (User)
  
- Finance Department (OU)
  Michael (User)
  
IT-Access (Security Group)
- John
- Sarah
- Michael
```


### Creating Organizational Unit
- Tools -> Active Directory Users and Computers
- Right click the root domain (`mydomain.com`)
- New tab -> Organizational Unit
- Name it (in this case: `Employees`) then ok

### Create a Group
- Tools -> Active Directory Users and Computers
- Show the mydomain.com
- right click the Organizational Unit (in this case: `Employees`) 
- New tab -> Group
- Named it, in this case `Sales Department` and `IT Department` then put the Global and make it Security Group