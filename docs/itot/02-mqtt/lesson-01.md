# Lesson 1: What is MQTT

MQTT is a light messaging protocol. Devices send data to a central server called the **broker**, and the broker passes it to everyone who asked for it.

## The problem
A factory has hundreds of sensors and many systems (dashboards, databases, MES). If every sensor connects directly to every system, you get thousands of connections. Change one system and many things break.

## The solution: publish/subscribe

| Part | What it does | Simple example |
| --- | --- | --- |
| Broker | Server in the middle. Receives every message and sends it to the right clients | Post office |
| Publisher | Client that sends data | A temperature sensor |
| Subscriber | Client that receives data | A Grafana dashboard |

A client can be a publisher, a subscriber, or both.

```mermaid
flowchart LR
  T[Temperature sensor] -- publish --> B((Broker))
  P[Pressure sensor] -- publish --> B
  B -- deliver --> G[Grafana dashboard]
  B -- deliver --> D[Database]
```

## Topic
Every message carries a topic, like `factory/line1/oven/temperature`. The topic is an **address or label**. The broker reads it to decide who gets the message. A subscriber tells the broker which topics it wants. This is called subscribing.

## Key idea: decoupling
- The publisher does not know who receives the data.
- The subscriber does not know who sent the data.
- Both only know the broker and the topic.

Adding a new system is easy: it just subscribes. Nothing else changes.

!!! tip "UNS link"
    Decoupling is the base of a Unified Namespace: every system talks to one hub instead of to each other.

## Why industry likes MQTT
- Small messages and low bandwidth
- Works on unstable networks
- Real time: data is pushed, no polling

## Quiz

Try to answer first, then open the answer.

??? question "1. What does the broker do?"
    It receives messages from publishers and sends each one to the clients that **subscribed to that topic**. It does not send data to everyone.

??? question "2. A new Grafana dashboard wants oven temperature. Does the sensor need a change?"
    No. Grafana connects to the broker and subscribes to the topic. The sensor does not even know.

??? question "3. What is a topic?"
    An **address or label** on the message, not a place where data is stored. Example: `factory/line1/fridge/temperature`.

