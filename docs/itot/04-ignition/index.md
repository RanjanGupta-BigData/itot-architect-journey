# 04 Ignition

**Goal:** move from Ignition developer to Ignition architect.

## Topics
- [ ] Gateway architecture, gateway network, distributed and hub-and-spoke designs
- [ ] Redundancy and high availability
- [ ] Tags and **UDTs**: parameters, nested UDTs, inheritance, design patterns
- [ ] UDT to UNS mapping; automatic UDT instances from MQTT
- [ ] SQL databases (MSSQL/PostgreSQL), transaction groups, named queries
- [ ] Tag historian
- [ ] Alarm pipelines and **ISA-18.2** alarm management
- [ ] Perspective and **ISA-101** HMI design
- [ ] Scripting with Python/Jython
- [ ] Security and authentication
- [ ] DevOps for OT: Git for Ignition projects, CI/CD, dev/test/prod
- [ ] Ignition on Docker and Kubernetes/OpenShift
- [ ] Backup, disaster recovery, performance monitoring

## Labs
- Lab 6: UDT design + automatic instance creation

## Outputs
- ADR on an Ignition deployment pattern
- Ignition Core (Q1) and Ignition Gold (Q3)

## Resources
- Inductive University (free, with credentials)
- Ignition user manual
- Ignition Exchange and the Inductive Automation forum

## Done when
- [ ] Design a UDT library for one machine family
- [ ] Explain a redundant, distributed Ignition architecture
- [ ] Pass Ignition Core, then Gold

## Interview practice

??? question "Questions to answer out loud"
    - Hub-and-spoke or single gateway: when and why?
    - How do you version and deploy Ignition projects safely?
    - How would you run Ignition on Kubernetes, and what are the risks?

!!! note "Check before you study"
    Resource names are starting points. Check that each page and course is still current.
