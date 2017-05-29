Las pruebas fueron realizadas con jmeter con un procesador de 1 núcleo y 2gb de RAM. Se probó con un máximo de 1000 usuarios concurrentes y un ramp-up que varió de 180 segundos a 30 segundos. La mayoría de los datos se observaron a través del comando docker stats que muestra los recursos utilizados por un container, salvo el tiempo promedio de respuesta y el throughput que fueron sacados de new relic.
 
Las primeras pruebas realizadas fueron con 100, 200 y 500 usuarios con un rump-up de 180 segundos. No hubo errores ni grandes consumo de recursos.
 
Las pruebas realizadas con 1000 usuarios y 180 de ramp-up tampoco dieron problemas, llegó a un pico máximo de 60% de CPU y un pico máximo de RAM de 150 MB. En promedio se utilizó un 50% de CPU, 130 MB de RAM, un tiempo de respuesta de 28.9 ms y 133 rpm (throughput).
 
Las pruebas que empezaron a fallar fueron las realizadas con 1000 usuarios y con un ramp-up de 30 segundos donde algunas consultas que contestaban las encuestas lanzaron un error de time out. Llegó a un pico máximo de 98% de CPU y un pico máximo de RAM de 900 MB. En promedio se utilizó un 90% de CPU, 500 MB de RAM, un tiempo de respuesta de 4370 ms y 128 rpm (throughput).
