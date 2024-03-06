# Milestone 6 - Blue Network and vyos Provisioning with Ansible

# Adding two new functions to the cloning script

- please note chatgpt was utilized for the get-ip function, specifically for the guest.ipaddress line, updated code here [milestone6code](https://github.com/ryanm292002/SEC480/blob/main/480-utils.psm1)
- Overall adding these two new functions wasnt too bad as I could essentially just go off what I had in milestone 5 and just used the proper cmdlets to meet the deliverable

Screenshot of the code:
![image](https://github.com/ryanm292002/SEC480/assets/71150667/bd62ad18-1f0e-4d48-a496-3e4aab46e1be)


# Creating a VYOS VM  (Utilized video from Milestone 1 document)

- My main firewall is pfsense, had to create a new vyos vm and set it up

1. Grab vyos ISO from folder, create new VM on the esxi host client, settings in screenshot below, USE THIN PROVISIONING AS ALWAYS
![image](https://github.com/ryanm292002/SEC480/assets/71150667/c6e1a32c-f691-4823-929f-dc645ff32710)

2. Power on vm, login with default vyos creds

3. run `install image` , go through basic default installation of vyos
- yes
- enter
- yes
- enter
- yes
- vyos password 'vyosdefault'
- enter
- reboot the system

4. Before starting to clone this VM, we need to remove the hardware id (MAC address) so it dosnt clone it, two devices with the same MAC address can mess up the network
![image](https://github.com/ryanm292002/SEC480/assets/71150667/c11d1a7c-3bb6-41e3-b0fa-b4ab777bc2c5)

- `configure`
- `delete interfaces ethernet eth1 hw-id`
- `delete interfaces ethernet eth0 hw-id`
- `commit`
- `save`

5. Set address to dhcp/enable ssh listening
![image](https://github.com/ryanm292002/SEC480/assets/71150667/7556b935-766d-4f2c-9f2a-09e0e337a6ad)

6.  poweroff vm, remove the cd/rom (iso file), take the 'base' snapshot

7. with the base snapshot set, the vyos vm is now ready to be clone for the lab


![image](https://github.com/ryanm292002/SEC480/assets/71150667/eb5522c1-569d-4fab-b5c0-3504c4868053)









