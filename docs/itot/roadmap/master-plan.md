# Master plan: January to December 2027

Fast track: the 24-month syllabus done in 12 months at 16-18 hours a week. Study can be compressed; real project experience cannot, so work decisions are logged all year.

## Five principles

1. **Steady effort.** 16-18 hours a week, with one light (revision only) week every 6 weeks.
2. **One output every month:** a diagram, lab, ADR, document or post.
3. **Work is a lab.** Learn from daily work and log decisions privately (no confidential details here).
4. **Mac-friendly labs:** Docker, OpenPLC, Ignition Maker Edition, HiveMQ, Kafka. Windows/Linux VM only where needed (WinCC OA).
5. **Teach back.** Explain every lesson in my own words.

## Q1 (Jan-Mar): OT foundation, MQTT, connectivity, Ignition, Sparkplug B

| Module | Focus |
| --- | --- |
| [01 OT fundamentals](../01-ot-fundamentals/index.md) | PLC, signals, Purdue, ISA-95 levels, functional safety awareness |
| [02 MQTT](../02-mqtt/index.md) | Lessons 3-14, exam level |
| [03 OPC UA](../03-opc-ua/index.md) | Information model, security, PubSub |
| [04 Ignition](../04-ignition/index.md) | UDT, SQL, gateway network, ISA-101/18.2, Git and CI/CD, Kubernetes |
| [05 Sparkplug B](../05-sparkplug-b/index.md) | Lifecycle, payload, primary host |

**Outputs:** Purdue diagram of a generic car plant · MQTT labs repo · first LinkedIn post
**Certifications:** HiveMQ MQTT Professional + MQTT 5, Ignition Core

## Q2 (Apr-Jun): UNS, Siemens, data platform, Azure

| Module | Focus |
| --- | --- |
| [06 Unified Namespace](../06-uns/index.md) | ISA-95 model, naming, governance, MES integration |
| [07 Siemens and WinCC OA](../07-siemens-wincc-oa/index.md) | WinCC OA architecture, DPT, CTRL, drivers |
| [08 Industrial data platform](../08-data-platform/index.md) | MQTT to Kafka, historians, contextualization, Cognite |
| [09 Azure](../09-azure/index.md) | IoT Operations, Event Grid MQTT, Fabric Real-Time Intelligence |

**Outputs:** UNS reference architecture + naming standard · **Capstone project 1: Mini Smart Factory**

## Q3 (Jul-Sep): OT security, manufacturing business, industrial AI

| Module | Focus |
| --- | --- |
| [10 OT security](../10-ot-security/index.md) | IEC 62443, NIS2, Cyber Resilience Act, NIST SP 800-82 |
| [11 Manufacturing business](../11-manufacturing-business/index.md) | MES/MOM, OEE, ROI, digital twin, Asset Administration Shell |
| [12 Industrial AI](../12-industrial-ai/index.md) | AI on UNS data, anomaly detection, AI strategy |

**Outputs:** **Project 2: Secure multi-site UNS** with threat model
**Certifications:** ISA/IEC 62443 Cybersecurity Fundamentals Specialist, Ignition Gold

## Q4 (Oct-Dec): Enterprise architecture and portfolio

| Module | Focus |
| --- | --- |
| [13 Enterprise architecture](../13-enterprise-architecture/index.md) | TOGAF ADM, governance, capability planning |
| [09 Azure](../09-azure/index.md) | Solutions architecture (AZ-104, then AZ-305) |

**Outputs:** **Project 3: IT/OT modernization strategy** · five reference architectures · internal architect L2 submission · one talk or webinar
**Certifications:** TOGAF EA Practitioner, Azure Solutions Architect Expert

## Running all year

- [Leadership track](../../leadership-career/leadership.md): 1-2 hours a week
- Sunday revision (30 min) and a monthly quiz
- Monthly review: what was done, what slipped, what to change
- Quarterly mock architect interview
- Plan review every quarter
