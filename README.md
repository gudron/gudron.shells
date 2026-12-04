gudron.shells
=============

Ansible role for install operation system shell's

Role Variables
--------------

### Public variables

  * `to_install: list`
    List of shells to install (and validate as supported).

    Currently supported (as applicable per OS): `bash`, `dash`, `ash`,
    `fish`, `zsh`, `sh`, `true`, `false`. Requesting a shell that is missing
    from the catalog of the target OS fails with an explicit error
    listing the supported shells.

  Full example: [defaults/main.yml](defaults/main.yml).

### Internal variables

  * `shells_installer_catalog: dict`
    Per-OS catalog of supported shells, defined in `vars/<OS>.yml`.
    Each entry has the following schema:
      * `bin_path: str` — absolute path of the shell binary
        (mandatory);
      * `package_name: str` — name of the package providing the shell.
        Optional: entries without `package_name` describe shells
        provided by the base system (service shells `true`/`false`,
        busybox shells `ash`/`sh`/`dash` on Alpine); for them the role
        performs no package installation and no repository setup;
      * `repository_name: str` — repository description required only
        when the package is not available in the default repositories
        (e.g. `ash` and `fish` from the Ubuntu universe component); the
        repository is added via the OS-specific module in
        `add_repository_module`.

  * `add_repository_module: str`
    Module used to add a `repository_name` repository
    (`apt_repository` on Debian/Ubuntu, `apk` on Alpine, `opkg` on
    other Linux distributions).

  * `ubuntu_mirror: str` (Ubuntu only)
    Mirror URL used in `repository_name` records; resolves to
    `ports.ubuntu.com` on non-x86 architectures.

Distribution-specific catalog deviations:

  * Ubuntu: the `fish` package lives in the universe component, so its
    catalog entry carries a `repository_name` enabling universe.
  * Ubuntu 26.04: the `ash` package does not exist in the 26.04
    repositories, so the `ash` entry maps to the `dash` package (the
    direct descendant of the original ash) with `bin_path: /bin/dash`.
    On older Ubuntu releases `ash` is installed from the universe
    component.

After installation every package-backed shell (an entry with
`package_name`) is registered in `/etc/shells`: the role
idempotently ensures the entry `bin_path` is present in the file.
Shells provided by the base system (entries without `package_name`)
are not subject to this registration.

Shells that are preinstalled in the base OS (for example, `bash` on
minimal Ubuntu/Debian installations) are handled idempotently: the
installation goes through `ansible.builtin.package` with
`state: present`, so an already installed shell is a no-op.

Supported platforms
-------------------

The role is automatically tested with Molecule (docker driver) on the
following platforms:

  * Ubuntu 24.04, 26.04
  * Debian 12, 13

Legacy platforms still listed in `meta/main.yml` (Ubuntu 16.04/18.04,
Debian 8/9, Alpine 3.11) are end-of-life and are no longer covered by
automated tests.

The `Alpine` and `OtherLinux` catalogs are maintained but not covered
by the molecule matrix: entries for these platforms are verified
statically (lint) only.

Instalation
-----------

Add **gudron.shells** role to your *requirements* file.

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
