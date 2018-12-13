These instructions will provide guidance to have your project up and running on your local machine for development and testing purposes. 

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