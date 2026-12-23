# Labs

Lab code lives in the `labs/` folder of this repo. All labs run on a Mac with Docker unless noted.

| # | Lab | Quarter | Tools |
| --- | --- | --- | --- |
| [1](lab-01.md) | MQTT basics: pub/sub, wildcards, retained | Q1 | Docker, Mosquitto |
| 2 | QoS, sessions, LWT, packets in Wireshark | Q1 | Mosquitto, Wireshark |
| 3 | Broker cluster failover | Q1 | Docker, HiveMQ/EMQX |
| 4 | OpenPLC: motor start/stop, temperature | Q1 | OpenPLC |
| 5 | OpenPLC → OPC UA → Ignition | Q1 | OpenPLC, Ignition Maker Edition |
| 6 | UDT design + automatic instances | Q1 | Ignition |
| 7 | Sparkplug B: rebirth, store and forward | Q1 | Ignition, HiveMQ |
| 8 | UNS namespace with ISA-95 | Q2 | HiveMQ, MQTT Explorer |
| 9 | MQTT → Kafka, 100 simulated machines | Q2 | Kafka, Python |
| 10 | Historian + Grafana OEE dashboard | Q2 | InfluxDB/TimescaleDB, Grafana |
| 11 | Azure Event Grid MQTT + Fabric RTI | Q2 | Azure |
| 12 | TLS/mTLS, ACL, zones and conduits | Q3 | HiveMQ |
| 13 | Anomaly detection on UNS data | Q3 | Python, Azure |
| 14 | WinCC OA DPT + MQTT driver | Q2 | Windows/Linux VM |

Optional: a Raspberry Pi with a cheap temperature sensor for real device data.
