[centos_networking_and_user.webm](https://github.com/user-attachments/assets/d329ed71-4a89-451b-836d-8d3e344789fc)
USE VIDEO FIRST AND FOREMOST ^^


IP Address and Netmask | 10.0.5.3/24 (REMEMBER THE "/24")

Gateway | 10.0.5.2
DNS | 10.0.5.5
Search Domain | alan.local
Hostname | dhcp01-yourname


ALSO REMEMBER PHYSICAL WIRES.


login as named user (alan)

Add new pointer record (new host, will add ptr record for you)

ping dhcp01-alan

ssh alan@dhcp01-alan

"
cd ~
mkdir sys255
cd sys255/
yum install -y tree
"

sudo -i will make you a root user

history | head -n 10 will show you your most recent commands

cat .bash_history will also show you your history record

3 commands I want to learn more about:

1. ftp
2. less
3. mv