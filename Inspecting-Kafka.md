When you are starting with Kafka, sometimes, it's very "difficult" to understand what's going on below the surface. In our case, what we showcase to the Explorer front-end is the result of processing the Ethereum blockchain with Kafka Streams.

To aid in debugging with this particular part, specially whenever you're working with the **processing** code, we have already have a couple of useful utilities that you can find on the `docker-compose.yml` file. 

Some of them are the following:

## Kafka Manager

[Kafka Manager](https://github.com/yahoo/kafka-manager) is an Open Source tool for inspecting, managing and see at a glance any Kafka cluster. It allows you to do the following:

- Manage multiple clusters
- Easy inspection of cluster state (topics, consumers, offsets, brokers, replica distribution, partition distribution)
- Run preferred replica election
- Generate partition assignments with option to select brokers to use
- Run reassignment of partition (based on generated assignments)
- Create a topic with optional topic configs (0.8.1.1 has different configs than 0.8.2+)
- Delete topic (only supported on 0.8.2+ and remember set delete.topic.enable=true in broker config)
- Topic list now indicates topics marked for deletion (only supported on 0.8.2+)
- Batch generate partition assignments for multiple topics with option to select brokers to use
- Batch run reassignment of partition for multiple topics
- Add partitions to existing topic
- Update config for existing topic
- Optionally enable JMX polling for broker level and topic level metrics.
- Optionally filter out consumers that do not have ids/ owners/ & offsets/ directories in zookeeper.

It's very useful to see in a graphical way all the topics that EthVM needs in order to process the Ethereum blockchain.

![](https://i.imgur.com/xCY8jsk.png)

### How to use it

To use it, first just proceed to bring up the processing environment first:

```sh
# Parent ethvm folder
$ bin/docker-run.sh up default
```

Wait a couple of minutes to end and after that:

```sh
# Parent ethvm folder
$ docker-compose up -d kafka-manager
```

If everything goes well, you can navigate to `http://localhost:9000` and be greeted with the admin panel. After that, just add a cluster with the following params:

![](https://i.imgur.com/EWHvLcp.png)

## Kafka Connect UI

Kafka Connect plays an important role in order to ingest data and also as well to save data to Postgres/Timescale. With  you can see easily the registered sources and sinks.

![](https://i.imgur.com/9lkTUn7.png)

### How to use it

To use it, first just proceed to bring up the processing environment first:

```sh
# Parent ethvm folder
$ bin/docker-run.sh up default
```

Wait a couple of minutes to end and after that:

```sh
# Parent ethvm folder
$ docker-compose up -d kafka-connect-ui
```

If everything goes well, you can navigate to `http://localhost:8000` and see the welcome page.

## Next

[Tools - EthVM CLI →](https://github.com/enKryptIO/ethvm/wiki/EthVM-CLI)