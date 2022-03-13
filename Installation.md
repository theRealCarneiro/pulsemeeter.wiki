# Table of Contents
- **[Requirements](#installing-dependencies)**
    - [Arch/Manjaro](#archmanjaro)
    - [Ubuntu (apt based)](#ubuntu-apt-based)
    - [Fedora](#fedora)
- **[Installation](#installation)**
    - [Arch](#archmanjaro-1)
    - [Pypi install](#pypi)
    - [Manual/Git install](#build-from-source)
- **[Uninstall](#uninstall)**

# Installing Dependencies
### Python dependencies
 - pip
 - [appdirs](https://pypi.org/project/appdirs/) (installed automatically when not building from source)
 - [setuptools](https://pypi.org/project/setuptools/) (installed automatically when not building from source)
 - [pygobject](https://pypi.org/project/PyGObject/) (installed automatically when not building from source)
### Optional dependencies
 - [noise-suppression-for-voice](https://github.com/werman/noise-suppression-for-voice/) (optional, but noise reduction will not work)
 - [swh-plugins](https://github.com/swh/ladspa) (optional, but equalizers will not work)
 - [pulse-vumeter](https://github.com/theRealCarneiro/pulse-vumeter) (optional, but volume meters will not work)

[noise-suppression-for-voice](https://github.com/werman/noise-suppression-for-voice/) has to be installed manually in most systems, there's a great tutorial on how to do it in the [wiki page](https://github.com/werman/noise-suppression-for-voice/wiki/Installation---Linux)

[pulse-vumeter](https://github.com/theRealCarneiro/pulse-vumeter) tutorial on [README](https://github.com/theRealCarneiro/pulse-vumeter/blob/main/README.md)

## Arch/Manjaro
All dependencies are pulled when downloading from the [AUR](https://aur.archlinux.org/packages/pulsemeeter-git)

## Ubuntu (apt based)
[noise-suppression-for-voice](https://github.com/werman/noise-suppression-for-voice/) and [pulse-vumeter](https://github.com/theRealCarneiro/pulse-vumeter) must be built from source
```sh
sudo apt update
sudo apt install python3-pip swh-plugins libgirepository1.0-dev libpulse-dev libappindicator3-dev
```

## Fedora
[pulse-vumeter](https://github.com/theRealCarneiro/pulse-vumeter) must be built from source
```sh
sudo dnf update
sudo dnf copr enable -y lkiesow/noise-suppression-for-voice
sudo dnf install -y ladspa-realtime-noise-suppression-plugin python3-pip ladspa-swh-plugins gobject-introspection-devel libappindicator-gtk3
```

If you're using pulseaudio (pipewire users don't need to install this) you need to install pulseaudio-utils:
```sh
sudo dnf install pulseaudio-utils
```

# Installation
## Arch/Manjaro
Two packages are available in the AUR [pulsemeeter-git](https://aur.archlinux.org/packages/pulsemeeter-git/) and [pulsemeeter](https://aur.archlinux.org/packages/pulsemeeter/).

## Any distro
### Pypi
A package is available for it in [pypi](https://pypi.org/project/pulsemeeter/)
```sh
sudo pip install pulsemeeter
```

### Build from source
```sh
git clone https://github.com/theRealCarneiro/pulsemeeter.git
cd pulsemeeter
pip install -r requirements.txt
sudo pip install .
```

## Uninstall

```sh
sudo pip uninstall pulsemeeter
```