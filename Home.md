# Practica Integradora 1: Temporizador 
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

Para la realización de esta practica utilizaremos los conocimientos obtenidos previamente en las practicas 1 y 2 para desarrollar un temporizador de hasta 3 minutos que tendrá 3 botones, estos se utilizaran para pausar la cuenta, para iniciar el temporizador o reiniciar la cuenta y el ultimo sera para precargar un valor de inicio de conteo. En este caso utilizaremos:
* Protoboard
* ATmega 328p
* 3 push-buttons
* 3 Display de 7 segmentos Ánodo común
* Resistencias de 330 Ohms
* 1 Led
* 1 dip-switch
* 3 convertidor BCD a 7 segmentos 74LS47


### Objetivo
El objetivo de esta practica es evaluar los conocimientos adquiridos en las practicas previas.

### Desarrollo
1.- El sistema comienza mostrando una cuenta por default de 3 min, este espera a que el botón de play(PINB5) se pulse para comenzar la cuenta regresiva.

2.- Una vez que la cuenta regresiva comenzó podemos presionar el botón de pausa(PINB4) y la cuenta se detendrá en espera de que se vuelva a presionar el botón de play. 

3.- Si el temporizador se encuentra en pausa, entonces podemos proceder a presionar el botón de set(PINC5) que nos permitirá precargar valores diferentes a los default por medio de un dip-switch(PINB0-PINB3).

4.- Se utilizo un Led(PINC4) para medir el tiempo de la cuenta y corroborar que si cambia cada 1 segundo.
 
## Diagrama de conexiones del 74LS47
![images](https://user-images.githubusercontent.com/99905630/160502673-657e8fc7-a969-4370-85d5-0e15c5e5c327.png)

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/157745635-46700426-239b-418b-854c-34c0c7843ab3.png)

## Esquemático de conexiones en físico
![20220324_172547](https://user-images.githubusercontent.com/99905630/160502508-c3853ff9-522b-4a41-bb23-032c7852d448.jpg)

![20220324_172604](https://user-images.githubusercontent.com/99905630/160502550-9adc67d3-eb80-4cb4-83ff-983e4c5ac96d.jpg)


## Medición de tiempo del temporizador en el PINC4.
![TEK00000](https://user-images.githubusercontent.com/99905630/157759047-9e1db911-6275-4f37-8737-5daeb354fc78.PNG)

## Preguntas y resultados
* ¿Cómo garantizas que los retardos son de aproximadamente 1 segundo?
Esto se garantiza ya que utilizamos el PINC4 para poner un led que parpadee cada vez que los displays de 7 segmentos cambien su valor y muestren como disminuye la cuenta del temporizador, de este modo haciendo uso del osciloscopio podremos saber cada cuanto cambia la cuenta, algo similar a lo que hicimos en la practica 2 para determinar la velocidad de los conteos.

* Presenta el diagrama de flujo del programa desarrollado

## Video
https://www.youtube.com/watch?v=gX4I65nZq7M 
