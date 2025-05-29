#include <ESP8266WiFi.h>
#include <PubSubClient.h>
#include <DHT.h>

// WiFi credentials
const char* ssid = "Livebox6-B35F";
const char* password = "4ntkh5hfdHPL";

// MQTT broker settings
const char* mqttServer = "test.mosquitto.org";
const int mqttPort = 1883;
const char* mqttUser = "";
const char* mqttPassword = "";

// MQTT topics
const char* mqttPubTopicFlame = "devices/Lab5sensor/ESP8266_wifi/flame_status";
const char* mqttSubTopic = "devices/Lab5sensor/ESP8266_wifi/control";
const char* mqttPubTopicTemp = "devices/NAPIoT-P2/anelieb/temperature";
const char* mqttPubTopicHumidity = "devices/NAPIoT-P2/anelieb/humidity";
const char* mqttPubTopicGas = "devices/NAPIoT-P2/anelieb/gas";

// Pins configuration
const int LED_RED = D0;
const int LED_BLUE = D5;
const int LED_GREEN = D6;
const int LED_YELLOW = D7;
const int FlameDO = D3;
const int gasSensorPin = A0;
const int BUZZER = D4;
const int FAN = D2;

// MQ-6 calibration
const int RL = 5000;
const float R0 = 35791.5;

// DHT11 setup
#define DHTPIN D1
#define DHTTYPE DHT11
DHT dht(DHTPIN, DHTTYPE);

// Clients
WiFiClient espClient;
PubSubClient client(espClient);

// Control flags
bool manualOverride = false;
bool manualState = false;

// Timing
unsigned long lastFlameMillis = 0;
unsigned long flameInterval = 1000;
unsigned long lastTempHumMillis = 0;
unsigned long tempHumInterval = 2000;
unsigned long lastGasMillis = 0;
unsigned long gasInterval = 3000;

// Buzzer/fan timers
bool buzzerActive = false;
unsigned long buzzerActivatedMillis = 0;

bool fanActive = false;
unsigned long fanActivatedMillis = 0;

void connectWiFi() {
  Serial.print("Connecting to WiFi: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected!");
  Serial.print("IP address: ");
  Serial.println(WiFi.localIP());
}

void callback(char* topic, byte* payload, unsigned int length) {
  String message;
  for (unsigned int i = 0; i < length; i++) {
    message += (char)payload[i];
  }
  message.trim();
  Serial.print("Received MQTT control: ");
  Serial.println(message);

  if (message == "1") {
    manualOverride = true;
    manualState = true;
    Serial.println("Manual ON: All OFF");
    digitalWrite(LED_RED, LOW);
    digitalWrite(LED_BLUE, LOW);
    digitalWrite(LED_GREEN, LOW);
    digitalWrite(LED_YELLOW, LOW);
    digitalWrite(BUZZER, HIGH);
    digitalWrite(FAN, LOW);
  } else if (message == "0") {
    manualOverride = true;
    manualState = false;
    Serial.println("Manual OFF: All ON");
    digitalWrite(LED_RED, HIGH);
    digitalWrite(LED_BLUE, HIGH);
    digitalWrite(LED_GREEN, HIGH);
    digitalWrite(LED_YELLOW, HIGH);
    digitalWrite(BUZZER, LOW);
    digitalWrite(FAN, HIGH);
  } else if (message == "auto") {
    manualOverride = false;
    Serial.println("Switched to Auto Mode");
  } else {
    Serial.println("Unknown command");
  }
}

void reconnectMQTT() {
  while (!client.connected()) {
    Serial.print("Connecting to MQTT...");
    if (client.connect("Simon_LED_001", mqttUser, mqttPassword)) {
      Serial.println("Connected!");
      client.subscribe(mqttSubTopic);
    } else {
      Serial.print("Failed, rc=");
      Serial.print(client.state());
      Serial.println(". Retrying...");
      delay(5000);
    }
  }
}

void setup() {
  Serial.begin(9600);
  delay(8000);

  pinMode(LED_RED, OUTPUT);
  pinMode(LED_BLUE, OUTPUT);
  pinMode(LED_GREEN, OUTPUT);
  pinMode(LED_YELLOW, OUTPUT);
  pinMode(BUZZER, OUTPUT);
  pinMode(FlameDO, INPUT);
  pinMode(FAN, OUTPUT);

  digitalWrite(LED_RED, LOW);
  digitalWrite(LED_BLUE, LOW);
  digitalWrite(LED_GREEN, LOW);
  digitalWrite(LED_YELLOW, LOW);
  digitalWrite(BUZZER, LOW);
  digitalWrite(FAN, LOW);

  connectWiFi();
  client.setServer(mqttServer, mqttPort);
  client.setCallback(callback);
  reconnectMQTT();

  dht.begin();
}

