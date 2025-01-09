# Piero Evita Paredes

## _Videos:_
Piero moviéndose en línea recta

https://github.com/user-attachments/assets/23486b97-ad03-45bd-90a9-f9e94c4df1f0

Piero evitando una esquina y pasando por una puerta, donde se puede ver el correcto funcionamiento de las leds

https://github.com/user-attachments/assets/ab35838a-c76e-45c6-83d5-a879f461abe1

## _Archivos:_
![image](https://github.com/user-attachments/assets/2fa0aed4-aaf5-4196-ba5a-abd2a88602c8)
Este es nuestro sistema en general, pasamos a analizar como funciona parte por parte para entender la lógica tras su funcionamiento.

### Sensores:
Lo primero de todo será tomar valores en con los sensores. Para conseguir transformar las medidas que ofrece el sensor en distancia fuimos probando que valores daba para cada una. con ello construimos y tabla de equivalencias:

![image](https://github.com/user-attachments/assets/3fa985ba-17fe-41dd-a6cd-3fc7aac691e3)

Esto lo metemos en un bloque de Look-Up table y podemos tomar los datos como se muestra a continuación:

![image](https://github.com/user-attachments/assets/d7cf877f-e6d1-4b4e-a918-e07fd8fce8f4)

Se obtiene una distancia, la cual hemos acotado entre 18 y 60 cm. Tomando estos valores, añadimos un controlador para lo leds y otro para los motores:

### Controlador Leds
Simplemente añadimos una lógica binaria que transforme por tramos la distancia en números del 1 al 15 (correspondiente a cada estado).

![image](https://github.com/user-attachments/assets/69655697-4d04-452e-a052-0704c02f4932)

### Leds
![image](https://github.com/user-attachments/assets/f1ecbcaf-52ca-4f44-b6f0-6590d178be38)

### Controlador Motores
Para el controlador de motores convertimos el rengo anterior (18-60) al correspondiente que queremos en motores (0-255). De este modo si se encuentre de frente ante una pared, parará completamente a 18 cm, para no chocar. Saturamos a 100 para que no corra demasiado durante las pruebas.

![image](https://github.com/user-attachments/assets/1fb740f5-88c6-4f11-bde2-b27255cd99f1)


### Motores
![image](https://github.com/user-attachments/assets/a649fbf9-d595-43b4-a7d4-111b70ff219e)

Como se desviaba un poco hacia la izquierda, significaba que la rueda derecha giraba más rápido que la otra, por eso reducimos la entrada que le llega con una ganancia. Esta se obtuvo por prueba y error, así que cuando se pruebe en el Piero_DIY habrá que volver a ajustarlo.

# Análisis de motores
Rampa
![image](https://github.com/user-attachments/assets/d8e554c7-8c26-47e4-b851-ebd833870490)

Pulsos
![image](https://github.com/user-attachments/assets/3274c66e-2ae7-4bad-83c7-251c3b7cbc8b)


# Control BA
![image](https://github.com/user-attachments/assets/ba0c0ef4-d8f8-4905-96d7-12d6b997c5ba)

El Piero físico solo implementa la salida a motores y la lectura de encoders.
