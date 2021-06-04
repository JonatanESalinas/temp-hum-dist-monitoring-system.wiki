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
Ahora se configuran los GPIO que serán usados para los sensores utilizados para este proyecto:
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