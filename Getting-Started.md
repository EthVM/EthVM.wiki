These instructions will provide guidance to have your project up and running on your local machine for development and testing purposes. 

## Prerequisites

### Have Git LFS installed

It is advisable to have `[Git LFS](https://git-lfs.github.com/)` installed on your system as the project is using it for storing test datasets to develop the front-end and to perform e2e testing. Proper instructions are on their main website, but you can issue the following:

Mac OS:

```sh
$ brew install git-lfs # If you're on Mac OS
$ git lfs install
```
Ubuntu / Debian:

```sh
$ curl -s https://packagecloud.io/install/repositories/github/git-lfs/script.deb.sh | sudo bash
$ sudo apt-get install git-lfs
$ git lfs install
```

### Develop with EthereumJ enabled

This step is optional, as everything is self contained properly in our `docker-compose.yml` file but, If you're planning to work on our [`ethereumj`](https://github.com/enKryptIO/ethereumj) fork during development then, we recommend you to clone the project like below (we are using git submodules for `ethereumj`):

```sh
$ git clone --recursive https://github.com/enKryptIO/ethvm.git
```

Otherwise, if you have already cloned it without specifying `--recursive` flag, just issue the following command in the terminal (it will fetch everything):

```sh
# in parent ethvm folder
$ git submodule init
$ git submodule update
```

After everything is cloned, just double check and be sure that `ethereumj` submodule is tracking properly `feature/kafka` branch.

### Setup a local DNS (or edit /etch/hosts file)

Internally, this `docker-compose.yaml` uses the great and the mighty [`traefik`](https://traefik.io/) as a frontend proxy. By default and for convenience, all of the services are exposed under the fake TLD `.lan`.

So, we recommend you to have a local DNS service like `DNSmasq` (instructions for [OSX](https://gist.github.com/ogrrd/5831371), [Linux](https://wiki.archlinux.org/index.php/dnsmasq) or [Windows](http://www.orbitale.io/2017/12/05/setup-a-dnsmasq-equivalent-on-windows-with-acrylic.html)) to resolve custom domains and to have access directly to exposed services with `.lan` domain.

Another different and classical approach is to edit and add these entries to `/etc/hosts` file, just like this (if you're using Windows 10, adapt accordingly):

```sh
127.0.0.1       ethvm.lan
127.0.0.1       mongo.ethvm.lan
127.0.0.1       ws.ethvm.lan
127.0.0.1       redis.ethvm.lan
```

## Windows 10 support

We're working hard to have support to other operating systems besides the usual suspects like `Linux` and `Mac OS`, so `Windows 10` is not an exception.

Although, there are some caveats you need to know in order to have a working environment, for now, we have detected the following issues (if you find another one, create an issue and we will try to help you):

- **traefik**: The image uses a shared mounted volume, depending on the installed version you have of `docker`, it may not init properly. [In this thread here's the solution](https://github.com/docker/for-win/issues/1829), basically, if you use PowerShell, set the environment variable to `$Env:COMPOSE_CONVERT_WINDOWS_PATHS=1`.
- **go-ethereum**: `Docker` doesn't build properly the image [(reason here)](https://github.com/ethereum/go-ethereum/issues/16828). To solve it, for now, you have to replace all `CRLF (\r\n)` characters with `LF (\n)` characters in the file `build/env.sh` (more information on the previous issue link).

## Developing

Now that you have done successfully the prerequisites steps (yay!), it's time to get your hands dirty. Just make sure you have installed [`docker`](https://docs.docker.com/install/) and [`docker-compose`](https://docs.docker.com/compose/install/) (we are using `18.06.1-ce` and `1.22.0` versions, respectively).

In order to bring up the project, issue the following command in the terminal:

```sh
$ cd ethvm
$ ./bin/up-simple.sh
```

The very first time you fire this command, it will start building the whole docker images for `ethvm`, `server` (so the boot time will take several minutes and the CPU will start doing heavy work!).

If you want to finish your development session, just write the following:

```sh
$ ./bin/down.sh
```
And to check logs:

```sh
# this is for all services
$ docker-compose logs -f 

# or you can specify the service name defined in docker-compose to read specific logs
$ docker-compose logs -f ethvm 
$ docker-compose logs -f server
# ... 
```


