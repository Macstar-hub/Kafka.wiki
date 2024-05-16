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