First, I entered my DHCP01 through SSH. Then I went to '/etc/ssh/sshd_config'. Then through VIM i changed #PermitRootLogin yes to #PermitRootLogin no.

/var/log/btmp is just login attempts. journalctl -u sshd is more of a generalized log of major system messages like logins and shutdowns, etc.