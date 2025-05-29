
## SCHEMSS  
**Smart Cargo Hold Environmental Monitoring & Safety System**

### Overview  
SCHEMSS is an Industry 4.0–driven Industrial Cyber-Physical System (ICPS) designed to transform sealed grain holds on bulk carriers into fully instrumented, self-monitoring environments. By embedding temperature, humidity, gas and flame sensors on an ESP8266 microcontroller and streaming data via MQTT to a Node-RED dashboard, SCHEMSS closes the “blind zone” in cargo holds—preventing spoilage, toxic atmospheres and dust explosions through real-time local alarms (LEDs + buzzer) and remote visibility.

### Key Features  
- **Multi-Parameter Sensing**  
  - Temperature & humidity (DHT11)  
  - Toxic gas detection (MQ-6)  
  - Flame detection  
- **Local Alerts**  
  - Color-coded LEDs and an audible buzzer for immediate crew warning  
- **Remote Monitoring**  
  - MQTT → Node-RED on FlowFuse for live graphs, thresholds and historical logs  
- **Automated Smart Contract**  
  - Solidity `SCHEMSSWarranty` enforces on-chain warranty, fault reporting, refunds and a 90-day bonus reward  

