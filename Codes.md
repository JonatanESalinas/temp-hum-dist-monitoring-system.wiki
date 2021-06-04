En esta sección se hablará acerca de los códigos empleados para resolver este proyecto.

El código principal del proyecto comienza con la declaración de las librerías:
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