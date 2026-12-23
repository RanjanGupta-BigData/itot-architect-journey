# Lab 1: MQTT basics

Practice lessons 1-3 with a local Mosquitto broker. Code: [`labs/lab-01-mqtt-basics`](https://github.com/RanjanGupta-BigData/itot-architect-journey/tree/main/labs/lab-01-mqtt-basics).

## Prerequisites
- Docker Desktop for Mac (check with `docker --version`)
- Optional: [MQTT Explorer](https://mqtt-explorer.com)

## Step 1: start the broker

```bash
cd labs/lab-01-mqtt-basics
docker compose up -d
```

## Step 2: publish/subscribe (lesson 1)
Terminal 1:
```bash
docker exec -it mqtt mosquitto_sub -h localhost -t 'factory/line1/oven/temperature' -v
```
Terminal 2:
```bash
docker exec mqtt mosquitto_pub -h localhost -t 'factory/line1/oven/temperature' -m '22'
```
Expected: `22` appears in terminal 1.

## Step 3: wildcards (lesson 2)
```bash
docker exec -it mqtt mosquitto_sub -h localhost -t 'plant1/+/+/temperature' -v
```
```bash
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/press/line1/temperature' -m '30'
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/press/line2/temperature' -m '31'
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/paint/line1/humidity' -m '55'
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/paint/line1/temperature' -m '25'
```
Expected: humidity does not appear. Then try `plant1/+/temperature`: nothing appears.

## Step 4: retained messages (lesson 3)
a) Without retain, publish, then subscribe:
```bash
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/oven/status' -m 'Running'
docker exec -it mqtt mosquitto_sub -h localhost -t 'plant1/oven/status' -F '%t %p retain=%r'
```
Expected: nothing.

b) With retain (`-r`), then subscribe again:
```bash
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/oven/status' -m 'Running' -r
```
Expected: `plant1/oven/status Running retain=1` at once.

c) Delete the retained message (`-n` = empty payload):
```bash
docker exec mqtt mosquitto_pub -h localhost -t 'plant1/oven/status' -r -n
```
Expected: a new subscriber gets nothing.

## Clean up
```bash
docker compose down
```
