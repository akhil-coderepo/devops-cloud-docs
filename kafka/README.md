# Apache Kafka Installation Guide

After install, follow [guide.md](./guide.md) in order. Questions: [interview-questions.md](./interview-questions.md).

**Version:** 4.4.0 (released 22 Oct 2026)  
**Official downloads:** https://kafka.apache.org/community/downloads/  
**Docker image:** `apache/kafka:4.4.0`

> Kafka 4.x uses **KRaft** (ZooKeeper-free) by default. Prefer KRaft for all new installs.

---

## Prerequisites

- Docker 24+ **or** Java 17+
- Minimum 2 CPU, 4 GB RAM (lab); 8 GB+ for multi-broker
- Ports: `9092` (clients), `9093` (controller, KRaft)

---

## Option A — Docker (single-node KRaft, recommended lab)

```bash
docker run -d \
  --name kafka \
  --restart=unless-stopped \
  -p 9092:9092 \
  -e KAFKA_NODE_ID=1 \
  -e KAFKA_PROCESS_ROLES=broker,controller \
  -e KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093 \
  -e KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092 \
  -e KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER \
  -e KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT \
  -e KAFKA_CONTROLLER_QUORUM_VOTERS=1@localhost:9093 \
  -e KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1 \
  -e KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1 \
  -e KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS=0 \
  -e CLUSTER_ID=MkU3OEVBNTcwNTJENDM2Qk \
  apache/kafka:4.4.0
```

### Verify

```bash
docker exec -it kafka /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 --list
```

### Create topic, produce, consume

```bash
docker exec -it kafka /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create --topic demo --partitions 3 --replication-factor 1

docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh \
  --bootstrap-server localhost:9092 --topic demo
# type a message, Ctrl+C to exit

docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh \
  --bootstrap-server localhost:9092 --topic demo --from-beginning
```

---

## Option B — Docker Compose (KRaft)

Save as `docker-compose.yml`:

```yaml
services:
  kafka:
    image: apache/kafka:4.4.0
    container_name: kafka
    restart: unless-stopped
    ports:
      - "9092:9092"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@localhost:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
```

```bash
docker compose up -d
docker compose logs -f kafka
```

---

## Option C — Binary (Linux)

### 1. Download

```bash
wget https://downloads.apache.org/kafka/4.4.0/kafka_2.13-4.4.0.tgz
tar -xzf kafka_2.13-4.4.0.tgz
cd kafka_2.13-4.4.0
```

### 2. Generate cluster ID & format storage

```bash
KAFKA_CLUSTER_ID="$(bin/kafka-storage.sh random-uuid)"
echo "Cluster ID: $KAFKA_CLUSTER_ID"

bin/kafka-storage.sh format -t "$KAFKA_CLUSTER_ID" -c config/kraft/server.properties
```

### 3. Start

```bash
bin/kafka-server-start.sh config/kraft/server.properties
```

### 4. Verify

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --list
```

---

## Native image (optional)

```bash
docker pull apache/kafka-native:4.4.0
```

Faster cold start for constrained environments; feature parity may differ—use `apache/kafka` for full labs.

---

## Post-install checklist

- [ ] Broker listens on `9092`
- [ ] Topic create / produce / consume works
- [ ] Consumer group shows with `kafka-consumer-groups.sh --describe`
- [ ] For production: set replication factor ≥ 3, enable TLS + SASL, separate controller voters

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| Clients can't connect | Fix `KAFKA_ADVERTISED_LISTENERS` to a hostname clients can resolve |
| Topic creation fails (replication) | Match RF to broker count (lab = 1) |
| Disk full / slow | Tune log retention (`log.retention.hours`) and segment size |
| Mixed ZK + KRaft configs | Do not mix; Kafka 4.x is KRaft-first |

---

## Interview talking points

- **KRaft vs ZooKeeper:** Controllers stored in Kafka metadata log; simpler ops, fewer moving parts.
- **Partitions & consumer groups:** Parallelism = partitions; one consumer per partition per group.
- **ISR / acks:** `acks=all` + `min.insync.replicas` for durability.
- **Exactly-once:** Idempotent producer + transactions.
- **Retention:** Time/size-based; compaction for changelog topics (Kafka Streams / CQRS).
- **Schema Registry / Connect / Streams:** Ecosystem around Kafka for ETL and stream processing.
