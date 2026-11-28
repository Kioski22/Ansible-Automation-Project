# Phase 8: Ansible Vault

## Goal
- 	Learn to keep secrets encrypted, so a project can be shared or put on GitHub without exposing them.
## What I did
- Created a vault password file outside the project (~/.vault_pass, permissions 600). Pointed ansible.cfg at it. Created group_vars/all/vault.yml with ansible-vault create, and put one placeholder secret inside. Proved it with vault-test.yml, which checks the secret loaded without printing it. Ran baseline.yml again to confirm nothing broke. Added the key file names to .gitignore.

## What went wrong
-  Nothing failed in this phase. Say that honestly, in one line. You can add that you started in the home folder and needed the venv and project folder for the later steps.
## Evidence
- ![Encrypted vault file](../screenshots/phase8-encrypted-file.png)
  - The encrypted vault file is shown in Vault format, with the contents hidden behind `$ANSIBLE_VAULT`.
- ![Vault password excluded with gitignore](../screenshots/phase8-gitignore.png)
  - The `.gitignore` settings exclude the backups, reports, vault password, and vault file paths.
- ![Vault password file permissions](../screenshots/phase8-vault-pass-perms.png)
  - The password file outside the project has `600` permissions and is owned by the current user.
- ![Vault test playbook](../screenshots/phase8-vault-test.png)
  - The vault test playbook loads the secret successfully without printing it.
## Limits
 - 	The secret is a placeholder. My routers log in with SSH keys, so there is no real password to protect yet. A real use would be an SNMP community or an API token. The key file is plain text in the lab. In a team it would come from a prompt or a secrets manager. If the vault password is lost, the encrypted file can't be recovered.
## In my own words
- ansible vault is a feature of ansible that allows the user to encrypt sensitive information like device configuration secrets,api keys, ssh creds , it is safe to commit the locked data (vault.yml)  not commiting the vault pass itself because that would be way too risky and prone to bots on github.
- i did not put the key file inside the project folder to mitigate the risk of it being committed online even though there's gitignore present 
