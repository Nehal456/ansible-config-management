# Ansible Configuration Management Project

## Objective
Automate the setup and configuration of a Linux web server to ensure repeatability and eliminate configuration drift.

## Implementation
1. Created an Ansible `inventory.ini` targeting the localhost.
2. Authored a `setup-nginx.yml` playbook that:
   - Updates the APT package cache.
   - Installs the NGINX package.
   - Ensures the NGINX service is running and enabled on boot.
3. Executed the playbook: `ansible-playbook -i inventory.ini setup-nginx.yml -K`

## Verification & Idempotency
- Ran the playbook a second time and confirmed that Ansible reported **zero changes** (`changed=0`), proving the system was already in the desired state (Idempotency).
- Verified NGINX was running by executing `curl http://localhost`.
