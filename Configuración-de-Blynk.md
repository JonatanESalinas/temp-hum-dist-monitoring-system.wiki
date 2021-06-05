En esta sección vamos a hablar sobre los pasos necesarios para configurar el dashboard de Blynk con el monitor de riego.

1. El primer paso es crear un nuevo proyecto, elegimos el nombre de nuestra preferencia, generic board como dispositivo y wifi como el tipo de conexión.
![IMG_3493](https://user-images.githubusercontent.com/48254222/120874460-6a919e00-c56c-11eb-9f53-1380b12872e1.PNG)


2. Ahora una vez que creamos el proyecto nos asignará un token único y lo enviará al email con el cual nos registramos en la app de Blynk. Ese token tiene que ser escrito en el código de mainRiego para poder conectarse con la interfaz de PyQT.

3. Presionamos un segundo la pantalla y se desplegara un menú de widgets, seleccionamos "labeled value" y lo soltamos en la parte de la pantalla que más nos guste, repetimos el procedimiento 3 veces con la finalidad de tener tres indicadores para la temperatura, humedad y nivel de H20, respectivamente.

4. Presionamos uno de los displays para configurarlo, le ponemos el nombre correspondiente, y luego seleccionamos el pin virtual al que vamos a conectarlo.

5. Luego elegimos el lapso de tiempo que queremos que este registrando la medida del sensor correspondiente Blynk. 

6. Tendremos una interfaz similar a esta, luego de haber repetido los pasos 4 y 5, para los tres indicadores.

7. Una vez que hayamos corrido el mainRiego.py podremos darle en la flecha de "play" en la esquina superior derecha de la pantalla y se establecerá la conexión con nuestro monitor de riego.

