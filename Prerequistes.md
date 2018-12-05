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

## Next

[Clone the repository →](https://github.com/enKryptIO/ethvm/wiki/Cloning)