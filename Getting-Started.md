These instructions will provide guidance to have your project up and running on your local machine for development and testing purposes. 

## Prerequisites

### Have Git LFS installed

It is advisable to have `[Git LFS](https://git-lfs.github.com/)` installed on your system as the project is using it for storing test datasets to develop the `front-end` and to perform `e2e` testing. Proper instructions are on their main website, but you can issue the following:

Mac OS:

```sh
$ brew install git-lfs
$ git lfs install
```
Ubuntu / Debian:

```sh
$ curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
$ sudo apt-get install git-lfs
$ git lfs install
```

### Clone the project recursively (or init submodules)

This project uses submodules (for now) in some of the `apps` folder. So, we recommend you to clone the repository like this:

```sh
$ git clone --recursive https://github.com/enKryptIO/ethvm.git
```

Otherwise, if you have already cloned it without specifying `--recursive` flag, just issue the following command in the terminal (and it will fetch everything):

```sh
# in parent ethvm folder
$ git submodule init
$ git submodule update
$ cd apps/ethereumj && git checkout develop # (or the branch you want to work on)
```

### Setup a local DNS (or edit /etc/hosts file)

To expose properly the services in an easy way, we rely on [`docker-compose`](https://docs.docker.com/compose/) and [`traefik`](https://traefik.io/) as a front-end proxy. 

By default, and for convenience, all of the services are exposed under the fake `.lan` TLD. Also, if you want, you can customize it to another value by editing the `.env` file. Like this:

```
[...]
DOMAIN=lan # change it to another possible value
```

Apart from choosing which TLD domain, we recommend you to have a local DNS service like `DNSmasq` (instructions for [OSX](https://gist.github.com/ogrrd/5831371) or [Linux](https://wiki.archlinux.org/index.php/dnsmasq)) to resolve custom domains and to have access directly to exposed services with `.lan` domain.

Another different and classical approach is to edit and add these entries to `/etc/hosts` file, just like below:

```sh
127.0.0.1       ethvm.lan        # Explorer
127.0.0.1       ws.ethvm.lan     # API
```

Also, if you want to explore the contents of the databases, you can extend the hosts entries with:

```sh
127.0.0.1       mongo.ethvm.lan
127.0.0.1       redis.ethvm.lan
```

## Developing

Now that you have done successfully the prerequisites steps (yay!), it's time to get your hands dirty. Just make sure you have installed [`docker`](https://docs.docker.com/install/) and [`docker-compose`](https://docs.docker.com/compose/install/) (we are using `18.06.1-ce` and `1.22.0` versions, respectively).

In order to bring up the project, issue the following command in the terminal:

```sh
# in parent ethvm folder
$ ./bin/ethvm.sh
```

The very first time you fire this command, it will start building the whole docker images for `ethvm`, `server` (so the boot time will take several minutes and the CPU will start doing heavy work!).

If you want to finish your development session, just write the following:

```sh
$ ./bin/down.sh
```