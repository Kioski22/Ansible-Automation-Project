# Phase 2: Give Ansible its own login on each router

## Goal
Give Ansible a dedicated account on each router that logs in with a key, not a password.

## What I did
- Created a key pair on ansible-ctl (ed25519). The private half stays on the control node, the public half goes on the routers.
- VyOS-1 and VyOS-2: created the account "ansible" and added the public key.
- MikroTik CHR: copied the public key file to the router, created a group with limited rights, created the account "ansible", imported the key.
- Locked the CHR account so it only works from the control node (10.0.100.11).
- Tested: ssh from ansible-ctl into all 3 routers with no password prompt.

## What went wrong
- Nothing major in this phase.
- Difference I noticed: VyOS takes the key as typed text, but RouterOS only imports it from a file stored on the router.

## Still open
- VyOS cannot restrict an account to one source IP by itself. It needs a firewall rule. Postponed until the verify playbook exists, so I can check I haven't locked myself out.


## In my own words
1. why did i  put the public key on the routers , and the private key stays on the ansible-ctl ? 
  - when the ansible control node initiates a ssh connection to one of the routers or  to the routers  it checks if theres an authorized public key configured on the device  and it sends a auth challenge   then the control node uses its private key  to produce a signature by then the router will verify  that signature using the public key if it succeeds the auth is accepted thats why when the control node tries to connect to a device  no password is asked 
2. Why does it matter that the CHR account only works from one IP address?
  - it is to ensure that the router's configuration will not be compromised by some rogue device 