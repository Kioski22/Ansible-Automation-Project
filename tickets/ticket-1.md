# Ticket 1 (easy): incomplete morning facts report

## Symptom
- NOC shift lead states “one router didn’t come back in the morning facts report”  and i saw failed authentication on CHR
## Scope
- only the chr 
## What I checked (in order)
- ran the playbook to verify the issue one router failed
- indentify which router is throwing out an issue - chr
- read the error block carefully  and it is pointing to a failed authentication
- Logged in manually to the failing router with the key. It worked, so the router, network and key are fine.
- i checked the  ansible-inventory --host of chr and noticed that the ansible_user contains the wrong username by comparing it to the log in credentials i used in the manual ssh log in i tested. 

## Root cause
 - The ansible_user in group_vars/routeros.yml was misspelled (ansbile)

## Fix
- changed the ansible_user  to the right username 
## How I verified
- reran the playbook, PLAY RECAP showed failed=0 on all 3 routers
## Prevention 
- Keep the playbook files in Git, so a change shows up as a before/after difference you can review.
- After any edit, run ansible-inventory --host <router> to check the values
- A tiny test run on one router first (--limit) before running all
