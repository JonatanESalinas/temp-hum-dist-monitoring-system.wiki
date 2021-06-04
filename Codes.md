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