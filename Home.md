# ROBOT SIGUELINEAS

# Índice
* [Introducción](#introducción)
* [Implementación](#implementación)
  * [Comunicación en serie](#comunicación-en-serie)
  * [Wi-Fi](#wi-fi)
  * [MQTT](#mqtt)
  * [FreeRTOS](#freertos)
* [Dificultades](#dificultades)
* [Resultado](#resultado)

---

# Introducción

Este es el blog de la [práctica p4](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/wikis/P4FollowLine) de la asignatura Sistemas empotrados y de tiempo real. Esta práctica trata de implementar un robot siguelíneas que de una vuelta en el menor tiempo posible hasta que detecte un obstáculo. El microcontrolador principal del robot es un Arduino UNO y se comunica en serie con una ESP32, que manda a un servidor MQTT mensajes JSON dando información sobre el estado en tiempo real del siguelineas.

![Coche Arduino](https://github.com/acruzr2021/blog_siguelineas/assets/92941087/975aa952-e8d0-4ae4-bae8-518ea7f7382a)


# Implementación

En los siguientes apartados aclararemos las diferentes herramientas que hemos usado para la realización de la práctica.

## Comunicación en serie

La comunicación serie es el proceso por el cual dos máquinas se comunican enviando datos de bit en bit de forma secuencial. Para ello se suele hacer uso de un canal de comunicación o buses.

Existen diversos protocolos y sistemas que lo usan, además de poder ser una comunicación síncrona o asíncrona. En nuestro caso, nos centraremos en el protocolo UART (Universal Asynchronous Receiver-Transmitter). Se utiliza una transmisión asíncrona, lo que significa que no hay un reloj compartido entre el emisor y el receptor. En lugar de eso, ambos dispositivos deben acordar la velocidad de transmisión o baudios, la cual determina la velocidad a la que los bits se transmiten a lo largo del canal de comunicación, 9600 baudios en este caso.

La placa Arduino UNO tiene dos pines para la comunicación serie: TX que nos permite el envío de datos; y RX para la recepción. Estos puertos van conectados mediante un cable al microcontrolador ESP32.

En la ESP se debe inicializar la función Serial dos veces, una para imprimir por pantalla y otra para la comunicación. Esta última se inicializa de esta forma:

```cpp
Serial.begin(9600, SERIAL_8N1);
```

La comunicación se realiza mediante las funciones de Serial.print() para el envío de datos y Serial.read() para recibirlos. 


## Wi-Fi

Para conseguir que la ESP32 se conectara a un Wi-Fi se tenía que añadir el código que nos proporcionó el profesor, que varía según a qué Wi-Fi nos conectamos.

Por ejemplo para conectarse a un Wi-Fi normal con el siguiente [código](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/blob/main/practicas/P4-FollowLineIoT/ESP32/connectWiFi/connectWifi.ino) sería suficiente.

Pero para conectarse a [eduroam](https://eduroam.urjc.es/) se necesitaría el siguiente [código](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/blob/main/practicas/P4-FollowLineIoT/ESP32/eduroam/eduroam.ino).

Lo único necesario para conectarse con estos códigos a través de la ESP32 sería rellenar los campos del nombre de la red y contraseña, y en caso de necesitar autentificación, añadir esa información también.

También hay que tener en cuenta que esto es solo una parte de todo el código que lleva implementado la ESP32, del que se hablará también en los siguientes apartados.

## MQTT

MQTT, Message Queuing Telemetry Transport, es un protocolo de comunicación máquina a máquina basado en el modelo publicador/suscriptor, teniendo un servidor central o broker. Sigue el estándar del protocolo IoT.

Dispone de distintos mecanismos de calidad de servicio, en nuestro caso, como no hemos especificado ninguno, se usa el por defecto, QoS0 (el mensaje se envía una única vez, puede que en caso de fallo no se reciba). Este está implementado en el microcontrolador ESP32, el cual se declara como publicador en el topic y puerto correspondiente, y, dependiendo del carácter enviado por el Arduino mediante comunicación serie, determinamos que mensaje JSON enviar.

## FreeRTOS

Esto no aparece en el enunciado de la práctica, pero fue algo intetesante que se comentó en clase y nos pareció algo muy útil.

FreeRTOS se trata de un kernel de tiempo real para sistemas embebidos. Organiza tareas como hilos independientes por prioridades. Aporta muchos beneficios respecto a la forma normal de programar en Arduino, como por ejemplo:
* Facilita la implementación de tareas o eventos en función del tiempo.
* Es bastante escalable dado su alta adaptabilidad a sistemas con recursos limitados.
* Es bastante modulable dado la naturalidad de su programación en tareas.
* Utiliza el tiempo "idle" del sistema lo que nos deja con la realización de tareas de bajo consumo o de mantenimiento del sistema, que se aprovecha muy bien en sistemas donde es muy necesaria la eficiencia energética

Para comportamientos muy simples no hace falta implementar algo de este nivel, pero para tareas más complicadas es muy útil por las razones dadas anteriormente. Se puede consultar la documentación en el [siguiente enlace](https://www.freertos.org/Documentation/RTOS_book.html) para obtener más información sobre su implementación.

# Dificultades

Las dificultades que nos hemos encontrado a la hora de realizar la práctica son variadas. Sobre todo el ajuste de velocidad para conseguir el mejor tiempo y que a la vez siguiera detectando la línea, acostumbrarse a nuevas herramientas como FreeRTOS o la comunicación en serie. También añadir que nos fue imposible implementar el PID a tiempo debido a complicaciones mencionadas anteriormente.

# Resultado

En el siguiente vídeo se puede ver el funcionamiento de nuestro programa, conseguimos el segundo mejor tiempo con 9'8 segundos 😎:

[![Video Arduino Sigue Lienas](https://github.com/acruzr2021/blog_siguelineas/assets/92941087/288a3485-6780-4acd-ad4e-d7171d631405)](https://www.youtube.com/watch?v=5g6rnanB05c)