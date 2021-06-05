Ahora bien, se declara la clase `Ui_MonitoreoRiego`. En esta clase están todas las funciones que permiten la funcionalidad de cada aspecto de la interfaz. En el constructor o función `__init__` de la clase, se liga el botón de "Temperatura", "Humedad" y "Nivel de agua" con su función correspondiente para desplegar los datos requeridos en la tabla; esto para que cuando alguno de estos botones se presione, se muestren los datos deseados al usuario. De igual forma, es posible observar que se crea un hilo que ejecutará paralelamente al hilo principal de la interfaz. Este hilo, llamado `hiloDash `, se encarga de ejecutar la función `subir_datos_dashboard`, la cual tiene un bucle que continuamente sube los datos de cada variable de los sensores al dashboard de Blynk:
```python
class Ui_MonitoreoRiego(QtWidgets.QMainWindow,Ui_MonitoreoRiego):
    def __init__(self, *args, **kwargs):
        QtWidgets.QMainWindow.__init__(self, *args, **kwargs)
        self.setupUi(self)

        self.temp_boton.clicked.connect(self.muestraDatosTemp)
        self.humedad_boton.clicked.connect(self.muestraDatosHume)
        self.nivel_boton.clicked.connect(self.muestraDatosNivel)
        self.stop_boton.clicked.connect(self.detener_muestra_datos)
        hiloDash = threading.Thread(target=subir_datos_dashboard)
        hiloDash.start()
```
La función `limpiaTabla`, limpia el contenido de la tabla de datos de la interfaz, de manera que cuando el usuario presione un botón para visualizar una nueva variable, se borren los datos previamente puestos en la tabla:
```python
    def limpiaTabla(self):
        miSistemaRiego.tablaDatos.clearContents()
        miSistemaRiego.tablaDatos.setRowCount(0)
```
La función `muestraDatosTemp`, se invoca al presionar el botón de "Temperatura". Esta función declara una variable global para indicar que se mostrarán datos de temperatura, limpia los dato actuales de la tabla, y crea un nuevo hilo llamado `hiloTemp`:
```python
    def muestraDatosTemp(self):
        global ahora_mostrando
        ahora_mostrando = 1
        
        self.limpiaTabla()

        hiloTemp = threading.Thread(target=self.insertaDatosTemp)
        hiloTemp.start()
```
El hilo `hiloTemp` ejecuta la función `insertaDatosTemp`, la cual pone en la tabla una nueva fila con un dato nuevo del sensor, cada segundo. Esto se logra con un ciclo while. Dentro del ciclo while, se coloca un try-except para leer el dato de temperatura del sensor, y atrapar cualquier excepción que pueda surgir. El dato leído es colocado en la variable global `randoNum`:
```python
    def insertaDatosTemp(self):
        global bandera_detener
        bandera_detener = False
        
        while(ahora_mostrando == 1 and bandera_detener == False):
            print("bandera_detener: " + str(bandera_detener))
            try:
                numRandom = dhtDevice.temperature
            except RuntimeError as error:
                numRandom = numRandom
            global randoNum
            randoNum = numRandom
            print(numRandom)
```
Luego, el dato de temperatura es enviado a la pantalla OLED para se mostrado al usuario. Además, se obtiene la fecha y hora y se les da formato para
ser desplegados junto al valor de temperatura en la tabla de la interfaz. Finalmente, se inserta la nueva fila con el nuevo dato en la interfaz, el sistema espera un segundo, y se limpia la pantalla OLED:
```python
            text = "Temperature(C°):"
            (font_width, font_height) = font.getsize(text)
            draw.text(
                (oled.width // 2 - font_width // 2, oled.height // 4 - font_height // 2),
                text,
                font=font,
                fill=255,
            )
            text1 = str(numRandom) 
            draw.text(
            (oled.width // 2 - font_width // 2, oled.height // 2 - font_height // 2),
            text1,
            font=font,
            fill=255,
            )
            # Display image
            oled.image(image)
            oled.show()
            time.sleep(0.01)
            
            datoDate = datetime.datetime.now()
            fecha = str(datoDate.day) + "/" + str(datoDate.month) + "/" + str(datoDate.year)
            hora = str(datoDate.hour) + ":" + str(datoDate.minute) + ":" + str(datoDate.second)

            renglonPos = miSistemaRiego.tablaDatos.rowCount()
            miSistemaRiego.tablaDatos.insertRow(renglonPos)
            miSistemaRiego.tablaDatos.setItem(renglonPos , 0, QtWidgets.QTableWidgetItem(str(numRandom)))
            miSistemaRiego.tablaDatos.setItem(renglonPos , 1, QtWidgets.QTableWidgetItem(fecha))
            miSistemaRiego.tablaDatos.setItem(renglonPos , 2, QtWidgets.QTableWidgetItem(hora))

            time.sleep(1)
            # Draw a smaller inner rectangle
            draw.rectangle(
              (BORDER, BORDER, oled.width - BORDER - -7, oled.height - BORDER - -7),
              outline=0,
              fill=0,
            )
            oled.image(image)
            oled.show()
            time.sleep(0.01)
```
El ciclo while de la función `insertaDatosTemp` se detendrá cuando el usuario presione el botón "Detener" u otro botón para visualizar los datos de otra variable.

