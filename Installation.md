# Installing gogios

As of version 2.2, gogios has builds available for Arch, Debian, Ubuntu, RHEL (and CentOS/Fedora), SLES (and OpenSUSE), and FreeBSD. I only upload builds for amd64/x86_64 and arm64, but I can provide builds for other architectures upon request.

## Via Package Manager

The easiest way to install and update is via packages when available. Sadly I do not have the money to run proper repositories outside of AUR. Maybe one day I will, but for now just do it by downloading the packages from the [releases page](https://github.com/BKasin/gogios/releases).

Pre-built plugins for checking common services can be downloaded [here](https://github.com/BKasin/gogios-plugins/releases).

### Debian and Ubuntu

The main package can be downloaded from releases. Then install with:

`dpkg -i gogios-$(version).deb`

The same method can be used for the plugins.

### Arch

gogios is available via Arch's AUR as either gogios or gogios-bin. I recommend using an AUR helper such as [yay](https://github.com/Jguer/yay) to simplify the package management process. Using yay the installation process would be:

`yay -S gogios` or `yay -S gogios-bin`

The first package will compile the current master branch from source, while the second will install the most recent release version. I do my best to keep the master branch as stable as possible between versions, but bugs will be more frequent.

### RHEL/CentOS/SLES/OpenSUSE

The main package can be downloaded from releases. Then install with:

`rpm -ivh gogios-$(version).rpm`

The same method can be used for the plugins.
