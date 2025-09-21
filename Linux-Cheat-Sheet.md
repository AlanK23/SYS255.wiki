sudo groupadd (groupname) #make a group
sudo usermod -a -G (or in some systems -aG) (groupname) (user) #add user to a group
sudo chmod 750 /marketing (7 is read write execute for user, 5 is read and execute for group and others get ZERO for no permissions #directory perms, security!

sudo chown (user):(group) (path to file you want to set perms for) #adjust user perms
