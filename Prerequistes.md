In order to develop properly on EthVM, follow the instructions below to install required dependencies on your system.

## Have Curl

It is advisable to have [`curl`](https://curl.haxx.se/) installed on your system as the project is using it for downloading  `data-sets` to develop easily the `front-end` without requiring to run full a Ethereum node alongside with Kafka to process data. 

Proper instructions can be found on their website.

## Have jq installed

Our [EthVM-CLI](https://github.com/EthVM/ethvm/wiki/EthVM-CLI) tool uses the awesome jq to perform lot of different and useful tasks. So, also make sure you [have it installed](https://stedolan.github.io/jq/download/):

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

Also we recommend you to have a local DNS service like `DNSmasq` (instructions for [OSX](https://gist.github.com/ogrrd/5831371) or [Linux](https://wiki.archlinux.org/index.php/dnsmasq)) to resolve custom domains and to have access directly to exposed services with aforementioned `.lan` domain.

Another different and classical approach is to edit and add these entries to `/etc/hosts` file, just like below:

```sh
# These two are mandatory
127.0.0.1       ethvm.lan        # Explorer
127.0.0.1       api.ethvm.lan    # API
```

Also, if you want to have extra entries, you can extend the hosts entries with:

```sh
127.0.0.1	kafka-1
127.0.0.1  	kafka-schema-registry
127.0.0.1	kafka-connect
127.0.0.1	zookeeper
127.0.0.1  	mongodb
# ...
```

We recommend you to take a look on the `docker-compose.yaml` file to see all registered `traefik` entries. Those entries are registered using regular labels like below:

```
'traefik.frontend.rule=Host:mongo.ethvm.${DOMAIN}'
```

## Next

[Project Structure →](https://github.com/EthVM/ethvm/wiki/Project-Structure)