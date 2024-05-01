# Prep

1. Create rocky vm with below specs
- 2 CPU, 2GB RAM, and add a 2nd hard disk drive in the VM options 
- Install OpenSSH Server, disable ipv6 (do this in nmtui)
- Use prep script from m4

2. Power down, remove iso, snapshot "FOG base"

3. Create linked clone using powercli cloner script to create a rocky base call it "FOG"

# Fog Installation

