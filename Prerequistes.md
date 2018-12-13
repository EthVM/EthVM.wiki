In order to develop properly on EthVM, follow the instructions below to install required dependencies on your system.

## Have Git LFS installed

It is advisable to have [`Git LFS`](https://git-lfs.github.com/) installed on your system as the project is using it for storing `datasets` to develop easily the `front-end` without requiring to run a ETH node or to perform `e2e` testing. 

Proper instructions to install this tool are on the [main website](https://git-lfs.github.com/) of the project, but you can issue the following on you terminal:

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

## Have jq installed

Our [EthVM-CLI](https://github.com/enKryptIO/ethvm/wiki/EthVM-CLI) tool uses the awesome jq to perform lot of different and useful tasks. So, also make sure you [have it installed](https://stedolan.github.io/jq/download/):

Mac OS:

```sh
$ brew install jq
```
Ubuntu / Debian:

```sh
$ sudo apt install jq
```
## Have Docker and Docker Compose installed

Just make sure you have installed [`docker`](https://docs.docker.com/install/) and [`docker-compose`](https://docs.docker.com/compose/install/). Anything up from `18.06.1-ce` and `1.22.0` versions, respectively, will work.

### Setup a local DNS (or edit /etc/hosts file)

To expose properly the services in an easy way, we rely on [`docker-compose`](https://docs.docker.com/compose/) and [`traefik`](https://traefik.io/) as a front-end proxy. 

By default, and for convenience, all of the services are exposed under the fake `.lan` TLD. If you want, you can customize it to another value by editing the `.env` file. Like this:

```
[...]
DOMAIN=lan # change it to another possible value
```

Also we recommend you to have a local DNS service like `DNSmasq` (instructions for [OSX](https://gist.github.com/ogrrd/5831371) or [Linux](https://wiki.archlinux.org/index.php/dnsmasq)) to resolve custom domains and to have access directly to exposed services with `.lan` domain.

Another different and classical approach is to edit and add these entries to `/etc/hosts` file, just like below:

```sh
# These two are mandatory
127.0.0.1       ethvm.lan        # Explorer
127.0.0.1       api.ethvm.lan     # API
```

Also, if you want to explore the contents of the databases or other services, you can extend the hosts entries with:

```sh
127.0.0.1       mongo.ethvm.lan
127.0.0.1       redis.ethvm.lan
...
```
We recommend you to take a look on the `docker-compose.yaml` file to see all registered `traefik` entries. Those entries are registerd using regular labels like below:

```
'traefik.frontend.rule=Host:mongo.ethvm.${DOMAIN}'
```

## Next

[Clone the repository →](https://github.com/enKryptIO/ethvm/wiki/Cloning)