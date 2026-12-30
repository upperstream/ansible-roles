# Changelog

## [Unreleased][]

* Added
  * [backup](backup/README.md): New role to install backup scripts and
    manage backup configuration on target hosts with the following
    features:
    * Installs `backup.sh` and `backup.awk` scripts for rsync-based
      backups of remote hosts.
    * `backup.sh` supports command-line options (`-c`/`--config` to
      specify config file, `-h`/`--help` for usage).
    * `backup.sh` uses templating to support custom `backup_home`
      paths.
    * Optional management of `backup.conf` configuration file via
      template.
    * Optional creation of the `backup` user and group.
    * Optional cron job setup for automated backups with optional
      `config` parameter to specify alternate configuration files.
    * Optional timestamped backup of `backup.conf` before modification
      (only created if the file will actually be changed).
    * Support for custom rsync paths on remote hosts (e.g., for macOS
      with Homebrew).
    * Support for comment lines (starting with `#`) and inline comments
      in `backup.conf`.
    * Empty lines in `backup.conf` are ignored (entire file is
      processed).
  * [base](base/README.md): Add support for configuring privilege
    escalation (sudo or doas) rules on non-Windows hosts with the
    following features:
    * Provider selection (sudo or doas).
    * Single configuration file management with validation.
    * Option to backup configuration before modification.
    * Option to append rules to existing configuration or completely
      replace it.
    * Fine-grained rule configuration with support for restricting
      commands, arguments, target user, and password requirements.
  * [podman](podman/README.md): New roll install [Podman][] and
    [podman-compose].  Currently targets Debian family including Ubuntu,
    and macOS hosts.
* Changed
  * Prevent false positive signal of `changed` when checking status of:
    * [desktop](desktop/README.md):
      * Chrome
    * [development](development/README.md):
      * GitHub CLI
    * [docker_host](docker_host/README.md):
      * Docker on Debian
    * [packer](packer/README.md):
      * Packer
    * [virtualisation](virtualisation/README.md):
      * KVM
      * Vagrant
      * Update VirtualBox default version to 7.2.
      * Add error handling for VirtualBox kernel module installation.
      * Install Vagrant VirtualBox plugin when VirtualBox and Vagrant
        are installed.
  * base:
    * Following changes are added to `users_to_create`:
      * new property `password_lock` to `users_to_create`, which locks
        the user if set to `true`.
      * `append` defaults to `false`.
      * `groups` defaults to empty.
      * `ssh_key` is added to generate an SSH key for the user with the
        following options:
        * `generate` - Generata an SSH key.
        * `type` - Key type.
        * `bits` - The number of bits of the key to create.
        * `passphrase` - The passphrase of the key to generate.
        * `comment` - The comment of the key to generate.
        * `replace` - Replace the existing key with a new one.
      * `authorized_keys` is changed from a simple list to a dictionary
        with the following properties:
        * `keys` - List of SSH public key objects with optional options
          and comments for each key.
        * `exclusive` - Boolean flag to replace all authorized keys or
          add to existing ones.
      * `cron` is added to manage cron jobs and environment variables
        for the user with the following properties:
        * `jobs` - Optional list of cron jobs with scheduling fields
          (minute, hour, day, month, day_of_week) and the command to
          execute.
        * `environment_vars` - Optional list of environment variable
          assignments in the format "KEY=VALUE" to be set for cron jobs.
  * desktop: Check installation status of Vivaldi before installation.
  * development: Follow new naming convention of GCM precompiled package.
  * [dropbox](dropbox/README.md): Dropbox Desktop dependencies are
    installed.
  * packer: Update repository cache after installing HashiCorp
    repository.
  * [remote_access_server](remote_access_server/README.md): Removed
    monexistent dependency.
  * [wireguard](wireguard/README.md): Corrected the problem that an
    empty line was inserted into the configuration file everytime
    ansible-playbook is executed.

[Podman]: https://podman.io/
[podman-compose]: https://github.com/containers/podman-compose

## [20260621][]

