# 02 MQTT

**Goal:** know MQTT well enough to pass all HiveMQ certifications without studying elsewhere, and to design production broker setups.

| Lesson | Topic | Certification | Status |
| --- | --- | --- | --- |
| [1](lesson-01.md) | What is MQTT, publish/subscribe, broker | Associate | Done |
| [2](lesson-02.md) | Topics and wildcards | Associate | Done |
| [3](lesson-03.md) | Retained messages | Associate, Professional | In progress |
| 4 | QoS 0, 1, 2 | Associate, Professional | |
| 5 | Sessions: clean and persistent | Professional | |
| 6 | Keep alive, Last Will (LWT), client take-over | Professional | |
| 7 | Packet structure and control packets | Expert | |
| 8 | Spec details: packet IDs, ordering, $SYS, edge cases | Expert | |
| 9 | Security: TLS, authentication, ACL | Professional | |
| 10 | MQTT 5 part 1: reason codes, expiry, user properties | MQTT 5 Professional | |
| 11 | MQTT 5 part 2: shared subscriptions, topic alias, request/response, flow control | MQTT 5 Professional | |
| 12 | Hands-on lab: Mosquitto, MQTT Explorer, Wireshark | All | |
| 13 | Broker clustering, bridging, scaling | Professional | |
| 14 | Mock exams and revision | All | |

## Resources
- HiveMQ MQTT Essentials and MQTT 5 Essentials (free articles)
- HiveMQ University courses
- OASIS MQTT 3.1.1 and MQTT 5.0 specifications
- Mosquitto and MQTT Explorer documentation

## Done when
- [ ] Pass HiveMQ Professional and MQTT 5 exams
- [ ] Explain QoS 2 packet flow on a whiteboard
- [ ] Run a 3-node broker cluster and explain failover

## Interview practice

??? question "Questions to answer out loud"
    - When would you use QoS 1 instead of QoS 2?
    - How does a persistent session behave when a client reconnects?
    - How do you secure an MQTT broker for a plant?

!!! note "Check before you study"
    Resource names are starting points. Check that each page and course is still current.
