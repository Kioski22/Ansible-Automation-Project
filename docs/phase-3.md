# Phase 3: Inventory and first contact

## Goal
Tell Ansible who the routers are, and prove it can talk to all 3.

## What I did
- Made the project folder with a settings file (ansible.cfg) that points to the inventory
- Wrote inventory.yml: an address book with 3 routers (vyos-1, vyos-2, chr) in groups (vyos, routeros)
- Wrote group_vars/vyos.yml and group_vars/routeros.yml: shared settings for each group (how to connect, which login, which key, which router language)
- Ran a one-off command on each group: "show version" on VyOS, "/system resource print" on the CHR
- Result: SUCCESS on all 3 routers, so the VyOS rolling build works with the collection

## What went wrong
- Ansible said "unable to parse inventory". The real cause: my file was named inventory.cfg, but ansible.cfg looked for inventory.yml. The contents were fine.
- Ansible also ran the wrong version (2.20.1) because I had not activated the venv in a new login. Always activate the venv first.
- The CHR said CHANGED even though I only looked. The RouterOS command module cannot tell a look from a change.
- Harmless warnings: "falling back to paramiko" (Ansible's backup SSH helper) and "deprecation" notices (the collection authors' old code).

## Evidence
- phase3-inventory-graph.png
- phase3-adhoc-success.png


## In my own words 
- Ansible we're not able to parse inventory due to file extension mismatch  instead of inventory.cfg it seeks a file named inventory.yml which are two different things  even though the file content were fine it couldn't parse a file that basically did not exist. 
- they speak different languages that's why the need different settings for ansible to be able to speak each router of different vendors language 