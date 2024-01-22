
Assigned a physical server located in Joyce, assigned a odd number. Goal: install ESXi 8x on server and deploy networking, firewall (pfsense) and a management virtual machine (xubutntu machine)

# ESXI INSTALLATION (SERVER MANAGMENT THROUGH IPMI) DAY 1 

1. Access management interface (WE did this remotley through IKVM)
- Find IP on network assignment sheet and visit 
- Login in with instructor porvided super credentials

2.  Access Server Console <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/05977527-f47c-4018-b8d3-7277e8380c09)

3. Using Rufus create bootable USB installed with ESXi, reboot server and pull up virtual keyboard and hit f11 to pull up boot menu of server
- Install ESXi through booting from USB, something along lines of "UEFI: ....."
- Choose the hard drive you want to install ESXi on 
- Create root password
![image](https://github.com/ryanm292002/SEC480/assets/71150667/69edc105-87d8-477c-8c55-6f81cb4bad49)

4. ESXi host management (while logged into actual server through IPMI/remote console)
- Change to proper Default gateway // IP configuration from network assignment:
![image](https://github.com/ryanm292002/SEC480/assets/71150667/0cb9e004-0ed7-4085-b0cb-528f13d4e69f)

- Change to proper connection:
![image](https://github.com/ryanm292002/SEC480/assets/71150667/b71873b2-b10d-40e4-b1df-d653cd71bf1d)

- Change hostname/ DNS servers(super15.cyber.local):
![image](https://github.com/ryanm292002/SEC480/assets/71150667/7abf0597-a9bb-41dc-bd7b-c6ec38b36d15)


# VMware ESXI Host Configuration/Initial setup Day 1-5)

![image](https://github.com/ryanm292002/SEC480/assets/71150667/38b762a3-efb0-43f1-9d52-92010ce678f4)

0. Login to IP address that configured through server, can access just like vcenter (enter IP in web browser)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/d7cc267a-f0d9-4230-89aa-f1088cf3bc00)


1. Add second hard drive ass a second data store
![image](https://github.com/ryanm292002/SEC480/assets/71150667/77f58545-2fbb-42fd-81e6-226c93b25756)

2. Create new VM, for this lab we need 2, PFsense firewall VM, Xubuntu WAN box
![image](https://github.com/ryanm292002/SEC480/assets/71150667/1c688fe9-1425-42f6-b674-55f0d04b33c5)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/30ee4e5e-43c6-4a41-b0cb-497400110251)

3. Use ISO when creating VM
![image](https://github.com/ryanm292002/SEC480/assets/71150667/9e23fc7f-ca30-4bf1-9ccc-dcacd65067c9)

4. Create new switch for WAN
![image](https://github.com/ryanm292002/SEC480/assets/71150667/7de6bdbf-a3e3-4660-9acc-689c18302cb4)

5. Create new port group for WAN, add newly created switch in step 4 to this port group

# PFSENSE (FIREWALL SETUP) (Day 5)
- Go through default installation configuration, pick option 2 to configure proper interfaces
![image](https://github.com/ryanm292002/SEC480/assets/71150667/f3cda6b5-fb1d-4fff-8f23-983ea3011c86)

# Xubuntu-wan box setup (Day 5)
- Create new vm via ISO, install Xubuntu

- Access PFsense via IP address, manage firewall
![image](https://github.com/ryanm292002/SEC480/assets/71150667/951da005-ab9b-4f41-9428-72a1521c9b0f)

- Xubuntu network configiguration
1. Change IP, Keep on VM network until after installation, change default gateway, change DNS server, change first route to 10.0.17.2

Keep on VM network until after installation, after installation can move it to created 480-wan network (adapter 2 on the firewall/10.0.17.2) <br>

![image](https://github.com/ryanm292002/SEC480/assets/71150667/ec337ca7-f03e-4835-ab73-c805456cb9c0)

![image](https://github.com/ryanm292002/SEC480/assets/71150667/245fd894-e17e-4b15-985d-43f3ac30df0d)

- Visit champlain.edu to test network connection/ping 8.8.8.8
![image](https://github.com/ryanm292002/SEC480/assets/71150667/464e2ea7-c43f-4bc9-a649-de22b40f967f)




















