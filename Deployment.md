**Work in progress**

When deploying EthVM to a server environment there are several key components to consider:

* [Kafka And Zookeeper](#kafka-and-zookeeper)
* [TimescaleDB](#timescaledb)
* [Kafka Connect](#kafka-connect)
* [Processors](#processors)

# Kafka and Zookeeper

## Transactions

It is recommended to deploy a minimum of 3 Kafka brokers, both for resiliency and because EthVM leverages [Kafka Transactions](https://www.confluent.io/blog/transactions-apache-kafka) within its processing layer. It is possible to run with less than 3 brokers, but to do so will require the addition of the following configuration properties:

```yaml
    KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
    KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
```
## Compression

# TimescaleDB

# Kafka Connect

# Processors