Similarmente, la función `muestraDatosHume` se invoca al presionar el botón "Humedad". De igual forma, esta función limpia el contenido actual de la tabla y crea una nuevo hilo llamado `hiloHume`:
```python
    def muestraDatosHume(self):
        global ahora_mostrando
        ahora_mostrando = 2
        
        self.limpiaTabla()

        hiloHume = threading.Thread(target=self.insertaDatosHume)
        hiloHume.start()    
```
El hilo `hiloHume` ejecuta la función `insertaDatosHume`, la cuál funciona igual que la función `insertaDatosTemp`. Hay un ciclo while que, cada segundo, lee del sensor DTH11 la humedad del entorno. Este dato leído es puesto en la variable global `hum`:
```python
    def insertaDatosHume(self):
        global bandera_detener
        bandera_detener = False
        
        while(ahora_mostrando == 2 and bandera_detener == False):
            print("bandera_detener: " + str(bandera_detener))
            try:
                numRandom= dhtDevice.humidity
            except RuntimeError as error:
                numRandom = numRandom
            global hum
            hum = numRandom
            print(numRandom)
```
Posteriormente, se muestra el nuevo valor de humedad en la pantalla OLED. También, se obtiene la fecha y hora actuales, se les da formato, y se inserta una nueva fila en la tabla de la interfaz. Finalmente, el hilo espera un segundo y luego limpia la pantalla OLED:
```python
            text = "Humidity(%):"
            (font_width, font_height) = font.getsize(text)
            draw.text(
                (oled.width // 2 - font_width // 2, oled.height // 4 - font_height // 2),
                text,
                font=font,
                fill=255,
            )
            text1 = str(numRandom) 
            draw.text(
            (oled.width // 2 - font_width // 2, oled.height // 2 - font_height // 2),
            text1,
            font=font,
            fill=255,
            )
            # Display image
            oled.image(image)
            oled.show()
            time.sleep(0.01)
            datoDate = datetime.datetime.now()
            fecha = str(datoDate.day) + "/" + str(datoDate.month) + "/" + str(datoDate.year)
            hora = str(datoDate.hour) + ":" + str(datoDate.minute) + ":" + str(datoDate.second)

            renglonPos = miSistemaRiego.tablaDatos.rowCount()
            miSistemaRiego.tablaDatos.insertRow(renglonPos)
            miSistemaRiego.tablaDatos.setItem(renglonPos , 0, QtWidgets.QTableWidgetItem(str(numRandom)))
            miSistemaRiego.tablaDatos.setItem(renglonPos , 1, QtWidgets.QTableWidgetItem(fecha))
            miSistemaRiego.tablaDatos.setItem(renglonPos , 2, QtWidgets.QTableWidgetItem(hora))            

            time.sleep(1)      
             # Draw a smaller inner rectangle
            draw.rectangle(
              (BORDER, BORDER, oled.width - BORDER - -7, oled.height - BORDER - -7),
              outline=0,
              fill=0,
            )
            oled.image(image)
            oled.show()
            time.sleep(0.01)  
```
Ahora bien, la función `muestraDatosNivel` se invoca al presionar el botón "Nivel de agua". También, esta función borra los datos actuales en la tabla, y crea un nuevo hilo llamado `hiloNivel`:
```python
    def muestraDatosNivel(self):
        global ahora_mostrando
        ahora_mostrando = 3
        
        self.limpiaTabla()

        hiloNivel = threading.Thread(target=self.insertaDatosNivel)
        hiloNivel.start()
```
El hilo `hiloNivel` ejecuta la función `insertaDatosNivel`. Esta función posee un ciclo while en el que primero se realiza la lectura de la distancia que está captando el sensor (esto es, el nivel del agua en el tanque). El dato es después guardado en la variable global `lev`:
```python
    def insertaDatosNivel(self):
        global bandera_detener
        bandera_detener = False
        
        while(ahora_mostrando == 3 and bandera_detener == False):
            print("bandera_detener: " + str(bandera_detener))
            # set Trigger to HIGH
            GPIO.output(pinTrigger, True)
            # set Trigger after 0.01ms to LOW
            time.sleep(0.00001)
            GPIO.output(pinTrigger, False)

            startTime = time.time()
            stopTime = time.time()

            # save start time
            while 0 == GPIO.input(pinEcho):
                startTime = time.time()

            # save time of arrival
            while 1 == GPIO.input(pinEcho):
                stopTime = time.time()

            # time difference between start and arrival
            TimeElapsed = stopTime - startTime
            # multiply with the sonic speed (34300 cm/s)
            # and divide by 2, because there and back
            distance = (TimeElapsed * 34300) / 2
            numRandom = round(distance,2)
            global lev
            lev = numRandom
            print(numRandom)
```
Posteriormente, se muestra el nuevo valor de nivel de agua en la pantalla OLED. También, se obtiene la fecha y hora actuales, se les da formato, y se inserta una nueva fila en la tabla de la interfaz. Por último, el hilo espera un segundo y luego limpia la pantalla OLED:
```python
            text = "H2O level(m):"
            (font_width, font_height) = font.getsize(text)
            draw.text(
                (oled.width // 2 - font_width // 2, oled.height // 4 - font_height // 2),
                text,
                font=font,
                fill=255,
            )
            text1 = str(numRandom) 
            draw.text(
            (oled.width // 2 - font_width // 2, oled.height // 2 - font_height // 2),
            text1,
            font=font,
            fill=255,
            )
            # Display image
            oled.image(image)
            oled.show()
            time.sleep(0.01)
            
            datoDate = datetime.datetime.now()
            fecha = str(datoDate.day) + "/" + str(datoDate.month) + "/" + str(datoDate.year)
            hora = str(datoDate.hour) + ":" + str(datoDate.minute) + ":" + str(datoDate.second)

            renglonPos = miSistemaRiego.tablaDatos.rowCount()
            miSistemaRiego.tablaDatos.insertRow(renglonPos)
            miSistemaRiego.tablaDatos.setItem(renglonPos , 0, QtWidgets.QTableWidgetItem(str(numRandom)))
            miSistemaRiego.tablaDatos.setItem(renglonPos , 1, QtWidgets.QTableWidgetItem(fecha))
            miSistemaRiego.tablaDatos.setItem(renglonPos , 2, QtWidgets.QTableWidgetItem(hora))

            time.sleep(1)  
            # Draw a smaller inner rectangle
            draw.rectangle(
              (BORDER, BORDER, oled.width - BORDER - -7, oled.height - BORDER - -7),
              outline=0,
              fill=0,
            )
            oled.image(image)
            oled.show()
            time.sleep(0.01)
```
La función `detener_muestra_datos` se invoca al presionar el botón "Detener". Esta función asigna nuevos valores a las variables globales `bandera_detener` y `ahora_mostrando`, lo que permite que si hay algún ciclo while ejecutando en otro hilo poniendo datos en la tabla, el ciclo se detenga y el hilo finalice:
```python
    def detener_muestra_datos(self):
        global bandera_detener
        bandera_detener = True
        global ahora_mostrando
        ahora_mostrando = -1

        print("lo puse en: " + str(bandera_detener))
        print("Detener!")
```
La función `main `se ejecuta cuando se escribe `pyhton3 mainRiego.py` en la terminal de la Raspberry Pi. Esta función crea una nueva ventana de la clase `Ui_MonitoreoRiego`, y se muestra al usuario:
```python
if __name__ == '__main__':
    app = QtWidgets.QApplication([])
    miSistemaRiego = Ui_MonitoreoRiego()
    miSistemaRiego.show()
    app.exec_()
```