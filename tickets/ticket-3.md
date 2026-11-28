## Symptom
- The baseline recap reports CHR as changed on consecutive runs.
- ![Ticket 3 baseline run 1](../screenshots/ticket3-run1.png)
- ![Ticket 3 baseline run 2](../screenshots/ticket3-run2.png)

## Scope
the baseline recap and the verify recap pointst to CHR 

## What I checked
i checked the baseline.yml 

## Root cause
 - The router's line gets trimmed when it is read, but the expected text kept its space, so the comparison never matched.

 - and i also found a trailing whitespace in banner_text variable  that's why this returns true 
 ('note: ' ~ banner_text) not in note_now.stdout[0]

## Fix
- I corrected my original Ansible condition by using note_now.stdout[0] instead of stdout_lines[0] with map('trim'). I also used ChatGPT's assistance to identify my lack of understanding of Jinja filters, particularly the trim filter, which helped me resolve the trailing whitespace issue and achieve idempotency. 
- but i forget about the white space comming from the all routers variable and with the initial fix  the tight guard for alterations becomes loose so i reverted back the guard  then removed the trailing whitespace in the all routers file. 
- with the first fix i silenced the noice but the problem is still there until iapply the second fix.

## How I verified
 - i verified with debug banner conditions written by chatgpt which helped me to identify the trailing whitespace 
 - rerun the baseline.yml 

## Prevention
**In the playbook**
1. **Pre-flight check.** I added a check the variables at the top of `baseline.yml`. It stops the playbook if banner_text is empty, or starts or ends with a space. I tested it by putting a space back on purpose in all_routers.yml, and it failed with banner_text is empty or has a space at the start or end before any router was touched.
   ![pre-flight fail](../screenshots/ticket3-preflight-fail.png)
2. **Run `verify.yml` after every change to the variables**, because the health check was what noticed the problem in this ticket.
3. **Writer and guard use the same value**, because the first fix trimmed only in the guard, so the command still sent the space to the router. That hid the problem.

**In the process**
- One blameless line about documenting variable changes.

**Known limit**
- The pre-flight only checksbanner_text. It would not catch a space in syslog_server or in an NTP server name.