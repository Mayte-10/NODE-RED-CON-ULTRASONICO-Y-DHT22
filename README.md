# Monitoreo de Temperatura, Humedad y Distancia usando Wokwi y Node-RED
## NODE-RED-CON-ULTRASONICO-Y-DHT22

- INTRODUCCIÓN
En esta práctica se integró un sistema de monitoreo en tiempo real mediante la comunicación entre el simulador Wokwi y la plataforma de automatización Node-RED. Para ello, se utilizó una ESP32 simulada con sensores DHT22 y HC-SR04.
Los datos capturados se enviaron desde Wokwi hacia Node-RED mediante protocolo MQTT, donde fueron procesados y representados en el dashboard por medio de indicadores y gráficas para temperatura, humedad y distancia.

- Objetivo
Desarrollar un sistema de monitoreo IoT utilizando Wokwi y Node-RED para visualizar temperatura, humedad y distancia en un dashboard.

- Requisitos y Materiales
1. WOKWI SIMULATOR (https://wokwi.com)
![](https://github.com/Mayte-10/-DHT22-CON-LCD/blob/main/WhatsApp%20Image%202025-11-30%20at%2019.54.34.jpeg)
2. ESP32
3. Sensor de temperatura y humedad DHT22
4. Sensor ultrasónico HC-SR04
5. Software Node-RED
Node-RED Dashboard (gráficas e indicadores)
Material de referencia

En los siguientes enlaces podrás acceder a cursos disponibles en la plataforma edu.codigoiot.com, donde se explica paso a paso cómo realizar las configuraciones necesarias:

- Instalación de VirtualBox y Ubuntu 20.04: (https://edu.codigoiot.com/course/view.php?id=812)
- Instalación de Node-RED (https://edu.codigoiot.com/course/view.php?id=817)
- Introducción a Node-RED (https://edu.codigoiot.com/course/view.php?id=278)

### Instrucciones
Requisitos previos

Para que este flujo funcione correctamente, es indispensable cumplir con los siguientes puntos:

1. Tener instalada una versión LTS de NodeJS. Para la elaboración de este documento se empleó la versión 16.17.0 LTS. Es importante que la instalación incluya las herramientas de compilación (Build Tools) necesarias para usar NPM.
2. Contar con Node-RED instalado mediante NPM. Al momento de crear este contenido se trabajó con la versión 3.0.2.

### Preparación del entorno

Antes de ejecutar el flujo, es necesario realizar lo siguiente:

1. Iniciar Node-RED utilizando el comando:
node-red
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/SIMBOLO%20DEL%20SISTEMA%20PASO%201.jpeg)
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/COMANDO%20NODE%20RED%20PASO%202.PNG)
  
3. Importar el flujo desde el repositorio correspondiente.

4. Presionar el botón Deploy para cargar los cambios en el sistema.

Instrucciones de operación

Para visualizar el funcionamiento del flujo, simplemente abre la pestaña Debug, donde podrás observar la actividad generada por los nodos.


- Desarrollo de la Práctica
  - Configuración en Wokwi
  - Se creó un proyecto con ESP32.
  - Se agregaron los sensores DHT22, HC-SR04 y LCD I2C.
  - Se programó la ESP32 para:
  - Leer temperatura y humedad del DHT22.
  - Obtener la distancia del sensor ultrasónico.
  - Mostrar datos simultáneamente en el LCD.
  - Publicar los valores por MQTT con tópicos como:
wokwi/temperatura
wokwi/humedad
wokwi/distancia
  - configuración en Node-RED
Se instaló el módulo dashboard.
Se agregaron nodos MQTT In para cada variable.
Se conectaron:
Indicadores (gauge) para temperatura, humedad y distancia.
Gráficas lineales (chart) que registran la evolución temporal.
Se diseñó un dashboard con secciones como:
Datos ambientales
Distancia / Nivel

# Para abrir el servidor coloque la siguiente dirección IP y presione ENTER. 127.0.0.1:1880
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/NODE%20RED%20PASO%203.jpg)

### COLOCAR EL BLOQUE MQTT IN Y CONFIGURAR DE LA SIGUIENTE FORMA 
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/CONFIGURACION%20MQTTT.PNG)

### COLOCAR EL BLOQUE JSON Y CONFIGURARLO COMO SE MUESTRA 
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/CONFIGURACION%20JSON.PNG)
### AGREGAR 3 FUNCIONES Y EDITARLAS COMO, TEMPERATURA, HUMEDAD Y DISTANCIA RESPECTIVAMENTE 

Configurar. colocando el siguiente código en cada bloque respectivamente:
```
msg.payload = msg.payload.TEMPERATURA;
msg.topic = "TEMPERATURA";
return msg;
```
```
msg.payload = msg.payload.HUMEDAD;
msg.topic = "HUMEDAD";
return msg;
```
```
msg.payload = msg.payload.DISTANCIA;
msg.topic = "DISTANCIA";
return msg;
```
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/DASHBOARD%20NODE%20RED.PNG)
![](        )
![](        )

### POSTERIOR AGREGAR LOS CHART Y GAUGE PARA CADA VARIABLE Y EDITAR, ADEMAS DE CONFIFURAR EL PANEL DE CONTROL
![](        )
![](        )
![](        )

### CONFIRMAR CONEXION 
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/conexion%20en%20wokwi%20para%20practica%20node%20red.PNG)

