# ROBOT SIGUELINEAS

# Indice
* [Introducción][#Introducción]
* [Implementación][imp]
  * [Comunicación Serie][serial]
  * [Wi-Fi][wifi]
  * [MQTT][mqtt]
  * [FreeRTOS][rto]
* [Dificultades][dif]
* [Resultado][res]


[imp]:
[serial]:
[wifi]:
[mqtt]:
[rto]:
[dif]:
[res]:


---

# Introducción

Este es el blog de la [práctica p4](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/wikis/P4FollowLine) de la asignatura Sistemas empotrados y de tiempo real. Esta práctica trata de implementar un robot siguelíneas que de una vuelta en el menor tiempo posible hasta que detecte un obstáculo. El microcontrolador principal del robot es un Arduino UNO y se comunica en serie con una ESP32, que manda a un servidor MQTT mensajes JSON dando información sobre el estado en tiempo real del siguelineas.

# Implementación

## Comunicación en serie

La comunicación serie es el proceso por el cual dos máquinas se comunican enviando datos de bit en bit de forma secuencial. Para ello se suele hacer uso de un canal de comunicación o buses.

Existen diversos protocolos y sistemas que lo usan, además de poder ser una comunicación síncrona o asíncrona. En nuestro caso, nos centraremos en el protocolo UART (Universal Asynchronous Receiver-Transmitter).

La placa Arduino UNO tiene dos pines para la comunicación serie: TX que nos permite el envío de datos; y RX para la recepción. Estos puertos van conectados mediante un cable al microcontrolador ESP32. Para ello, deben estar configurados a la misma velocidad en ambas placas, 9600 baudios en este caso.


## Wi-Fi

Para conseguir que la ESP32 se conectara a un Wi-Fi se tenía que añadir el código que nos proporcionó el profesor, que varía según a qué Wi-Fi nos conectamos.

Por ejemplo para conectarse a un Wi-Fi normal con el siguiente [código](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/blob/main/practicas/P4-FollowLineIoT/ESP32/connectWiFi/connectWifi.ino) sería suficiente.

Pero para conectarse a [eduroam](https://eduroam.urjc.es/) se necesitaría el siguiente [código](https://gitlab.eif.urjc.es/roberto.calvo/setr/-/blob/main/practicas/P4-FollowLineIoT/ESP32/eduroam/eduroam.ino).

Lo único necesario para conectarse con estos códigos a través de la ESP32 sería rellenar los campos del nombre de la red y contraseña, y en caso de necesitar autentificación, añadir esa información también.

También hay que tener en cuenta que esto es solo una parte de todo el código que lleva implementado la ESP32, del que se hablará también en los siguientes apartados.

## MQTT

## FreeRTOS

Esto no aparece en el enunciado de la práctica, pero fue algo intetesante que se comentó en clase y nos pareció algo muy útil.

FreeRTOS se trata de un kernel de tiempo real para sistemas embebidos. Organiza tareas como hilos independientes por prioridades.