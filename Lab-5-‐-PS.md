# Licensing Vcenter

- Followed Instructions provided in lab
- Once VMware academic account created, can be requested from: https://itacademy[.]vmware.com/catalog?pagename=Software-Licenses-Repository
- Go into vsphere >> administration >> licensing, apply vSphere license to exit host and venter license to vcenter



# VSCODE // Powershell module setup
- Install Vscode from browser

- Setup module directory: <br>
![image](https://github.com/ryanm292002/SEC480/assets/71150667/920dc12d-de3f-4b79-b407-af64b847109d)

- In powershell within the newly created structure run: <br>
`New-ModuleManifest -Path ./480-Utils.psd1 -Author 'ryanm292002' -CompanyName 'RyanM' -RootModule '480-Utils.psm1' -Description 'vSphere automation module for DevOps'`


Useful commands contained in this module
`480Banner`
`480Connect [-server]`
`Get-480Config [-config_path]`
`Select-480BaseVMFolder`
`Select-480BaseVM [-folder]`
`Select-480Snapshot [-vm]`
`New-480SnapshotFrom-Name [-vmName]```
`Set-480NetworkAdapters [-vname (VM Name) `
`480Cloner [-config_path]`
`480PowerToggle [-vname (VM Name)] [-powerAction ("On"/"Off")]`

