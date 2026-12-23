# 05 Sparkplug B

**Goal:** use Sparkplug B correctly and know its limits.

## Topics
- [ ] Why Sparkplug exists: state awareness and a defined payload on top of MQTT
- [ ] Topic namespace: spBv1.0/group_id/message_type/edge_node_id/device_id
- [ ] NBIRTH, DBIRTH, DATA, NDEATH, DDEATH, NCMD, DCMD, STATE
- [ ] bdSeq and seq numbering
- [ ] Protobuf payload: metrics, aliases, datatypes, timestamps
- [ ] Primary host application and rebirth requests
- [ ] Store and forward
- [ ] Limitations: rigid namespace, little semantic context, protobuf decoding

## Labs
- Lab 7: Ignition MQTT Transmission → HiveMQ → MQTT Engine; rebirth and network cut tests

## Outputs
- ADR: Sparkplug B vs plain JSON for a given use case

## Resources
- Eclipse Sparkplug 3.0 specification
- Eclipse Tahu (reference implementation)
- Cirrus Link MQTT module documentation

## Done when
- [ ] Explain the full BIRTH/DEATH lifecycle with bdSeq
- [ ] Show rebirth and store-and-forward working in the lab
- [ ] Write the Sparkplug vs JSON ADR

## Interview practice

??? question "Questions to answer out loud"
    - What problem does Sparkplug B solve that plain MQTT does not?
    - What happens when an edge node loses its connection?
    - What are the limits of Sparkplug B in a UNS?

!!! note "Check before you study"
    Resource names are starting points. Check that each page and course is still current.
