Bienvenido a la wiki de este repositorio!

**Video Demostrativo del proyecto**

https://www.youtube.com/watch?v=ZwKv2e-bWCQ

**Descripción general**

Este repositorio contiene el código de un sistema de monitoreo de temperatura y humedad de un invernadero. También, monitorea el nivel de agua de un tanque utilizado para el riego de las parcelas del invernadero. Se posee una interfaz en donde el usuario es capaz de seleccionar una de las tres variables: temperatura, humedad o nivel de agua; y dependiendo de la variable seleccionada, los datos leídos del sensor correspondiente son desplegados cada segundo en una tabla de la interfaz, y en una pantalla OLED física. Además, dichos datos son actualizados cada 10 segundos en un dashboard en la aplicación "Blynk", para que estos puedan ser visualizados desde la palma de la mano en cualquier parte del mundo.

Este código es el proyecto final de la materia de Arquitectura de Computadoras.

Miembros del equipo:

Carlos Mario Bielma Avendaño    A01730645

Jonatan Emanuel Salinas Ávila   A01731815

Sergio Alonso Saldaña Millán    A01731958

**Hardware utilizado**
* Raspberry Pi 4
* Pantalla OLED 128x32
* Sensor DHT11 (Temperatura y Humedad)
* Sensor ultrasónico HC-SR04

**Diagrama de conexiones**

Aquí se presentan las conexiones realizadas entre la Raspberry Pi 4, la pantalla OLED y los dos sensores:

![conexiones](https://user-images.githubusercontent.com/38736789/120869199-85a7e200-c55b-11eb-898c-13473eab4610.jpeg)

**Guía de uso**

Al ejecutar el programa mediante el comando en la terminal: `python3 mainRiego.py`, es posible observar que se despliega la siguiente interfaz de usuario:

![interfaz1](https://user-images.githubusercontent.com/38736789/120731498-5df84180-c4a9-11eb-90d8-6aef5fea03f2.png)

Al presionar el botón "Temperatura", "Humedad" o "Nivel de agua"; el usuario puede observar que se comienzan a desplegar los datos de dicha variable cada segundo en la tabla de la interfaz. Por ejemplo, si se presiona el botón de Temperatura, se comienzan a desplegar los datos de esta variable, como se muestra en el siguiente ejemplo:

![interfaz2](https://user-images.githubusercontent.com/38736789/120731580-8d0eb300-c4a9-11eb-849f-48f4605d627e.png)

La tabla posee tres columnas: La primera en donde se despliega el valor del sensor, la segunda que despliega la fecha, y la tercera que muestra la hora
de la medición. De la misma forma, el usuario será capaz de visualizar cada medición en la pantalla OLED conectada a la Raspberry Pi. Si por ejemplo, se hizo clic en el botón de "Humedad", se mostrarán los datos en la tabla y en la pantalla, así como se muestra en la siguiente imagen:

![pantalla](https://user-images.githubusercontent.com/38736789/120731590-90a23a00-c4a9-11eb-99b8-73bdf04e5e28.PNG)

Si el usuario presiona el botón "Detener", se detendrá el despliegue de los datos, pero los que se hayan desplegado hasta ese momento en la tabla seguirán ahí.

**Secuencia de configuración de la app Blynk**

Además del despliegue de los datos en la interfaz de usuario, el sistema actualiza cada 10 segundos el dato de cada variable en un dashboard para IoT, propio de la app para smartphones "Blynk". Para acceder a esta característica, el usuario debe descargar en su celular esta app:

![blynk_logo](https://user-images.githubusercontent.com/38736789/120869998-6611b900-c55d-11eb-81ba-aab97569adc3.png)

Una vez descargada, debe utilizar el token: `LZQUvA7lj5kncfTqvwxKdU4IW2r55Vgw` para enlazar el código con el dashboard. Una vez hecho esto, es posible ahora ver cada actualización de las mediciones (en un intervalo de 10 segundos) desde el celular, como se muestra en la imagen:

![app](https://user-images.githubusercontent.com/38736789/120731832-027a8380-c4aa-11eb-8b4c-b9ae98f82985.jpeg)
