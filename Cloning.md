This project uses sub-modules in some of the `apps` folder. It's important to have this into consideration to avoid having issues when sub-modules are not properly initialized.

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

Normally the sub-modules are fixed at a particular commit. If you want to stay at the top, make sure you explicitly change to a branch. Just like this:

```sh
# in parent ethvm folder
$ cd apps/ethereumj
$ git checkout develop   # or the branch you want to work on
```

## Next

[Project Structure →](https://github.com/enKryptIO/ethvm/wiki/Project-Structure)