# 🧠 CP5 - Edge Computing  
## Projeto: Vinheria Agnello IoT (Prova de Conceito)

Este projeto foi desenvolvido como parte da avaliação da disciplina **Edge Computing**, do curso de **Engenharia de Software - FIAP**.  
O objetivo foi demonstrar uma **Prova de Conceito (PoC)** de captura e transmissão de dados utilizando o **ESP32**, com sensores de temperatura, umidade e luminosidade.

---

## 📋 Objetivo

O projeto tem como foco a leitura de dados ambientais com o **sensor DHT11 (temperatura e umidade)** e o **sensor LDR (luminosidade)**, enviando as informações via **protocolo MQTT** para o aplicativo **MyMQTT**, simulando a coleta e monitoramento de dados em tempo real.

---

## ⚙️ Tecnologias e Componentes Utilizados

- **ESP32 Dev Module**  
- **Sensor DHT11** (temperatura e umidade)  
- **Sensor LDR** (luminosidade)  
- **Aplicativo MyMQTT** (para visualizar os dados publicados)  
- **Protocolo MQTT** (comunicação entre ESP32 e broker MQTT)  
- **Arduino IDE** (para desenvolvimento e upload do código)

---

## 🚀 Como Testar o Projeto

1. Abra o código no **Arduino IDE**.  
2. Vá em **Ferramentas → Placa → ESP32 Dev Module**.  
3. No código, edite:
   ---

## 💻 Código do ESP32 (Arduino)

Abaixo está o código completo utilizado durante a demonstração do projeto:

```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include "DHT.h"

const char* ssid = "NOME_DA_REDE";       // Nome da rede Wi-Fi
const char* password = "SENHA_DA_REDE";  // Senha da rede
const char* mqtt_server = "192.168.0.100"; // IP do broker MQTT (ex: servidor da VM do professor)

#define DHTPIN 4
#define DHTTYPE DHT11
#define LDR_PIN 34

DHT dht(DHTPIN, DHTTYPE);
WiFiClient espClient;
PubSubClient client(espClient);

const char* topic = "/iot/d";
unsigned long lastMsg = 0;

void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Conectando-se à rede Wi-Fi: ");
  Serial.println(ssid);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWi-Fi conectado!");
  Serial.print("Endereço IP: ");
  Serial.println(WiFi.localIP());
}

void reconnect() {
  while (!client.connected()) {
    Serial.print("Conectando ao broker MQTT...");
    if (client.connect("ESP32Client")) {
      Serial.println(" Conectado!");
    } else {
      Serial.print(" Falha, rc=");
      Serial.print(client.state());
      Serial.println(" Tentando novamente em 5 segundos...");
      delay(5000);
    }
  }
}

void setup() {
  Serial.begin(115200);
  dht.begin();
  setup_wifi();
  client.setServer(mqtt_server, 1883);
}

void loop() {
  if (!client.connected()) {
    reconnect();
  }
  client.loop();

  unsigned long now = millis();
  if (now - lastMsg > 5000) {
    lastMsg = now;

    float h = dht.readHumidity();
    float t = dht.readTemperature();
    int ldrValue = analogRead(LDR_PIN);

    if (isnan(h) || isnan(t)) {
      Serial.println("Falha ao ler o DHT11!");
      return;
    }

    String payload = "{\"temperature\": " + String(t) +
                     ", \"humidity\": " + String(h) +
                     ", \"light\": " + String(ldrValue) + "}";

    Serial.print("Publicando: ");
    Serial.println(payload);
    client.publish(topic, payload.c_str());
  }
}

