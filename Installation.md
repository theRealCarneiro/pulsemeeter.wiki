# Table of Contents
- **[Requirements](#installing-dependencies)**
    - [Dependencies](#dependencies)
    - [Make dependencies](#make-dependencies)
    - [Python dependencies](#python-dependencies)
    - [Arch/Arch-Based](#archarch-based)
    - [Ubuntu (apt based)](#ubuntu-apt-based)
    - [Fedora](#fedora)
- **[Installation](#installation)**
    - [Distro Packages](#distro-packages)
    - [Arch/Arch-Based](#archarch-based-1)
    - [Nix/NixOS](#nixnixos)
    - [Manual/Git zip install](#build-zipapp-from-source-recommended-for-non-technical-users)
    - [Manual/Git install](#Build-from-source)
    - [Pypi install](#pypi)
- **[Uninstall](#uninstall)**

---

# Installing Dependencies

### Dependencies
 - python3
 - gobject-introspection
 - pipewire-pulse

### Make Dependencies
 - pip
 - make
 - git

### Python dependencies
Pip will automatically install these dependencies for you 
 - [pulsectl](https://pypi.org/project/pulsectl)
 - [pulsectl_asyncio](https://pypi.org/project/pulsectl_asyncio)
 - [pydantic](https://pypi.org/project/pydantic/)
 - [pygobject](https://pypi.org/project/PyGObject/)

### Arch/Arch-Based
All dependencies are pulled when downloading from the [AUR](https://aur.archlinux.org/packages/pulsemeeter-git)

### Ubuntu/Linux Mint/Debian/Pop OS (apt based)
```sh
sudo apt update
sudo apt install gir1.2-gtk-4.0 python3-pydantic python3-gi python3-pip git 
```

### Fedora (dnf based)
```sh
sudo dnf update
sudo dnf install -y gtk4 gobject-introspection python3-pydantic python3-gobject python3-pip git
```

# Installation

Some Linux distributions already provide Pulsemeeter as a package in their official or community repositories:

| Distro      | Package                                                                                                          |
|-------------|------------------------------------------------------------------------------------------------------------------|
| Arch Linux  | [![AUR Stable](https://img.shields.io/badge/AUR-pulsemeeter-cyan?logo=arch-linux&logoColor=white-linux&logoColor=white)](https://aur.archlinux.org/packages/pulsemeeter/)<br>[![AUR Git](https://img.shields.io/badge/AUR-pulsemeeter--git-red?logo=arch-linux&logoColor=white)](https://aur.archlinux.org/packages/pulsemeeter-git/) |
| Mageia      | [![Mageia](https://img.shields.io/badge/Mageia-Cauldron-blue?logo=mageia&logoColor=white)](https://madb.mageialinux-online.org/show?distribution=cauldron&architecture=x86_64&rpm=pulsemeeter&repo=&group=&page=) |
| Nix         | [![Nix](https://img.shields.io/badge/Nix-Stable-blue?logo=nixos&logoColor=white)](https://search.nixos.org/packages?channel=unstable&show=pulsemeeter&from=0&size=50&sort=relevance&type=packages&query=pulsemeeter) |


## Arch/Arch-based
Two packages are available in the AUR [pulsemeeter-git](https://aur.archlinux.org/packages/pulsemeeter-git/) and [pulsemeeter](https://aur.archlinux.org/packages/pulsemeeter/).
```
yay -S pulsemeeter
```
```
paru -S pulsemeeter
```

## Nix/Nixos

### Nixpkgs package
The nixpkgs repository already contains the `pulsemeeter` [package](https://search.nixos.org/packages?channel=26.05&query=pulsemeeter#show=pulsemeeter). You can add `pkgs.pulsemmeter` to your package list.

### Flakes
This repository has a nix flake, which allows for temporary runs with
```
nix run github:theRealCarneiro/pulsemeeter
``` 

To install it to your system, add
```nix
pulsemeeter = {
    url = "github:theRealCarneiro/pulsemeeter";
    inputs.nixpkgs.follows = "nixpkgs";
};
```
to the `inputs` of your flake then add it to your package list with 
```
inputs.pulsemeeter.packages.${pkgs.stdenv.system}.default
```

## Any distro

### Build into single binary from source (**Recommended**)
A very straightforward way to install pulsemeeter is using the `makefile`, it builds a zip build of the application with most python dependencies already bundled:
```sh
git clone https://github.com/theRealCarneiro/pulsemeeter.git
cd pulsemeeter
sudo make install
```
To uninstall just run this on the source directory:
```sh
sudo make uninstall
```

### Build from source (venv)
```sh
git clone https://github.com/theRealCarneiro/pulsemeeter.git
cd pulsemeeter
python -m venv .venv
source .venv/bin/activate
pip install .
```

### Build from source (pipx)
```sh
git clone https://github.com/theRealCarneiro/pulsemeeter.git
cd pulsemeeter
python -m venv .venv
source .venv/bin/activate
pipx install .
```

### Build from source using --break-system-packages (**NOT RECOMENDED**)
Since pep 668, pip now doesn't allow users to manage their system packages, passing that responsibility to the Distro package manager.
To go around that you have to pass `--break-system-packages` to pip (WARNING: like the name suggests, doing this might break your system):
```sh
git clone https://github.com/theRealCarneiro/pulsemeeter.git
cd pulsemeeter
sudo pip install . --break-system-packages
```

### Pypi
A package is available for it in [pypi](https://pypi.org/project/pulsemeeter/)
```sh
sudo pip install pulsemeeter
```

Or use pipx for automatically managing the venv:
```sh
pipx install pulsemeeter
```

## Uninstall

```sh
sudo pip uninstall pulsemeeter
```