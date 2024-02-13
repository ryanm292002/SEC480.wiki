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
- Poweroff all hosts in node (power off from esxi host not vcenter) >> Right click host in vcenter >> Maintenance mode >> enter maintenence mode



2. Create ou structure

3. Create vcenterldap service account
4. Create vcenter-admin AD group (add your -adm useer)
5. Join vcenter to Domain
6. Reboot vcenter appliance (this is not just power on/off VM!)
7. Copy AD cert to xubuntu-wan
8. May require DC1 reboot
9. Add new SSO Provider on vcenter (Active Directory over LDAP)
10. Need the proper “DNs” for users and groups OU’s in AD
11. Add your vcenter-admin account to SSO Users and Groups - Administrators in vcenter


 

# 4.2
