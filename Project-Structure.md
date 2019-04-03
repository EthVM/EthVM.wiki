This repository holds a mirage of different sub-projects that in conjunction forms EthVM (we are following the [monorepo](https://medium.com/@maoberlehner/monorepos-in-the-wild-33c6eb246cb9) way of living). 

For the main sub-projects we're working on, all of them are located under `apps/` folder:

| Directory               | Written in | Purpose                                                                                                                                                                                                                                                                     |
|:------------------------|:-----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `apps/processing`       | Kotlin     | The processing engine written in Kotlin and that uses Kafka.                                                                                                                                                                                                                |
| `apps/contracts`        | Solidity   | A set of contracts that helps to obtain tokens balances for a particular address (will be deprecated soon).                                                                                                                                                                 |
| `apps/explorer`         | VueJs      | A VueJs front-end application where users navigate to explore the Blockchain.                                                                                                                                                                                               |
| `apps/api`              | NodeJs     | A NestJs reactive API that the front-end uses to communicate with the Blockchain service.                                                                                                                                                                                   |

Also, there are a couple of other different directories, not related itself to any concrete sub-project, that lives in the parent one. Some of them are:

| Directory                    | Written in             | Purpose                                                                                                                                                                                                                                        |
|:-----------------------------|:-----------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| `bin/`                       | NodeJs / Bash          | Contains helper scripts that aids in different aspects of the development. See more information in the [CLI documentation reference](https://github.com/enKryptIO/ethvm/wiki/EthVM-CLI).                                                       |
| `postman/`                   | Postman (Js)           | A simple Postman collection that contains all `ethereum` JSON RPC calls.                                                                                                                                                                       |
| `terraform/`                 | Terraform / Kubernetes | Contains Terraform definitions to deploy EthVM on a cloud environment like AWS or DO (a work in progress, tough).                                                                                                                              |
| `docker/`                    | Docker                 | Folder that contains different `docker` images that are used by Docker Compose / Terraform.                                                                                                                                                    |
| `docker-compose.yml`         | Docker                 | This `docker-compose` file contains everything needed to setup a private environment that is ready for development.                                                                                                                            |

## Next

[Running EthVM locally →](https://github.com/EthVM/ethvm/wiki/Running-EthVM)                                                                         