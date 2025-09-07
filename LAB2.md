First is Ch@mpl@1n!25 for the Administrator default account.

open server manager on AD01



Set the following:
IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2 
DNS 10.0.5.2
Discoverable option.  If this dialog shows up, select Yes for those systems on your LAN.
in network settings

Time should be set to UTC-5:00 Eastern Time (US & Canada)

REMEMBER ((IMPORTANT))
Computer name:  ad01-yourname (make sure you get this right).


Using a command or powershell prompt, double check that your hostname has been set and that you have external connectivity as shown below. ((WHOAMI)) and ping 8.8.8.8




Open Server Manager.  From the Manage menu, Select Add Roles and Features
The following screenshots will show only those screens where non-default configuration is required.

Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services:

this will take a moment

Choose the restart destination server option, and select yes on the confirmation dialog.  

Do something productive or grab caffeine for yourself while you wait for the next part.

After installation, we need to configure our server to be the primary domain controller for our domain (yourname.local).  Select the link to Promote this server to a domain controller.  Make absolutely sure you have set the hostname before moving forward with promoting this system.

We are going to create a new forest.  Name this forest yourname.local, where yourname is your first name. (firstname.local)

Enter a DSRM password.  This password is used to recover the directory in case of error.  You would use it in production if things went terribly wrong.

Because we gave our environment a .local top level domain(TLD), an error is indicated during installation.  Valid top level domains are domains like .com, .gov, .edu, .net.  Because this is an internal domain, we will leave it as is.  The naming of local domains is the subject of many debates among systems administrators.

AN ERROR IS NORMAL DONT PANIC!!!


Installation will take a few minutes and a reboot.  When you log back in, you will be logging in as the Domain Administrator (with credentials in Active Directory) as opposed to the Local Administrator (credentials stored locally within Windows OS credentials & not in AD domain credentials).

alan/administrator is your local admin acct

After installation and a lengthy reboot, you will find that your ad01 server's network configuration has changed somewhat.  Your DNS server now points to 127.0.0.1 (which is the local loopback adapter for ad01, i.e. it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.

The following commands run from ad01 show that we cannot access fw01 by name and only by IP address.  We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.

We are going to create a DNS record on our server such that anyone using ad01 as a DNS server (including itself) can resolve the domain name fw01.yourname.local to 10.0.5.2.

go to DNS manager, right click, DNS manager

alan.local, new host

host: fw01-alan
ip: 10.0.5.2
create new ptr record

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

success!! yay!!

