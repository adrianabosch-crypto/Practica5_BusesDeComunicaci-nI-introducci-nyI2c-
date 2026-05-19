# Informe de Práctica 5: Buses de Comunicación I (I2C)

**Asignatura:** Sistemas Basados en Microcontroladores  
**Fecha:** 19 de mayo de 2026  
**Nombre del Alumno:** Adriana Bosch y Martí Cabanes  
**Enlace al Repositorio de GitHub:** [Inserta aquí el enlace a tu repositorio]

---

## 1. Objetivos de la Práctica
* Comprender el funcionamiento físico y lógico de los buses de comunicación entre un microcontrolador y sus periféricos.
* Familiarizarse con las especificaciones del estándar de comunicación serie síncrono I2C (Inter-Integrated Circuit).
* Configurar e implementar un programa de escaneo de bus I2C para identificar direcciones hexadecimales activas utilizando pines de mapeo personalizados.
* Integrar y controlar simultáneamente múltiples dispositivos periféricos (Pantalla OLED y Sensor AHT) compartiendo las mismas líneas del bus.

---

## 2. Introducción Teórica

La función principal de un bus es permitir la conexión lógica entre los diferentes subsistemas que componen el computador o sistema embebido. Los buses están formados por conductores metálicos por los cuales se transmiten señales eléctricas (voltajes) que representan bits de datos, direcciones y señales de control mediante un protocolo preestablecido.

El protocolo **I2C (Inter-Integrated Circuit)** es un bus de comunicación serie, síncrono y *half-duplex* diseñado para conectar circuitos integrados en una misma placa mediante únicamente dos hilos:
* **SDA (Serial Data):** Línea bidireccional por la cual se transfieren los bytes de datos.
* **SCL (Serial Clock):** Línea de reloj generada siempre por el dispositivo maestro para sincronizar la lectura de los bits.

### Características clave del protocolo:
1. **Arquitectura Maestro-Esclavo:** El maestro (en nuestro caso, el ESP32) tiene el control total del bus, inicia y finaliza las transferencias, y genera la señal de reloj. Los esclavos (sensores/pantallas) solo transmiten cuando el maestro los direcciona explícitamente.
2. **Direccionamiento de 7 bits:** Cada dispositivo esclavo dispone de una dirección física única grabada en su hardware. Esto permite conectar teóricamente hasta 112 dispositivos en el mismo par de cables.
3. **Líneas en Colector Abierto (Pull-up):** El bus requiere obligatoriamente resistencias conectadas a $V_{CC}$ para mantener las líneas en estado lógico alto cuando nadie transmite. El ESP32 incorpora resistencias de pull-up internas, pero al ser de un valor muy elevado ("blandas", aprox. 20-30 k$\Omega$), limitan la velocidad del bus debido al efecto capacitivo en los flancos de subida. En entornos reales se recomiendan resistencias externas de entre 1 k$\Omega$ y 4.7 k$\Omega$.

---

## 3. Ejercicio 1: Escáner I2C

### 3.1. Descripción del Funcionamiento
El firmware realiza un barrido iterativo completo del direccionamiento I2C para identificar qué periféricos responden en los pines GPIO 8 (SDA) y GPIO 9 (SCL):
1. El maestro genera una condición de **START** (transición de alto a bajo en SDA mientras SCL está en alto).
2. Se ejecuta un bucle `for` que recorre las direcciones de la 1 a la 126. En cada una, se envía la dirección de 7 bits junto con un bit de escritura ($R/\bar{W}=0$).
3. Tras enviar la dirección, el maestro libera la línea SDA durante el noveno pulso de SCL. Si un dispositivo físico posee dicha dirección, tira de la línea SDA a nivel bajo generando un **ACK** (Acknowledge), lo que devuelve un `error == 0`. Si no hay respuesta, las pull-ups mantienen la línea en alto (**NACK**).
4. El maestro genera una condición de **STOP** para liberar el bus antes de proceder con la siguiente dirección del bucle.

### 3.2. Código Fuente (`main.cpp`)

```cpp
#include <Arduino.h>
#include <Wire.h>

// 1. Relacionamos los pines con nombres de variables (a y b)
const int a = 8; // Pin para SDA
const int b = 9; // Pin para SCL

void setup() {
  // 2. Usamos las variables en el Wire.begin
  Wire.begin(a, b); 
  
  Serial.begin(115200);
  while (!Serial);
  Serial.println("\nI2C Scanner");
  Serial.print("Escaneando en SDA (pin ");
  Serial.print(a);
  Serial.print(") y SCL (pin ");
  Serial.print(b);
  Serial.println(")");
}

void loop() {
  byte error, address;
  int nDevices = 0;

  Serial.println("Scanning...");

  for (address = 1; address < 127; address++) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();

    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address < 16) Serial.print("0");
      Serial.print(address, HEX);
      Serial.println(" !");
      nDevices++;
    }
    else if (error == 4) {
      Serial.print("Unknown error at address 0x");
      if (address < 16) Serial.print("0");
      Serial.println(address, HEX);
    }
  }
  
  if (nDevices == 0) Serial.println("No I2C devices found\n");
  else Serial.println("done\n");

  delay(5000); 
}


```

