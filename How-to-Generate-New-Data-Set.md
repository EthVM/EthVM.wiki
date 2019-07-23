**Prior to starting the docker containers, update parity node peers by:**
1. Open _.env_ file in root folder
2. Configure `PARITY_MIN_PEERS` and` PARITY_MAX_PEERS` to greater than 0 (e.g. 30, 60) and start parity service by:

`docker-compose up parity`

2. Watch parity logs for number of blocks synced and stop it when happy with the number of blocks
4. Reconfigure `PARITY_MIN_PEERS` and `PARITY_MAX_PEERS` for 0 peers

**How to process:** 
1. Start docker containers in root folder : 

`/bin/docker-run.sh up -m dev `

Wait for the containers and topics finish initializing.  

2. Meanwhile open the project with Java IDE, navigate and open : 

_./apps/processing/kafka-streams/src/main/kotlin/com/ethvm/kafka/streams/Main.kt_

Make sure that com.ethvm.kafka.streams.MainKt debug configuration has JRE 1.8

3. Once docker script has finished. Run Main.kt 

Wait for all the processes to finish. It depends by how many blocks you downloaded. You can check that by running:

`docker stats`

_db-principal container should be around or below 10% CPU_

4. open postgres client  by default it is at http://localhost:8082/ 
connect to: db-principal;
and run query:

` update metadata set value = 'false' where key = 'sync_status';`

5. Check the explorer app has no errors (by default http://ethvm.lan)

6. Create Dataset back up by running:

`bin/postgres.sh dump`

7. If you want to upload the dump run

`bin/postgres.sh upload-dump`