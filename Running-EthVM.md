In order to develop on EthVM, there are two possible ways of launching the environment. Choosing one or another will depend on which part you want to focus while developing.

Before proceeding, make sure you have the [required dependencies](https://github.com/EthVM/ethvm/wiki/Prerequistes) properly configured. 

Also take a look on our [`ethvm.sh` CLI](https://github.com/EthVM/ethvm/wiki/EthVM-CLI) script as we're going to use it (and if you haven't done it yet, make `bin/` folder runnable with `chmod +x bin/*`).

## Simple

This mode is suitable for **developing mainly the front-end**. It will deploy the following `docker` services:

* MongoDB
* API
* Explorer

*Caveats*: In this mode, our `ethvm.sh` script will auto deploy a fixed data-set of the first 100-130K blocks from Ethereum Main Net. The only missing feature that the front-end will have is that the real time updates are absent (as the data-set is a fixed one). Apart from that, is a good way to having a look on how the explorer looks like.

Issue the following command in the terminal:

```sh
# in parent ethvm folder
$ ./bin/ethvm.sh docker up simple
```

The very first time you fire this command, it will start building the some needed docker images (so, the boot time will take several minutes, please be patient!).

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