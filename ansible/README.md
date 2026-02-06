
## Ansible Config

The following folder contains the ansible configurations and implementation. The following folders contains inventory and playbooks.
The inventory folder contains the configurations of the `servers` of which ansible would be able to access and run the scripts written,
in the playbook folder.

The playbook folder contains scripts that executes a task that is able install and setup applications or programs implemented. These are the 
following implementation as listed below:
- ping (Pinging to check if the host is able to communicate with the servers)
- setup_server (Installs the required packages that is needed to run and deploy docker swarm)
- docker_permission_fix (Fixed the permission issues for newly installed docker,
  to run docker commands without the usage of sudo)
- docker_swarm (Changes UFW permission if enabled, creates docker managers and joins managers and workers to the docker swarm)
- portainer_deploy (Deploys portainer on the following server)
- swarmpit_deploy (Deploys swarmpit application on the following server. Will not work for latest version of docker-compose)