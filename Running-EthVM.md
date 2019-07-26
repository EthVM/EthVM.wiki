In order to develop on EthVM, there are multiple possible ways of launching the environment. Choosing one or another will depend on which part you want to focus on while developing.

Before proceeding, make sure you have the [required dependencies](https://github.com/EthVM/ethvm/wiki/Prerequistes) properly installed and configured. Also, make sure your `bin/` scripts are allowed to run (just a simple `chmod +x bin/*` will be enough).

Below we describe each mode in detail:

* [Simple](#Simple)
* [Dev](#Dev)
* [Private](#Private)

## Previous considerations

If you're using Docker on Mac OS or Windows, as is using a Virtual Machine to run it properly, make sure you have added enough memory to the Docker Engine daemon, the more the merrier, but at least a minimum of `8Gb` is a good choice. Otherwise you will risk to have a crappy development experience.

## Simple

This mode is suitable for **developing mainly the front-end** with a fixed data-set of the first 130K (approx) blocks from Ethereum Ropsten network (we generate that dataset and keep it updated on a daily basis).

**Pros**:
* Useful to develop front-end.
* Useful to test how EthVM looks and feels without needing a beefy computer.

**Caveats**:
* Real time notifications are disabled.
* Data is static. 

The main docker services that are going to be running are:

* Traefik
* API
* Explorer
* Timescale / Postgres

In order to launch this mode, write the following command in the terminal:

```sh
# In parent ethvm folder
$ ./bin/docker-run.sh up --mode simple # (or use shorthand -m like: ./bin/docker-run.sh up -m simple)
```

The very first time you fire this command, it will start building some needed docker images so, the boot time will take several minutes, please be patient!.

After a couple of minutes and, if everything goes well, you can navigate directly to your browser:

```sh
# You can customize the default domain in .env file
http://ethvm.lan
```

A good idea is to keep track of the logs (in order to detect possible issues):

```sh
$ docker-compose logs -f api
$ docker-compose logs -f explorer
```

Whenever you want to finish your development session, just write the following:

```sh
$ ./bin/docker-run.sh down
```

## Dev

This mode is the regular one you want to use whenever you desire to **improve the processing engine** (i.e: everything that lies under `apps/processing`). 

By default, it will deploy the following docker services:

* Traefik - For having access to containers using custom internal domains
* Timescale - Where we store processed data
* API - The API to access our processed data
* Explorer - The explorer where we can see processed data
* Zookeeper - Needed by Kafka to run properly
* Kafka - Streaming processor
* Kafka Schema Registry - Where Avro entities are stored
* Kafka Connect - Where we register our custom connectors like our MongoSink, EthTokensList, TokenExchangeRates...
* Pgweb - A UI for inspecting the data in the db - accessible at localhost:8082

Apart from previous containers, you have the option to spin up a couple of extra ones with handy utilities for working with Kafka mainly:

* Kafka Connect UI - A complete front-end to inspect Kafka Connect sources / sinks.

**NOTES**: 

1. Keep in mind that above container is useful for aiding in development, but not mandatory, so if your are low on resources we recommend you to save CPU and memory by not launching it.

For starting your session, you can write the following in the terminal:

```sh
# in parent ethvm folder
$ ./bin/docker-run.sh up  
```

The above command will do the following:

1. Initialize Kafka and registers EthVM topics
2. Initialize Timescale and create tables with required indexes and a simple replica set with only one node
3. Builds the Avro models that are inside `apps/processing/avro` sub-project
4. Builds the fat JAR connector that is uploaded to `Kafka Connect`
5. Register into `Kafka Connect` our sinks / sources
6. Done!

After everything is setup and no errors have appeared, then nirvana is one step away! 

We are using `IntelliJ` as our main editor for everything related to `apps/processing`. As the project is a regular `gradle` multi-project, you can open import in the IDE like the image below:

![](https://i.ibb.co/2Y9j9Wc/Screen-Shot-2019-02-14-at-10-47-04.png)

After everything is configured you should obtain a proper environment for development on `apps/processing`:

![](https://i.ibb.co/1KXZh5p/Screen-Shot-2019-02-14-at-10-46-12.png)

On the other hand, the other part you need is to fill your Kafka topics with data. For doing so, right now we are using `EthereumJ` as our main source (but we are working on a Web3 Source, once that is ready proper instructions will appear here!). 

In the meantime, for using `EthereumJ`, make sure you have already initialized the `git submodules` as was mentioned in section cloning.

Second, you only need to open it in your `IntelliJ` like the following:

![](https://i.ibb.co/WzFK4nY/Screen-Shot-2019-02-14-at-11-03-08.png)

And with that you have your `IntelliJ` fully configured to start developing.

Congratulations! Happy coding!

If you want to finish your development session, just write the following:

```sh
$ ./bin/docker-run.sh down
```

## Next

[Getting Started - Inspecting Kafka →](https://github.com/EthVM/ethvm/wiki/Inspecting-Kafka)