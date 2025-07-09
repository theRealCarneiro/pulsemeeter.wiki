# Table of Contents
- **[Requirements](#installing-dependencies)**
    - [Arch/Manjaro](#archmanjaro)
    - [Ubuntu (apt based)](#ubuntu-apt-based)
    - [Fedora](#fedora)
- **[Installation](#installation)**
    - [Arch](#archmanjaro-1)
    - [Manual/Git zip install](#build-zipapp-from-source-recommended-for-non-technical-users)
    - [Manual/Git install](#Build-from-source)
    - [Pypi install](#pypi)
- **[Uninstall](#uninstall)**

# Installing Dependencies

### Dependencies
 - pip
 - libappindicator3
 - gobject-introspection-1.0
 - libpulse

### Python dependencies
Pip will automatically install these dependencies for you 
 - [pulsectl](https://pypi.org/project/pulsectl)
 - [pulsectl_asyncio](https://pypi.org/project/pulsectl_asyncio)
 - [pydantic](https://pypi.org/project/pydantic/)
 - [pygobject](https://pypi.org/project/PyGObject/)

## Arch/Manjaro
All dependencies are pulled when downloading from the [AUR](https://aur.archlinux.org/packages/pulsemeeter-git)

## Ubuntu/Linux Mint (apt based)
[noise-suppression-for-voice](https://github.com/werman/noise-suppression-for-voice/) and [pulse-vumeter](https://github.com/theRealCarneiro/pulse-vumeter) must be built from source
```sh
sudo apt update
sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-ayatanaappindicator3-0.1 python3-pydantic
```

## Fedora
[pulse-vumeter](https://github.com/theRealCarneiro/pulse-vumeter) must be built from source
```sh
sudo dnf update
sudo dnf install -y python3-gobject gtk3 ayatana-appindicator3 gobject-introspection python3-pydantic
```

# Installation
## Arch/Manjaro
Two packages are available in the AUR [pulsemeeter-git](https://aur.archlinux.org/packages/pulsemeeter-git/) and [pulsemeeter](https://aur.archlinux.org/packages/pulsemeeter/).

## Any distro

### Build into single binary from source (recommended for non technical users)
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

### Build from nightly source

```diff
- Warning: These are development versions and may include bugs!
```

```sh
git clone https://github.com/theRealCarneiro/pulsemeeter.git
cd pulsemeeter
git checkout nightly
pip install .
```

## Uninstall

```sh
sudo pip uninstall pulsemeeter
```