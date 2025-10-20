# Ansible Basics — Notes

## Ways to run Ansible
- Ad-hoc commands (one-liners)
- Playbooks (YAML for repeatable automation)

## Common ad-hoc examples
ansible localhost -m command -a "ls -l"
ansible ansible_clients -m ping -i inventory/hosts

## Playbook examples
ansible-playbook playbooks/nginx-deployment.yaml
ansible-playbook -i inventory/hosts playbooks/nginx-deployment-managednodes.yaml
