# Phase 1: Build the control node

## Goal
 Build one Linux server computer in vmware (ansible-ctl) that can give orders to all 3 routers 

 ## What i did
 - Created a VM in VMware with ubuntu server 
 - Gave it 2 network cards NAT (NIC that connects to the internet through my pc) and LAB-MON (Lab monitoring) (to the routers)
 - set fixed address on the LAB-mon card : 10.0.100.11
 - added routes so it an reach the router loopbacks 1.1.1.1 , 2.2.2.2 , 3.3.3.3  in the ubuntu server 
 -  Installed Ansible inside a virtual environment (a private toolbox for this project)
 - Checked the 3 router "drivers" (collections): vyos.vyos, community.routeros, ansible.netcommon
 ## What went wrong
 - The VMware wizard only offered Host-only, NAT or Bridged. I fixed it by choosing NAT and adding a second card on LAB-MON afterwards.
 - The network file broke because one line was indented wrongly.
 - Nano said "no such file" because I left out the "/" at the start of /etc/netplan.

 ## Evidence
 
 - phase1-ansible-version.png
 
 ## in my own words

 - the VM needed two NICs which to allow the server to communicate with the virtual network with router (labmon) while also being able to communicate and download applications using the NAT interface Ubuntu also blocks installing Python packages system-wide, so the venv isn’t just cleaner, it’s the way that works.

 - ansible uses a "private toolbox" or "Venv" so it doesn't affect the computer's shared python installation  it basically isolates the python packages for this project from other python projects. 

