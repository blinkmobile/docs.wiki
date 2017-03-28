Some of our projects are developed using Vagrant. Benefits include:
- development execution environment (for testing, etc) is the same, regardless of the actual hardware or developer preferences
- dependencies and libraries for the project do not pollute the host system

## Installation

1. download and install [VirtualBox](https://www.virtualbox.org/)

2. download and install [Vagrant](https://vagrantup.com)

3. install the vbguest plugin: `vagrant plugin install vagrant-vbguest`

4. install [Ansible](http://www.ansible.com/home), perhaps via [homebrew](http://docs.ansible.com/intro_installation.html#latest-releases-via-homebrew-mac-osx)
 or [pip](http://docs.ansible.com/intro_installation.html#latest-releases-via-pip)

## Usage

Note: all `vagrant` commands below assume that your current working directory is `PROJECT_DIR`.

### Project Initialisation

1. `vagrant up --no-provision`

2. configure any local fact files (see below) if necessary

3. `vagrant provision`


#### Ansible "Local Facts"

If the process fails due to undefined variables or missing facts, then refer to the project-specific documentation for more details.

Facts files for Ansible belong in `/etc/ansible/facts.d/` inside the virtual machine. See the "administration" instructions below.

### Administration via SSH

You can connect to the virtual machine with `vagrant ssh`. From this shell, you should be able to run `vi` or `nano` to edit files.

For example, to configure a fact file:
```
vagrant ssh
sudo vi /etc/ansible/facts.d/myfacts.fact
```

### Updating

It is recommended that you re-provision after doing any of the following:

- updating the code base (e.g. cloning, changing branches or `git pull`ing)

- making changes to `/etc/ansible/facts.d/bmp.fact`

```
vagrant provision
```