# WOKWI 
- COLOCAR EL CODIGO SIGUIENTE 
```
#include <ArduinoJson.h>
#include <WiFi.h>
#include <PubSubClient.h>
#define BUILTIN_LED 2
#include "DHTesp.h"
const int DHT_PIN = 15;
const int Trigger = 2;   //Pin digital 2 para el Trigger del sensor
const int Echo = 4; 
DHTesp dhtSensor;
long duration;
int distance;
int safetyDistance;
// Update these with values suitable for your network.

const char* ssid = "Wokwi-GUEST";
const char* password = "";
const char* mqtt_server = "3.121.19.141";
String username_mqtt="DIPLOMADO";
String password_mqtt="12345678";

WiFiClient espClient;
PubSubClient client(espClient);
unsigned long lastMsg = 0;
#define MSG_BUFFER_SIZE  (50)
char msg[MSG_BUFFER_SIZE];
int value = 0;

void setup_wifi() {

  delay(10);
  // We start by connecting to a WiFi network
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  randomSeed(micros());

  Serial.println("");
  Serial.println("WiFi connected");
  Serial.println("IP address: ");
  Serial.println(WiFi.localIP());
}

void callback(char* topic, byte* payload, unsigned int length) {
  Serial.print("Message arrived [");
  Serial.print(topic);
  Serial.print("] ");
  for (int i = 0; i < length; i++) {
    Serial.print((char)payload[i]);
  }
  Serial.println();

  // Switch on the LED if an 1 was received as first character
  if ((char)payload[0] == '1') {
    digitalWrite(BUILTIN_LED, LOW);   
    // Turn the LED on (Note that LOW is the voltage level
    // but actually the LED is on; this is because
    // it is active low on the ESP-01)
  } else {
    digitalWrite(BUILTIN_LED, HIGH);  
    // Turn the LED off by making the voltage HIGH
  }

}

void reconnect() {
  // Loop until we're reconnected
  while (!client.connected()) {
    Serial.print("Attempting MQTT connection...");
    // Create a random client ID
    String clientId = "ESP8266Client-";
    clientId += String(random(0xffff), HEX);
    // Attempt to connect
    if (client.connect(clientId.c_str(), username_mqtt.c_str() , password_mqtt.c_str())) {
      Serial.println("connected");
      // Once connected, publish an announcement...
      client.publish("outTopic", "hello world");
      // ... and resubscribe
      client.subscribe("inTopic");
    } else {
      Serial.print("failed, rc=");
      Serial.print(client.state());
      Serial.println(" try again in 5 seconds");
      // Wait 5 seconds before retrying
      delay(5000);
    }
  }
}

void setup() {
  pinMode(BUILTIN_LED, OUTPUT);     // Initialize the BUILTIN_LED pin as an output
  Serial.begin(115200);
  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
  dhtSensor.setup(DHT_PIN, DHTesp::DHT22);
  Serial.begin(9600);//iniciailzamos la comunicación
  pinMode(Trigger, OUTPUT); //pin como salida
  pinMode(Echo, INPUT);  //pin como entrada
  digitalWrite(Trigger, LOW);//Inicializamos el pin con 0
}

void loop() {

// distancia= duracion*0.034/2;

safetyDistance = distance;
long t; //tiempo de retardo de eco
  long d; //distancia en centimetros

  digitalWrite(Trigger, HIGH);
  delayMicroseconds(10);          
  digitalWrite(Trigger, LOW);
  
  t = pulseIn(Echo, HIGH); //obtenemos el ancho del pulso
  d = t/59;             //calculo de distancia en cm
  
  Serial.print("Distancia: ");
  Serial.print(d); 
  Serial.print("cm");
  Serial.println();
  delay(2000);     

TempAndHumidity  data = dhtSensor.getTempAndHumidity();
  if (!client.connected()) {
    reconnect();
  }
  client.loop();

  unsigned long now = millis();
  if (now - lastMsg > 2000) {
    lastMsg = now;
    //++value;
    //snprintf (msg, MSG_BUFFER_SIZE, "hello world #%ld", value);

    StaticJsonDocument<128> doc;

    doc["DEVICE"] = "Mayte Torres";
    //doc["Anho"] = 2025;
    //doc["Empresa"] = "MAY";
    doc["TEMPERATURA"] = String(data.temperature, 1);
    doc["HUMEDAD"] = String(data.humidity, 1);
   doc["DISTANCIA"] = String(d);

    String output;
    
    serializeJson(doc, output);

    Serial.print("Publish message: ");
    Serial.println(output);
    Serial.println(output.c_str());
    client.publish("DIPLOMADO", output.c_str());
  }
}
```
# AGREGAR LAS LIBRERIAS CORRESPONDIENTES 
![](        )
# COMPILAR 
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/compilar%20node%20red.PNG)
![](https://github.com/Mayte-10/NODE-RED-CON-ULTRASONICO-Y-DHT22/blob/main/compilar%20con%20wokwi.PNG)
Flujo del sistema

1. La ESP32 obtiene los datos
2. los publica por MQTT
3. Node-RED los recibe
4. los representa en el dashboard en tiempo real.


- RESULTADOS
WOKWI:
  - El DHT22 respondió correctamente mostrando variaciones de temperatura y humedad.
  - El sensor ultrasónico proporcionó distancias en tiempo real, permitiendo simular niveles.
  - La pantalla LCD mostró localmente los tres valores de forma clara.
  - La comunicación MQTT funcionó correctamente, enviando datos sin retrasos perceptibles.

En Node-RED:

  - Se visualizaron indicadores (gauges) para los tres valores.
  - Las gráficas permitieron observar los cambios a lo largo del tiempo.
  - El dashboard quedó para consulta en tiempo real.
