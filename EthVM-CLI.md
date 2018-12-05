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

   **NOTE**: This command has not been developed since long time, it may need a refactor. All the source code is inside `bin/monkey` folder.

   Shortcut: **`m`**

   Possible sub-commands are:
    
   * `ethvm monkey random`
     * Generates a fixed amount of random txs (regular ones, not internal ones produced by smart contracts)
   * `ethvm monkey deploy`
     * Deploys a new contract (possible values are specified in contracts.json file)
   * `ethvm monkey contract-address <txhash>`
     * Obtains the contract address for the specified tx hash (if any)
   * `ethvm monkey balance <address>`
     * Obtains the balance for the given address (if any)
   * `ethvm monkey confirm <txhash>'`
   * `ethvm monkey exec [contract-address] [method] [method-args...]`
     * Executes the specified smart contract method (no input validation, so make sure you're passing correctly arguments).

* **`mongo`**

    Utility to operate with MongoDB.
    
    Shortcut: **`m`**

    Possible sub-commands are:

    * `ethvm mongo init`
    * `ethvm mongo bootstrap`
    * `ethvm mongo create-dump`
    * `ethvm mongo help`

* **`kafka`**

    Utility to operate with Kafka.

    Shortcut: **`k`**

    Possible sub-commands are:

    * `ethvm kafka init`
    * `ethvm kafka bootstrap`
    * `ethvm kafka create-dump`
    * `ethvm mongo help`

* **`terraform`**

    Utility to operate with Kafka.

    Shortcut: **`tf`**

    Possible sub-commands are:

    * `ethvm terraform install`
      * Install terraform Prints help information.
    * `ethvm terraform help`
      * Prints help information.

* **`version`**

     Prints current version of the tool.

* **`help`**
     
     Prints help information

<br>

### 

## Next

[Deployment](https://github.com/enKryptIO/ethvm/wiki/Deployment)