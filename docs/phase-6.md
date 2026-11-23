# Phase 6: Baseline push

## Goal 
 - all 3 routers follow one standard: hostname, syslog to 10.0.100.10, NTP, pre-login banner.
## What I did
 - surveyed all 3 routers, chose the standard, wrote a VyOS play and a RouterOS play, ran a dry run, took a backup, then Run 1 and Run 2.
## What went wrong
- A leftover <NTP server> blank was caught by reading the file, because the syntax check didn't catch it.
-  The dry run crashed with 'dict' has no attribute 'stdout'. Fix: check_mode: false on the 3 read tasks.
- Run 2 showed changed on VyOS even though nothing needed changing. The command list was empty ("commands": []), the router's compare saved said no changes, and the cause was how save: true is checked. Fix: a separate save task that runs only when something changed.
## Evidence
- phase6-check-diff.png
- phase6-run1.png
- phase6-run2.png
- phase6-banner-vyos.png

## Limits: CHR NTP status is waiting (no internet), and the new save task has only been skipped so far, never run for a real change.


## In my own words
- idempotent means repeating the first command without changing the outcome it  and router 2 proves it when it print the same output at the first command when it is run 
- routeros an vyos needs different approach because they're different routers from different vendors and they have restraints of their own for example routeros always thought everytime you run a task even it is to survey the router for info it marks it as a change so what i did The "when:" guard and the read task are the key pieces.