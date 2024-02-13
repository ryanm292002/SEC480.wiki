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
