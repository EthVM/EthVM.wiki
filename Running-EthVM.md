In order to develop on EthVM, there are two possible ways of launching the environment. Choosing one or another will depend on which part you want to focus while developing.

Before proceeding, make sure you have the [required dependencies](https://github.com/EthVM/ethvm/wiki/Prerequistes) properly configured. 

Also take a look on our [`ethvm.sh` CLI](https://github.com/EthVM/ethvm/wiki/EthVM-CLI) script as we're going to use it (and if you haven't done it yet, make `bin/` folder runnable with `chmod +x bin/*`).

## Simple

This mode is suitable for **developing mainly the front-end** with a fixed data-set of the first 100-130K blocks from Ethereum Main Net (with the caveat of having the real time notifications absent). It will deploy the following `docker` services:

* Traefik
* MongoDB
* API
* Explorer

Issue the following command in the terminal:

```sh
# in parent ethvm folder
$ ./bin/ethvm.sh docker up simple
```

The very first time you fire this command, it will start building some needed docker images (so, the boot time will take several minutes, please be patient!).

After a couple of minutes, you can navigate directly to your browser (using your configured domain, by default is `lan`):

```sh
http://ethvm.lan
```

A good idea is to keep track of the logs (so you will detect possible issues):

```sh
$ docker-compose logs -f api
$ docker-compose logs -f explorer
```

Whenever you want to finish your development session, just write the following:

```sh
$ ./bin/ethvm.sh docker down
```

## Default

This mode is the regular one you want to use whenever you desire to **improve the processing engine** (i.e: everything that lies under `apps/processing`). 

It will deploy the following docker services:

* Traefik - For having access to containers using custom internal domains
* MongoDB - Where we store processed data
* API - The API to access our processed data
* Explorer - The explorer where we can see processed data
* Zookeeper - Needed by Kafka to run properly
* Kafka - 
* Kafka Schema Registry - Where Avro entities are stored
* Kafka Connect - Where we register our custom processors like our MongoSink, EthTokensList, TokenExchangeRates...

Apart from previous containers, it will spin up a couple of extra ones with handy utilities for working with Kafka mainly:

* Kafka Rest Proxy - This exposes several parts of Kafka to be usable via an API
* Kafka Connect UI - It displays useful information about Kafka Connect, as long as it display registered sinks / sources.
* Kafka Topics UI - Displays all current registered topics and what's data have been inserted (useful to double check that everything is working as expected).
* ZooNavigator API - Exposes an API for Zookeeper
* ZooNavigator Web - It displays useful information related to Zookeeper
* KSQL Server - It creates an instance of KSQL Server that will allow you to use KSQL CLI
* KSQL CLI - If you want to play with some of cool features of KSQL before testing with Kafka Streams, this image will be useful.

**NOTES**: 

1. Keep in mind, that above containers are useful for aiding in development, but not mandatory, so if your are low on resources we recommend to shut down those to save CPU cycles and memory (a simple `docker-compose stop kafka ksql-server...` will be enough, take a list of the names in the `docker-compose.yaml` file).
2. If you're using Docker on Mac OS, make sure you have added enough memory to the Docker Engine (the more the better or at least a minimum of 6Gb will be ideal. If you don't do it, you're risking yourself to saturate your machine).

For starting your session, you can write the following in the terminal:

```sh
# in parent ethvm folder
$ ./bin/ethvm.sh docker up
```

The above command will do the following:

1. Initializes Kafka registering EthVM topics
2. Initalizes MongoDB creating collection with required indexes and a simple replica set with only one node
3. Builds our Avro models that are inside `apps/processing/avro` subproject
4. Builds our fat JAR connector that is uploaded to `Kafka Connect`
5. Register into `Kafka Connect` our sinks / sources
6. Done!

After everything is setup and no errors has appeared, the next is to start developing. We are using `IntelliJ` as our main editor for everything related to `apps/processing`. 

As the project is a regular `gradle` multi-project, you can open import in the IDE like the image below:

![](https://i.ibb.co/2Y9j9Wc/Screen-Shot-2019-02-14-at-10-47-04.png)

After everything is configure you should obtain a proper environment for development on `apps/processing`:

![](https://i.ibb.co/1KXZh5p/Screen-Shot-2019-02-14-at-10-46-12.png)

On the other hand, the other part you need is to fill your Kafka topics with data. For doing so, right now we are using `EthereumJ` as our main source (but we are working on a Web3 Source, once that is ready proper instructions will appear here!). 

In the meantime, for using `EthereumJ`, make sure you have already have initialized the `git submodules` as it was mentioned in section cloning.

Second, you only need to open it in your `IntelliJ` like the following:

![](https://i.ibb.co/WzFK4nY/Screen-Shot-2019-02-14-at-11-03-08.png)

And with that you have your `IntelliJ` fully configured to start developing.

In order to run what we usually do is a two step process:

1. We run `EthereumJ` to fetch a concrete number of blocks from Main Net (as is the fastest network)
2. We run our Processing to process those fetched blocks

**NOTE**: You can run both at the same time, but keep in mind what we mentioned before about having a beefy machine on your hands.

The main class that we use to fetch blocks in `EthereumJ` is called `EthereumKafkaStarter` (also, `EthereumJ` offers a neat feature to stop fetching more blocks if a certain number has been reached, so it's useful to grab a bunch of blocks and later process them).

![](https://i.ibb.co/cQ32CGf/Screen-Shot-2019-02-14-at-11-13-45.png)

As you can see `Intellij` offers you a way to directly run the `main` method, so press Play to fetch the blocks.

Once the block fetching is finished (or while the process is running), you can go to your other `IntelliJ` and run our processors like below:

![](https://i.ibb.co/6rPYj5k/Screen-Shot-2019-02-14-at-11-18-11.png)

After executing the last class, everything will start processing like "crazy". If everything goes well, you will see how your MongoDB instance is being populated with processed data (and double check on the Explorer).

And to finish your development session, just write the following:

```sh
$ ./bin/ethvm.sh docker down
```

Happy coding!

## Next

[Getting Started - Debugging Kafka →](https://github.com/EthVM/ethvm/wiki/Debugging-Kafka)