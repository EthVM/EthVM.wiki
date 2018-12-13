In order to develop on EthVM, there are three possible ways of launching the environment. Choosing one or another will depend on which part you want to focus.

Before proceeding, make sure you have the [required dependencies](https://github.com/enKryptIO/ethvm/wiki/Prerequistes) properly configured. 

Also take a look on our [`ethvm.sh` CLI](https://github.com/enKryptIO/ethvm/wiki/EthVM-CLI) script as we're going to use it (and if you haven't done it yet, make `bin/` folder runnable with `chmod +x bin/*`).

## Simple

This mode is suitable for **developing mainly the front-end**. It will deploy the following `docker` services:

* MongoDB
* Redis
* API
* Explorer

Caveats: In this mode, our `ethvm.sh` script will auto deploy a fixed dataset of the first 100.000K blocks from Ethereum main net. The caveat that this imposes is that the front-end is going to loose some of its features like real time updates of blocks and other entities that usually happens when running the full mode.

Issue the following command in the terminal:

```sh
# in parent ethvm folder
$ ./bin/ethvm.sh docker up simple
```

The very first time you fire this command, it will start building the whole docker images (so the boot time will take several minutes, please be patient).

If you want to finish your development session, just write the following:

```sh
$ ./bin/ethvm.sh docker down
```

## Default

This mode is the regular one we want to use while we're working on improving the processing engine. As we're working on a better and improved version that soon will be available on develop, we're not documenting this part yet.

But if you feel adventurous, as previously explained, you can write the following in the terminal:

```sh
# in parent ethvm folder
$ ./bin/ethvm.sh docker up
```

And to finish your development session, just write the following:

```sh
$ ./bin/ethvm.sh docker down
```

## Full

This mode is not yet finished. Stay tuned!

## Next

[Tools - EthVM CLI →](https://github.com/enKryptIO/ethvm/wiki/EthVM-CLI)