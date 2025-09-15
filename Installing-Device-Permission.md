Out-of-the-box support for Beacn devices was released as part of `systemd` version 257.7. If you've reached this page, your distribution isn't providing that package yet so you'll need to perform some manual steps. Follow the instructions below for your distribution then restart the Beacn Utility. If you need any help, feel free to reach out to us on [Discord](https://discord.gg/PdsscuEhMh).

## Debian based systems (Ubuntu, Mint, Pop!_OS, elementary, etc)
* Download the [`.deb`](https://github.com/beacn-on-linux/beacn-permissions/releases/download/v0.0.1/beacn-permissions_0.0.1_all.deb) file
* For most distributions you can simply double click to install
* **Manual Install:**
  * Open a Terminal, navigate to the file you downloaded, then run:
  * `sudo dpkg -i ./beacn-permissions_0.0.1_all.deb`

## Redhat based systems (CentOS, Fedora Workstation, etc)
* Download the [`.rpm`](https://github.com/beacn-on-linux/beacn-permissions/releases/download/v0.0.1/beacn-permissions-0.0.1-1.noarch.rpm) file
* For most distributions, you can simply double click to install
* **Manual Install:**
  * Open a Terminal, navigate to the file you downloaded, then run:
  * `sudo rpm -i ./beacn-permissions-0.0.1-1.noarch.rpm`

## Fedora Atomic based systems (Bazzite)
* Download the [`.rpm`](https://github.com/beacn-on-linux/beacn-permissions/releases/download/v0.0.1/beacn-permissions-0.0.1-1.noarch.rpm) file
* Open a Terminal, navigate to the file you downloaded, then run:
* `rpm-ostree install ./beacn-permissions-0.0.1-1.noarch.rpm`
* Reboot your PC

## Arch based systems
Arch already has `systemd` 257.7 available in its repositories, so ensure that's installed and up-to-date. If you're running an Arch based distribution that's running behind, please follow the 'Manual Installation' instructions below.

## Manual Installation
* Download the [`50-beacn.rules`](https://github.com/beacn-on-linux/beacn-permissions/blob/main/src/50-beacn.rules) file
* Place the file in `/etc/udev/rules.d`, Do *NOT* change the file name
* Run `sudo udevadm control --reload-rules && sudo udevadm trigger`