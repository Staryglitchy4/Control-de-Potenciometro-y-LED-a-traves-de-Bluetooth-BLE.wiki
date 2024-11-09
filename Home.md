# Control de Potenciómetro y LED a través de Bluetooth BLE

Integrantes:
* García Rodríguez Javier Rodrigo
* Náchez Sánchez Haziel Enrique
* Montes Arellano Hiram David
* Zanella Camacho Ana Paula

## Descripcion general

En esta práctica se utiliza un ESP32 para interactuar con un potenciómetro y controlar un LED mediante tecnología Bluetooth Low Energy (BLE). A través de una aplicación BLE, como nRF Connect, los usuarios podrán monitorear el voltaje del potenciómetro y controlar el estado de un LED. Este proyecto es ideal para experimentar con BLE y controlar dispositivos de manera inalámbrica.

## Requisitos de Hardware y Software
### Hardware
* Potenciómetro (preferiblemente de 10kΩ).
* ESP32 (modelo ESP32 Dev Kit V1 o ESP32 Xiao C3).
* LED de cualquier color.
* Resistencia de 220Ω (opcional, para limitar la corriente del LED).
* Cableado para las conexiones.
* Teléfono móvil con la aplicación nRF Connect instalada.
* Computadora con Arduino IDE para cargar el código en el ESP32.
* Cable USB para conectar y programar el ESP32.
### Software
* Arduino IDE con las bibliotecas BLE y WiFi para ESP32.

## Objetivos generales
Esta práctica está dividida en cinco objetivos. Cada objetivo se basa en el anterior, aumentando la funcionalidad del sistema BLE.

## Objetivo 1: Monitoreo de Voltaje a través del Monitor Serial (POTXIAO.ino)

Conectar el potenciómetro al ESP32 para leer y monitorear el voltaje en tiempo real a través del monitor serial. Configurar el pin del potenciómetro como entrada analógica y realizar lecturas con el ADC (convertidor analógico-digital) integrado del ESP32. Las lecturas analógicas se transforman en valores de voltaje en el rango de 0 a 3.3V y se muestran en el monitor serial.

### Conexiones:
* GND del potenciómetro al GND del ESP32.
* VCC del potenciómetro a 3.3V del ESP32.
* Pin de señal del potenciómetro a un pin analógico del ESP32 (como D35 en el Dev Kit V1 o un pin analógico cerca del USB-C en el Xiao C3).

<img src="https://github.com/user-attachments/assets/4ff5e0ab-3245-4265-83c7-129d2e6dc208" width=60% height=60%>

1. Definición del Pin del Potenciómetro

```
const int potPin = A0;
```
En este paso, se define el pin donde se conecta el potenciómetro en el ESP32, usando A0 como pin analógico.

2. Configuración Inicial

```
void setup() {
  Serial.begin(115200);
  while (!Serial) {
    delay(10);
  }
}
```
Serial.begin(115200); inicializa el monitor serial a una velocidad de 115200 baudios.
while (!Serial) { delay(10); } asegura que el puerto serial esté listo antes de continuar. Esta espera activa es útil para que el puerto se estabilice y no haya fallas en la comunicación serial.

3. Lectura y Conversión del Potenciómetro

```
int potValue = analogRead(potPin);
```
analogRead(potPin); lee el valor analógico del potenciómetro, un número entre 0 y 4095, ya que el ADC (Convertidor Analógico a Digital) en el ESP32 es de 12 bits.

4. Mapeo a Voltaje

```
float potVoltage = map(potValue, 0, 4095, 0, 3300);
potVoltage /= 1000;
```
map(potValue, 0, 4095, 0, 3300); convierte el valor de 0 a 4095 al rango de voltaje real de 0 a 3300 milivoltios (3.3V).
Luego, potVoltage /= 1000; convierte el valor de milivoltios a voltios, obteniendo un valor en el rango de 0.0 a 3.3V.

5. Visualización en el Monitor Serial

```
Serial.print("Voltaje del Potenciómetro: ");
Serial.print(potVoltage);
Serial.println(" V");
```
Serial.print y Serial.println imprimen el valor en voltios en el monitor serial, añadiendo " V" al final para indicar la unidad.

<img src="https://github.com/user-attachments/assets/056c0023-3e3a-4c3a-a6e3-eeb9dabeb811" width=60% height=60%>

## Objetivo 2: Control de un LED desde el Monitor Serial (LEDXIAO.ino)
Controlar el encendido y apagado del LED mediante comandos seriales (S para encender y N para apagar). Esto permite al usuario interactuar con el ESP32 directamente desde el monitor serial.

### Conexiones:
* Cátodo (lado corto) del LED a GND del ESP32.
* Ánodo (lado largo) del LED a un pin digital del ESP32, con una resistencia de 220Ω para proteger el LED (opcional).

<img src="https://github.com/user-attachments/assets/4baa4c40-1c84-4e2a-a96d-1a6f3b5ccdcf" width=60% height=60%>

