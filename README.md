gudron.shells
=============

Ansible role for install operation system shell's

Role Variables
--------------

### General variables
  * `to_install: list`
    List of shell's where the environment will be prepared.

    Currently supported: `bash`, `zsh`, `ash/dash`

  Full example: [defaults/main.yml](defaults/main.yml).

Shells that are preinstalled in the base OS (for example, `bash` on
minimal Ubuntu/Debian installations) are handled idempotently: the
installation goes through `ansible.builtin.package` with
`state: present`, so an already installed shell is a no-op. A missing
`repository_name` does not break the installation — the repository
task is skipped when `repository_name` is not defined.

Supported platforms
-------------------

The role is automatically tested with Molecule (docker driver) on the
following platforms:

  * Ubuntu 24.04, 26.04
  * Debian 12, 13

Legacy platforms still listed in `meta/main.yml` (Ubuntu 16.04/18.04,
Debian 8/9, Alpine 3.11) are end-of-life and are no longer covered by
automated tests.

Instalation
-----------

Add **gudron.sudo** role to your *requirements* file.

```yaml
  - src: git@github.com:gudron/gudron.shells.git
    scm: git
    version: master
```

Install roles via **ansible-galaxy** tool.

```bash
ansible-galaxy install -p roles -r requirements.yml
```

Example Playbook
----------------

    - hosts: example_project:&example_project_stage
      any_errors_fatal: "{{ any_errors_fatal | default(true) }}"
      gather_facts: True

      roles:
        - name: gudron.shells
          vars: 
            to_install:
              - zsh
              - ash

License
-------

Apache