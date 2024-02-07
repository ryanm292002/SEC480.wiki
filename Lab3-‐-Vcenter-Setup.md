1. In esxi, change CD/ data iso of uxbuntu wan to vcenter vsca iso

![image](https://github.com/ryanm292002/SEC480/assets/71150667/81dc5ccc-44a9-453c-927b-726e3241e2f4)


2. Mount the ISO, change to the VSCA directory in terminal, go to vsca ui installer, run the installer inside on lin64 folder
`./installer`

![image](https://github.com/ryanm292002/SEC480/assets/71150667/bc909ef0-0ad7-40db-81d8-567f0c0e91a2)

3. Stage 1, Deploy Vcenter

- Change network adapter
- Change IP, DNS, Gateway

4. Stage 2 Setup Vcenter
- Add NTP server, "pool.ntp.org"
- Create single sign on domain (just user default vsphere.local for now)
- Move on past stage 2, complete the install

5. Login to Vcenter then create a new data center
![image](https://github.com/ryanm292002/SEC480/assets/71150667/ac6f9b4a-092b-4850-8eb0-8b95a3eeb146)

![image](https://github.com/ryanm292002/SEC480/assets/71150667/18d487ea-7d2c-4866-9fa1-980a07b43d6c)

6. Add host
![image](https://github.com/ryanm292002/SEC480/assets/71150667/b3122ec2-b1ab-418f-8a76-337dce68655e)
![image](https://github.com/ryanm292002/SEC480/assets/71150667/92330350-7314-4ea4-8ce6-921e041b3848)

7. All VMs from esxi host automatically added to datacenter
![image](https://github.com/ryanm292002/SEC480/assets/71150667/da8db614-0c2b-4b37-871b-c78a7085bc33)


