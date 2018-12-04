This project uses sub-modules in some of the `apps` folder. It's important to have this into consideration to avoid having issues when sub-modules are not properly initialized.

### Clone the project recursively (or init sub-modules)

```sh
$ git clone --recursive https://github.com/enKryptIO/ethvm.git
```

Otherwise, if you have already cloned it without specifying `--recursive` flag, just issue the following command in the terminal (and it will fetch everything):

```sh
# in parent ethvm folder
$ git submodule init
$ git submodule update
$ cd apps/ethereumj && git checkout develop # (or the branch you want to work on, usually stick to develop)
```