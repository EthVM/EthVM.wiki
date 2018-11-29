## EthVM Command Line Interface Reference

This reference describes the syntax of the EthVM Command Line Interface (CLI) options and subcommands.

```
ethvm [OPTIONS] [COMMAND]
```

Runs the Pantheon Ethereum full node client.

## Options

<dl>
  <dt><code>-h, --help</code></dt>
  <dd>Show the help message and exit.</dd>
  <br>
  <dt><code>-v, --version</code></dt>
  <dd>Print version information and exit.</dd>
</dl>

***

## Commands

EthVM subcommands are: 

* `docker`

   Utility that wraps docker / docker-compose commands to spin up a EthVM development environment.

   Possible options are:

   * `ethvm docker up [full|simple]`
   * `ethvm docker down`
   * `ethvm docker rebuild`
   * `ethvm docker restart`

* `docker-build`
   
   Builds different docker images easily for EthVM project.

   Possible options are:

   * `ethvm docker-build <block-file>`
   
* `monkey`

    Utility to generate random transactions to a defined RPC endpoint.

    Possible options are:
    
    * `ethvm monkey`

<br>

### 