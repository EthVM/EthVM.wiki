## EthVM Command Line Interface Reference

This reference describes the syntax of the EthVM Command Line Interface (CLI) options and subcommands.

```
ethvm [GLOBAL_OPTIONS] [COMMAND] [ARGS...]
```

## Global Options

<dl>
  <dt><code>-h, --help</code></dt>
  <dd>Show the help message and exit.</dd>
  <br>
  <dt><code>-v, --version</code></dt>
  <dd>Print version information and exit.</dd>
</dl>

***

## Commands

* **`docker`**

     Utility that wraps docker / docker-compose commands to spin up an environment ready to develop locally.

     Shortcut: `**d**`

     Possible subcommands are:

     * `ethvm docker up [full|simple]`
     * `ethvm docker down`
     * `ethvm docker rebuild`
     * `ethvm docker restart`

* **`docker-build`**
   
     Builds different docker images easily needed by the EthVM project.

     Shortcut: `**db**`

     Possible subcommands are:

     * `ethvm docker-build <image>`
   
* **`monkey`**

    Utility to generate random transactions, token transfer events... to a defined RPC endpoint.

    Shortcut: `**m**`

    Possible subcommands are:
    
    * `ethvm monkey random`
    * `ethvm monkey deploy`
    * `ethvm monkey contract-address <txhash>`
    * `ethvm monkey balance <address>`
    * `ethvm monkey confirm <txhash>'`
    * `ethvm monkey exec [contract-address] [method] [method-args...]`

<br>

### 