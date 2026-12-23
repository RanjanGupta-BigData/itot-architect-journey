# Lesson 3: Retained messages

Normally the broker forwards a message and forgets it. With the **retain flag**, the broker keeps the last message of a topic and gives it to every new subscriber at once.

## The problem
A sensor publishes temperature every 10 minutes. A dashboard subscribes at 10:04. Without retain, it shows nothing until 10:10.

## The solution

```
10:00  Sensor: 22 (retain=true)    -> broker stores "22"
10:04  Dashboard subscribes        -> gets "22" at once
10:10  Sensor: 23 (retain=true)    -> broker now stores "23"
```

## Rules (exam topics)
1. The broker keeps **only one** retained message per topic, the latest. No history.
2. To **delete** a retained message, publish an **empty payload** (0 bytes) with `retain=true` to that topic.
3. A wildcard subscription receives the retained messages of **all matching topics**.
4. A retained message is delivered only at **subscribe time**. After that, messages flow normally.
5. A message delivered from the retained store has **retain flag = 1** for the subscriber, so it knows this is a stored value, not a new live message.
6. A retained message stays until it is replaced or deleted, even if the publisher disconnects. (MQTT 5 message expiry can remove it automatically: lesson 10.)

## When to use it

| Use retain | Do not use retain |
| --- | --- |
| **State** data: machine Running/Stopped, current temperature, setpoint | **Event** data: alarm raised, part produced, button pressed |
| Answers "what is the situation now?" | Answers "something happened" |

!!! danger "Why not events?"
    A new subscriber would treat an old retained alarm as a new one. A 9 a.m. "machine stopped" alarm could fire again on a dashboard opened in the evening.

!!! tip "UNS link"
    A UNS promises the current state of everything in one place. Retained messages make that work.

## Lab
[Lab 1](../labs/lab-01.md), step 4.

## Homework
1. What is the benefit of a retained message, in one line?
2. Which need `retain=true`? (a) machine status (b) "part #1234 produced" (c) current oven temperature (d) emergency stop alarm
3. Five retained messages were published to one topic: 20, 21, 22, 23, 24. What does a new subscriber get?
4. How do you delete a retained message sent by mistake?
5. A subscriber receives a message with retain flag = 1. What does it mean?

*Answers will be added after review.*
