Welcome to the kn-ansible wiki!


This is my first attempt and ansible stuff. I've an environment of Debian & CentOS in various releases.  The playbooks I use here are a very broad and generic example of how to do tasks that I find myself repeating on hosts, such as installing VMWare-tools.

# The Playbooks
## install/ plays
These are used to install various packages on every hosts, regardless of distro
### install/vmware-tools.yml
Gathers packages, downloads tar from local server, and installs.  Clean up of /tmp at the end

## update/ plays
Used to simply run an update on a package/service/distro
### install/pkg-update.yml
Simply uses the OS's package manager to update packages, nothing else.