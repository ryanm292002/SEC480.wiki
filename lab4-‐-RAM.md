# 4.1 Setting up Active Directory LDAP
1. Setup AD certificate via PowerShell (get ldap up and running) <br>
`Get-WindowsFeature -Name AD-Certificate` <br>
`Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools`

![image](https://github.com/ryanm292002/SEC480/assets/71150667/95e94af4-5261-471c-ab0d-3849b8406ec1)

`Install-AdcsCertificationAuthority ``
  `-CAType EnterpriseRootCa ``
  `-CryptoProviderName "RSA#Microsoft Software Key Storage Provider" ``
  `-KeyLength 2048 ``
  `-HashAlgorithmName SHA512 ``
  `-ValidityPeriod Years ``
  `-ValidityPeriodUnits 3`

- Verify the certificate works (open in dc1)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/5abb5bc0-ded6-4e9d-b5a1-6c7f84f9e4bd)

 

# 4.2
