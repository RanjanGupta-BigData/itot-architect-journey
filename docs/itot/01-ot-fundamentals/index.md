# 01 OT fundamentals

**Goal:** understand the factory floor well enough to design architecture for it.

## Topics
- [ ] What industrial automation is; IT vs OT priorities (safety and availability first)
- [ ] PLC architecture and the scan cycle
- [ ] Sensors, actuators, digital and analog signals (4-20 mA, 24 V)
- [ ] Reading ladder logic (read only)
- [ ] PLC vs HMI vs SCADA vs DCS
- [ ] Purdue model, levels 0-5, and the industrial DMZ
- [ ] ISA-95 levels and ISA-88 basics
- [ ] Functional safety awareness (IEC 61508/61511): safety systems are never touched by IT
- [ ] Time sync (NTP/PTP) and OT network basics (VLANs, segmentation)

## Labs
- Lab 4: OpenPLC motor start/stop and temperature monitoring

## Outputs
- Purdue model diagram of a generic car plant with data flows and trust boundaries

## Resources
- OpenPLC project documentation
- RealPars (YouTube): PLC and automation basics
- ISA overview pages on ISA-95 and the Purdue model
- Inductive University: industrial basics lessons

## Done when
- [ ] Draw the Purdue model from memory and place PLC, SCADA, MES, ERP and the DMZ
- [ ] Explain a PLC scan cycle in two minutes
- [ ] Explain why IT never touches a safety system

## Interview practice

??? question "Questions to answer out loud"
    - What is the difference between a PLC and a DCS?
    - Where does an MQTT broker sit in the Purdue model, and why?
    - Why are availability and safety ranked above confidentiality in OT?

!!! note "Check before you study"
    Resource names are starting points. Check that each page and course is still current.
