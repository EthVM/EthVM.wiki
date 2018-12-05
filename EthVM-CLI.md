This reference describes the syntax of the EthVM CLI (Command Line Interface) sub-commands.

```
ethvm [GLOBAL_OPTIONS] [COMMAND] [ARGS...]
```

## Commands

* **`docker`**

     Utility that wraps docker / docker-compose commands to spin up an environment ready to be developed locally.

     Shortcut: **`d`**

     Possible sub-commands are:

     * `ethvm docker up [default|full|simple]`
       * This command will create, start and configure docker containers depending on the environment you want to develop. For more information read [Running EthVM](https://github.com/enKryptIO/ethvm/wiki/Running-EthVM) page.
     * `ethvm docker start`
       * This command will start stopped docker services.
     * `ethvm docker stop`
       * This command will stop running docker services.
     * `ethvm docker down`
       * This command stops and removes docker containers, networks, images, and volumes. Use it whenever you want to stop developing on the project.
     * `ethvm docker restart`
       * This command will restart all running docker containers.
     * `ethvm docker help`
       * Prints help information.

* **`docker-build`**
   
     Builds (and allows to push) different EthVM docker images needed by the EthVM project.

     Shortcut: **`db`**

     Possible sub-commands are:

     * `ethvm docker-build build <image|all>`
       * Build a docker container specified in <image> argument or build all registered images. To see a list of known images just print help.
     * `ethvm docker-build push <image|all>`
       * Push (using registered account) a docker container specified in <image> argument or push all registered images. To see a list of known images just print help.
     * `ethvm docker-build help`
       * Prints help information.
   
* **`monkey`**

    Utility to generate random transactions, token transfer events... to a defined RPC endpoint.

    Shortcut: **`m`**

    Possible sub-commands are:
    
    * `ethvm monkey random`
    * `ethvm monkey deploy`
    * `ethvm monkey contract-address <txhash>`
    * `ethvm monkey balance <address>`
    * `ethvm monkey confirm <txhash>'`
    * `ethvm monkey exec [contract-address] [method] [method-args...]`

<br>

### 