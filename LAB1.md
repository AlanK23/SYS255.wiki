This lab we learned about proxmox, QEMU, Linux, networking, and other skills to connect a Windows 10 machine to another system and eventually to the internet! 

Gateways: the "hallways" of the internet. Machines cannot connect without doors and hallways, gateways are these hallways and doors.

ALWAYS check MAC addresses; good practice.

1st option: vtnet0
2nd: vtnet1


FOR GOOD PRACTICE AND LATER NOTES: 

Step 2: Set interface IP address
The first interface vtnet0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network.  Make sure to use your assigned IP address 


Select 2 to Set interface IP Address
Select 1 to pick the WAN interface
Do not use DHCP for the WAN IPv4 address
Enter your Assigned WAN IP from the Network Assignments sheet in Canvas
You are using a 24 bit subnet mask
For the WAN, your upstream gateway is 10.0.17.2
Use the gateway as your IPv4 name server as well
We will not be using IPv6, respond no when asked about DHCP.
Press <ENTER> to bypass IPv6 configuration
Do not enable DHCP server on WAN
When asked about HTTP for the GUI, respond no (we want to use secure https)


Select 2 again to configure the other Interface's IP Address
Select 2 to pick the LAN interface
We are not using DHCP
Your LAN IP Address is 10.0.5.2.  This is the same for every student.
You are using a 24 bit subnet mask
You do not have an upstream LAN gateway (you are the gateway for the LAN).  Press <ENTER>
No DHCPv6
Press <ENTER> to bypass IPv6 configuration
Do not enable a LAN DHCP Server
Do not revert to HTTP

Windows Client - wks01
Figure out how to adjust wks01's Proxmox Network Configuration so it is on your LAN segment 
Your hostname/computer name should be set to wks01-yourfirstname.

Open File Explorer
Right-click on “This PC”
Click “Properties”
Click on “Change Settings”
Click “Change” next to “To rename this computer…”
Then type: wks01-yourfirstname
Check “firstname” to your real first name.
You should be now in your new local admin account, on a host with your new hostname.


Make sure you have the following network configuration items taken care of following installation:
IP: 10.0.5.100
SUBNET MASK: 255.255.255.0
DEFAULT GATEWAY: 10.0.5.2

PREFFERED GATEWAY: 10.0.5.2

REMEMBER TO REBOOT LINUX AFTER THIS, DIDNT WORK FIRST TIME AFTER NOT REBOOTING. Don't get frustrated if it doesn't work first try, it took windows a second to realize what was happening. (maybe update drivers like you did first time around).


You may have noticed that your Windows 10 system is not connected to the internet, so we will need to adjust our firewall (fw01) to make this happen.  Navigate to fw01's LAN IP address (bypass any certificate warning).


Use the same password you used when logging into the PfSense console.

The following are screens where you need to change the default.
Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN
System Wizard: General Information
Hostname: fw1-yourfirstname
Domain: yourfirstname.local
Primary DNS: 8.8.8.8
System Wizard:  Configure WAN Interface
RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"
System / User Manager:  Set Root Password
Up to you. If you set it, then you need to remember it!


If you are unsure about any connections; ping google.
