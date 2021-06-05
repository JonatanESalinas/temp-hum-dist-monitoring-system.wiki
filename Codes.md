En esta sección se hablará acerca de los códigos empleados para resolver este proyecto.

El código principal del proyecto comienza con la declaración de las librerías, entre ellas se puede destacar la utilizada para la interfaz PyQT, la usada para la OLED, la usada para la conexión con Blynk, la usada para leer el sensor de Temperatura y de humedad, y la utilizada para el manejo de GPIO's de la Raspberry Pi:
```python
from PyQt5 import QtGui, QtCore
from PyQt5.QtCore import *
from PyQt5.QtGui import *
from MonitoreoRiego import *
import random
import datetime
import time
import threading
import serial
import board
import digitalio
from PIL import Image, ImageDraw, ImageFont
import adafruit_ssd1306
import BlynkLib
import RPi.GPIO as GPIO
import adafruit_dht
import signal
import sys
```
Ahora se configura el modo GPIO que será usado para la conexión de los sensores utilizados en este proyecto:
```python
GPIO.setwarnings(True)
GPIO.setmode(GPIO.BCM)
```
Se utilizaron el GPIO 24 para el Trigger del HC-SR04, el GPIO 24 para el Echo del HC-SR04, el GPIO 17 para el sensor DHT11 y el GPIO 4 para el reset de la pantalla OLED:
```python
pinTrigger = 18
pinEcho = 24
dhtDevice = adafruit_dht.DHT11(board.D17, use_pulseio=False)
oled_reset = digitalio.DigitalInOut(board.D4)
```
Se configura el token que será utilizado para comunicarse con el dashboard de la aplicación para celular Blynk:
```python
blynk = BlynkLib.Blynk('LZQUvA7lj5kncfTqvwxKdU4IW2r55Vgw')
```
Ahora se definen los parámetros y variables que serán utilizadas por la pantalla OLED en la cual se desplegarán en tiempo real las mediciones tomadas por el sensor que se este monitoreando en ese momento:
```python
i2c = board.I2C()
oled = adafruit_ssd1306.SSD1306_I2C(WIDTH, HEIGHT, i2c, addr=0x3C, reset=oled_reset)
```
Se limpia la pantalla:
```python
oled.fill(0)
oled.show()
```
Se crea la variable encargada de la imagen, la cual se va a estar usando para dibujar y desplegar texto en la OLED:
```python
image = Image.new("1", (oled.width, oled.height))
```
Se crea un objeto que va a ser el encargado de dibujar sobre la imagen previamente creada, y se realizan algunas configuraciones como el tamaño y la fuente de la letra:
```python
draw = ImageDraw.Draw(image)

draw.rectangle((0, 0, oled.width, oled.height), outline=0, fill=0)

draw.rectangle(
    (BORDER, BORDER, oled.width - BORDER - 1, oled.height - BORDER - 1),
    outline=0,
    fill=0,
)

font = ImageFont.load_default()
```
Se configura la señal que va a estar siendo utilizada para la medición del sensor de distancia HC-SR04, así como se configuran como salida el trigger y como entrada el echo del mismo sensor. Cabe mencionar, que se define una función "close" encargada de limpiar los GPIO's.
```python
def close(signal, frame):
	print("\nTurning off ultrasonic distance detection...\n")
	GPIO.cleanup() 
	sys.exit(0)

signal.signal(signal.SIGINT, close)
GPIO.setup(pinTrigger, GPIO.OUT)
GPIO.setup(pinEcho, GPIO.IN)
```
Se crean la bandera utilizada para detener el programa como las variables que serán utilizadas para ser mostradas en blynk cuando todavía no se haya elegido el sensor que se va a estar monitoreando.
```python
bandera_detener = False
ahora_mostrando = -1
randoNum = -1
hum = -1
lev = -1
```
Se declaran los pines virtuales que van a ser usados para recibir la información en el dashboard de Blynk, así como se asignan a estos la variable correspondiente:
```python
# Register Virtual Pin
@blynk.VIRTUAL_READ(2)
# Register Virtual Pin
@blynk.VIRTUAL_READ(3)
# Register Virtual Pin
@blynk.VIRTUAL_READ(4)
def my_read_handler():
     global temp
     blynk.virtual_write(2, temp)
     global hum
     blynk.virtual_write(3, hum)
     global lev
     blynk.virtual_write(4, lev)
````
Finalmente se define una función encargada de establecer la conexión con Blynk: 
```python

def subir_datos_dashboard():
    print("started!")
    while True:
        blynk.run()
```
