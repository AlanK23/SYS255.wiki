1st option: vtnet0 2nd: vtnet1

FOR GOOD PRACTICE AND LATER NOTES:

Step 2: Set interface IP address The first interface vtnet0 will be assigned to an WAN address that is documented in the course Network Assignments in Canvas. This interface represents the outside of your network. Make sure to use your assigned IP address

Select 2 to Set interface IP Address Select 1 to pick the WAN interface Do not use DHCP for the WAN IPv4 address Enter your Assigned WAN IP from the Network Assignments sheet in Canvas You are using a 24 bit subnet mask For the WAN, your upstream gateway is 10.0.17.2 Use the gateway as your IPv4 name server as well We will not be using IPv6, respond no when asked about DHCP. Press to bypass IPv6 configuration Do not enable DHCP server on WAN When asked about HTTP for the GUI, respond no (we want to use secure https)

Select 2 again to configure the other Interface's IP Address Select 2 to pick the LAN interface We are not using DHCP Your LAN IP Address is 10.0.5.2. This is the same for every student. You are using a 24 bit subnet mask You do not have an upstream LAN gateway (you are the gateway for the LAN). Press No DHCPv6 Press to bypass IPv6 configuration Do not enable a LAN DHCP Server Do not revert to HTTP

Windows Client - wks01 Figure out how to adjust wks01's Proxmox Network Configuration so it is on your LAN segment Your hostname/computer name should be set to wks01-yourfirstname.

Open File Explorer Right-click on “This PC” Click “Properties” Click on “Change Settings” Click “Change” next to “To rename this computer…” Then type: wks01-yourfirstname Check “firstname” to your real first name. You should be now in your new local admin account, on a host with your new hostname.

Make sure you have the following network configuration items taken care of following installation: IP: 10.0.5.100 SUBNET MASK: 255.255.255.0 DEFAULT GATEWAY: 10.0.5.2

PREFFERED GATEWAY: 10.0.5.2

REMEMBER TO REBOOT LINUX AFTER THIS, DIDNT WORK FIRST TIME AFTER NOT REBOOTING. Don't get frustrated if it doesn't work first try, it took windows a second to realize what was happening. (maybe update drivers like you did first time around).

You may have noticed that your Windows 10 system is not connected to the internet, so we will need to adjust our firewall (fw01) to make this happen. Navigate to fw01's LAN IP address (bypass any certificate warning).

Use the same password you used when logging into the PfSense console.

The following are screens where you need to change the default. Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN System Wizard: General Information Hostname: fw1-yourfirstname Domain: yourfirstname.local Primary DNS: 8.8.8.8 System Wizard: Configure WAN Interface RFC1918 Networks: Uncheck "Block private networks from entering via WAN" System / User Manager: Set Root Password Up to you. If you set it, then you need to remember it!

If you are unsure about any connections; ping google.



First is Ch@mpl@1n!25 for the Administrator default account.

open server manager on AD01

Set the following: IP Address: 10.0.5.5 Netmask: 255.255.255.0 Gateway 10.0.5.2 DNS 10.0.5.2 Discoverable option. If this dialog shows up, select Yes for those systems on your LAN. in network settings

Time should be set to UTC-5:00 Eastern Time (US & Canada)

REMEMBER ((IMPORTANT)) Computer name: ad01-yourname (make sure you get this right).

Using a command or powershell prompt, double check that your hostname has been set and that you have external connectivity as shown below. ((WHOAMI)) and ping 8.8.8.8

Open Server Manager. From the Manage menu, Select Add Roles and Features The following screenshots will show only those screens where non-default configuration is required.

Select Active Directory Domain Services->Add Features. Pick Active Directory Domain Services:

this will take a moment

Choose the restart destination server option, and select yes on the confirmation dialog.

Do something productive or grab caffeine for yourself while you wait for the next part.

After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local). Select the link to Promote this server to a domain controller. Make absolutely sure you have set the hostname before moving forward with promoting this system.

We are going to create a new forest. Name this forest yourname.local, where yourname is your first name. (firstname.local)

Enter a DSRM password. This password is used to recover the directory in case of error. You would use it in production if things went terribly wrong.

Because we gave our environment a .local top level domain(TLD), an error is indicated during installation. Valid top level domains are domains like .com, .gov, .edu, .net. Because this is an internal domain, we will leave it as is. The naming of local domains is the subject of many debates among systems administrators.

AN ERROR IS NORMAL DONT PANIC!!!

Installation will take a few minutes and a reboot. When you log back in, you will be logging in as the Domain Administrator (with credentials in Active Directory) as opposed to the Local Administrator (credentials stored locally within Windows OS credentials & not in AD domain credentials).

alan/administrator is your local admin acct