_Ignorar el potenciómetro de la imagen_

1. Definición del Pin del LED
En este paso, definimos el pin al cual está conectado el LED en el ESP32. En este caso, usamos el pin digital D6 como salida.
```
const int ledPin = 6;
```

2. Configuración Inicial
Configuramos el ledPin como salida con pinMode(ledPin, OUTPUT);.
Aseguramos que el LED esté apagado al inicio del programa con digitalWrite(ledPin, LOW);.
Iniciamos el monitor serial a 115200 baudios y mostramos un mensaje de bienvenida para instruir al usuario.
```
void setup() {
  pinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, LOW);  // Apagar el LED al inicio
  Serial.begin(115200);
  Serial.println("Envía 'S' para encender el LED o 'N' para apagarlo.");
}
```

3. Recepción de Comandos del Monitor Serial
En el bucle principal (loop), verificamos si hay datos disponibles en el monitor serial con Serial.available(). Si hay datos, leemos el carácter recibido con Serial.read() y lo almacenamos en la variable command.
```
if (Serial.available() > 0) {
  char command = Serial.read();
}
```

4. Control del LED según el Comando Recibido
Si el comando es 'S', encendemos el LED con digitalWrite(ledPin, HIGH); y mostramos el mensaje "LED encendido" en el monitor serial.
Si el comando es 'N', apagamos el LED con digitalWrite(ledPin, LOW); y mostramos el mensaje "LED apagado".
```
if (command == 'S') {
  digitalWrite(ledPin, HIGH);  // Encender el LED
  Serial.println("LED encendido");
} 
else if (command == 'N') {
  digitalWrite(ledPin, LOW);  // Apagar el LED
  Serial.println("LED apagado");
}
```

<img src="https://github.com/user-attachments/assets/32f9bec2-dbd8-42c0-9914-b6a9f49b86d5" width=49% height=49%>
<img src="https://github.com/user-attachments/assets/89f524e4-680d-4574-9c48-9d6b6a5492b4" width=49% height=49%>

_Ignorar el potenciómetro de las imágenes_

## Objetivo 3: Transmisión de Datos del Potenciómetro vía BLE  y Objetivo 4: Control del LED a través de Bluetooth BLE (POT_BTXIAO.ino)
Enviar los valores del potenciómetro al teléfono móvil a través de BLE, permitiendo el monitoreo remoto desde una aplicación BLE como nRF Connect. Los valores de voltaje se envían automáticamente cada 0.1 segundos. Controlar el LED desde la aplicación BLE en el teléfono móvil, enviando los comandos S y N para encender y apagar el LED.

### Configuración:
Conexión BLE: Configurar el ESP32 para transmitir datos periódicamente cada 100 ms. Crear una característica BLE que reciba los comandos S y N.
Aplicación: Conectar el dispositivo BLE (ESP32) a la aplicación nRF Connect y visualizar los datos de voltaje en tiempo real. Programar el ESP32 para interpretar estos comandos y encender o apagar el LED en consecuencia.

<img src="https://github.com/user-attachments/assets/993d4449-3053-4195-b1b6-db166f2d10e1" width=60% height=60%>

#### Monitoreo de Potenciómetro (Objetivo 3)
1. Definición del Pin del Potenciómetro
```
const int potPin = A0;
```
Se utiliza el pin analógico A0 para leer el valor del potenciómetro.

2. Lectura y Escalado del Valor del Potenciómetro
```
int potValue = analogRead(potPin);
float scaledValue = map(potValue, 0, 4095, 0, 3300) / 1000.0;
```
analogRead(potPin); captura el valor analógico del potenciómetro, entre 0 y 4095.
map() convierte el valor a un rango de voltaje de 0 a 3.3V, dividiendo entre 1000 para obtener el valor en voltios.

3. Conversión y Envío del Valor
```
char potValueStr[8];
dtostrf(scaledValue, 4, 2, potValueStr);
pCharacteristic->setValue(potValueStr);
pCharacteristic->notify();
```
El valor en voltios se convierte a una cadena de texto usando dtostrf().
La característica BLE envía el valor a dispositivos conectados mediante notify().

#### Control del LED mediante BLE (Objetivo 4)
1. Definición del Pin del LED
```
const int ledPin = 6;
```
Se define el pin digital donde está conectado el LED, en este caso D6.

2. Configuración del Callback para el LED
```
class MyCallbacks : public BLECharacteristicCallbacks {
  void onWrite(BLECharacteristic *pCharacteristic) {
    String value = pCharacteristic->getValue();
    if (value == "S") {
      digitalWrite(ledPin, HIGH); // Encender LED
    } else if (value == "N") {
      digitalWrite(ledPin, LOW);  // Apagar LED
    }
  }
};
```
MyCallbacks define el comportamiento del ESP32 cuando recibe datos desde BLE.
Si el valor recibido es "S", el LED se enciende. Si es "N", el LED se apaga.

