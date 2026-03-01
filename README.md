
# Smart Home MQTT Publish–Subscribe System using Node-RED

## Overview

This project implements a Smart Home monitoring and control system using **Node-RED** and the **MQTT (Message Queuing Telemetry Transport)** protocol with a Mosquitto MQTT broker.

The objective of this project is to demonstrate a fully functional  **Publish–Subscribe architecture** , including:

* Multiple independent publishers
* A multi-level wildcard subscriber
* QoS (Quality of Service) message handling
* Retained messages
* Real-time dashboard visualization

The system models a realistic smart home environment where devices communicate indirectly through an MQTT broker, ensuring scalability, flexibility, and loose coupling.

---

## System Architecture

The system follows the MQTT publish–subscribe model:

Publishers → MQTT Broker → Subscribers → Dashboard

### 1. Publishers

The following simulated devices act as publishers in this system:

* Temperature sensor (Living Room)
* Humidity sensor
* Door status (Open / Closed)
* PC power consumption monitor
* System status publisher (retained message)

Each publisher is implemented in Node-RED using:

* Inject nodes (to simulate device triggers)
* Function nodes (to generate realistic data)
* MQTT-out nodes (to publish to the broker)

Publishers do not communicate directly with subscribers. They only publish messages to specific topics on the broker.

---

### 2. MQTT Broker

* Broker: Mosquitto
* Host: localhost
* Port: 1883

The broker performs the following roles:

* Receives messages from publishers
* Matches topics with subscriber subscriptions
* Routes messages to the correct subscribers
* Handles QoS delivery acknowledgements
* Stores retained messages for future subscribers

The broker ensures loose coupling between producers and consumers.

---

### 3. Subscribers

The system includes two types of subscribers:

#### A. Dedicated Topic Subscribers

These subscribe to specific topics for dashboard visualization:

* smarthome/temp
* smarthome/humidity
* smarthome/door
* smarthome/pcpower
* smarthome/system/status

Each subscriber updates a corresponding UI component in real-time.

---

#### B. Wildcard Subscriber

A multi-level wildcard subscription is used:

smarthome/#

The `#` symbol matches all subtopics under the `smarthome` namespace.

This subscriber receives messages from:

* smarthome/temp
* smarthome/humidity
* smarthome/door
* smarthome/pcpower
* smarthome/system/status

Purpose of wildcard subscriber:

* Global monitoring
* Debug logging
* Demonstrating MQTT topic hierarchy
* Showing broker routing behavior

---

## Topic Hierarchy

The system uses a structured and scalable topic design:

* smarthome/temp
* smarthome/humidity
* smarthome/door
* smarthome/pcpower
* smarthome/system/status

### Design Principles

* Clear hierarchical structure
* Logical grouping under a single root namespace
* Easy scalability for additional devices
* Support for wildcard subscriptions
* Clean separation of device domains

This topic design demonstrates best practices in MQTT architecture.

---

## Publish–Subscribe Roles Explained

### Publishers

* Generate sensor data
* Publish to specific topics
* Are unaware of subscribers
* Use defined QoS levels

### Broker

* Acts as central message router
* Matches topic subscriptions
* Ensures message delivery
* Stores retained messages

### Subscribers

* Subscribe to relevant topics
* Receive updates automatically
* Update logs and dashboard components

This decoupled design improves scalability and maintainability.

---

## Wildcard Functionality

The multi-level wildcard subscription:

smarthome/#

allows one subscriber to receive all messages within the smart home namespace.

This demonstrates:

* Flexible topic filtering
* Centralized monitoring
* Simplified debugging
* Easy system expansion without code changes

Wildcard subscriptions are essential in large IoT systems where multiple devices publish dynamically.

---

## QoS (Quality of Service)

MQTT supports three QoS levels:

QoS 0 – At most once delivery (no acknowledgement)
QoS 1 – At least once delivery (acknowledged)
QoS 2 – Exactly once delivery (guaranteed no duplication)

In this implementation:

* Sensor data uses QoS 0 for lightweight communication.
* Critical system status messages can use QoS 1 for reliability.

QoS controls delivery reliability between publishers and subscribers via the broker.

---

## Retained Messages

Retained messages are implemented for:

smarthome/system/status

When a retained message is published:

* The broker stores the last message.
* Any new subscriber immediately receives the latest status upon connection.

This ensures that the dashboard always reflects the current system state, even after restart.

### Difference Between QoS and Retained

QoS controls delivery reliability.
Retained controls message persistence.

Both are fundamental MQTT features and are demonstrated in this project.

---

## Dashboard Visualization

The system includes a real-time dashboard built using Node-RED Dashboard.

### Dashboard Sections

### Sensors

* Door status display
* System status indicator

### Climate

* Living Room Temperature (Gauge)
* Humidity Trend (Live Chart)

### Power and Security

* PC Power Draw (Gauge)

All components update dynamically as MQTT messages are received from the broker.

This demonstrates real-time IoT visualization.

---

# Screenshots and Evidence

All screenshots are stored inside the `Screenshots` directory.

---

## 1. Final Node-RED Flow Architecture

This screenshot shows:

* All publishers
* MQTT broker configuration
* Wildcard subscriber
* Dedicated topic subscribers
* Dashboard routing logic

Image:

/Screenshots/flow_diagram.png

---

## 2. Dashboard Visualization

This screenshot shows:

* Temperature gauge
* Humidity chart
* PC power gauge
* Door status
* System status

Image:

![Dashboard](https://chatgpt.com/c/Screenshots/dashboard.png)

---

## 3. Debug Log – Topic Verification

This screenshot shows:

* Messages from at least two different topics
* System status topic messages
* Topic names clearly visible in debug panel

Image:

![Logs](https://chatgpt.com/c/Screenshots/logs.png)

---

## 4. MQTT Output Demonstration

This screenshot shows:

* MQTT-out configuration
* Publishing behavior
* Topic routing verification

Image:

![MQTT Out Temp](https://chatgpt.com/c/Screenshots/mqttout_temp.png)

---

## 5. Dashboard Group Layout (Optional Visual Structure)

This screenshot shows:

* UI grouping structure
* Layout organization

Image:

![Groups](https://chatgpt.com/c/Screenshots/groups.png)

---

## Testing and Validation

The system was validated by:

* Confirming multiple publishers send independent messages
* Verifying wildcard subscriber receives all topic messages
* Demonstrating retained message behavior
* Observing QoS-based delivery
* Monitoring real-time dashboard updates

Debug logs confirm correct broker routing and topic matching.

---

## How to Run the Project

1. Install Node.js
2. Install Node-RED
3. Install Mosquitto MQTT broker
4. Start Mosquitto
5. Start Node-RED
6. Deploy the flow
7. Open dashboard at [http://localhost:1880/ui](http://localhost:1880/ui)

---

## Learning Outcomes

This project demonstrates:

* Practical implementation of MQTT publish–subscribe architecture
* Structured topic hierarchy design
* Multi-level wildcard subscriptions
* QoS reliability mechanisms
* Retained message persistence
* Real-time IoT dashboard visualization
* Decoupled distributed system communication

---

## Conclusion

This Smart Home MQTT system successfully implements a scalable, modular, and real-time publish–subscribe architecture using Node-RED and Mosquitto.

The system demonstrates:

* Topic-based message routing
* Wildcard subscriptions
* QoS message handling
* Retained message behavior
* Live IoT dashboard visualization

The implementation fulfills all assignment requirements and models a realistic smart home IoT system.

---

## Author

Sujal Dixit
Integrated M.Tech – Computer Science Engineering
VIT University
