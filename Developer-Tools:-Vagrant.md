Some of our projects are developed using Vagrant. Benefits include:
- development execution environment (for testing, etc) is the same, regardless of the actual hardware or developer preferences
- dependencies and libraries for the project do not pollute the host system

## Installation

1. download and install [VirtualBox](https://www.virtualbox.org/)

2. download and install [Vagrant](vagrantup.com)

3. install the vbguest plugin: `vagrant plugin install vagrant-vbguest`

4. install [Ansible](http://www.ansible.com/home) using `pip` or `pip2` (requires Python 2.x), for example:

    ```
    sudo pip install --upgrade ansible
    ```


## Usage

### Initialisation

```
cd PROJECT_DIR
vagrant up
```

Note: the first time you run `vagrant up` it will automatically call `vagrant provision` for you.

If the process fails due to undefined variables or missing facts, then refer to the project-specific documentation for more details.

### Updating

It is recommended that you re-provision after doing any of the following:

- updating the code base (e.g. cloning, changing branches or `git pull`ing)

- making changes to `/etc/ansible/facts.d/bmp.fact`

```
cd PROJECT_DIR
vagrant provision
```
