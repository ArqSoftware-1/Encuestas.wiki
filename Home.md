# Características que consideramos para seleccionar las tecnologías

En base a la prueba de concepto y análisis que realizamos para la etapa 1 decidimos utilizar las siguientes tecnologías:

- Angular 2 ( 2.0 final realase )
- NodeJS >= 5.4.1
- Bootstrap 3.3.7
- Mongoosejs 3.2.10

Para comenzar decidimos elegir un conjuntos de tecnologías que se estén utilizando mucho en la actualidad para la creación de aplicaciones web y aplicaciones móviles. A parte de las que mencionamos anteriormente también habíamos seleccionado a Backbone.js y AngularJS 1, las cuales fueron descartadas de acuerdo a las ventajas que nos proporcionaban las otras.


## NodeJS

Analizamos varios puntos a favor y en contra de utilizar NodeJS y decidimos utilizarlo para desarrollar el sistema, principalmente por las ventaja que nos proporciona a diferencia de otros servidores como el Apache.

### Ventajas

- De Node principalmente nos resulto interesante lo fácil que es construir aplicaciones escalables, además de que es un tipo de servidor más veloz que otros, como por ejemplo apache utilizando PHP.

- Utiliza el lenguaje de programación Java Script, con lo que se utilizaría el mismo lenguaje en el servidor que en el cliente.

- Es un tipo de servidor más veloz que otros, como por ejemplo apache utilizando mod_php. Teniendo en cuenta que la aplicacion puede tener muchos alumnos completando una encuesta de forma concurrente, este punto es importante.

- Es una tecnología reciente, pero con una comunidad grande y que crece dia a dia.

- Es utilizado en páginas web como gmail o LinkedIn.

- Cuando se hacen peticiones de muchos recursos a la misma vez, la filosofía de no bloquear hilos de node, permite atender a todas las peticiones de una forma más óptima.

- Si se cae otro tipo de servidor (apache, Tomcat, nginx, etc), o se pone en mantenimiento, sería completamente independiente a este servidor.

- Es fácilmente escalable, salvo casos excepcionales, no lanza errores, sino que excepciones, con lo que es dificil que caiga el servidor.


### Desventajas

- Es una tecnología joven.

- En muchos casos si no se cuida el código, puede ser muy complicado de depurar.

- El envío de imágenes o archivos CSS muy pesados va a funcionar igual o un poco peor que otros servidores del mercado.

- Si se cae en un nodo el manejador de eventos, implica que el servidor no podrá aceptar ni enviar peticiones.


## MongoDB

Como base da datos decidimos utilizar MongoDB debido que actualmente se está utilizando mucho por las empresas y además se pueden obtener las siguientes ventajas.

### Ventajas

- Esquemas flexibles. Las colecciones en MongoDB poseen un esquema flexible, totalmente dinámico. Las colecciones no fuerzan a los documentos a poseer una determinada estructura.

- MongoDB fue diseñado para sistemas de propósito general, haciéndolo apropiado para un gran número de casos.

- MongoDB es más rápido en las operaciones de escritura, para operaciones de escritura sencillas es entre 2 y 4 veces más rápido, para un número de escrituras elevado. En millones de escrituras de registros de acceso, MongoDB duplica en rendimiento a MySQL. Y en escrituras concurrentes es más rápido.

### Desventajas

- MongoDB no soporta joins ni transacciones. Sin embargo posee índices secundarios, un propio lenguaje de consulta muy expresivo, escrituras de documentos atómicas, y lecturas consistentes.

- MongoDB no soporta transacciones de múltiples documentos. 

- Sus datos ocupan mucho en el disco.

## Angular2

Una de nuestras motivaciones para usar Angular2 es que nunca lo habiamos usado, a diferencia de AngularJS 1 que ya habiamos utilizado y nos habia parecido muy interesante.

### Ventajas

- Angular 2 esta más enfocado en dar mas soporte a la construcción de aplicaciones móviles híbridas mejorando en general el desempeño y el uso de Angular en los dispositivos móviles.

- Angular 2 tiene un mejor rendimiento y manejo de memoria que Angular 1, permitiendo crear aplicaciones de nivel empresarial.

Permite programar en TypeScript.

### Desventajar

- Angular 2 es más complicado de aprender que el 1 y Backbone por ejemplo.

- Es un framework muy nuevo (que no extiendo de angular1 ) y por eso puede contener errores.