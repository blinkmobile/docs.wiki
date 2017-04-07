Some of our projects are developed using Vagrant. Benefits include:
- development execution environment (for testing, etc) is the same, regardless of the actual hardware or developer preferences
- dependencies and libraries for the project do not pollute the host system


## Installation

1. download and install [VirtualBox](https://www.virtualbox.org/)

2. download and install [Vagrant](https://vagrantup.com)

3. install the vbguest plugin: `vagrant plugin install vagrant-vbguest`

4. if the project-specific documentation requires it, install [Ansible](https://docs.ansible.com/ansible/index.html)


## Usage

Note: all `vagrant` commands below assume that your current working directory is `PROJECT_DIR`,
and must be executed from the host (never within the guest VM).


### Project Initialisation

1. `vagrant up --no-provision`

2. configure any local fact files (see below) if necessary

3. `vagrant provision`

If the process fails due to undefined variables or missing facts, then refer to the project-specific documentation for more details.


### Preparing Fact Files

Please refer to project-specific documentation as to the name and contents of any required Ansible fact files

Ansible fact files are machine-specific or deployment-specific,
similar to [`.env`](https://www.npmjs.com/package/dotenv) files,
or environment variables

These Ansible fact files belong in `/etc/ansible/facts.d/` inside the virtual machine

By default,
Vagrant links your PROJECT_DIR from the "host" to the `/vagrant/` directory within the VM "guest"

As such, here is an example process for customising and installing / updating a fact file:

1.  copy your template fact file to PROJECT_DIR, or otherwise start a fresh one there

2.  customise your fact file: PROJECT_DIR/example.fact (for example)

3.  `vagrant ssh` to conveniently sign-in to the VM guest

4.  GUEST: `sudo mkdir -p /etc/ansible/facts.d` to ensure the VM guest is ready for a fact file

5.  GUEST: `sudo cp /vagrant/example.fact /etc/ansible/facts.d/` (with the actual name of your fact file)


### Administration via SSH

You can connect to the virtual machine with `vagrant ssh`. From this shell, you should be able to run `vi` or `nano` to edit files.

For example, to configure a fact file:
```
vagrant ssh
sudo vi /etc/ansible/facts.d/myfacts.fact # GUEST
```

### Updating

It is recommended that you re-provision after doing any of the following:

- updating the code base (e.g. cloning, changing branches or `git pull`ing)

- making changes to `/etc/ansible/facts.d/bmp.fact`

```
vagrant provision
```


### Troubleshooting

-   you may need to `vagrant halt` and `vagrant up --provision` a few times to resolve temporary / random issues

-   ignore Ansible errors marked with "ignoring", these tasks are designed this way and are not actual errors that you should be worried about