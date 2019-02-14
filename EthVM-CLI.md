This reference describes the syntax of the EthVM CLI (Command Line Interface) sub-commands.

```
ethvm [GLOBAL_OPTIONS] [COMMAND] [ARGS...]
```

## Commands

* **`docker`**

     Utility that wraps docker / docker-compose commands to spin up an environment ready to be developed locally.

     Shortcut: **`d`**

     Possible sub-commands are:

     * `ethvm docker up [default|simple]`
       * This command will create, start and configure docker containers depending on the environment you want to develop. For more information read [Running EthVM](https://github.com/EthVM/ethvm/wiki/Running-EthVM) page.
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
   
* **`mongo`**

    Utility to operate with MongoDB.
    
    Shortcut: **`m`**

    Possible sub-commands are:

    * `ethvm mongo init`
      * Initializes MongoDB with required components for EthVM.
    * `ethvm mongo bootstrap`
      * Inserts into MongoDB a dump file with a dataset.
    * `ethvm mongo create-dump`
      * Creates a MongoDB dump file.
    * `ethvm mongo help`
      * Print the help information and exit.

* **`kafka`**

    Utility to operate with Kafka.

    Shortcut: **`k`**

    Possible sub-commands are:

    * `ethvm kafka create-topics`
      * Creates EthVM Kafka topics.
    * `ethvm kafka list-topics`
      * List current registered Kafka topics.
    * `ethvm kafka reset-topics`
      * Resets registered Kafka topics to have offset 0.
    * `ethvm mongo help`
      * Print the help information and exit.

* **`terraform`**

    Utility to operate with Terraform (not being used at the moment).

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