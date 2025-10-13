1. Set Administrator Password
Upon first boot, you'll be prompted to set the local Administrator password.
Document this in your password manager!
2. Launch sconfig
cmdsconfig
3. Configure Network Settings (Option 8)
Option 8: Network Settings
Select the network adapter (usually 1)
Option 1: Set Network Adapter Address
  - Choose Static IP
  - IP Address: 10.0.5.8
  - Subnet Mask: 255.255.255.0
  - Default Gateway: 10.0.5.2
Option 2: Set DNS Servers
  - Primary DNS: 10.0.5.4 (your AD02 DC)
  - Secondary DNS: (optional backup)
4. Change Computer Name (Option 2)
Option 2: Computer Name
Enter: FS01-alan
Reboot when prompted
5. Configure Windows Update (Option 5)
Option 5: Windows Update Settings
Choose Automatic (recommended) or Manual
Option 6: Download and Install Updates (do this now)
6. Join Active Directory Domain (Option 1)
Option 1: Domain/Workgroup
Choose 'D' for Domain
Enter your domain: alan.local
Provide AD admin credentials: alan\alan-adm
Reboot when prompted
7. Login with Domain Admin
After reboot, use "Other user"
Username: alan\alan-adm
Password: [your admin password]
Phase 2: RSAT Configuration on AD02
1. Install RSAT Features
Server Manager → Manage → Add Roles and Features
Installation Type: Role-based or feature-based installation
Server Selection: AD02
Features:
  ✓ Remote Server Administration Tools
    ✓ Role Administration Tools
      ✓ File Services Tools
        ✓ File Server Resource Manager Tools
2. Add FS01 to Server Manager
Server Manager → All Servers → Right-click → Add Servers
Search by name: FS01-alan
Add the server to the list
3. Verify Connectivity
Server Manager → All Servers
Verify both AD02 and FS01 appear as "Online"
Phase 3: Active Directory Structure
1. Create OU Structure
AD02: Server Manager → Tools → Active Directory Users and Computers
Right-click alan.local → New → Organizational Unit

Create:
- SYS255
  - Computers
  - Groups
  - Servers
  - Users
2. Create Security Group
Navigate to: SYS255 → Groups
Right-click → New → Group
Group name: Sales-Users
Group scope: Global
Group type: Security
Click OK
3. Create User Accounts
Navigate to: SYS255 → Users
Right-click → New → User

User 1:
- First name: Alice
- User logon name: alice
- Password: [set complex password]
- Uncheck "User must change password at next logon"
- Check "Password never expires" (lab environment only!)

User 2:
- First name: Bob
- User logon name: bob
- Same password settings
4. Add Alice to Sales-Users Group
Right-click Alice → Add to a group
Enter: Sales-Users
Click OK
Phase 4: File Server Configuration
1. Install File Services Role on FS01 (from AD02)
Server Manager → Dashboard → Add roles and features
Installation Type: Role-based
Server Selection: FS01-alan
Server Roles:
  ✓ File and Storage Services
    ✓ File and iSCSI Services
      ✓ File Server
      ✓ File Server Resource Manager
Install
2. Open Firewall for FSRM (on FS01)
From AD02, connect to FS01 via PowerShell or CMD:
Enter-PSSession -ComputerName FS01-alan

Run:
netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes

Exit-PSSession
3. Verify FSRM Access
AD02: Server Manager → Tools → File Server Resource Manager
Action → Connect to Another Computer
Computer name: FS01-alan
Verify successful connection
4. Create Sales Share
Server Manager → File and Storage Services → Shares
Right-click Shares → New Share
Share Profile: SMB Share - Quick
Server: FS01-alan
Share location: (leave default volume)
Share name: Sales
Local path: C:\Shares\Sales
Remote path: \\FS01-alan\Sales
Click Next
5. Configure Share Permissions
Customize permissions → Permissions
Share Permissions tab:
  Remove: Everyone
  Add: Sales-Users
    - Grant: Full Control (Share level)
  
