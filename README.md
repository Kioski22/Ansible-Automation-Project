
# Ansible Network Automation (NOC lab)

A small network automation project built in a home lab. Ansible configures three routers from two vendors (VyOS and MikroTik), takes backups before changes, applies one shared standard, and runs a health check that says pass or fail. I built it to practise the daily work of a NOC / Junior Network Engineer: making the same change safely on many devices, and proving that nothing drifted.

Author: Randy M. Flores

## The lab

Everything runs in GNS3 and VMware Workstation on one Windows PC.

| Device | Role |
|---|---|
| `vyos-1`, `vyos-2` | VyOS 2026.10 rolling routers (loopbacks 1.1.1.1 and 2.2.2.2) |
| `chr` | MikroTik CHR, RouterOS 7.24.5 (loopback 3.3.3.3) |
| LibreNMS VM | Monitoring, plus Oxidized (config history) and the syslog receiver |
| `ansible-ctl` | Control node: Ubuntu Server 26.04 with Ansible core 2.21.6 in a virtual environment |

Collections used: `vyos.vyos` 6.2.0, `community.routeros` 3.23.0, `ansible.netcommon` 8.7.1.

The routers accept **SSH key login only**, using a dedicated `ansible` account. On the CHR that account is restricted to the control node's address.

## What it does

| Playbook | Purpose |
|---|---|
| `playbooks/facts.yml` | Collects facts from the routers into report files |
| `playbooks/backup.yml` | Saves a dated copy of each router's configuration before a change |
| `playbooks/baseline.yml` | Applies the standard: hostname, syslog, NTP and a login banner |
| `playbooks/verify.yml` | Health check: reads each router and says healthy or does not match the standard |
| `playbooks/vault-test.yml` | Proves the encrypted vault file loads, without printing the secret |

### How the baseline works

- **Pre-flight check first.** It stops the run if `banner_text` is empty or has a space at the start or end, before any router is touched.
- **VyOS routers** use `vyos_config`, which compares the requested lines with the running configuration and changes only what is missing. The NTP servers are applied with a loop over a list in the variables file. The config is saved only when something actually changed.
- **The MikroTik CHR** uses the `command` module, which only types commands and always reports `changed`. So the playbook follows a "look first, change only if needed" pattern: a read task, then a change task guarded by `when:`. The banner guard compares the whole line exactly.
- **Idempotent:** the first run changes what is missing, and the second run shows `changed=0` on all three routers.

![Second baseline run, changed=0](screenshots/phase6-idempotency-proof.png)

### How the health check works

`verify.yml` only reads. For each VyOS router it checks the hostname, the syslog target, the banner and all three NTP servers. For the CHR it checks the identity, the NTP client and server, the syslog target and the banner. I tested it by breaking the CHR banner on purpose and watching it fail, then repairing it with the baseline and watching it pass.

![Health check, all routers healthy](screenshots/phase9-verify-all.png)

## Standard values (one place)

The values live in `group_vars/all_routers.yml`: `syslog_server`, `ntp_servers` and `banner_text`. Changing one value there changes every router.

## How to run it

```
source ~/ansible-env/bin/activate
cd ~/Ansible-Network-Automation
ansible-playbook playbooks/backup.yml
ansible-playbook playbooks/baseline.yml --check --diff
ansible-playbook playbooks/baseline.yml
ansible-playbook playbooks/verify.yml
```

Note: `--check --diff` shows what would change. The MikroTik tasks that make changes are skipped in check mode, because that module cannot simulate commands.

## Keeping secrets safe

- `group_vars/all/vault.yml` is encrypted with Ansible Vault, so it is safe to commit.
- The vault password file (`~/.vault_pass`) lives in my home folder, **outside** the project, with permissions `600`. `.gitignore` also lists common key file names as a second layer.
- `backups/` and `reports/` are never committed, because router backups can contain hashed passwords and the network layout.
- The vault in this repo holds only a placeholder, because the routers log in with SSH keys and there is no real secret to protect yet. To run the project yourself, create your own vault file with `ansible-vault create group_vars/all/vault.yml`.

## Problems I solved

Each problem is written up as a ticket, with symptom, scope, root cause, fix and prevention:

- [Ticket 1](tickets/ticket-1.md): a misspelled variable name stopped Ansible from logging in to the CHR.
- [Ticket 2](tickets/ticket-2.md): the banner guard checked only part of the text, so an altered banner passed unnoticed.
- [Ticket 3](tickets/ticket-3.md): an invisible trailing space in a variable made every run report changes and made the health check fail. This led to the pre-flight check.

Notes for each phase are in [`docs/`](docs/).

## Lessons learned

- Always activate the virtual environment and enter the project folder first.
- A syntax check proves the file is readable, not that the values are right.
- A module can report `changed` even when it only reads, so read-only tasks need `changed_when: false`.
- Hiding a symptom is not fixing the cause: a first fix quieted the output but opened a gap, and tests showed it.
- A check should be seen failing at least once before it is trusted.
- Print the expected value next to the actual value when two things should match. Invisible differences like a trailing space only show up that way.

## Limits and next steps

- This is a lab, not production. The routers are virtual and the vault holds a placeholder.
- The CHR's NTP is configured but not synchronised, because the lab has no internet access.
- The health check reads configuration text. It does not prove the network works end to end, for example that syslog messages really arrive.
- The pre-flight check covers `banner_text` only. A next step is to check every variable the same way.
- Possible improvements: turn the baseline into Ansible roles, and restrict the VyOS `ansible` account to the control node with a firewall rule.