After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat. Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.

The following commands run from ad01 show that we cannot access fw01 by name and only by IP address. We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.

We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.

go to DNS manager, right click, DNS manager

alan.local, new host

host: fw01-alan ip: 10.0.5.2 create new ptr record

error will come up

right click reverse lookup zones, new zone

net id: 10.0.5

check, apply, uncheck, apply the PTR record update box, this instruction was written strangely but that's what you need to do.

open active directory users and computers

new user under users

name: firstname.lastname-adm

full name Alan Kemeny (adm)

REMEMBER REMEMBER: ADD ALL YOUR STATIONS AS A POINTER IF YOU WANT TO CONNECT THEM TO YOUR DOMAIN!!!!!!

Set wks01's DNS to 10.0.5.5 (ad01's address)

on wks01, go to ctrl pannel and system security settings and change the domain to alan.local

username should be alan.kemeny-adm

[centos_networking_and_user.webm](https://github.com/user-attachments/assets/d329ed71-4a89-451b-836d-8d3e344789fc) USE VIDEO FIRST AND FOREMOST ^^

IP Address and Netmask | 10.0.5.3/24 (REMEMBER THE "/24")

Gateway | 10.0.5.2 DNS | 10.0.5.5 Search Domain | alan.local Hostname | dhcp01-yourname

ALSO REMEMBER PHYSICAL WIRES.

login as named user (alan)

Add new pointer record (new host, will add ptr record for you)

ping dhcp01-alan

ssh alan@dhcp01-alan

" cd ~ mkdir sys255 cd sys255/ yum install -y tree "

sudo -i will make you a root user

history | head -n 10 will show you your most recent commands

cat .bash_history will also show you your history record

sudo dnf install -y dhcp-server (install the DHCP stuffs)

COPY YOUR CONFIG FILE

cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak (REMEMBER THE D as in daemon) vi /etc/dhcp/dhcpd.conf (vim)

image
enter the following into the file ^

ssytemctl: status dhcp enable dhcp (enables on boot)

firewall-cmd --list-all firewall-cmd --add-service=dhcp -permanent (MAKE SURE ITS PERMANENT) firewall-cmd --reload firewall-cmd --list-all

ON WKS01: ipv4 settings obtain IP and DNS automatically uncheck then check ipv4 enable box DO NOT USE TERMINAL TO RESTART SERVICE

check with ipconfig /all

YAY DHCP SHOULD BE ENABLED!!





CHEATS FOR LINUX:

File and Directory Management:
ls: Lists the contents of a directory. Use ls -l for a detailed list (permissions, owner, size, date modified) and ls -a to show hidden files.
pwd: Prints the current working directory.
cd <directory_name>: Changes the current directory. Use cd .. to go up one level, and cd ~ to go to your home directory.
mkdir <directory_name>: Creates a new directory.
rmdir <directory_name>: Removes an empty directory.
cp <source_file> <destination>: Copies files or directories. Use cp -r to copy directories recursively.
mv <source> <destination>: Moves or renames files or directories.
rm <file_name>: Deletes files. Use rm -r to delete directories and their contents. Use rm -f to force deletion without confirmation.
touch <file_name>: Creates an empty file or updates the timestamp of an existing file. 
File Content Viewing and Manipulation:
cat <file_name>: Displays the entire content of a file to the terminal.
less <file_name>: Allows viewing file content page by page, with scrolling capabilities. Press q to quit.
head <file_name>: Displays the first few lines of a file (default is 10). Use head -n 5 <file_name> for the first 5 lines.
tail <file_name>: Displays the last few lines of a file (default is 10). Use tail -f <file_name> to continuously monitor a file for new content.
grep <pattern> <file_name>: Searches for a specific pattern within a file.
System Information and Processes:
uname -a: Displays detailed information about the system kernel.
df -h: Shows disk space usage in a human-readable format.
du -sh <directory_name>: Shows the disk usage of a specific directory in a human-readable format.
top: Displays real-time information about running processes and system resource usage.
ps aux: Lists all running processes.
kill <process_id>: Terminates a process by its ID.
Networking:
ping <hostname_or_ip>: Tests network connectivity to a host.
wget <URL>: Downloads files from the internet.
curl <URL>: Transfers data from or to a server, supporting various protocols.
Permissions:
chmod <permissions> <file_name>: Changes file permissions. Example: chmod 755 script.sh
chown <user>:<group> <file_name>: Changes the owner and group of a file.
Help and Manuals:
man <command_name>: Displays the manual page for a specific command, providing detailed information on its usage and options.

you got this.

<img width="878" height="526" alt="image" src="https://github.com/user-attachments/assets/ff2edfb6-fdc2-4b8b-a933-e63286650737" />
