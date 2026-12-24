---
layout: post
title: "[Distributed Systems] Types of Messaging Queues, and When RabbitMQ Beats Kafka"
date: 2026-12-24 00:00:00 +0530
categories: distributed-systems
tags: [distributed_systems, messaging, rabbitmq, kafka, sqs, pub_sub]
author: "Seroze"
published: true
---

"Message queue" gets used for several quite different systems. The quickest way to tell
them apart is to ask two questions: *who gets each message?* and *what happens to it after
it's read?*

## Contents
{:.no_toc}

* TOC placeholder — replaced by kramdown
{:toc}

## The main types {#types}

**Work queue.** Each message is a job for one worker. Once the worker acknowledges it, the
message is deleted. If the worker crashes first, someone else gets it. Good for sending
emails, resizing images and other background jobs. *Examples: RabbitMQ, Amazon SQS.*

**Pub/sub.** Each message is an announcement, and every subscriber gets a copy. In the
simplest form nothing is stored, so a subscriber that's offline misses it. *Examples: core
NATS, Redis Pub/Sub. Amazon SNS also fans out, but retries failed deliveries.*

**Log.** Messages are appended to a file-like log and stay there after they're read. Each
group of consumers keeps its own position and can rewind. Good for event streams, analytics
and change data capture. *Examples: Kafka, Amazon Kinesis, Redpanda.*

The lines blur. RabbitMQ can fan out and has log-like streams, Kafka has added queues, and
NATS adds storage through JetStream. I compared that last one with Kafka in
[NATS vs Kafka]({% post_url 2026-09-24-nats-vs-kafka %}).

## Side by side {#comparison}

| System | Type | After it's read | Ordering | Good for |
|---|---|---|---|---|
| RabbitMQ | Work queue, with flexible routing | Deleted on ack | Per queue, looser with several workers | Background jobs, routing |
| Amazon SQS | Managed work queue | Deleted by the consumer | Best effort; strict per group with FIFO | Jobs on AWS with nothing to run |
| Core NATS | Pub/sub | Not stored | Per publisher | Fast service-to-service messages |
| Kafka | Log | Kept until retention ends | Per partition | Event streams, replay |

## RabbitMQ {#rabbitmq}

In RabbitMQ, producers don't write to a queue directly. They publish to an **exchange**,
which decides which queues get the message:

- **Direct:** the routing key matches exactly.
- **Topic:** the routing key matches a pattern, like `orders.*.failed`.
- **Fanout:** every bound queue gets a copy.

The broker then *pushes* messages to workers and waits for each one to be acknowledged.
**Prefetch** controls how many unacknowledged messages a worker can hold. With a prefetch
of 1, a worker gets its next message only after finishing the current one.

## Why RabbitMQ can finish sooner than Kafka {#rabbitmq-vs-kafka}

Take two workers and six tasks. T1 takes 6 seconds and the rest take 1 second each.

<img src="{{ site.baseurl }}/assets/images/kafka-vs-rabbitmq-slow-task.png" alt="Timeline of six tasks on two workers. With a Kafka consumer group and 2 partitions, T3 and T5 wait behind the slow T1 while Worker B sits idle, finishing at 8 seconds. With one RabbitMQ queue and prefetch 1, Worker B takes all the short tasks, finishing at 6 seconds." style="background: #ffffff; border-radius: 6px;" />

**Kafka finishes at 8 seconds.** In a consumer group, each partition belongs to one worker.
T1, T3 and T5 landed in Worker A's partition, so T3 and T5 wait behind T1. Worker B
finishes its own partition after 3 seconds and sits idle, because it can't take work from
A's. This is **head-of-line blocking**.

**RabbitMQ finishes at 6 seconds.** There is one shared queue and no worker owns any part
of it. While A is stuck on T1, B keeps taking the next task. Everything is done as soon as
T1 is.

The prefetch setting matters here. With a high prefetch, RabbitMQ could hand T3 and T5 to
Worker A in advance, and they'd be stuck behind T1 just the same.

### So is RabbitMQ faster? {#is-it-faster}

For this kind of work, yes: **slow tasks that take uneven amounts of time**. It isn't faster
in general.

For moving lots of data, Kafka wins easily. In
[Confluent's 2020 benchmark](https://www.confluent.io/blog/kafka-fastest-messaging-system/),
Kafka peaked at 605 MB/s and mirrored RabbitMQ at 38 MB/s. RabbitMQ did have lower p99
latency, 1 ms against 5 ms, but at a much lighter load (30 MB/s against 200 MB/s).
Confluent sells Kafka and both systems have changed since, so take the exact numbers
loosely.

Kafka's blocking also buys something: messages in a partition are handled in order.
RabbitMQ gave that up in the picture, where T6 finishes before T1.

### Kafka is closing the gap {#share-groups}

Kafka now has **share groups**, which became
[production-ready in Kafka 4.2](https://kafka.apache.org/blog/2026/02/17/apache-kafka-4.2.0-release-announcement/).
Several workers can read from the same partition and acknowledge messages one by one, much
like a work queue. The cost is the same as RabbitMQ's: you lose strict ordering. The picture
above shows a classic consumer group.

### Rule of thumb {#rule-of-thumb}

- **RabbitMQ is used for separate jobs with uneven run times**, where you want per-task
  retries, priorities or routing. *Examples: sending emails, processing images.*
- **Kafka is used for high-volume event streams**, where you need replay, several
  independent readers or ordering per key. *Examples: market data, clickstreams.*

## How I'd choose {#choosing}

1. **Background jobs, especially uneven ones:** RabbitMQ, or SQS if you're on AWS and don't
   want to run a broker.
2. **Many consumers reading the same events, or replay:** Kafka.
3. **Quick messages nobody needs later:** core NATS.
4. **Already running Kafka and need a job queue too:** try share groups before adding a
   second system.

## Further reading {#further-reading}

- [Kafka alternatives](https://monedula.dev/kafka/alternatives/) on monedula.dev: how
  RabbitMQ, IBM MQ, Apache Iggy and Apache Fluss each work, compared with Kafka point by
  point. It also has a simulator that runs each one next to a Kafka cluster, so you can
  watch where they behave differently.
