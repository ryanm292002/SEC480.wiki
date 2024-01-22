
Assigned a physical server located in Joyce, assigned a odd number. Goal: install ESXi 8x on server and deploy networking, firewall and a management virtual machine

# ESXI INSTALLATION (SERVER MANAGMENT THROUGH IPMI)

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
- Change to proper Default gateway // DNS
![image](https://github.com/ryanm292002/SEC480/assets/71150667/63e212cf-3932-4cc9-839c-e2237cb0ae0d)

![image](https://github.com/ryanm292002/SEC480/assets/71150667/0cb9e004-0ed7-4085-b0cb-528f13d4e69f)

Change to proper connection:
![image](https://github.com/ryanm292002/SEC480/assets/71150667/b71873b2-b10d-40e4-b1df-d653cd71bf1d)




- Change hostname (super15.cyber.local)


# VMware ESXI Host Configuration/Initial setup 

![image](https://github.com/ryanm292002/SEC480/assets/71150667/38b762a3-efb0-43f1-9d52-92010ce678f4)

0. Login to IP address that configured through server, can access just like vcenter (enter IP in web browser)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/d7cc267a-f0d9-4230-89aa-f1088cf3bc00)


1. Add second hard drive ass a second data store
![image](https://github.com/ryanm292002/SEC480/assets/71150667/77f58545-2fbb-42fd-81e6-226c93b25756)

2. 













