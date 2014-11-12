An increasing portion of our service projects are best developed and executed within a Docker container environment. This guide covers basic installation and usage to get you started.

## Installation

[Docker](https://github.com/docker/docker) is a Linux-native technology, that makes Linux containers easier to use. If you are using Linux with a sufficiently modern kernel, then you should be able to install and use it directly.

[Boot2Docker](https://github.com/boot2docker/boot2docker) is a tool that provides Docker by first running Linux within a VirtualBox virtual machine. Use this if you use OS X or Windows.

[Fig](http://www.fig.sh/) is a tool that makes Docker easier to use. It allows services and their inter-dependencies to be defined, so that multiple containers can be managed with a few commands.

## Tips

### Boot2Docker hostname

1. `boot2docker config | grep LowerIP`: for our purposes, this is the IP address where Docker will begin exposing forwarded ports

2. add an entry to your `/etc/hosts` file for this IP address, e.g:

```
192.168.59.103 boot2docker
```

### Boot2Docker forwarding ports

With pure Docker, you can access a service on a forwarded port (e.g. 8080:80, port 8080 outside and port 80 inside the container) by connecting to localhost (e.g. `localhost:8080`).

However, if you are using Boot2Docker, you'll need to use the IP address of the virtual machine instead of localhost. If you use the hostname tip, then you should connect to `boot2docker:8080` (for example).

### Boot2Docker running out of space

The virtual machine created by Boot2Docker is only allocated 20GB of storage, which can fill up depending on your usage.

To clear out unused containers and unused images, run the following:

```sh
docker rm $(docker ps -q -a -f status=exited)
docker rmi $(docker images -q -a -f dangling=true)
```

#### allocate more space for Boot2Docker

These steps will destroy all images and containers!

```sh
boot2docker delete
boot2docker init -s 20000
```

- the default size is 20000 (20GB), but you can change that number to anything you like

### Shell initialisation: `~/.zshrc` or `~/.bashrc`

If you put this in your shell initialisation file, you won't have to worry about setting the necessary environment variables.

```sh
if whence docker > /dev/null; then
  if whence boot2docker > /dev/null; then
    $(boot2docker shellinit)
  fi
fi
```

Note: this will output a harmless error if the Boot2Docker VM is not running, which I consider a nice reminder in my very first shell of the morning to run `boot2docker up`.