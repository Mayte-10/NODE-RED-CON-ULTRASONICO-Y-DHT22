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
2. Importar el flujo desde el repositorio correspondiente.

3. Presionar el botón Deploy para cargar los cambios en el sistema.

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
