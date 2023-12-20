# ROBOT SIGUELINEAS

# Indice
* [Introducción][intr]
* [Implementación][imp]
  * [Comunicación Serie][serial]
  * [Wifi][wifi]
  * [MQTT][mqtt]
  * [RTO][rto]
* [Dificultades][dif]
* [Resultado][res]


[intr]: https://github.com/acruzr2021/blog_siguelineas/wiki#introducci%C3%B3n
[imp]:
[serial]:
[wifi]:
[mqtt]:
[rto]:
[dif]:
[res]:


---

# Introducción

Este es el blog de la práctica p4 de la asignatura Sistemas empotrados y de tiempo real. Esta práctica trata de implementar un robot siguelíneas que de una vuelta en el menor tiempo posible hasta que detecte un obstáculo. El microcontrolador principal del robot es un Arduino UNO y se comunica en serie con una ESP32, que manda a un servidor MQTT mensajes JSON dando información sobre el estado en tiempo real del siguelineas.

