Las pruebas fueron realizadas con **JMeter** Y **Docker**, este último fue configurado inicialmente con un procesador de 1 núcleo y 2gb de RAM. Se probó con un máximo de 1000 usuarios concurrentes y un ramp-up que varió de 180 segundos a 30 segundos. La mayoría de los datos se observaron a través del comando docker stats que muestra los recursos utilizados por un container, salvo el tiempo promedio de respuesta y el throughput que fueron sacados de new relic.
 
Las primeras pruebas realizadas fueron con 100, 200 y 500 usuarios con un rump-up de 180 segundos. No hubo errores ni grandes consumo de recursos. La aplicación seguia funcionando normalmente.
 
Las pruebas realizadas con 1000 usuarios y 180 de ramp-up tampoco dieron problemas, llegó a un pico máximo de 60% de CPU y un pico máximo de RAM de 150 MB. En promedio se utilizó un 50% de CPU, 130 MB de RAM, un tiempo de respuesta de 28.9 ms y 133 rpm (throughput).
 
Las pruebas que empezaron a fallar fueron las realizadas con 1000 usuarios y con un ramp-up de 30 segundos donde algunas consultas que contestaban las encuestas lanzaron un error de time out en JMeter, debido a que el servidor estaba procesando demasiadas peticiones y tardaba mucho en responderlas. Llegó a un pico máximo de 98% de CPU y un pico máximo de RAM de 900 MB. En promedio se utilizó un 90% de CPU, 500 MB de RAM, un tiempo de respuesta de 4370 ms y 128 rpm (throughput).
 
**Mas pruebas realizadas con 1000 usuarios concurrentes**:
 
**1-** <br />
Ramp up: 120 <br />
Ram: 1000 mb <br />
CPU: 1 núcleo utilizando el 100% <br />
mem_swappiness: deshabilitado <br />
 
RESULTADO: La aplicación no inicia ya que se queda sin memoria mientras carga los usuarios, minimo necesita alrededor de 1.4gb.
 
**2-** <br />
Ramp up: 120 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 100% <br />
mem_swappiness: deshabilitado <br />
 
RESULTADO: En esta prueba no hubo fallas, la aplicación se comportó correctamente. Utilizó un promedio de 180 MB de RAM y un promedio de uso de CPU del 23%. Finalizada la prueba el throughtput fue de 333 rpm y el tiempo de respuesta promedio fue de 1,380 ms.
 
**3-** <br />
Ramp up: 120 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 20% <br />
mem_swappiness: deshabilitado <br />
 
RESULTADO: La aplicación tardó aproximadamente 10 minutos en iniciar con todos los datos. Tuvo un 25.4% de error cuando empezó a quedarse sin CPU, debido a que el servidor estaba procesando demasiadas peticiones y tardaba mucho en responderlas. Con el comando docker stats se pudo observar que la aplicación llegó a picos de CPU del 20%. Utilizó en promedio 370 MB de Ram y 14% de CPU con un throughtput  de 187 rpm y 52,800 ms de tiempo de respuesta.

## Tests de performance con HAProxy

Las siguientes pruebas fueron ejecutadas con los mismos recursos que las anteriores pero con 2 aplicaciones. El algoritmo utilizado para el equilibrio de carga fue round-robin.

**1-** <br />
Ramp up: 120 <br />
Ram: 1000 mb <br />
CPU: 1 núcleo utilizando el 100% <br />
mem_swappiness: deshabilitado <br />

RESULTADO: Al igual que en la prueba con una aplicación, no pudo iniciarya que se queda sin memoria mientras carga los usuarios, minimo necesita alrededor de 1.4gb.

**2-**<br />
Ramp up: 120 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 100% <br />
mem_swappiness: deshabilitado <br />

RESULTADO: En esta prueba nuevamente no hubo fallas pero notamos mejoras, una de las aplicaciones llego a un promedio de 95 MB de RAM y la otra llego a 140 MB, el promedio de CPU fue de un 16% y un 10% respectivamente, el throughtput para ambas fue de 229 rpm y el tiempo de respuesta fue de 203 ms y 229 ms para la otra app.

**3-** <br />
Ramp up: 120 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 20% <br />
mem_swappiness: deshabilitado <br />
 
RESULTADO: Notamos que hubo una mejora en el promedio de uso de RAM que fue de 160 y 170 MB, el tiempo de respuesta mejoro notablemente a 5,120 ms y 8,270 ms, de igual manera mejoro el throughtput que fue de 99 rpm y 96 respectivamente. A pesar de las mejoras la aplicación comenzó a fallar ya que hubo casos en que ambas app no llegaban a recuperarse a tiempo.

**Pruebas Con 10 minutos**

La primer prueba fue realizada con una app.

**1-** <br />
Ramp up: 600 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 100% <br />
mem_swappiness: deshabilitado <br />

RESULTADO: En esta prueba se uso un promedio de memoria de 120 MB, se utilizo en promedio un 13% de CPU, tuvo un tiempo de respuesta de 35 ms y un throughtput  de 197 rpm. No se registraron errores.

**2-** <br />
Ramp up: 600 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 50% <br />
mem_swappiness: deshabilitado <br />

RESULTADO: En esta prueba se uso un promedio de memoria de 110 MB, se utilizo en promedio un 17% de CPU, tuvo un tiempo de respuesta de 49 ms y un throughtput  de 230 rpm. No se registraron errores.

La primer pruebas realizadas con dos app.

**1-** <br />
Ramp up: 600 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 100% <br />
mem_swappiness: deshabilitado <br />

RESULTADO: En esta prueba se uso un promedio de memoria de 120 MB para una app y 110 MB para la otra, se utilizo en promedio un 9% y 6% de CPU, tuvo un tiempo de respuesta de 31 ms y 55 ms, un throughtput  de 119 rpm para las dos app. No se registraron errores.

**2-** <br />
Ramp up: 600 <br />
Ram: 1400 mb <br />
CPU: 1 núcleo utilizando el 50% <br />
mem_swappiness: deshabilitado <br />

RESULTADO: En esta prueba se uso un promedio de memoria de 590 MB para una app y 600 MB para la otra, se utilizo en promedio un 12% y 17% de CPU, tuvo un tiempo de respuesta de 1,890 ms y 791 ms, un throughtput  de 58 rpm y 64 rpm. No se registraron errores.


## Conclusión

Al terminar de realizar las pruebas notamos que la aplicación siempre lograba mantenerse viva (más allá de la carga que le diéramos), solamente que al sobrecargarla con tantas peticiones concurrentes respondía de forma más lenta las peticiones, debido a que el CPU se utilizaba al máximo, produciendo así errores de time out en JMeter.
En las pruebas de HA con dos app notamos mejoras claras en tiempo de respuestas lo que producia muchos menos errores de timeout por parte de JMeter.