* Added
  * [ai_stuff](ai_stuff/README.md): Add support for installation of
    [Codex CLI][].
  * ai_stuff: Add support for installing [GitHub Copilot CLI][].
  * ai_stuff: Add support for installing [opencode][].
  * [base](base/README.md): Add support for Windows hosts to set
    hostname.
  * [desktop](desktop/README.md):
    * Add support for installation of Chrome and Firebox browsers on
      Windows hosts.
    * Add support for installation of Chrome and Firefox browsers on
      Fedora host
  * desktop: Add support for installation of [Vivaldi][] browser on
    Debian hosts
  * [development](development/README.md):
    * Add support for installation of [Mise][].
    * Add support for [Beyond Compare][] on [Red Hat][] hosts.
  * [docker_host](docker_host/README.md): Add support for Docker Engine
    installation on Ubuntu host.
  * Add [dropbox](dropbox/README.md) role, which installs the [Dropbox][]
    client.  Currently Debian and Ubuntu target hosts are supported.
  * [wireguard](wireguard/README.md): Add support for installation on
    systems adopting SysV Init, such as [Devuan][] and Red Hat.
* Changed
  * Generalise role definitions between Windows hosts and other OS hosts:
    * Rename `false_for_macos` variable to `false_for_macos_and_windows`,
      which is now used for macOS hosts and Windows hosts to deny
      privilege escalation to install packages.
    * Use `ansible.builtin.package` module to install packages on
      Windows instead of `chocolatey.chocolatey.win_chocolatey` module.
  * ai_stuff: Use Homebrew package of [Gemini CLI][] on macOS hosts.
  * ai_stuff: Use official installation script for [Claude Code][].
  * ai_stuff: Charmbracelet's OpenCode is now called [Crush][].
  * [development](development/README.md): introduce `gcm_version`
    variable to specify the [Git Credential Manager][] version to
	install, which defaults to `2.7.0`.
  * [packer](packer/README.md): Update support for Fedora host.
* Fixed
  * [docker_host](docker_host/README.md): Correct package name for
    Docker on macOS.
  * [packer](packer/README.md): Corrected the GPG key URL for Debian and
    Devuan hosts.

[Claude Code]: https://docs.anthropic.com/en/docs/claude-code/overview
[Codex CLI]: https://developers.openai.com/codex/cli/ "Codex CLI"
[Crush]: https://github.com/charmbracelet/crush
  "GitHub - charmbracelet/crush: Glamourous agentic coding for all 💘"
[Devuan]: https://www.devuan.org/
[Dropbox]: https://www.dropbox.com/
[Gemini CLI]: https://github.com/google-gemini/gemini-cli
  "GitHub - google-gemini/gemini-cli: An open-source AI agent that
  brings the power of Gemini directly into your terminal."
[Git Credential Manager]: https://github.com/git-ecosystem/git-credential-manager
[GitHub Copilot CLI]: https://github.com/features/copilot/cli/
[Mise]: https://mise.jdx.dev/
[opencode]: https://opencode.ai/
   "OpenCode | The open source AI coding agent"
[Red Hat]: https://www.redhat.com/en/topics/linux "Understanding Linux"
[Vivaldi]: https://vivaldi.com
    "Vivaldi Browser | Powerful, Personal and Private web browser"

## [20260102]

* Added
  * [base](base/README.md): Add support for configuring shell and SSH
    public keys for users.
  * [node](node/README.md): Add support for node installation on BSD
    hosts.
  * Add [surface](surface/README.md) role, which installs Linux kernel
    and drivers for Microsoft Surface devices.
* Changed
  * base: Declare the set_fact task for Arch Linux change nothing and
    never fails; it merely defines the list of AUR helpers.
  * base: Add the default value for AUR helper.
  * [development](development/README.md), [packer](packer/README.md),
    [virtualisation](virtualisation/README.md): Use
    `ansible.builtin.deb822_repository` module instead of
    `ansible.builtin.apt_key` module as `apt-key` is deprecated in
    Debian 13.
  * [remote_access_server](remote_access_server/README.md): Perform
    server component installation only when `remote_access_server` is
    defined.
  * [wireguard](wireguard/README.md): Create [WireGuard][]
    configuration file only when `wireguard` is defined.