NTFS Permissions tab (optional for additional security):
  Configure as needed for defense-in-depth
  
Apply → OK → Create → Close
Phase 5: Testing Access
1. Test as Alice (should succeed)
Log into WSK02 as: alan\alice
Open File Explorer
Navigate to: \\FS01-alan\Sales
Create a test file: Right-click → New → Text Document
Edit the file and save it
Result: Alice can read and write ✓
2. Test as Bob (should fail)
Log out and log into WSK02 as: alan\bob
Open File Explorer
Navigate to: \\FS01-alan\Sales
Result: Access Denied (Bob is not in Sales-Users group) ✓
Phase 6: Group Policy Drive Mapping
1. Create New GPO
AD02: Server Manager → Tools → Group Policy Management
Navigate to: Forest → Domains → alan.local
Right-click your domain → Create a GPO in this domain
Name: Map Sales Drive
Right-click "Map Sales Drive" → Edit
2. Configure Drive Mapping
Group Policy Management Editor:
User Configuration → Preferences → Windows Settings → Drive Maps
Right-click → New → Mapped Drive

Action: Create
Location: \\FS01-alan\Sales
Reconnect: Checked
Label as: Sales Share
Drive Letter: S:
Common tab:
  ✓ Item-level targeting → Targeting button
  New Item → Security Group
  Group: alan\Sales-Users
  Apply → OK
3. Link GPO to Users OU
Group Policy Management Console
Right-click: SYS255/Users OU
Link an Existing GPO
Select: Map Sales Drive
OK
4. Test Policy Application
Log into WSK02 as Alice
Open CMD or PowerShell:
gpupdate /force
gpresult /r

Log out and log back in
Verify S:\ drive appears in File Explorer
S:\ should point to \\FS01-alan\Sales

Security Considerations
Time Synchronization
Windows authentication (Kerberos) is highly sensitive to time differences. Time skew greater than 5 minutes between client and DC will cause authentication failures. Always ensure:

All systems sync to the same time source
Domain Controllers use external NTP servers
Member servers/workstations sync to DCs

Principle of Least Privilege

Bob was intentionally excluded from Sales-Users to demonstrate access control
Users should only have access to resources required for their job function
Use groups rather than individual permissions (scalability)
Regular access reviews prevent permission creep

Server Core Security Advantages

Reduced attack surface (no GUI components to exploit)
Fewer services running = fewer vulnerable entry points
Smaller Windows Update footprint
Industry best practice for dedicated server roles

Remote Management Security

RSAT allows management without RDP (fewer open ports)
Always use jump servers/bastion hosts in production
Never install RSAT on Domain Controllers in production (we did for lab simplicity)
Use dedicated admin workstations for privileged operations


Troubleshooting Tips
Cannot join domain:

Verify DNS settings point to DC
Ping the domain controller by hostname and IP
Check firewall rules on both systems
Ensure time synchronization is correct

Cannot connect via RSAT:

Verify server appears in Server Manager
Check Windows Firewall rules on target server
Confirm WinRM service is running
Test connectivity: Test-NetConnection FS01-alan -Port 5985

Access Denied errors:

Verify user is in correct security group
Check both Share and NTFS permissions
Run gpupdate /force to apply new group memberships
Log out/in for group membership changes to take effect

Drive mapping doesn't appear:

Verify GPO is linked to correct OU
Check item-level targeting is configured correctly
Run gpresult /h report.html to verify policy applies
Ensure user account is in targeted security group


Commands Reference
powershell# Server Configuration
sconfig

# Network Configuration
netsh interface ip set address "Ethernet" static 10.0.5.8 255.255.255.0 10.0.5.2
netsh interface ip set dns "Ethernet" static 10.0.5.4

# Join Domain
Add-Computer -DomainName alan.local -Credential alan\alan-adm -Restart

# Firewall Management
netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes

# Group Policy Update
gpupdate /force
gpresult /r
gpresult /h C:\report.html