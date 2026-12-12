# Experiment---10---MQTT-Communication-using-
# MQTT-Communication-using-Arduino Wifi R4
## AIM:
To establish MQTT (Message Queuing Telemetry Transport) communication using the Arduino UNO R4 WiFi board and demonstrate data transmission through LED blinking, PIR motion detection and ultrasonic distance measurement.

## REQUIREMENTS:
Hardware:

Arduino UNO R4 WiFi

LED

PIR motion sensor (HC-SR501)

Ultrasonic sensor (HC-SR04)

Breadboard

Jumper wires

USB cable

Wi-Fi internet connection

Software:

Arduino IDE

WiFiS3 library

PubSubClient MQTT library

MQTT broker (e.g., test.mosquitto.org)
## DIAGRAM:


## PROGRAM:
### 1) LED Blinking

#include <WiFiS3.h>
#include <PubSubClient.h>

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

const char* mqtt_server = "test.mosquitto.org";

WiFiClient espClient;
PubSubClient client(espClient);

const int ledPin = 13;
unsigned long previousMillis = 0;
bool ledState = false;

void reconnect() {
  while (!client.connected()) {
    if (client.connect("UNO_R4_LED_Client")) {
      Serial.println("MQTT Connected");
    } else {
      delay(2000);
    }
  }
}

void setup() {
  Serial.begin(9600);
  pinMode(ledPin, OUTPUT);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected");

  client.setServer(mqtt_server, 1883);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }

  client.loop();

  if (millis() - previousMillis >= 1000) {
    previousMillis = millis();

    ledState = !ledState;
    digitalWrite(ledPin, ledState);

    if (ledState) {
      client.publish("arduino/led", "LED ON");
      Serial.println("LED ON - Published");
    } else {
      client.publish("arduino/led", "LED OFF");
      Serial.println("LED OFF - Published");
    }
  }
}

### 2) PIR Sensor

#include <WiFiS3.h>
#include <PubSubClient.h>

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

const char* mqtt_server = "test.mosquitto.org";

WiFiClient espClient;
PubSubClient client(espClient);

const int pirPin = 2;

void reconnect() {
  while (!client.connected()) {
    if (client.connect("UNO_R4_PIR_Client")) {
      Serial.println("MQTT Connected");
    } else {
      delay(2000);
    }
  }
}

void setup() {
  Serial.begin(9600);
  pinMode(pirPin, INPUT);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected");

  client.setServer(mqtt_server, 1883);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }

  client.loop();

  int motion = digitalRead(pirPin);

  if (motion == HIGH) {
    client.publish("arduino/pir", "MOTION DETECTED");
    Serial.println("Motion Detected");
  } else {
    client.publish("arduino/pir", "NO MOTION");
    Serial.println("No Motion");
  }

  delay(1000);
}

### 3) Ultrasonic Sensor

#include <WiFiS3.h>
#include <PubSubClient.h>

const char* ssid = "YOUR_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

const char* mqtt_server = "test.mosquitto.org";

WiFiClient espClient;
PubSubClient client(espClient);

const int trigPin = 3;
const int echoPin = 4;

void reconnect() {
  while (!client.connected()) {
    if (client.connect("UNO_R4_Ultrasonic_Client")) {
      Serial.println("MQTT Connected");
    } else {
      delay(2000);
    }
  }
}

void setup() {
  Serial.begin(9600);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected");

  client.setServer(mqtt_server, 1883);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }

  client.loop();

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH, 30000);

  float distance = duration * 0.0343 / 2;

  if (duration == 0) {
    Serial.println("No Object Detected");
  } else {
    Serial.print("Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    char message[20];
    dtostrf(distance, 1, 2, message);

    client.publish("arduino/ultrasonic", message);
  }

  delay(1000);
}


## OUTPUT:
1. LED Blinking
WiFi Connected
MQTT Connected
LED ON - Published
LED OFF - Published
LED ON - Published
LED OFF - Published


2. PIR Sensor
WiFi Connected
MQTT Connected
No Motion
No Motion
Motion Detected
Motion Detected


3. Ultrasonic Sensor
WiFi Connected
MQTT Connected
Distance: 15.25 cm
Distance: 20.40 cm
Distance: 35.60 cm


MQTT Topics
Experiment	MQTT Topic	Published data
LED	arduino/led	LED ON / LED OFF
PIR	arduino/pir	MOTION DETECTED / NO MOTION
Ultrasonic	arduino/ultrasonic	Distance in cm

## RESULT:
Thus, MQTT communication was successfully implemented using the Arduino UNO R4 WiFi. LED blinking, PIR motion detection and ultrasonic distance measurement were performed, and their respective data were published to the MQTT broker through Wi-Fi.
