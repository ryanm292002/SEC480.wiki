# 4.1 Setting up Active Directory LDAP
1. Setup AD certificate via PowerShell (get ldap up and running) <br>
`Get-WindowsFeature -Name AD-Certificate` <br>
`Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`

![image](https://github.com/ryanm292002/SEC480/assets/71150667/95e94af4-5261-471c-ab0d-3849b8406ec1)

`Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 3`

- Verify the certificate works (open in dc1)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/5abb5bc0-ded6-4e9d-b5a1-6c7f84f9e4bd)
- Second Verification
`netstat -ano | findstr 636`


2. Go to administrative area of vsphere client >> Single Sign on Section
![image](https://github.com/ryanm292002/SEC480/assets/71150667/2dafb6ef-1d0b-41ff-9c12-1826bec6d6e1)


3. Join the vsphere client to domain (ryan.local)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/dd29115b-0980-41cb-832d-dd57cc001bdb)]

4. Reboot Node (CLI)
(https://portal.nutanix.com/page/documents/details?targetId=vSphere-Admin6-AOS-v6_7:vsp-node-restart-vsphere6-t.html)
- Administration >> deployment >> system configuration >> reboot node


5. Create ou structure (ad users groups on dc1)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/94038440-4ac8-49b4-a240-cc7206a35496)

6. Create vcenterldap service account (this will be the account that binds to vcenter sso)

7. Create vcenter-admin AD group (add your -adm user) this is the group that will bind to vcenter, if the user is inside the group they will be able to login

8. Copy AD cert to xubuntu-wan (get the cert with the following command)
`openssl s_client -connect dc1.ryan.local:636 -showcerts`

9. Add new SSO Identity source Provider on vcenter (Active Directory over LDAP)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/54c2ae77-67f9-453a-bfc2-a20dbe951e9c)


10. Need the proper “DNs” for users and groups OU’s in AD (configure properly, add cert taken from dc1)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/3718b919-9fc9-4382-9653-21a622fa2fb7)


11. Add your vcenter-admin account to SSO Users and Groups - Administrators in vcenter (added the vcenter-admins group from step 7 above)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/89178fda-a392-4bf4-959a-778069d39352)


# 4.2 Creating first clone

`Follow Xubuntu dependencies for Powercli and Ansible on xubuntu-wan`
`https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies`
`Powercli to clone DC1 to make a server2019 base VM`
`https://greenmountaincyber.com/docs/topics/vmware/powercli/extracting-snapshots`
`Repeat steps used for DC1 to make vyos and xubuntu base vms`

1. After installing dependecies linked above, should be able to run powershell front xubuntu terminal, set vcenter variable to domain name
![image](https://github.com/ryanm292002/SEC480/assets/71150667/03b19160-1f59-44eb-b09b-66b5846c116a)

2. Connect to vcenter with newly created variable
`Connect-VIServer -Server $vcenter`

![image](https://github.com/ryanm292002/SEC480/assets/71150667/eab1655c-6aa7-4416-bfc2-7405de31f1fe)

3. Quick check of what vms are in vcenter
`get-vm`

![image](https://github.com/ryanm292002/SEC480/assets/71150667/07312d5e-691e-4ee9-a68a-280d6f488787)

4. Set variable to dc1 from get-vm check
`$vm = get-vm -Name dc1`

![image](https://github.com/ryanm292002/SEC480/assets/71150667/8d8930e9-b937-4ad1-ac3d-e4ef233b9664)

5. Create snapshot variable and capture snapshot using $vm variable
`$snapshot = Get-Snapshot -VM $vm -Name "Base"`
![image](https://github.com/ryanm292002/SEC480/assets/71150667/1f275950-358d-4e9d-ae3d-70f047c51fc3)

6. Check vmhost // create vmhost variable
![image](https://github.com/ryanm292002/SEC480/assets/71150667/c8b5588f-b371-432a-ac3a-bdef7312948c)

`Get-VMhost`

7. Create data store variable: <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/afdf7d94-8ccc-4a70-8e03-1865e23f55cb)

8. Create linked clone variable <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/5ec05a6b-fade-446a-bf05-059903778c40)

9. Create a new linked clone, once the linked clone is made you can create new base VMS <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/32dca189-ea20-44c2-a987-f8fd04e460e5)

![image](https://github.com/ryanm292002/SEC480/assets/71150667/be9a3fce-15cc-4f73-a9d5-466f8f7d9c31)


10. Take a snapshot of the base VM <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/e6f328af-ed0a-44e1-b638-dca85fd075db)

11. Remove the linked clone <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/5326e7b4-b8fd-4985-852c-d5490d76c090)

# 4.3 Ubuntu-LinkedClone

1. Create 2 new vmware folders (prod, base VM)

2. Prepare ubuntu-server iso 
- Download from: (https://ubuntu.com/download/server)

3. Follow instructions to setup the VM correctly.
https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/

4. During installation, create rangeuser <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/6fe99468-4904-43b0-9118-133629fe1ae2)

5. Disbale ipv6
`sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1`
`sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1`
`sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1`

6. pull the following script down, then run the script, after script is done, shutdown, remove CD, take a snapshot called "base"
`wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh`

7. Run the script "clone.ps1" in the code section to easily create linked clone, create base vm based off that linked clone and then delete the linked clone
[https://github.com/ryanm292002/SEC480/blob/main/clone.ps1](https://github.com/ryanm292002/SEC480/blob/main/clone.ps1)