3. Configuración y Publicidad BLE
```
BLEDevice::init("ESP32-TILICO");
pServer = BLEDevice::createServer();
pService = pServer->createService(SERVICE_UUID);
pCharacteristic = pService->createCharacteristic(
                    CHARACTERISTIC_UUID,
                    BLECharacteristic::PROPERTY_READ |
                    BLECharacteristic::PROPERTY_WRITE |
                    BLECharacteristic::PROPERTY_NOTIFY
                  );
pCharacteristic->setCallbacks(new MyCallbacks());
pService->start();
```
Se configura el servidor BLE, el servicio y la característica.
Se asocian los callbacks para recibir y procesar los comandos BLE que controlan el LED.

4. Publicidad del Dispositivo
```
BLEAdvertising *pAdvertising = BLEDevice::getAdvertising();
pAdvertising->addServiceUUID(SERVICE_UUID);
pAdvertising->start();
```
Inicia la publicidad BLE para que el dispositivo sea visible a las aplicaciones BLE como nRF Connect.

<img src="https://github.com/user-attachments/assets/e3bddccd-5196-4f26-a4e3-ecfab95d5876" width=25% height=25%>
<img src="https://github.com/user-attachments/assets/0a7bd39d-7ff8-403a-914b-d1a50dcb2c61" width=25% height=25%>

<img src="https://github.com/user-attachments/assets/993d4449-3053-4195-b1b6-db166f2d10e1" width=60% height=60%>

## Objetivo 5: Monitoreo y Control Automático del LED mediante BLE (ControlXIAO.ino)
Configurar el ESP32 para monitorear el voltaje del potenciómetro y controlar el estado del LED de manera automática. Cuando el voltaje excede 2.1V, el LED se enciende automáticamente y se notifica a la aplicación BLE en tiempo real.

### Configuración:
* Monitorización Automática: Configura el ESP32 para leer el voltaje del potenciómetro y activar el LED si supera el umbral de 2.1V.
* UUIDs BLE: Utiliza un UUID para el valor del potenciómetro y otro para el estado del LED, permitiendo que ambos valores se monitoreen desde nRF Connect.

<img src="https://github.com/user-attachments/assets/7a758b75-ee0e-437c-bfda-8dcf45c23442" width=25% height=25%>

1. Definir el Pin del Potenciómetro y del LED
Se utiliza el pin A0 para el potenciómetro y D6 para el LED.
```
const int potPin = A0;
const int ledPin = 6;
```

2. Definir el Umbral para el LED
El umbral se establece en 2.1V, que define el punto en el cual el LED se encenderá.
```
const float THRESHOLD_VOLTAGE = 2.1;
```

3. Iniciar el Servidor BLE y las Características
Se configura el servidor BLE y se definen las características para el potenciómetro y el LED.
```
BLEDevice::init("ESP32-TILICO");
pService = pServer->createService(SERVICE_UUID);
pPotCharacteristic = pService->createCharacteristic(POT_CHARACTERISTIC_UUID, BLECharacteristic::PROPERTY_READ | BLECharacteristic::PROPERTY_NOTIFY);
pLedCharacteristic = pService->createCharacteristic(LED_CHARACTERISTIC_UUID, BLECharacteristic::PROPERTY_READ | BLECharacteristic::PROPERTY_NOTIFY);
```

4. Leer y Escalar el Valor del Potenciómetro
Se lee el valor del potenciómetro con analogRead() y se convierte de 0-4095 a voltios (0-3.3V).
```
int potValue = analogRead(potPin);
float scaledValue = map(potValue, 0, 4095, 0, 3300) / 1000.0;
```

5. Notificar el Valor del Potenciómetro
El valor se convierte a una cadena y se envía como notificación a través de BLE.
```
char potValueStr[8];
dtostrf(scaledValue, 4, 2, potValueStr);
pPotCharacteristic->setValue(potValueStr);
pPotCharacteristic->notify();
```

6. Función updateLedState para el LED
Esta función actualiza el estado del LED (encendido/apagado) y notifica el cambio a los dispositivos conectados.
```
void updateLedState(bool state) {
  ledState = state;
  digitalWrite(ledPin, state ? HIGH : LOW);
  String ledStateStr = state ? "ON" : "OFF";
  pLedCharacteristic->setValue(ledStateStr.c_str());
  pLedCharacteristic->notify();
}
```

7. Verificar el Umbral del Voltaje y Actualizar el Estado del LED
Si el voltaje supera el umbral, el LED se enciende y se notifica; si no, el LED se apaga.
```
if (scaledValue > THRESHOLD_VOLTAGE && !ledState) {
  updateLedState(true);
} else if (scaledValue <= THRESHOLD_VOLTAGE && ledState) {
  updateLedState(false);
}
```

https://github.com/user-attachments/assets/c9b658c2-872c-423c-bcea-f3c72a43ba6c