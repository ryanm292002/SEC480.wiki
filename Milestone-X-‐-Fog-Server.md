# Prep

1. Create rocky vm with below specs
- 2 CPU, 2GB RAM, and add a 2nd hard disk drive in the VM options 
- Install OpenSSH Server, disable ipv6 (do this in nmtui)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/f015f345-f7c6-436b-b2ff-f02d743711e5)
- `yum install openssh`

2. Power down, remove iso, snapshot "FOG base"

3. Create linked clone using powercli cloner script to create a rocky base call it "FOG"

# Second Hard Drive Setup

1. `sudo -i`
2. `fdisk -l`
3. Choose a hard drive, we chose second : `fdisk /dev/sdb`
4. `n` (newpartition, just go with the default options)
5. `w` write the partition out
6. See new partition with `fdisk -l`, should see sdb1
7. `mkfs.ext4 /dev/sdb1`
8. `mkdir /images` (where sdb1 partition will be mounted)
9. `nano /etc/fstab`, Append: /dev/sdb1 _tab_ /images _tab_ ext4 _tab_ defaults _tab_ 0 _spacebarx1_ 0
10. `mount -a ` (runs a test mounting)
11. `cd /images`, here we should see a lost and found file 

# Installing Fog

1. Install git
2. git clone https://github.com/FOGProject/fogproject.git
3. Turn off selinux/ or change from enforcing to permissive
4. Adjust firewall//chmod 755 on the images folder
5. Run the installer in the bin folder in the new fogproject directory <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/8bef6e1e-86e6-47eb-9e9a-f63b262c8e51) <br>
6. Log into the web gui and check for green, if theres red re check the firewall rules <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/11af7b8f-25dd-4cdd-b2c1-4217d2eaf062)
7. Change the default password

# DHCP prereq
- option 66 = ip of fog server
- option 67 = undionly.kpxe

![image](https://github.com/ryanm292002/SEC480/assets/71150667/cb8edbf3-650e-4682-afce-e60e4c8bd94f)

# Image capture

1. Create a new xubuntu machine on the 480 network, this will be the machine that gets its image captured

2. Create a new image in the fog web gui (Image Type: Multiple Partition Image) 
![image](https://github.com/ryanm292002/SEC480/assets/71150667/78dd9f29-944e-4ce6-87f4-802d90e56e12)

3. With newly created xubuntu machine boot into bios and boot from network, should give boot into fog, use quick registration method

4. Go into gui and confirm the host was captured:
![image](https://github.com/ryanm292002/SEC480/assets/71150667/0de0cf06-36b5-4b9d-b006-5e8d293ea8ec)

5. Configure the host with the image created in step 2:
![image](https://github.com/ryanm292002/SEC480/assets/71150667/8bdbc127-0c0d-4f3c-92de-9680d475e9a2)

6. Boot back into the xubuntu-capture mahine bios, boot from network again, we can see the partcloner actually grabbing the partition and will upload it to the fog server
![image](https://github.com/ryanm292002/SEC480/assets/71150667/372734cc-416a-4a91-bad4-308ecbdf1b8d)
<br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/2dee5d3f-3e06-4dd9-af7e-4c4597371597)


Test and deploy the image

1. Create a new ubuntu based vm to try to deploy the xubuntu image on <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/2f805820-6913-4591-a92d-ed69ccd2cf50)

2. Boot into bios and go to the boot menu, choose deploy image option, this will deploy the image created from the fog server to the new machine <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/35ee01e2-525d-4532-8988-e7a6c6009e03)

3. Deploy the image to the new machine, make sure to test the deployment actually worked
![image](https://github.com/ryanm292002/SEC480/assets/71150667/f88e5202-9af7-4ee4-86e5-ac8826faa247)







