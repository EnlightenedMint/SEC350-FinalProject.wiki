## Config

hostname: centos-group16

ip/mask: 172.16.50.5/29


### IP Assignment

CentOS comes standard with nmtui, a gui for Network Manager and for dealing with the network assignments for CentOS.

1. Open nmtui, simply type the following command

nmtui 

2. Once open, select 'Edit a connection', select 'ens192' and select edit. Set IPv4 configuration from Automatic to Manual, assign correct IP and subnet mask. 

172.16.50.5/29

3. Back out to the 'Edit a connection' screen and select 'Set system hostname'. Name the system 'centos-group16'

4. Restart network manager to apply the changes

systemctl restart network


### Adding a named sudo user

adduser group16

Fill out the prompts, everything after setting your password can be left blank (spam enter)


