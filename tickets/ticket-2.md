
## Symptom
TICKET 2 (medium)

Reported by: Security audit team
Priority: Medium

- Our scan found that one device in the lab shows login banner wording that is not our standard. But the Ansible baseline playbook was run and it reported no changes needed. Please find out why the playbook did not catch it, and fix it properly.




## Scope
 - on CHR  the login banner is "Authorized access only. Changes are optional."


## What I checked Root cause
- 1st i checked the the routers to see who has their configuration changed far from the standard

- (in a real noc environment i would check just to verify if the change was not really documented)

- 2nd. inspected the  baseline.yml to see what was changed but  my unfamilarity with the syntax got me to be resourceful so i used an ai to explain the task "Write the banner if it is missing" and found out that  the task is looking if the show-at-cli-login: yes and  'Authorized access only' is not in  note_now  but it appears in note_now so it skips setting the login note to the standard login note.

- the guard only looked for the start of the text (Authorized access only), so the changed ending passed the test. That is the "module behavior" skill this ticket is about. Say it as plainly as that in the Root cause section.


## Fix 
- so the fix is making the "when:" of the task  look for the desired  login note in the note_now if it didnt appear then execute the command when: "'Authorized access only. All changes must be documented.' not in note_now.stdout[0]"

## How I verified 
- i re run the baseline.yml and the checked the recap if the chr part have changed 

TASK [Write the banner if it is missing] *******************************************************************************
changed: [chr]

PLAY RECAP *************************************************************************************************************
chr                        : ok=4    changed=1    unreachable=0    failed=0    skipped=2    rescued=0    ignored=0
vyos-1                     : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0
vyos-2                     : ok=1    changed=0    unreachable=0    failed=0    skipped=1    rescued=0    ignored=0

## Prevention.

- ensure that the authorized users only could access the network room / cabinet 
- raise the issue of an undocumented change of the login note that was totally against the standard note so an internal investigation could happen so that the likeliness of this happening again is unlikely but make it professional so that it won't make a workplace quarrel 
