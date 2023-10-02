### Introducción
Teniendo en cuenta que la practica propuesta hace referencia a la implementación de IPV6 junto al conocido IPV4 se inicia de la siguiente manera:
Para comenzar el laboratorio se realizo el subneteo respectivo para cada intranet (Bogota y Madrid) y los routers ISP con direcciones IPV6. Y para "Internet" IPV4. Por lo que el subneteo quedaría de la siguiente manera.

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/ae50a1bf-5a67-4f66-b5e1-8f3d380eeb40)

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/e5565eca-8cd4-4f35-b59a-6cb48ac02502)

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/516ec496-9777-4eb5-965d-2dda2a177ba6)

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/394d307a-ba2e-4d06-a6ed-5cb1c652f8f4)

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/c6657e5b-80b6-409d-bc04-0809c159e4a5)

### Desarrollo

Primero se creó cada vlan en cada switch y router, además de asignar cada vlan a sus respectivos puertos según lo indicaba la topología usando los siguientes comandos
 
![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/f474331c-f212-4629-8b33-1f154bb3c3b4)

Luego se crearon las subinterfaces pertenecientes a cada vlan en el puerto conectado entre la red BOG y el router, en este caso fue el puerto fastEthernet0/1. Se usaron los siguientes comandos

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/90e19410-cafd-4603-b746-5cd9d9077f9a)

Para cada vlan y subinterfaz se crearon las siguientes vlans: 25 para invitados, 50 para internos, 72 para el servidor e impresoras, 100 para VoIP y finalmente 99 para la vlan nativa. Con esto ya cada PC cuando se indica que autoconfigure su ipv6 su request message llega al router a su respectiva interfaz y con eso obtiene lo necesario para su ip como se muestra en las siguientes imágenes.
 
![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/f6ce8550-9aae-4ee8-9bfb-f677325a987a)

Pertenece a la vlan 50 2001:1200:A5:3::/64 a diferencia del siguiente PC que pertenece a la vlan invitados 2001:1200:A5:2::/64
 
![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/b26623aa-887b-4cfc-bc74-1025b2931db5)

Prueba conexión entre PC
 
![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/b4f2b13e-1acc-4488-b808-076da24840af)

Configuración Access-List
Para lo que se requiere en el laboratorio es necesario crear dos Access list, una que permita acceso a la pagina [www.dact.com](http://www.dact.com/) en el servidor web desde el puerto 443(https) y otra desde el puerto 80(http). Los comandos necesarios para dicho proceso son los siguientes

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/cc4ef9e1-5ccf-43cf-a903-8171190b173e)

 
Primero se crean las Access list HTTPS-ACL y HTTP-ACL. El primer permit permite acceso desde cualquier cliente de la subnet internal (2001:1200:A5:3::/64) acceso al servidor web desde el puerto designado a https; y el segundo permit permite acceso al servidor DNS para la resolución de nombres, desde resto de niega cualquier otro puerto.
Y para la Access list HTTP-ACL se siguió el mismo proceso, la única diferencia es que en los permit solo aplica el filtro de trafico a cualquier Dispositivo perteneciente a las subnet característica de Invitados.
Verificación desde PC en vlan internal
De acuerdo con lo planteado en la guía, un PC en la vlan Internal solo puede acceder a la pagina desde HTTPS, no HTTP.
 
Aquí se muestra que no es posible

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/a591fbaf-9093-4701-a54e-4a3d0f2e9fd2)

Pero si se intenta acceder desde https el PC logra comunicarse con la página correctamente

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/735af3f8-3419-438f-8f24-ec56a855f8d8)

Paso siguiente fue la configuracion del EIGRP, teniendo en cuenta que su mejor convergencia para nuestro caso.

Este se realizo con los siguientes comandos

![image](https://github.com/diegoac231/Lab2_AdminRedes/assets/125577841/1794c528-d31f-4718-83ef-2aea54075f26)

Teniendo en cuenta que se habilita el servicio y por interfaz se defina la dirección ipv6 que corresponda. En este caso la de intranet bogota y con el link local de los computadores de esta red.

### Conclusiones

Con esta practica se pudo afianzar conceptos pasados en los cuales se tuvo dificultades y permitio este importante acercamiento a IPV6 que dia a dia esta mas presente. La practica de EIGRP O OSPF son conceptos que aun cuestan llevar a la practica y se esperan ser dominados en un futuro.
