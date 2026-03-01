
# Smart Home MQTT Publish–Subscribe System using Node-RED

## Overview

This project implements a Smart Home monitoring and control system using **Node-RED** and the **MQTT (Message Queuing Telemetry Transport)** protocol with a Mosquitto broker.

The system demonstrates a complete  **Publish–Subscribe architecture** , including:

* Multiple publishers (simulated smart home devices)
* A multi-level wildcard subscriber
* QoS message delivery levels
* Retained messages
* Real-time dashboard visualization

The implementation models a realistic IoT smart home environment with climate monitoring, power monitoring, door status tracking, and system state management.

---

## System Architecture

The system follows the MQTT publish–subscribe model, where publishers and subscribers communicate indirectly through a central broker.

### Publishers

The following simulated devices act as publishers:

* Temperature sensor (Living Room)
* Humidity sensor
* Door status (Open / Closed)
* PC power consumption monitor
* AC thermostat setpoint
* System mode
* System status (retained message)

Each publisher:

* Uses Inject + Function nodes in Node-RED
* Generates simulated sensor data
* Publishes to a defined MQTT topic
* Uses appropriate QoS levels

Publishers are completely decoupled from subscribers and do not know who consumes their data.

---

### MQTT Broker

* Broker Used: Mosquitto
* Host: localhost
* Port: 1883

The MQTT broker is responsible for:

* Routing messages based on topic matching
* Managing QoS delivery guarantees
* Storing retained messages
* Maintaining client connections

The broker enables loose coupling between producers and consumers.

---

### Subscribers

The system uses two types of subscribers.

#### 1. Wildcard Subscriber

A multi-level wildcard subscription is used:

smarthome/#

This subscriber receives all messages under the `smarthome` topic hierarchy.

Purpose:

* Global monitoring
* Debug logging
* Demonstrating MQTT wildcard functionality
* Observing message routing by the broker

---

#### 2. Dedicated Subscribers

Specific MQTT-in nodes subscribe to individual topics for dashboard updates:

* smarthome/temp
* smarthome/humidity
* smarthome/door
* smarthome/pcpower
* smarthome/system/status

These subscribers update the UI in real-time.

---

## Topic Hierarchy Design

The project uses a structured topic naming scheme:

* smarthome/temp
* smarthome/humidity
* smarthome/door
* smarthome/pcpower
* smarthome/ac/setpoint
* smarthome/system/mode
* smarthome/system/status

### Design Principles

* Logical grouping under a single root: smarthome
* Clear separation of device domains
* Easy scalability
* Support for wildcard monitoring
* Clean routing of data

This structured hierarchy demonstrates best practices in MQTT topic design.

---

## Dashboard Visualization

The system includes a live dashboard built using Node-RED Dashboard.

### Dashboard Sections

### Sensors

* Door status display
* System status indicator

### Climate

* Living Room Temperature (Gauge)
* Humidity Trend (Live Chart)

### Power and Security

* PC Power Draw (Gauge)

All widgets update dynamically as MQTT messages are received.

The dashboard demonstrates real-time IoT data visualization.

---

## Publish–Subscribe Roles in the System

### Publishers

* Generate sensor/device data
* Publish messages to specific topics
* Do not know who receives the messages

### MQTT Broker

* Central message router
* Matches topic subscriptions
* Forwards messages to appropriate subscribers
* Handles QoS acknowledgements
* Stores retained messages

### Subscribers

* Subscribe to specific topics
* Receive updates automatically
* Update logs and dashboard components

This demonstrates decoupled system communication.

---

## Wildcard Usage

The system uses a multi-level wildcard subscription:

smarthome/#

The `#` symbol matches all subtopics under `smarthome`.

For example, it receives:

* smarthome/temp
* smarthome/humidity
* smarthome/door
* smarthome/pcpower
* smarthome/system/status

### Why Wildcards Are Important

* Enable centralized monitoring
* Simplify debugging
* Support scalable architectures
* Allow dynamic topic expansion without code changes

This demonstrates flexible topic filtering in MQTT.

---

## QoS (Quality of Service)

MQTT supports three QoS levels:

QoS 0 – At most once
No acknowledgement. Fast but not guaranteed.

QoS 1 – At least once
Message is acknowledged by receiver.

QoS 2 – Exactly once
Highest reliability. Ensures no duplication.

In this project:

* Sensor data uses QoS 0 for lightweight transmission.
* Critical system messages may use QoS 1.

This demonstrates how reliability can be adjusted depending on message importance.

---

## Retained Messages

Retained messages are used for:

smarthome/system/status

When a retained message is published:

* The broker stores the last message.
* Any new subscriber immediately receives the latest status upon connection.

### Difference Between QoS and Retained

QoS controls delivery reliability.
Retained controls message persistence.

Retained messages ensure the dashboard reflects the current system state even after restart.

---

## Testing and Validation

The system was validated by:

* Confirming multiple publishers send independent messages.
* Verifying wildcard subscriber receives all topic messages.
* Demonstrating system status retained behavior.
* Showing live updates on the dashboard.
* Confirming broker routing via debug logs.

---

## How to Run the Project

1. Install Node.js.
2. Install Node-RED:
   npm install -g node-red
3. Install Mosquitto MQTT broker.
4. Start Mosquitto:
   mosquitto -v
5. Start Node-RED:
   node-red
6. Open:
   [http://localhost:1880](http://localhost:1880/)
7. Deploy the flow.
8. Open dashboard:
   [http://localhost:1880/ui](http://localhost:1880/ui)

---

## Learning Outcomes

This project demonstrates:

* Practical implementation of MQTT publish–subscribe architecture
* Topic hierarchy design
* Wildcard subscriptions
* QoS delivery mechanisms
* Retained message behavior
* Real-time IoT dashboard development
* Decoupled distributed communication

---

## Conclusion

This Smart Home MQTT system successfully implements a modular, scalable, and real-time publish–subscribe architecture using Node-RED and Mosquitto.

The system demonstrates:

* Topic-based message routing
* Multi-level wildcard subscriptions
* QoS reliability mechanisms
* Retained message persistence
* Live IoT dashboard visualization

The implementation fulfills all assignment requirements and models a realistic smart home IoT environment.

---

## Author

Sujal Dixit
Integrated M.Tech – Computer Science Engineering
VIT University
