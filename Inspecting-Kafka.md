When you are starting with Kafka, sometimes, it's very "difficult" to understand what's going on below the surface. In our case, what we showcase to the Explorer front-end is the result of processing with Kafka Streams among other components.

To aid in debugging with this particular part, specially whenever you're working with the **processing** code, we have added support to well known Kafka management front-ends and utilities.

## Landoop Lenses

[Lenses](https://www.landoop.com/lenses-overview/) is a magnificent Kafka related front-end that allows, among other things, to do the following:

* View and Query Kafka Topic Data (Avro & JSON) - Browse and query with Lenses SQL
* View data topologies and monitor every aspect of your Kafka cluster
* View and manage your Data Schemas
* Build and monitor ETL pipelines with open source Kafka Connectors
* Execute KStreams processors instrumented in SQL in Kubernetes or Connector workers
* Set up alerting and external notifications on liveliness of streaming systems
* Data governance: Auditing on all actions, data lineage & multi-tenancy
* Fine-grained security. Role based access with LDAP support
* Manage Quotas, ACLs

Below you can see a couple of screenshots with data that comes directly from EthVM:

![](https://i.ibb.co/7yDTxr6/Screen-Shot-2019-02-18-at-10-49-22.png)
![](https://i.ibb.co/vDXJpt0/Screen-Shot-2019-02-18-at-10-49-41.png)
![](https://i.ibb.co/3mZxDtG/Screen-Shot-2019-02-18-at-10-50-23.png)

As you can see, Lenses allows you to use the full power of Kafka in a complete different way than with our Explorer front-end. It's also a tool that can be used to research Ethereum data easily.

### How to obtain a License

In order to work, Lenses needs a license (as is just a commercial product). The good part is that if you're going to use it for development purposes, you can obtain a free developer license.

In order to do so, just navigate to the following URL: [Lenses License URL](https://www.landoop.com/downloads/lenses/)

Once you have received the email with the license URL, you only need to update the `.env` file:

```sh
# Inside .env file
# [...]
# Lenses - Obtain your license URL here: https://www.landoop.com/downloads/lenses/
# NOTE: Paste the URL without double quotes:
# LENSES_LICENSE_URL=https://dl.lenses.stream/d/?id=1234-1234-1234-1234-1234
LENSES_LICENSE_URL=https://dl.lenses.stream/d/?id=1234-1234-1234-1234-1234
```

To use it, first just proceed to bring up the processing environment first:

```sh
# Parent ethvm folder
$ bin/ethvm.sh docker up
```

Wait a couple of minutes to end and after that:

```sh
# Parent ethvm folder
$ docker-compose up -d lenses
```

If everything goes well, you can navigate to `http://localhost:9991` and be greeted with the login screen (the user is `admin` and the password `admin`).

# KSQL

To be written

## Next

[Tools - EthVM CLI →](https://github.com/enKryptIO/ethvm/wiki/EthVM-CLI)