# Phase 9: Health check

## Goal
-	One playbook that checks all 3 routers against the standard and says healthy or fail, instead of me logging in to look.
## What I did
- Defined 5 checks: reachable, hostname, syslog, NTP, banner. Wrote verify.yml. The VyOS play reads the config and asserts 4 conditions. The CHR play reads 5 commands in one go and asserts 6. The expected values come from the variables file. Then I broke the CHR banner on purpose to prove the check can fail.
## What went wrong
- When I added the CHR play, part of the paste was duplicated at the end of the file, and YAML failed with did not find expected '-' indicator. I looked at the file with cat -A, took a backup, deleted the 3 repeated lines, and the syntax check passed.
## Evidence
- ![VyOS health check](../screenshots/phase9-verify-vyos.png)
  - The VyOS configuration check reports both VyOS routers healthy.
- ![All-router health check](../screenshots/phase9-verify-all.png)
  - The complete health check run validates the VyOS and MikroTik routers.
- ![Intentional CHR failure](../screenshots/phase9-verify-fail.png)
  - Breaking the CHR banner makes the verify play fail at the banner assertion.
- ![Baseline repair](../screenshots/phase9-baseline-repair.png)
  - The baseline play restores the standard configuration and reports no remaining changes.
- ![Verify after repair](../screenshots/phase9-verify-fixed.png)
  - Running the health check again shows the repaired CHR and all routers are healthy.
## Limits
-  Image links to the 5 screenshots, each with one line on what to look at. Paste the YAML error text from your terminal too, if you still have it.
## In my own words
- the difference between baseline.yml and verify.yml is that baseline  verify.yml is the one that make sure that the device configuration doesn't change.
- i break something on purpose as proof that the verify.yml  can detect when a change happens.
