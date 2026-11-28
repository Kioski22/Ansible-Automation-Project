# Phase 7: Variables

## Goal 
- Stop typing the same values in several places. Keep the syslog IP, NTP servers and banner text in one variables file, so one edit changes every router.
## What I did
Created group_vars/all_routers.yml with syslog_server, ntp_servers and banner_text. Used them in the VyOS play, with a loop for the three NTP servers. Used banner_text in the CHR banner task, with a stricter guard that compares the whole line. Ran the playbook after each change, and every run stayed at changed=0.
## What went wrong
1) I left a test word (wowowo) in the guard. It would have made the banner task run on every run, and I caught it in a screenshot. 
2) The CHR read task failed twice with command timeout triggered. Adding +cet512w to the CHR username in group_vars/routeros.yml fixed it. The most likely cause is RouterOS wrapping long lines, but I never reproduced the failure after removing the suffix.

## Evidence
![final run](screenshots/phase7-final-run.png)

## Limits
- The CHR still adds only time1, typed in the playbook, and does not use the list. The routers' roles are not built (a possible next improvement). The group_vars files live on the VM and get copied to the PC repo in Phase 10.

## In my own words

1. having ansible fill up the placeholders in the baseline.yml in a centralized variables file so that it can easily pull it from there instead of having to type the same values in several places. 
2. the loop goes through the typed  servers in the all router until its nothing more to loop through. 