# Phase 4: Facts report (read only)

## Goal
Ask every router about itself (version, hostname, uptime) without changing anything.

## What I did
- Wrote playbooks/facts.yml with 2 plays: one for the VyOS group, one for the RouterOS group
- Each play types a few "show" commands, keeps the answers in a box (register), and saves them to one text file per router on ansible-ctl (delegate_to: localhost)
- Result: reports/vyos-1.txt, vyos-2.txt, chr.txt

## What went wrong
- Nothing broke in this phase.
- Noticed: the CHR task needed changed_when: false, otherwise RouterOS reports "changed" even for a read-only look.

## Evidence
- ![Facts report files](../screenshots/phase4-facts-report.png)
  - The report files are saved on ansible-ctl and contain the VyOS version, hostname, uptime, and system information.
- ![Facts play recap](../screenshots/phase4-play-recap.png)
  - The play recap shows both the VyOS and MikroTik facts plays completing without failures.

## In my own words
Why does the file have two plays instead of one?
- due to the fact that im running two different router vendor  and the languages that the router from that vendor speaks differently from each other  the commands are not the same from the way they were structured to be typed in the cli of the routers.

What would happen if I removed delegate_to: localhost? 
- it would possibly save the file in the router not in the control node (turns out i was wrong haha) 
