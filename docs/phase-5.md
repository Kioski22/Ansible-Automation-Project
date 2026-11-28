# Phase 5: Backup playbook

## Goal
- Save each router’s settings into a dated folder on ansible-ctl

## What I did
- created a new playbook file for backing up configs
- ran the playbook file 
- checked for secrets (sensitive-looking words)

## What went wrong
- Nothing broke in this phase.
- Why would I keep Ansible backups when Oxidized already backs up the routers

## Evidence
- ![Router configuration backups](../screenshots/phase5-backups.png)
  - The backup directory contains dated folders and separate configuration files for each router.

## In my own words

- it is to actively check for changes before pushing any new changes as per oxidized it check for changes every after polling 
- Backups can hold more than passwords: hashed passwords, SNMP settings, public keys, and your internal IP layout. Even hashed passwords can be cracked.
- Git remembers everything. If you push a secret and delete it later, it’s still in the history.

Why must backups/ never go to GitHub?
- it is surrounded by bots that constantly search for private things such as secrets, password, and api 
pushing your backups might put your network at risk. 
