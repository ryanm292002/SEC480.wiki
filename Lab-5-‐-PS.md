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
`480Banner` <br>
`480Connect [-server]`  <br>
`Get-480Config [-config_path]`  <br>
`Select-480BaseVMFolder`  <br>
`Select-480BaseVM [-folder]`  <br>
`Select-480Snapshot [-vm]`  <br> 
`New-480SnapshotFrom-Name [-vmName]`  <br>
`Set-480NetworkAdapters [-vname (VM Name) `  <br>
`480Cloner [-config_path]`  <br>
`480PowerToggle [-vname (VM Name)] [-powerAction ("On"/"Off")]`

