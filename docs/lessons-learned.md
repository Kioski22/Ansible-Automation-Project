## every time you log in 
- source ~/ansible-env/bin/activate
- cd ~/Ansible-Network-Automation


## Why did Ansible say it found no routers, even though my inventory file had the right content?
 my answer : Ansible we're not able to parse inventory due to file extension mismatch  instead of inventory.cfg it seeks a file named inventory.yml which are two different things  even though the file content were fine it couldn't parse a file that basically did not exist. 

 claude's feedback : 
 - : correct. The file did not exist under the name Ansible was looking for, so the right content didn’t matter. One small precision: it’s a name mismatch, not only the extension. ansible.cfg said inventory.yml, and the file was called inventory.cfg.

Add one line to your note about the second cause you found today. You ran Ansible from the home folder, so it couldn’t see ansible.cfg. Two different mistakes gave the same symptom: “no routers found”. That’s a useful lesson, so add it to docs/lessons-learned.md


## What would happen if I removed delegate_to: localhost? 

- it would possibly save the file in the router not in the control node (turns out i was wrong)
Answer 2: close, but not quite.

What would actually happen: Ansible would try to run the file-saving step on the router, and it would most likely fail.

Why: the copy module needs a small Linux program to run on the target machine. A router isn’t a Linux computer you can drop programs on. It only accepts typed commands, which is why we use network_cli.

Analogy: you ask the delivery person to save a file on the shop’s cash register. The register can’t do that, so they come back with an error. delegate_to: localhost means “do this part at your own desk.”


## notes from the ticket 1
"When Ansible fails but a manual SSH works, compare the values Ansible holds (ansible-inventory --host) with what worked by hand."


## note phase 6 
ansible syntax checker only checks the actual syntax of your yml file and will not check the values if it make sense or not 