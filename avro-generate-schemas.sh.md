## Description

In order to update our custom Avro schemas, you can run this little utility that will do it automatically for you.

Just run `bin/avro-generate-schemas.sh` script utility in parent folder. Updated schemas will be stored on `Bolt` inside package `io.enkrypt.bolt.models` and in `go-ethereum` inside package `ethvm/models`.

