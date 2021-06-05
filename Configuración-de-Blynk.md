En esta sección vamos a hablar sobre los pasos necesarios para configurar el dashboard de Blynk con el monitor de riego.

1. El primer paso es crear un nuevo proyecto, elegimos el nombre de nuestra preferencia, generic board como dispositivo y wifi como el tipo de conexión.
![IMG_3493](https://user-images.githubusercontent.com/48254222/120874460-6a919e00-c56c-11eb-9f53-1380b12872e1.PNG)


2. Ahora una vez que creamos el proyecto nos asignará un token único y lo enviará al email con el cual nos registramos en la app de Blynk. Ese token tiene que ser escrito en el código de mainRiego para poder conectarse con la interfaz de PyQT.
![IMG_3494](https://user-images.githubusercontent.com/48254222/120874521-990f7900-c56c-11eb-9b8e-b7fce6ee05b1.PNG)

3. Presionamos un segundo la pantalla y se desplegara un menú de widgets, seleccionamos "labeled value" y lo soltamos en la parte de la pantalla que más nos guste, repetimos el procedimiento 3 veces con la finalidad de tener tres indicadores para la temperatura, humedad y nivel de H20, respectivamente.

![IMG_3495](https://user-images.githubusercontent.com/48254222/120874530-9f9df080-c56c-11eb-8c0b-fb282ca629c7.PNG)

4. Presionamos uno de los displays para configurarlo, le ponemos el nombre correspondiente y las unidades de medición del sensor correspondiente, y luego seleccionamos el pin virtual al que vamos a conectarlo.

![IMG_3496](https://user-images.githubusercontent.com/48254222/120874536-a298e100-c56c-11eb-8e3c-ebf235a04e07.PNG)

![IMG_3497](https://user-images.githubusercontent.com/48254222/120874540-a593d180-c56c-11eb-8e4f-5e3ed021d349.PNG)

5. Luego elegimos el lapso de tiempo que queremos que este registrando la medida del sensor correspondiente Blynk. 


![IMG_3498](https://user-images.githubusercontent.com/48254222/120874543-a88ec200-c56c-11eb-90be-629982ae9be9.PNG)

6. Tendremos una interfaz similar a esta, luego de haber repetido los pasos 4 y 5, para los tres indicadores.

![IMG_3499](https://user-images.githubusercontent.com/48254222/120874547-aa588580-c56c-11eb-9641-6af33d495f4c.PNG)

7. Una vez que hayamos corrido el mainRiego.py podremos darle en la flecha de "play" en la esquina superior derecha de la pantalla y se establecerá la conexión con nuestro monitor de riego. Se inicializan los indicadores en -1.
<img width="412" alt="Captura de Pantalla 2021-06-04 a la(s) 19 48 25" src="https://user-images.githubusercontent.com/48254222/120874780-e0e2d000-c56d-11eb-8813-b0c966e56fe9.png">

<img width="413" alt="Captura de Pantalla 2021-06-04 a la(s) 19 46 48" src="https://user-images.githubusercontent.com/48254222/120874783-e3452a00-c56d-11eb-8c06-a5e7d14332eb.png">

8. Luego de 10 segundos se reflejará el valor correspondiente en el indicador correspondiente, dependiendo de que sensor estamos monitoreando.

![IMG_3500](https://user-images.githubusercontent.com/48254222/120874907-69617080-c56e-11eb-97e0-ae8556b89b67.PNG)


