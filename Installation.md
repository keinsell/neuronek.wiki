## Precompiled binaries

Please visit the [GitHub Releases Page](https://github.com/keinsell/neuronek/releases) for pre-built binaries and installation instructions for your platform. <span style="background-color:mistyrose;">Application currently is a pre-alpha stage</span>. Moreover, I didn't manage to build a website on which I would be actually hosting packages. Moreover, I didn't publish them yet to any package manager, so you are supposed to run PowerShell or bash script that will install binary release on your machine.



## Package Managers

> [!WARNING]
> Application is in the early stage of development and to avoid polluting package managers with application that can be
> potentially dead in a few months, I do recommend installing from source or using available pre-build binaries.
> Application will be available for `homebrew`, `pacman`, `nix`, `scoop`, `dnf` and `apt` when it would be considered
> production-ready.



| Operating System | Package Manager | Installation command |
| --- | --- | --- |
| macOS | Homebrew |  |
| Windows | Scoop |  |
| Linux (Debian/Ubuntu) | APT |  |
| Linux (Arch Linux) | Pacman |  |
| Linux (Fedora/CentOS) | DNF |  |
| Linux/NixOS/nix-darwin | Nix |  |



## Compilation from source (advanced users)

Application can be installed with `cargo` and providing URL to this repository, this may be the most conformable way for users who are looking for the latest version of application or are familiar with `cargo` package manager.

```bash
cargo install --git https://github.com/keinsell/neuronek.git
```

You can use `--tag` to lock-in on a specific version of the application instead of relying on `trunk` branch.

```bash
cargo install --git https://github.com/keinsell/neuronek.git --tag v0.0.1-alpha.1
```