3.3. Resultados Obtenidos y EvidenciasAl ejecutar el programa, el terminal del monitor serie de PlatformIO confirmó la detección exitosa de dos dispositivos conectados al bus I2C:Dispositivo DetectadoDirección HexadecimalFunción en el SistemaSensor AHT0x38Captura de temperatura y humedad relativaPantalla OLED SSD13060x3CInterfaz gráfica y renderizado de textoFotografía del Montaje (Parte 1):

(Guarda la foto de tu circuito en una carpeta de tu proyecto, por ejemplo en images/foto_parte1.jpg, y pon la ruta correcta abajo)

## 4. Ejercicio 2: Pantalla OLED y Sensor AHT

4.1. Descripción del Funcionamiento

Una vez verificadas las direcciones en el bus, se desarrolló un firmware unificado. El programa realiza una petición de datos estructurada a través de eventos de la librería de Adafruit (sensors_event_t) hacia la dirección 0x38.

El ESP32 procesa los valores en punto flotante de la temperatura y la humedad relativa y, acto seguido, escribe en el buffer de la pantalla OLED (0x3C). Se emplean diferentes tamaños de fuente (setTextSize) para destacar la lectura de temperatura sobre el resto de parámetros, aplicando un refresco completo de pantalla (display()) cada 2 segundos.

4.2. Código Fuente (main.cpp)
C++
```cpp
#include <Arduino.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>
#include <Adafruit_AHTX0.h> // Librería para el sensor AHT

#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64

const int pinSDA = 8;
const int pinSCL = 9;

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, -1);
Adafruit_AHTX0 aht; // Objecte per al sensor AHT10/20

void setup() {
  Serial.begin(115200);
  Wire.begin(pinSDA, pinSCL);

  // Inicialitzar Pantalla (0x3C)
  if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3C)) {
    Serial.println("Error OLED");
    for(;;);
  }

  // Inicialitzar Sensor AHT (L'adreça 0x38 la gestiona la llibreria automàticament)
  if (!aht.begin()) {
    Serial.println("Error: No s'ha trobat el sensor AHT!");
    while (1) delay(10);
  }

  display.clearDisplay();
  display.setTextColor(WHITE);
}

void loop() {
  sensors_event_t humidity, temp;
  aht.getEvent(&humidity, &temp); // Llegeix temperatura i humitat

  // Netejar pantalla
  display.clearDisplay();
  
  // Títol
  display.setTextSize(1);
  display.setCursor(0,0);
  display.println("SENSORS I2C (0x38)");
  
  // Mostrar Temperatura real
  display.setTextSize(2);
  display.setCursor(0, 20);
  display.print(temp.temperature); // Ara agafem el valor real de l'esdeveniment
  display.print(" C");

  // Mostrar Humitat (opcional, ja que aquest sensor la dóna)
  display.setTextSize(1);
  display.setCursor(0, 50);
  display.print("Humitat: ");
  display.print(humidity.relative_humidity);
  display.print("%");

  display.display();

  delay(2000);
}
```

4.3. Evidencias del Funcionamiento Dinámico

Para demostrar el correcto comportamiento del bus al gestionar múltiples periféricos y la lectura dinámica del sensor bajo estímulos reales, se registraron las siguientes pruebas:

  Funcionamiento Estable: La pantalla OLED muestra de manera continua los datos meteorológicos locales de la estancia.

  Prueba de Variación de Temperatura: Se aplicó un cambio térmico directo sobre el sensor AHT (acercando el dedo/fuente de calor). En el archivo de vídeo adjunto se observa cómo el valor en pantalla responde de forma inmediata aumentando sus valores en grados Celsius y, tras retirar el estímulo, se aprecia el descenso paulatino de los dígitos hasta estabilizarse de nuevo.

Enlace al Vídeo Demostrativo:

👉 Haz clic aquí para ver el vídeo de la temperatura fluctuando (Sustituye esta dirección por tu enlace real de YouTube, Google Drive o la ruta del archivo de vídeo subido en GitHub)

## 5. Conclusiones

  Se ha validado de forma práctica la enorme ventaja del bus I2C para optimizar el hardware, permitiendo comunicar dos dispositivos de distinta naturaleza (pantalla gráfica y sensor ambiental) compartiendo únicamente un par de cables de señales (GPIO 8 y GPIO 9).

  La reconfiguración nativa mediante la instrucción Wire.begin(a, b) demostró la flexibilidad que posee la matriz de pines interna (GPIO Matrix) del ESP32 para desviar periféricos de hardware a los pines asignados en el diseño.

   El programa de escaneo se consolida como un pilar fundamental en las etapas de depuración rápida, permitiendo comprobar fallos de cableado, verificar el estado de las resistencias de pull-up y confirmar la correcta asignación de direcciones de esclavo antes de implementar el firmware principal.
