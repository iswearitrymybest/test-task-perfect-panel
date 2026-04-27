# Commands to run playbook

```bash
ansible-galaxy collection install -r requirments.yml
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
```

# Commands to interact with secrets (ansible-vault)

```bash
ansible-vault encrypt vars/vault.yml
ansible-vault edit vars/vault.yml
```

Ansible-vault password: `123456`