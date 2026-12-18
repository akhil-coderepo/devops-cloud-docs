# Kafka — Configure and integrate

Install a single KRaft node from [README.md](./README.md) (image `apache/kafka:4.4.0`). This file starts after the broker accepts connections. Questions: [interview-questions.md](./interview-questions.md), section A through F, in that order.

---

## 1. The broker is up

```bash
docker exec -it kafka /opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092
```

If this fails, fix listeners and `KAFKA_ADVERTISED_LISTENERS` before you create a topic. A client outside the container must use the advertised address, not the container-only name, unless it shares the Docker network.

---

## 2. Topic, then one producer, then one consumer

```bash
docker exec kafka /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create --topic orders --partitions 3 --replication-factor 1

docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh \
  --bootstrap-server localhost:9092 --topic orders

docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 --topic orders --from-beginning
```

Type a line in the producer. It appears in the consumer. Partition count 3 is the lab. Replication factor 1 is the lab. Production is replication factor 3 across three brokers, which this single container is not.

---

## 3. A real producer setting

In application config, in this order:

1. `acks=all`
2. `enable.idempotence=true`
3. A key that is the entity you need ordered (order id, account id), not a constant
4. Retries left on

Then run the console consumer in a group:

```bash
docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 --topic orders --group billing --from-beginning
```

Restart that consumer. It must not re-read records it committed. `--from-beginning` on an **existing** group does not rewind committed offsets. A new group name does.

---

## 4. Prove lag

Stop the consumer. Produce more. Describe the group:

```bash
docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh \
  --bootstrap-server localhost:9092 --describe --group billing
```

`LAG` greater than zero with the process stopped is expected. Lag with the process running and idle is the handler or the downstream, not “Kafka is slow.”

---

## 5. Production shape (do not pretend the lab is this)

1. Three brokers, three AZs, KRaft controllers as a quorum of three.
2. Topic replication factor 3, `min.insync.replicas=2`.
3. TLS and an ACL per application principal. No shared superuser. No PLAINTEXT listener left open.
4. Retention sized to the disk and the replay window.
5. Consumers commit **after** the database write. Poison messages go to a dead-letter topic after a limit.
6. On AWS, Amazon MSK is the same client contract. It does not fix a bad key or a single partition.

Clients in EKS use the bootstrap brokers’ DNS, a NetworkPolicy that allows 9092, and secrets for SASL from Secrets Manager. The cluster is not something you install with Helm next to the app unless you are the platform team and you meant to operate brokers.

---

## 6. Integrate

| System | Role |
|--------|------|
| App | Produces and consumes |
| Schema | Agree the payload before you compact or evolve it |
| Connect | Sink or source; read the task error before restarting |
| Observability | Consumer lag alert, under-replicated partitions, disk |

A deploy of the app is still Jenkins or GitOps. Kafka does not deploy itself.
