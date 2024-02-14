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


 

# 4.2
