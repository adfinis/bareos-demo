Bareos Demo
---

## Introduction
Bareos demo environment to show how Adfinis manages Bareos with their own Ansible Collection `adfinis.bareos`.

This environment was used during a [Bareos Expert Circle](https://www.bareos.com/meet/) in December 2026.

More details can be found in the README of the Ansible Collection itself: https://github.com/adfinis/ansible-collection-bareos

### System overview
Bareos Director:
* expert-circle-alicea (Including Bareos WebUI)

Bareos Storage Daemons:
* expert-circle-boba
* expert-circle-bobb

Bareos File Daemons (Clients):
* expert-circle-claraa 
* expert-circle-clarab 
* expert-circle-daniela (MariaDB)
* expert-circle-danielb (MariaDB)
* expert-circle-emiliaa (PostgreSQL)
* expert-circle-emiliab (PostgreSQL)

The file `inventory` gives a better overview regarding the host grouping and hierarchy. 

## Get started

### Ansible
The Ansible Collection requires `ansible-core >= 2.15`. On newer distros you should be fine, but for example on Debian 12 the Ansible version is too old.

A newer version of Ansible can be installed in a [Python venv](https://docs.python.org/3/library/venv.html) like this:
```bash
python3 -m venv </path/to/venv>
source </path/to/venv>/bin/activate
pip install requirements.txt
```
### Ansible Galaxy
The Ansible Collection `adfinis.bareos` and other requirements can be installed from the `requirements.yml` file like this:
```bash
ansible-galaxy install -r requirements.yml
```
### Example Playbook
The repo features an example `playbook.yml` which highlights how the individual Ansible Roles of the Collection can be used. The playbook features different tags to call specific parts individually.
```bash
# call the role adfinis.bareos.bareos_repository to configure the Bareos repository on all machines
ansible-playbook playbook.yml -i inventory --tags repository --check --diff
```

Instead of this example playbook, the Collection `adfinis.bareos` also includes dedicated playbooks to call individual Roles like this:
```bash
# call the role adfinis.bareos.bareos_dir directly with the playbook packaged in the ansible collection
ansible-playbook adfinis.bareos.bareos_dir_role -i inventory --check --diff
```
