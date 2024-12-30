<<<<<<< HEAD
# Updating.......


## Configuring VLANs
1. enable 
2. conf t
3. Vlan 2
4. name "ghost"
5. exit (2)
6. conf t
7. int fa0/1 (interface)
8. Switchport mode access 
9. Switchport access vlan #
![](Pasted%20image%2020241227160000.png)
## Show IP address
1. enable
2. show ip interface brief 
![](Pasted%20image%2020241227161344.png)
## Changing the hostname
1. enable 
2. configure t
3. hostname [name you want]

## Add a banner message
1. enable
2. configure t
3. Banner motd &
4. This is for the nerdy lab of Cameron Dilger

## To set IP address in Switch
1. enable 
2. configure t
3. int vlan[id]
4. ip address 192.168.50.50 255.255.255.0
5. exit
6. default-gateway 192.168.50.1

## Set the current clock time
1. en
2. clock set 3:03:14 Decemeber 12 2024

enable password - shows in plain text
enable secret (password) - encrypt password



aaa new-model
authentication, authorization, accounting,

1. Set hostname
2. IP domain-name example.cameronxdx.net
3. username (username) privilege 15 secret (password)
4. Set enable secret password
5. aaa new-model
6. crypto key generate rsa 2048
7. ip ssh time-out - session unattenaded for amount it will log out
8. ip ssh authentication-retries 2
9. line vty 0 15 - current vty lines
10. transport input ssh


Trunking
First switch (upstairs) 
vlan 1

en
conf t
int gi 0/1
switchport trunk encapsulation dot1q
switchport mode trunk

2nd switch(downstairs)
vlan10 

## Factory Reset Switch 

1. Open putty session to console port
2. Power on switch
3. Hold Mode Button
4. Hold until you see the password 
5. flash_init
6. Delete config.txt and vlan.dat
7. del flash:config.txt | del flash:vlan.dat
8. boot - to reboot

=======
# Updating.....


## Configuring VLANs
1. enable 
2. conf t
3. int Vlan 10 
4. name "ghost"
5. exit (2)
6. conf t
7. int fa0/1 (interface)
8. Switchport mode access 
9. Switchport access vlan #

## Show IP address
show ip interface brief 

## Changing the hostname
1. enable 
2. configure t
3. hostname [name you want]

## Add a banner message
1. enable
2. configure t
3. Banner motd &
4. This is for the nerdy lab of Cameron Dilger

## To set IP address in Switch
1. enable 
2. configure t
3. int vlan[id]
4. ip address 192.168.50.50 255.255.255.0


## Set the current clock time
1. en
2. clock set 3:03:14 Decemeber 12 2024

enable password - shows in plain text
enable secret (password) - encrypt password



aaa new-model
authentication, authorization, accounting,

1. Set hostname
2. IP domain-name example.cameronxdx.net
3. username (username) privilege 15 secret (password)
4. Set enable secret password
5. aaa new-model
6. crypto key generate rsa 2048
7. ip ssh time-out - session unattenaded for amount it will log out
8. ip ssh authentication-retries 2
9. line vty 0 15 - current vty lines
10. transport input ssh


Trunking
First switch (upstairs) 
vlan 1

en
conf t
int gi 0/1
switchport trunk encapsulation dot1q
switchport mode trunk

2nd switch(downstairs)
vlan10 

## Factory Reset Switch 

1. Open putty session to console port
2. Power on switch
3. Hold Mode Button
4. Hold until you see the password 
5. flash_init
6. Delete config.txt and vlan.dat
7. del flash:config.txt | del flash:vlan.dat
8. boot - to reboot

>>>>>>> d889dd4436aff9419c03f02dd007905222997d2c
