# Milestone 6 - Blue Network and vyos Provisioning with Ansible

# Deliverable 1 Adding two new functions to the cloning script

- please note chatgpt was utilized for the get-ip function, specifically for the guest.ipaddress line, updated code here [milestone6code], I understand how it works, the regex of grabbing the IP with \d+\.\d+\ was something I was unfamiliar with and was struggling with. (https://github.com/ryanm292002/SEC480/blob/main/480-utils.psm1)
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

configuration lines:
vyos@vyos# delete interfaces ethernet eth0 address dhcp   <br>
[edit]
vyos@vyos# set protocols static route 0.0.0.0/0 next-hop 192.168.7.250 <br>
[edit]
vyos@vyos# set interfaces ethernet eth0 description 480-wan <br>
[edit]
vyos@vyos# set system name-server 192.168.4.4 <br>
[edit]
vyos@vyos# set system name-server 192.168.5.5 <br>
[edit]
vyos@vyos# delete system name-server 192.168.5.5 <br>
[edit]
vyos@vyos# set system name-server 192.168.4.5 <br>
[edit]
vyos@vyos# set service dns forwarding listen-address 10.0.17.2 <br>
[edit]
vyos@vyos# set service dns forwarding allow-from 10.0.17.0/24 <br>
[edit]
vyos@vyos# set service dns forwarding system <br>
[edit]
vyos@vyos# set nat source rule 10 source address 10.0.17.0/24 <br>
[edit]
vyos@vyos# set nat source rule 10 outbound-interface eth0 <br>
[edit]
vyos@vyos# set nat source rule 10 translation address masquerade <br>
[edit]
vyos@vyos# set system host-name blue1-fw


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


# Deliverable 2  Create a clone of the vyos base image called 'blue1-fw'
- just utilized my 480clonner function, was quick and easy to create the clone of vyos.base <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/c80120f9-28ac-426a-97d7-5069f9eee5e8)



# Deliverable 3.  Create a utility function within 480-utils.ps1 that will start a VM by name

- I had a poweron option within my cloning function, really all I had to do was cut the code and paste it into a function called 'powervm', and also add an option to power off. Also just lists the VMs out so the user knows what they have to choose from. <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/e56d1201-e665-4c12-9a33-5bc4c393ba70)


# Deliverable 4. Create a utility function called Set-Network within 480-utils.ps1 that sets a virtual machine network adapter to the network of your choice. 
- https://developer.vmware.com/docs/powercli/latest/vmware.vimautomation.core/commands/set-networkadapter/
- Utilized reccomended cmdlets to 1. List the VMS, 2. List the adapters on the VM, 3. list the available networks to assign to, 4. Set the network adapter with chosen network.
- Overall this function was a little challenging since I had to research what was required for the set-networkadapter cmdlet, the interface you want to change, aswell as the network you want to change it to is required.

![image](https://github.com/ryanm292002/SEC480/assets/71150667/90b21d5a-6e52-42bd-9e7e-b4aa65a1c1a6)


# Deliverable 5 : setting up ansible and running an ansible ping
- on the vyos base machine there should be 2 network adapters, put eth0 to 480wan and eth1 to the new blue network

link to ansible code [Ansible Code](https://github.com/ryanm292002/SEC480/tree/main/ansible)

- Create a snapshot of blue1-fw before running ansible stuff to revert back when doing the demo

- Make sure to set network adapter 1 to 480-wan and have it to dhcp to test the ansible ping aswell as to test running the playbook changing the IP to .200

- ansible ping:
`ansible vyos -m ping -i inventories/fw-blue1-vars.txt --user vyos --ask-pass`

- ansible playbook, the documentation didnt lie this was pretty challenging, first when on the 3rd task booting the configuration from the config.boot.j2, it simply couldnt find the file, even when I specified the exact location, ended up having to make a templates folder so it was ansible/templates/files/vyos/config.boot.j2 (config file) and it finally worked, also had to change the network variable in the playbook file to 'lan' since thats what the boot file was calling.

- running ansible play book
`ansible-playbook -i inventories/fw-blue1-vars.txt --user vyos --ask-pass vyos-config.yaml`

- blue1-fw-vars.txt = file that has variables that gets called back to in the playbook
- .yaml/.yml = play book files






















