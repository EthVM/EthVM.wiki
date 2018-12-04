This project uses sub-modules in some of the `apps` folder. It's important to have this into consideration to avoid having issues when sub-modules are not properly initialized.

## Clone the project recursively (or init sub-modules)

If you haven't cloned yet the repository, just type this command:

```sh
$ git clone --recursive https://github.com/enKryptIO/ethvm.git
```

Otherwise, if you have already cloned it without specifying `--recursive` flag, just write the following commands in the terminal:

```sh
# in parent ethvm folder
$ git submodule init
$ git submodule update
```
Also, make sure you are on the right branch for the sub-modules: