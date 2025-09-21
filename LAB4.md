NOT USING PUTTY (I am a "traditionalist")

sudo dnf install  -y dhcp-server (install the DHCP stuffs)

COPY YOUR CONFIG FILE

cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak (REMEMBER THE D as in daemon)
vi /etc/dhcp/dhcpd.conf (vim)

<img width="505" height="241" alt="image" src="https://github.com/user-attachments/assets/6c06cf8b-2333-44f8-b8f1-b344b4d503b8" />

enter the following into the file ^

ssytemctl:
status dhcp
enable dhcp (enables on boot)

firewall-cmd --list-all
firewall-cmd --add-service=dhcp -permanent (MAKE SURE ITS PERMANENT)
firewall-cmd --reload
firewall-cmd --list-all

ON WKS01:
ipv4 settings
obtain IP and DNS automatically
uncheck then check ipv4 enable box DO NOT USE TERMINAL TO RESTART SERVICE

check with ipconfig /all

YAY DHCP SHOULD BE ENABLED!!