void loop() {
  if (!client.connected()) {
    reconnectMQTT();
  }
  client.loop();

  unsigned long now = millis();

  // Flame
  if (now - lastFlameMillis >= flameInterval) {
    lastFlameMillis = now;
    int flameVal = digitalRead(FlameDO);
    if (!manualOverride) {
      if (flameVal == HIGH) {
        Serial.println("Flame Detected!");
        client.publish(mqttPubTopicFlame, "Flame Detected");
        digitalWrite(LED_RED, HIGH);
        digitalWrite(BUZZER, HIGH);
        buzzerActive = true;
        buzzerActivatedMillis = now;
        digitalWrite(FAN, HIGH);
        fanActive = true;
        fanActivatedMillis = now;
      } else {
        Serial.println("No Flame Detected.");
        client.publish(mqttPubTopicFlame, "System okay");
        digitalWrite(LED_RED, LOW);
      }
    }
  }

  // Temperature & Humidity
  if (now - lastTempHumMillis >= tempHumInterval) {
    lastTempHumMillis = now;
    float humidity = dht.readHumidity();
    float temperature = dht.readTemperature();

    if (!isnan(humidity) && !isnan(temperature)) {
      const char* tempStatus;

      if (temperature <= 15.0) {
        tempStatus = "Safe";
        if (!manualOverride) digitalWrite(LED_GREEN, LOW);
      } else if (temperature > 10.0 && temperature <= 30.0) {
        tempStatus = "Caution";
        if (!manualOverride) digitalWrite(LED_GREEN, LOW);
      } else {
        tempStatus = "Warning";
        if (!manualOverride) {
          digitalWrite(LED_GREEN, HIGH);
          digitalWrite(BUZZER, HIGH);
          buzzerActive = true;
          buzzerActivatedMillis = now;
          digitalWrite(FAN, HIGH);
          fanActive = true;
          fanActivatedMillis = now;
        }
      }

      if (!manualOverride) {
        if (humidity < 50.0 || humidity > 70.0) {
          digitalWrite(LED_YELLOW, HIGH);
          digitalWrite(BUZZER, HIGH);
          buzzerActive = true;
          buzzerActivatedMillis = now;
          digitalWrite(FAN, HIGH);
          fanActive = true;
          fanActivatedMillis = now;
        } else {
          digitalWrite(LED_YELLOW, LOW);
        }
      }

      char tempPayload[64];
      snprintf(tempPayload, sizeof(tempPayload), "{\"temperature\": %.1f, \"status\": \"%s\"}", temperature, tempStatus);
      client.publish(mqttPubTopicTemp, tempPayload);

      char humPayload[64];
      snprintf(humPayload, sizeof(humPayload), "{\"humidity\": %.1f}", humidity);
      client.publish(mqttPubTopicHumidity, humPayload);
    } else {
      Serial.println("DHT11 read failed!");
    }
  }

  // Gas
  if (now - lastGasMillis >= gasInterval) {
    lastGasMillis = now;
    float sensorValue = analogRead(gasSensorPin);
    float sensorVoltage = sensorValue * (5.0 / 1023.0);
    float Rs = ((5.0 - sensorVoltage) / sensorVoltage) * RL;
    float ratio = Rs / R0;

    Serial.print("Gas Rs/R0: ");
    Serial.println(ratio);

    if (!manualOverride) {
      if (ratio < 0.5) {
        Serial.println("Gas Detected!");
        digitalWrite(LED_BLUE, HIGH);
        digitalWrite(BUZZER, HIGH);
        buzzerActive = true;
        buzzerActivatedMillis = now;
        digitalWrite(FAN, HIGH);
        fanActive = true;
        fanActivatedMillis = now;
        String payload = "{\"gas\":\"detected\", \"ratio\": " + String(ratio, 2) + "}";
        client.publish(mqttPubTopicGas, payload.c_str());
      } else {
        Serial.println("No Gas.");
        digitalWrite(LED_BLUE, LOW);
        String payload = "{\"gas\":\"none\", \"ratio\": " + String(ratio, 2) + "}";
        client.publish(mqttPubTopicGas, payload.c_str());
      }
    }
  }

  // Timed OFF for buzzer (1s) and fan (5s)
  if (buzzerActive && now - buzzerActivatedMillis >= 1000) {
    digitalWrite(BUZZER, LOW);
    buzzerActive = false;
  }
  if (fanActive && now - fanActivatedMillis >= 5000) {
    digitalWrite(FAN, LOW);
    fanActive = false;
  }

  // Manual override OFF state (fully deactivate)
  if (manualOverride && manualState == false) {
    digitalWrite(LED_RED, LOW);
    digitalWrite(LED_BLUE, LOW);
    digitalWrite(LED_GREEN, LOW);
    digitalWrite(LED_YELLOW, LOW);
    digitalWrite(BUZZER, LOW);
    digitalWrite(FAN, LOW);
  }

  delay(50); // brief delay to avoid busy loop
}
