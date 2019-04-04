This reference describes the syntax of several CLI (Command Line Interface) sub-commands that are present inside `bin/` folder.

**NOTE**: In order to run correctly these commands, we recommend you to give execution permissions to 'bin/' folder with `chmod +x bin/*`.

## Commands

* **`docker-run.sh`**

     Utility that wraps docker / docker-compose commands to spin up an environment ready to be developed locally.

     Possible sub-commands are:

     * `bin/docker-run.sh up [default|simple]`
       * This command will create, start and configure docker containers depending on the environment you want to develop. For more information read [Running EthVM](https://github.com/EthVM/ethvm/wiki/Running-EthVM) page.
     * `bin/docker-run.sh start`
       * This command will start stopped docker services.
     * `bin/docker-run.sh stop`
       * This command will stop running docker services.
     * `bin/docker-run.sh down`
       * This command stops and removes docker containers, networks, images, and volumes. Use it whenever you want to stop developing on the project.
     * `bin/docker-run.sh restart`
       * This command will restart all running docker containers.
     * `bin/docker-run.sh help`
       * Prints help information.

* **`docker-build.sh`**
   
     Builds (and allows to push) different EthVM docker images needed by the EthVM project to Docker Hub.

     Possible sub-commands are:

     * `bin/docker-build.sh build <image|all>`
       * Build a docker container specified in <image> argument or build all registered images. To see a list of known images just print help.
     * `bin/docker-build.sh push <image|all>`
       * Push (using registered account) a docker container specified in <image> argument or push all registered images. To see a list of known images just print help.
     * `bin/docker-build.sh help`
       * Prints help information.
   
* **`mongo.sh`**

    Utility to operate with MongoDB.
    
    Possible sub-commands are:

    * `bin/mongo.sh init`
      * Initializes MongoDB with required components for EthVM.
    * `bin/mongo.sh bootstrap`
      * Inserts into MongoDB a dump file with a dataset.
    * `bin/mongo.sh create-dump`
      * Creates a MongoDB dump file.
    * `bin/mongo.sh help`
      * Print the help information and exit.

* **`kafka.sh`**

    Utility to operate with Kafka.

    Possible sub-commands are:

    * `bin/kafka.sh create-topics`
      * Creates EthVM Kafka topics.
    * `bin/kafka.sh list-topics`
      * List current registered Kafka topics.
    * `bin/kafka.sh reset-topics`
      * Resets registered Kafka topics to have offset 0.
    * `bin/kafka.sh help`
      * Print the help information and exit.

<br>

### 

## Next

[Deployment](https://github.com/enKryptIO/ethvm/wiki/Deployment)