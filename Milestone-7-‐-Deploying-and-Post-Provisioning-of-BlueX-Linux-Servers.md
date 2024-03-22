
# 7.1 

1. Download Rocky ISO (https://rockylinux.org/download/)

2. Go to ESXI, Upload the iso to datastore, register a new VM and create the base VM for Rocky.

3. Run the script found @ https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh

4. Sudo yum install wget

5. Wget 'https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh'

6. Create base snapshot 

# 7.2 

(Adding static route to the blue network on 480-fw)

1. Firstly my 480-fw is on pfsense so the setup is a little different.

2. Add gateway in the webconfig of pfsense: 
Systems > routing > gateways > Add+
- Lan
- Name=bluefirewallroute
- Gateway=10.0.17.200

3. Add static route
Systems > routing > static routes
- destination network = 10.0.5.0/24
- Gateway = bluefirewallroute

4. Create the new inventory file // playbook for provisioning DHCP
Playbook link:
Inventory yaml file: 




