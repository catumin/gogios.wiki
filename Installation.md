# Installing gogios

As of version 2.1, only Arch, Debian, and Ubuntu are officially supported via packages. Support for RHEL, OpenSUSE, and other versions of Linux is planned. All Linux versions that I have tried so far work when building from source.

## Via Package Manager

The easiest way to install and update is via packages when available.

### Debian and Ubuntu

I currently do not have the money to run a repository that can added to apt/sources, so you will have to manually install the .deb files from the [releases page](https://github.com/BKasin/gogios/releases). Once downloaded to the server that gogios will be installed on, just install it with:

`dpkg -i gogios-$(version).deb`

### Arch

gogios is available via Arch's AUR as either gogios or gogios-bin. I recommend using an AUR helper such as [yay](https://github.com/Jguer/yay) to simplify the package management process. Using yay the installation process would be:

`yay -S gogios` or `yay -S gogios-bin`

The first package will compile the current master branch from source, while the second will install the most recent recent version. I do my best to keep the master branch as stable as possible between versions, but bugs will be more frequent.

### Source

Installing from source is currently the only way to install on RHEL, SuSe, and other Linux flavors. I am doing my best to remedy this. The process to install from source is:

