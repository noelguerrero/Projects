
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
### Windows Server 2025 Set up and Static IP configuration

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