Olympus can be installed in a variety of ways and supports multiple operating system.

# Windows Installer

1. Go to the [latest release page](https://github.com/barulicm/olympus/releases/latest).
1. Download Olympus_VERSION_x64-setup.exe from the Assets list.
1. Double click the installer in your downloads folder to run it.
1. Follow the instructions in the installation wizard to complete installation.
1. Once installation is complete, you can run Olympus from the applications list of your start menu.

# Linux Installer

Supports Debian-based Linux systems.

1. Go to the [latest release page](https://github.com/barulicm/olympus/releases/latest).
1. Download Olympus_VERSION_amd64.deb from the Assets list.
1. Install the Debian package, replacing VERSION in the command below with the version number of your downloaded installer.
   ```bash
   sudo dpkg -i ./Olympus_VERSION_amd64.deb
   ```
1. One installation is complete, you can run Olympus with the `olympus` command.

# Docker
Supports most operating systems, but only recommended for users already familiar with running Docker containers.

The Olympus docker image is available at https://github.com/barulicm/olympus/pkgs/container/olympus.

You can pull the latest image with this command:

```bash
docker pull ghcr.io/barulicm/olympus:latest
```

When running the docker image, make sure to publish exposed ports.

```shell
docker run -P ghcr.io/barulicm/olympus
```

# Running From Zip

Supports Windows and Linux and allows running without installing.

1. Go to the [latest release page](https://github.com/barulicm/olympus/releases/latest).
1. Download the zip file for your operating system from the Assets list.
1. Extract the contents of the zip file on your computer.
1. Run the Olympus executable within the extracted zip folder.
