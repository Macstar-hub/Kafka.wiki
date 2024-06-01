### 0- For create new partion and topic: 
```bash 
./kafka-topics.sh --bootstrap-server localhost:9092 --create --topic <sample-topic> --replication-factor 3 --partitions 3
```

### 1- Add partion kafka:  
``` bash
./bin/kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic  <sample-topic> --partitions 6
```
### 2- Describe group: 
```bash
./kafka-consumer-groups.sh --describe --bootstrap-server kafka-broker:9092 --group <sample-topic>
```

### 3- List all groups:
```bash
 ./kafka-consumer-groups.sh --all-groups --list --bootstrap-server kafka-broker:9092
```
### 4- for delete consumer group : 
#### 4-1: before all disconnect all consumer from consumer group. 
#### 4-2: for reset offsets: 
```bash
./kafka-consumer-groups.sh --bootstrap-server kafka1:9091 --topic <sample-topic> --group <sample-topic-consumer-group> --execute --reset-offsets  --to-earliest
```
#### 4-3: for delete consumer group: ./kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --group <sample-topic-consumer-group> --delete

### 6- for change replication factor in the fly please act as below: 
#### 6-1: create json file as below with name increase-replication-factor.json:
#### 6-2: 
```json
{
 "version":1,
 "partitions":[
      {"topic":"sample-topic","partition":0,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":1,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":2,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":3,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":4,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":5,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":6,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":7,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":8,"replicas":[1,2,3]},
      {"topic":"sample-topic","partition":9,"replicas":[1,2,3]}
 ]
}
```
#### 6-3: run command: 
```bash 
./kafka-reassign-partitions.sh --bootstrap-server localhost:9092 --reassignment-json-file increase-replication-factor.json --execute
```
#### 6-4: for check: 
```bash 
./kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic  <sample-topic>
```
#### 6-5: for more [Help](https://stackoverflow.com/questions/64523258/reduce-topic-replication-factor-with-kafka-manager-or-kafka-cli)

### 7- kafka-mirror-maker2: 
#### 7-1: in same cluster after stop kafka mirror maker: 
```bash 
kafka-topics --bootstrap-server kafka1:9092 --delete --topic 'kafka1.*.heartbeats'
```
#### 7-2: in before any start export: 
```bash
export KAFKA_LOG4J_OPTS="-Dlog4j.configuration=file:/etc/kafka/connect-log4j.properties"
```
#### 7-3: for delete all heathbeat topic 
topic:
```bash
kafka-topics --bootstrap-server kafka1:9092 --delete --topic 'kafka1.*.heartbeats'
```
#### 7-4: for replace all topic name with new topic name: 
```bash
sed -i 's/kafka2/kafka_test2/g' mm2.properties
```
#### 7-5: for mirror maker start: 
```bash
connect-mirror-maker mm2.properties
```

#### 8: for remaning messages:
```bash 
./kafka-run-class.sh kafka.admin.ConsumerGroupCommand \
    --group sample-topic-group \
    --bootstrap-server kafka:9092 \
    --describe
```
#### 8-1: where is LAG is remmaning message on this topic 

#### 9: how to add retention time: 

```bash 
./kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type topics --entity-name sample-topic --add-config retention.ms=432000000
```
#### 9-1: For delete Or reset retenation time: 
```bash 
./kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type topics --entity-name sample-topic  --delete-config retention.ms
```

#### 10: how to see retition time specific kafka topics:

```bash 
./kafka-topics.sh --bootstrap-server kafka1:9092 --describe sample-topic 
```

#### 11: for delete consumer group id fromn specific topic: 
```bash 
./kafka-consumer-groups.sh --bootstrap-server kafka1:9092 --delete-offsets --group sample-topic -group  --topic sample-topic
```
#### 12: for reset offset excute [command](https://gist.github.com/marwei/cd40657c481f94ebe273ecc16601674b)
#### 13: for show all config in topic: 

```bash
./kafka-configs.sh --bootstrap-server kafka1:9092 --entity-type topics --entity-name sample-topic --describe --all
```

#### 14: for enable JMX port in kafka:
#### 14-1: Edit 
```bash
bin/kafka-run-class.sh and set KAFKA_JMX_OPTS variable
```
#### 14-1-1: 
```bash
KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote=true -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=localhost -Djava.net.preferIPv4Stack=true"
```
#### 14-2: Update bin/kafka-server-start.sh add the below line
#### 14-2-1: 
```bash
export JMX_PORT=1616
```
#### 15: Log size dir: 
```bash 
/bin/kafka-log-dirs.sh --describe --bootstrap-server <KafakBrokerHost>:<KafakBrokerPort> --topic-list <YourTopic>
```
#### 15-1: for check all kafka log dir size please exec above command.

#### 16: for delete all event partition from spcefic topic exec as below :
#### 16-1: create json file with: 
``` bash 
vim /delete-partition-event.dir/json-creator.sh
```
#### 16-1-1: set partition number and topic name
#### 16-2: if used strimzi 
```bash
kubectl cp topic-test.json -c kafka kafka/kafka-cluster-green-kafka-8:/tmp
```
#### 16-3: 
```bash
./kafka-delete-records.sh --bootstrap-server localhost:9092 --offset-json-file /tmp/topic-test.json
```
#### 17: for change broker level [config](https://docs.confluent.io/platform/current/installation/configuration/topic-configs.html)

### 17-1: for add config:
```bash
./kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type brokers --entity-name 8 --add-config 
log.cleaner.delete.retention.ms=3600000
```
#### 17-2: for describe:
```bash
./kafka-configs.sh --bootstrap-server localhost:9092 --describe --entity-type brokers --entity-name <broker-id>
```
#### 17-3: for delete:
```bash
./kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type brokers --entity-name <broker-id> --delete-config 
log.cleaner.delete.retention.hour
```
### 18: How To Get All topic level config: 
```bash 
/opt/kafka/bin/kafka-configs.sh --bootstrap-server localhost:9092 --describe --entity-type topics --entity-name <sample-topic>  --all
```

### 18: How To Find Witch Topic Exist On Broker: 
```bash 
/opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic <sample-topic-name> | awk '{print $6}' | sort -n | uniq
```

#### 19: For change topic level segmention byte: 
```bash 
/opt/kafka/bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type topics --entity-name <sample-topic>  --add-config segment.bytes=300000000
```
#### 20: For Define Log Size with specific topic:
```bash 
/opt/kafka/bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type topics --entity-name <sample-topic>  --add-config retention.bytes=90000000
```

### 20-1: Note
* if in retention policy longer rtaintion is valid for example if we have 1000 ms retenain.ms and 100000 retain.bytes and if in 1000ms just 5000 bytes write in active segment so kafka wait untill 100000 bytes to fill in active segment and if segment.bytes also set to 100000 bytes.
> For example we have expected from kafka to delete all old record longer 90 MB with below example config:
segment.bytes: 300000000 -> Active segment rolle out to old segment in 300 MB Size,
retention.byte: 90000000 -> If old segment in bigger than  90MB must be cleanup.policy
log.retention.check.interval.ms=300000 ->  Execute retaintion thread in every 30 s
cleanup.policy=delete                  -> Clean up policy must set to delete after retaintion policy meet.