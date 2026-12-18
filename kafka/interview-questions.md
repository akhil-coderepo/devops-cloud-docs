# Kafka Interview Questions (Scenario-Based)

Senior bank for Kafka 4.x with KRaft. Install steps stay in [README.md](./README.md). ZooKeeper is not the default you propose for a new cluster.

---

## A. Brokers, KRaft, topics

**S1. A new cluster was designed with one broker “for simplicity.”**  
**A:** One broker is a lab. Production topics need a replication factor of 3 and `min.insync.replicas` of 2 so one broker loss is not data loss. Spread brokers across AZs. A replication factor of 3 on one broker cannot be satisfied.

**S2. The cluster has three brokers in one AZ.**  
**A:** An AZ failure takes the quorum and every replica. Place brokers in three AZs and set the topic’s rack awareness so replicas are not piled into one rack. Clients must also survive an AZ; a single consumer in the failed AZ is an application outage even if Kafka is up.

**S3. Why is there no ZooKeeper in the design?**  
**A:** Kafka 4 uses KRaft. Controllers (combined or separate) replicate the metadata log. You operate a controller quorum, not a second ZooKeeper cluster. Combined mode is fine for a lab. Separate controller nodes are what you use when broker load must not pause metadata.

**S4. Controller quorum lost one of three members.**  
**A:** A three-node quorum tolerates one loss. Do not restart the other two “to be safe.” Replace the lost controller and let it catch up. Losing two of three is an outage. Do not run a two-controller quorum.

**S5. You created a topic with one partition and the consumer group cannot keep up.**  
**A:** Parallelism is capped by partitions. One partition means one active consumer in the group. Add partitions (ordering by key is now only per new partition assignment; existing key order guarantees do not magically span the new split). Don’t add consumers beyond the partition count and expect them to read.

---

## B. Producers

**S6. `acks=1` and a broker died after the ack. The message is gone.**  
**A:** `acks=1` returns when the leader wrote it, before followers did. Use `acks=all` with `min.insync.replicas=2` so the ack means the ISR has it. Throughput drops. That is the trade for not losing acknowledged messages.

**S7. The producer retries and you see duplicates.**  
**A:** Retries without idempotence can duplicate. Enable idempotent producer (`enable.idempotence=true`, which forces sane acks and in-flight limits). That gives you one copy per partition for that producer session. It is not an end-to-end exactly-once business transaction by itself.

**S8. Idempotence is on and you still see duplicates in the database.**  
**A:** The consumer processed the message, crashed before committing the offset, and processed it again. Exactly-once into your database needs an idempotent write (key) or a transaction that commits the offset with the DB write. Kafka idempotence does not cover the consumer’s side effect.

**S9. `max.in.flight.requests.per.connection` was raised and order broke.**  
**A:** Multiple in-flight requests can reorder on retry. Idempotence allows a small in-flight window and still preserves order per partition. A large window without it does not. Ordering is per partition key, never global across partitions.

**S10. A producer timeout storm started after a brief network blip.**  
**A:** `delivery.timeout.ms` expired and the app treated timeouts as unknown. Some records landed, some did not. The app must use idempotence and retries, and it must not create a second producer that resends blindly without the same transactional or idempotent identity. Look at broker request handlers and ISR before you scale producers.

---

## C. Consumers and lag

**S11. Consumer lag grows. CPU on the consumer is idle.**  
**A:** The consumer is blocked on the downstream (database, HTTP), or `max.poll.interval.ms` is being approached so it stops fetching, or the partition count is one. Lag with idle CPU is usually downstream or too few partitions, not “Kafka is slow.”

**S12. The group rebalances every minute.**  
**A:** Poll interval exceeded, heartbeats missed (`session.timeout.ms`), or a pod restart loop. A rebalance storm pauses everyone. Lengthen the poll interval only if processing is legitimately long, and fix the crash loop. Cooperative rebalance reduces the stop-the-world if the clients support it.

**S13. `auto.offset.reset=latest` on a new group skipped the backlog you needed to replay.**  
**A:** `latest` starts at the end. `earliest` reads retained history. A new group name is a new offset. Pick the reset on purpose. Don’t change the group name as a “retry” unless you mean to reprocess or to skip.

**S14. One poison message blocks a partition forever.**  
**A:** The consumer crashes on that offset, restarts, and crashes again. Send it to a dead-letter topic after N tries and commit past it, or fix the handler. Stopping the group to save one bad record stalls every later record on that partition.

