Redhat based Linux servers often ship with SSH turned on.  This combined with a known "root" user who is able to attempt login remotely presents a security flaw that must be addressed by the systems administrator before the system is accessible over the internet.  The typical solution involves explicitly preventing root from logging in via the sshd_config file.


Disable remote root ssh access within the PermitRootLogin no flag in  /etc/ssh/sshd_config file. 

Restart sshd, logout and login again via SSH, so that your new hostname takes hold in the active session.

Running Apache
Install the httpd daemon.

Add ports 80/tcp & 443/tcp or HTTP and HTTPS defined services to your firewall permanently. 

firewall-cmd --permanent --add-port=80/tcp
firewall-cmd --permanent --add-port=443/tcp
firewall-cmd --reload

Scroll down and take a look at the message to Administrators.

Go ahead and remove the welcome.conf file referenced in the message, and add a new file to /var/www/html/ called index.html. Add a welcome message including your hostname.  

MAKE REAL DAMN SURE YOUR MACHINES HAVENT RESTARTED THEMSELVES AT RANDOM!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

install PHP config the website file, youve done website design for years you know where its located at this point