* Fixed
  * remote_access_server: Fix indentation in variable declaration for
    startwm_sh_file in xrdp task.
  * virtualisation: [Vagrant][] installation using [Chocolatey][] was
    attempted on non- Windows hosts.

## [20251024][]

* Added
  * Add [ai_stuff](ai_stuff/README.md) role, which installs
    [Claude Code][], [Gemini CLI][], and [OpenCode from charm.sh][]
  * [base](base/README.md): Add support for Windows
  * [desktop](desktop/README.md): Add support for [Xfce][] installation
    on Debian family hosts and OpenBSD family hosts
  * [development](development/README.md): Add support for [Beyond
    Compare][] on Debian family hosts and Windows hosts
  * development: Add support for Windows to install [GitHub CLI][] and
    [Visual Studio Code][]
  * Add [node](node/README.md) role to install [Node.js][] using [nvm][].
  * [packer](packer/README.md): Add support for Windows
  * [virtualisation](virtualisation/README.md): Add support for Windows
    to install [Hyper-V][], [Vagrant][] and [VirtualBox][]

[Beyond Compare]: https://www.scootersoftware.com/
  "Scooter Software - Home of Beyond Compare"
[Chocolatey]: https://chocolatey.org/
[GitHub CLI]: https://cli.github.com/
[Hyper-V]: https://learn.microsoft.com/windows-server/virtualization/hyper-v/
[Node.js]: https://nodejs.org/
[nvm]: https://github.com/nvm-sh/nvm
[OpenCode from charm.sh]: https://github.com/opencode-ai/opencode
[Vagrant]: https://developer.hashicorp.com/vagrant
[VirtualBox]: https://www.virtualbox.org/ "Oracle VirtualBox"
[Visual Studio Code]: https://code.visualstudio.com/
[Xfce]: https://www.xfce.org/

## [20250618][]

* Added
  * [desktop](desktop/README.md): Add support for OpenBSD to set up dwm
  * [docker_host](docker_host/README.md): Add support for Devuan and
    macOS
  * [virtualisation](virtualisation/README.md): Refactor KVM and
    Vagrant installation tasks for clarity and consistency
  * [wireguard](wireguard/README.md): Add role for setting up WireGuard

[WireGuard]: https://www.wireguard.com/

## [20250412][]

* Added
  * Add `sound` role for configuring audio playback features
  * [base](base/README.md) Add tasks for macOS:
    * to bootstrap configuration
    * to install miscellaneous GUI tools
  * [desktop](desktop/README.md): Add support for installing web
    browsers on macOS
  * [development](development/README.md): Add support for installing
    tools on macOS:
    * [Android SDK][] command line tools
    * [Android Studio][]
    * OpenJDK
    * [repo][]
    * [Visual Studio Code][]
  * [packer](packer/README.md): Add support for Devuan
  * [virtualisation](virtualisation/README.md): Add support for macOS
* Changed
  * desktop: Change variable name for [Firefox][] without Snap from
    `firefox_without_snap` to `firefox`.  This implies that the role
    prefers non- Snap version on Firefox over Snap version.
  * development: Refactory for [Game of Trees][] configuration

[Android SDK]: https://developer.android.com/tools
[Android Studio]: https://developer.android.com/studio
[Firefox]: https://www.mozilla.org/firefox/
[Game of Trees]: https://gameoftrees.org/index.html
[repo]: https://gerrit.googlesource.com/git-repo/

## [20250212][]

* Added
  * Add [cuda](cuda/README.md) role to install CUDA on Debian hosts
  * Add [docker_host](docker_host/README.md) role to set up docker host
    on Debian hosts
  * Add support for executing roles on macOS.  This introduces a
    variable `false_for_macos`, which should be set to `false` when
    roles are executed against macOS hosts.  This ensures that package
    installation is performed by a normal user on macOS, where the
    `ansible.builtin.package` module relies on [Homebrew][] for package
    management.
  * [base](base/README.md): Add support to configure the hostname of
    the target host

[Homebrew]: https://brew.sh/
    "Homebrew — The Missing Package Manager for macOS (or Linux)"

## [20241108][]