**S15. You committed offsets and then the process failed before the database write.**  
**A:** You acknowledged work you did not finish. Commit after the side effect, or use a transactional outbox. Committing before the write is how you lose messages with a green consumer.

**S16. Lag is zero and users still say events are late.**  
**A:** Lag is the consumer, not the producer path. The producer may be buffering (`linger.ms`), or the event was late before it was produced. Check produce time versus event time. Zero lag does not mean the pipeline is on time.

---

## D. Retention, keys, and storage

**S17. A topic ran the disk to 100% and brokers went offline.**  
**A:** Retention (`retention.ms` or `retention.bytes`) is too high for the disk, or a consumer stopped and you were afraid to delete. Kafka is not an infinite disk. Set retention to the replay window you can afford, alert on disk, and keep a partition count you can actually rebalance. A full disk is an availability incident, not a storage surprise.

**S18. Compaction was turned on and a consumer still sees old values.**  
**A:** Compaction is asynchronous and keeps the latest keyed record, not a database. Tombstones need time and `delete.retention.ms`. Unkeyed records are not compacted the way people expect. Don’t use compaction as a cache invalidation system without understanding the lag.

**S19. All messages used the same key “so we keep order.”**  
**A:** One key is one partition. You serialized the entire topic onto one consumer. Key by an entity id that matches the order you need (account, aggregate), and let other keys use other partitions.

**S20. You increased partitions on a keyed topic and order looks wrong.**  
**A:** The partition for a key is `hash(key) % partitionCount`. Changing the count moves keys. Old records stay where they were; new records follow the new mapping. Downstream order per key breaks across the change. Plan partition counts. Don’t resize casually.

---

## E. Security and multi-team

**S21. Every application uses one principal that can read every topic.**  
**A:** ACLs per application principal: write on its topic, read on its group and topic, describe only where needed. A shared superuser is how a test job wipes a prod topic. On AWS, SASL or IAM auth on MSK beats PLAINTEXT on a public listener.

**S22. PLAINTEXT listeners are open in the VPC “because TLS was hard.”**  
**A:** Anyone on the network can produce and consume. Turn on TLS and SASL (or MSK IAM). Close the plaintext listener after clients migrate. Don’t leave both forever.

**S23. A team’s consumer group was deleted by another team.**  
**A:** Group IDs are a global namespace with weak guards unless ACLs deny it. Prefix group IDs by service and ACL `DELETE` on groups. Document the group id in the same repo as the consumer.

---

## F. MSK, Connect, and operations

**S24. Self-managed Kafka versus Amazon MSK, they ask you to choose.**  
**A:** MSK runs brokers and patching; you still own topic design, partitions, retention, client timeouts, and consumer idempotence. Self-managed is for a team that will run KRaft, disk, and upgrades. Don’t pick self-managed to avoid learning partitions. The failure modes in this file exist on both.

**S25. Kafka Connect tasks are failed and the sink connector is red.**  
**A:** Read the task error: bad transform, schema mismatch, or the sink (S3, database) rejected the batch. Connect will retry and can block a topic if errors are set to fail. Dead-letter the bad records if the business allows, and fix the schema. Restarting the connector without reading the error repeats it.

**S26. You need a second region copy.**  
**A:** MirrorMaker 2 replicates topics and can translate consumer group offsets. It is asynchronous. It is not a single quorum across regions. Design for lag and for what happens when the source region is gone. Don’t promise zero RPO because MM2 exists.

**S27. Under-replicated partitions alert fired after a deploy.**  
**A:** A broker is down, slow, or out of ISR. See which broker left the ISR and why (disk, network, GC). Don’t raise `unclean.leader.election` to green the alert. An unclean election serves stale data. Restore the follower.

**S28. A consumer must replay yesterday.**  
**A:** If retention still holds the data, reset the group offsets to the timestamp and restart consumers in a controlled way (stop the group first so you don’t fight a live member). If retention already dropped the segments, the data is gone. Replay is a retention decision you make before the incident.

**S29. Close it.**  
**A:** Three brokers across AZs, replication factor 3, `min.insync.replicas` 2, `acks=all`, idempotent producer, partitions sized for consumer parallelism, keys chosen for order, offsets committed after the side effect, ACLs per app, and disk retention you can afford. Lag with idle CPU is the consumer’s downstream. KRaft controllers are a quorum you don’t restart for fun. MSK does not fix a bad key or a poison message.
