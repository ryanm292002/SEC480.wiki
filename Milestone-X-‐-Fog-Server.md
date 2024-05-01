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




