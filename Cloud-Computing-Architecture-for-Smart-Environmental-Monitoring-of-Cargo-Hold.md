**Cloud Computing Architecture for Smart Environmental Monitoring of Cargo Hold**


           
<img width="575" alt="image" src="https://github.com/user-attachments/assets/d646147b-fbe4-4d0e-8543-000de19d1339" />



The smart environmental monitoring system for cargo hold safety integrates a robust combination of sensors and cloud computing technologies to detect and respond to potentially hazardous conditions such as temperature spikes, gas leaks, high humidity and fire. This project leverages the power of real-time data acquisition, edge processing, and cloud integration to ensure a proactive safety framework, particularly suited for confined or high-risk environments like marine cargo holds or industrial storage compartments.

**1. Central Microcontroller Unit – ESP8266 as the IoT Hub**

At the heart of the system lies the ESP8266 microcontroller, a Wi-Fi-enabled board acting as the primary data collection and communication hub. It interfaces with multiple environmental sensors and processes real-time data at the edge before forwarding critical information to the cloud. The ESP8266 is responsible for:

* Collecting data from all connected sensors.

* Executing logic for local decision-making (e.g., threshold checks for temperature, gas concentration).

* Communicating with the cloud server using MQTT protocol, ensuring low-latency and efficient data transfer.

**2. Multi-Sensor Integration for Safety Monitoring**

A diverse array of sensors is employed to cover various environmental parameters:

* Temperature & Humidity Monitoring: Using DHT11 sensors to ensure cargo hold climate remains within safe operational limits. Exceeding values trigger alerts for early overheating or condensation risks.

* Gas Detection Module (MQ-6): Detects flammable gases such as methane (CH₄), LPG, and alcohol vapors through analog resistance-based sensing.

* Flame Detection: A flame sensor actively monitors for any signs of fire, with immediate system response including LED alerts and console warnings.

**3. Cloud Integration via MQTT Protocol**

The system uses the MQTT (Message Queuing Telemetry Transport) protocol to publish sensor readings and system statuses to a cloud server. This lightweight protocol is ideal for IoT applications due to its efficiency and reliability over constrained networks. Key features include:

* Real-time data streaming from ESP8266 to the cloud.

* Topic-based publishing allowing scalable addition of new sensor nodes.

* Retained messages and persistent sessions for reliability.

**4. Node-RED-Based Dashboard and Control Interface**

The cloud backend is managed using a Node-RED platform, which processes incoming sensor data through visually designed logic flows. The dashboard offers a user-friendly interface that includes:

* Live Gauges and Status Indicators for temperature, humidity, and gas concentration.

* Conditional Logic to trigger alerts, visual warnings, and simulated alarms.

* Manual Control through sliders and switches to test sensor response.

* Text & Audio Outputs for real-time warnings and feedback.

This interface is accessible through any browser, enabling remote system interaction and monitoring from outside the cargo hold.

**5. Real-Time Alerts and Feedback Mechanism**

Upon detection of abnormal environmental conditions:

* Alerts are displayed on the dashboard.

* Visual signals (LEDs) and optional audio alarms are activated.

* Sensor data is logged for post-event analysis.

The system is capable of sending push notifications or emails through integrated services (e.g., IFTTT or third-party APIs), further expanding the responsiveness of the monitoring framework.