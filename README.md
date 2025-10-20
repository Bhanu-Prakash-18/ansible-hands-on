# ansible-hands-on

Practice repository for Ansible basics: ad-hoc commands, playbooks, and inventory.

## Structure
- playbooks/ - sample playbooks (localhost & managed nodes) and index.html
- inventory/ - sample hosts file
- notes/ - short Ansible notes

## Quick commands
- Check connectivity:
  ansible ansible_clients -i inventory/hosts -m ping
- Run on localhost:
  ansible-playbook playbooks/nginx-deployment.yaml
- Run on managed nodes:
  ansible-playbook -i inventory/hosts playbooks/nginx-deployment-managednodes.yaml