* Added
  * [base](base/README.md): Add support for:
    * arbitrary packages installation
    * configuring NFS client functionality on FreeBSD and Linux hosts
  * [desktop](desktop/README.md): Add support for installation of
    [Cinnamon][] desktop and [KDE Plasma][] desktop on FreeBSD host
* Changed
  * [desktop](desktop/README.md): [dwm][] was installed using
    distribution package even if another version built from source code
    was installed
  * [packer](packer/README.md): Use binary package of [Packer][] on
    FreeBSD host instead of the official package from Packer website
  * [remote_access_server](remote_access_server/README.md): Copy
    `startwm.sh` script into every target user's home directory on the
    target host if the script exists in `files/{{ target_host }}`
    directory
  * [virtualisation](virtualisation/README.md): Skip compilation of
    [VirtualBox][] kernel driver on non- Linux hosts

[Cinnamon]: https://projects.linuxmint.com/cinnamon/
    "Linux Mint Projects by linuxmint"
[dwm]: https://dwm.suckless.org/
[KDE Plasma]: https://kde.org/plasma-desktop/ "KDE Plasma Desktop"
[Packer]: https://www.packer.io/ "Packer by HashiCorp"

## [20241002][]

* Added
  * [base](base/README.md): Add support for installation of AUR helper
    on Arch Linux hosts
  * [desktop](desktop/README.md): Add support for installation of
    desktop tools and web browsers on Artix Linux host
  * [development](development/README.md):
    * Add support for GitHub CLI installation Arch Linux hosts
    * Add support for [Game of Trees][] installation on OpenBSD host
    * Add support for [Visual Studio Code][] installation on FreeBSD
      host
  * [packer](packer/README.md): Add support for Packer installation on
    Arch Linux hosts
  * [remote_access_server](remote_access_server/README.md): Add support
    for installation of xrdp on Arch Linux hosts
  * [virtualisation](virtualisation/README.md):
    * Add support on Artix Linux host for
      * enabling KVM
      * installation of Vagrant and VirtualBox
    * Add support for installation of VMware workstation on Arch Linux
      hosts
    * Add support for [Proxmox VE][] installation on Debian host
* Changed:
  * [desktop](desktop/README.md): Use [kewlfft.aur.aur][] Ansible
    module to install tools on Arch Linux hosts

[kewlfft.aur.aur]: https://github.com/kewlfft/ansible-aur
[Proxmox VE]: https://www.proxmox.com/en/proxmox-virtual-environment/overview

## [20240819][]

* Added
  * Add `CHANGELOG.md` file
  * Add [remote_access_server](remote_access_server/README.md) module
    to install remote access servers such as `xrdp`
  * [desktop](desktop/README.md): Add support for dwm installation with
    applying patches
  * [virtualisation](virtualisation/README.md): Add support for
    installation of KVM to Red Hat hosts
  * [virtualisation](virtualisation/README.md): Add support for
    installation of VirtualBox to Red Hat hosts
* Changed
  * [desktop](desktop/README.md): Add more documentation of the module
  * [development](development/README.md): Add support for installation
    of Visual Studio Code on Red Hat hosts
  * [packer](packer/README.md): Add support for Fedora host

[Unreleased]:
  https://github.com/upperstream/ansible-roles/compare/20260621...HEAD
[20260621]:
  https://github.com/upperstream/ansible-roles/compare/20260102...20260621
[20260102]:
  https://github.com/upperstream/ansible-roles/compare/20251024...20260102
[20251024]:
  https://github.com/upperstream/ansible-roles/compare/20250618...20251024
[20250618]:
  https://github.com/upperstream/ansible-roles/compare/20250412...20250618
[20250412]:
  https://github.com/upperstream/ansible-roles/compare/20250212...20250412
[20250212]:
  https://github.com/upperstream/ansible-roles/compare/20241108...20250212
[20241108]:
  https://github.com/upperstream/ansible-roles/compare/20241002...20241108
[20241002]:
  https://github.com/upperstream/ansible-roles/compare/20240819...20241002
[20240819]:
  https://github.com/upperstream/ansible-roles/releases/tag/20240819
