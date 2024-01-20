
Assigned a physical server located in Joyce, assigned a odd number. Goal: install ESXi 8x on server and deploy networking, firewall and a management virtual machine

# ESXI INSTALLATION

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

4. ESXi host management
- Change to proper Default gateway // DNS
![image](https://github.com/ryanm292002/SEC480/assets/71150667/63e212cf-3932-4cc9-839c-e2237cb0ae0d)

- Change hostname (super15.cyber.local)










