# Podman

Installs [Podman][] and, optionally, [podman-compose][] to the target
host.

## Supported Operating Systems

* Debian and its descendants (Debian, Devuan, Ubuntu, ...)
* macOS (Darwin)

The role fails immediately for any other OS family.

## Role Variables

### Optional Variables

* `install_podman_compose`: (Boolean) Whether to install
  `podman-compose` in addition to Podman.  Defaults to `true` (see
  `defaults/main.yml`).  Set it to `false` (e.g. in `host_vars` or
  `group_vars`) if you don't need `podman-compose`.

  The role compares the value with `== true`, so it must be a real
  boolean.  When overriding it on the command line, pass it as JSON,
  e.g. `-e '{"install_podman_compose": false}'`; a plain
  `-e install_podman_compose=true` is a string and skips the
  installation.

## What This Role Does

### Debian and its descendants

Debian's own Podman packages tend to be outdated, so this role installs
Podman from the third-party [podman-package][] APT repository, which
provides pinned, recent Podman builds for Debian and Ubuntu.

The following tasks are executed with privilege escalation
(`become: true`):

1. Downloads the repository signing key to
   `/etc/apt/keyrings/podman-package.gpg`.
2. Adds the `podman-package` repository in deb822 format with the
   `main` (Podman and its version-pinned companion packages) and `extra`
   (newer `passt`, `crun` and `conmon`) components.  The suite is the
   target host's codename (`ansible_lsb.codename`).  On Devuan hosts,
   the codename is translated to the matching Debian release:

   | Devuan      | Debian     |
   |-------------|------------|
   | `excalibur` | `trixie`   |
   | `daedalus`  | `bookworm` |
   | `chimaera`  | `bullseye` |
   | `beowulf`   | `buster`   |
   | `ascii`     | `stretch`  |
   | `jessie`    | `jessie`   |

3. Installs the packages `podman`, `passt`, `crun` and `conmon`.
4. If `install_podman_compose` is `true` (the default), installs `pipx`
   and then installs `podman-compose` globally with `pipx`.  When
   `podman-compose` is newly installed, the
   [`podman-compose is installed`](#handlers) handler is notified.

### macOS

Installs the `podman` package, plus `podman-compose` when
`install_podman_compose` is `true` (the default), through the
`ansible.builtin.package` module, i.e. with [Homebrew][].  Homebrew must
already be installed on the target host.  The tasks don't escalate
privileges, because Homebrew should run as a normal user.  When
`podman-compose` is newly installed, the
[`podman-compose is installed`](#handlers) handler is notified.

On macOS, Podman runs containers inside a Linux virtual machine.  This
role only installs the tools.  It does not create or start the machine,
so run the following as the target user after the role has been
applied:

```sh
podman machine init
podman machine start
```

## Handlers

* `podman-compose is installed`: Prints a reminder (via the `debug`
  module) on how to make `podman compose` use `podman-compose` as its
  external compose provider.  It is notified by the `podman-compose`
  installation task on both Debian and macOS hosts.  Like any handler,
  it only runs when that task reports `changed`, i.e. on the first
  installation, and runs at the end of the play (or at
  `meta: flush_handlers`).

  The role doesn't change Podman's configuration itself.  To follow the
  reminder, either add the following to a `containers.conf` file, e.g.
  `/etc/containers/containers.conf` for all users or
  `~/.config/containers/containers.conf` for a single user (see
  `containers.conf(5)` for all locations):

  ```toml
  [engine]
  compose_providers = ["podman-compose"]
  ```

  or set the environment variable `PODMAN_COMPOSE_PROVIDER` to
  `podman-compose`.

## Dependencies

* The [community.general][] collection is required on the Ansible
  controller for the `community.general.pipx` module (used on Debian
  hosts when `install_podman_compose` is `true`, which is the
  default):

  ```sh
  ansible-galaxy collection install community.general
  ```

* Debian hosts need the `lsb-release` package so that Ansible can
  gather the `ansible_lsb` facts.
* Debian hosts need internet access to
  `https://andrewtheguy.github.io/podman-package`.

## Example Playbook

Install Podman and `podman-compose` (default behaviour):

```yaml
- hosts: container_hosts
  roles:
    - role: podman
```

Install Podman only:

```yaml
- hosts: container_hosts
  roles:
    - role: podman
      vars:
        install_podman_compose: false
```

## Limitations

* Only Debian and its descendants and macOS are supported.
* On Debian hosts, the target release must be published by the
  [podman-package][] repository.  If it isn't, `apt` fails to update
  its package lists.
* Rootless Podman configuration (e.g. `/etc/subuid` and `/etc/subgid`
  entries) and `containers.conf` / `registries.conf` customisation are
  not managed by this role.

[community.general]: https://galaxy.ansible.com/ui/repo/published/community/general/
[Homebrew]: https://brew.sh/
[Podman]: https://podman.io/
[podman-compose]: https://github.com/containers/podman-compose
[podman-package]: https://github.com/andrewtheguy/podman-package
