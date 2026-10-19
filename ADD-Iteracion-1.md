## Paso 2: Seleccionar los driver a diseñar 
Objetivo de la Iteración 1: definir la estructura general de Trotamundos, identificando sus principales elementos y responsabilidades, de manera que permita escalar ante grandes volúmenes de usuarios y picos de tráfico, interoperar con proveedores externos de viajes y servicios de correo, y cumplir los objetivos de rendimiento y latencia establecidos.

**QA-03** (Escalabilidad)
**Qa-01** (Rendimiento y latencia)
**QA-04** (Interoperabilidad)

## Paso 3: Definir que elemento del sistema voy a diseñar
Como recién es la iteración 1, vamos a diseñar **todo el sistema de trotamundos**, ya que no hay arquitectura interna.

## Paso 4: Seleccionar conceptos y diseños (Patrones y tácticas)
En este paso, se selecciona que patrón de diseño vamos a utilizar para el sistema de trotamundos. 

### Alternativa 1: Arquitectura Cliente-Servidor

La arquitectura Cliente-Servidor es una alternativa posible para implementar Trotamundos, ya que permite separar la interfaz de usuario, utilizada desde la web o el dispositivo móvil, de la lógica de negocio y el acceso a los datos, gestionados desde el servidor.

**QA-03: Escalabilidad**

Una ventaja es que se pueden desplegar varias instancias del servidor detrás de un balanceador de cargas para distribuir las solicitudes y aumentar la capacidad de procesamiento. Sin embargo, si el servidor depende de una base de datos compartida, esta puede convertirse en un cuello de botella ante picos de tráfico. Además, agregar instancias requiere una correcta distribución de la carga y una adecuada gestión del estado compartido.

**QA-04: Interoperabilidad**

El servidor puede comunicarse con API estandarizadas de proveedores externos, como aerolíneas, hoteles y servicios de correo, facilitando la integración con estos sistemas. No obstante, la interoperabilidad depende del diseño de las interfaces, los protocolos, los formatos de intercambio de datos y el manejo de errores de los sistemas externos.

**QA-01: Rendimiento y latencia**

La centralización de la lógica de negocio en el servidor facilita la aplicación de tácticas como el uso de caché, el procesamiento concurrente y la optimización de consultas para mejorar el rendimiento. Sin embargo, el servidor y la base de datos pueden convertirse en cuellos de botella ante picos de tráfico. Además, las llamadas a servicios externos pueden incrementar la latencia y verse afectadas por los límites de solicitudes de los proveedores.

**Conclusión**

La arquitectura Cliente-Servidor es una alternativa viable para Trotamundos porque permite separar las responsabilidades entre los clientes y el servidor, y admite el uso de tácticas para abordar la escalabilidad, la interoperabilidad y el rendimiento. Sin embargo, su capacidad para satisfacer estos atributos depende de las decisiones de diseño y de cómo se resuelvan los posibles cuellos de botella. Por eso, es necesario compararla con las alternativas de monolito modular y microservicios antes de tomar una decisión arquitectónica definitiva.


### Alternativa 2: Arquitectura Monolito Modular


El monolito modular es una alternativa posible para implementar Trotamundos, ya que permite organizar la aplicación en módulos con responsabilidades bien definidas, como usuarios, itinerarios, reservas, interoperabilidad y analítica.

**QA-03: Escalabilidad**

Una ventaja es que se pueden desplegar varias instancias de la aplicación detrás de un balanceador de cargas para distribuir las solicitudes y aumentar la capacidad de atención. Sin embargo, como los módulos forman parte de una misma unidad desplegable, normalmente es necesario replicar toda la aplicación, aunque solo un módulo requiera más recursos. Esto puede generar un uso ineficiente de los recursos disponibles.

**QA-04: Interoperabilidad**

Se puede implementar un módulo específico para gestionar la comunicación con sistemas externos mediante API, encapsulando las particularidades de cada proveedor. Esto facilita el mantenimiento y reduce el impacto de los cambios en las integraciones. No obstante, la interoperabilidad depende del diseño de las interfaces, los protocolos, los formatos de intercambio de datos y el manejo de errores de los sistemas externos.

**QA-01: Rendimiento y latencia**

Se pueden aplicar tácticas como el uso de caché para reducir las consultas repetidas a la base de datos, y la concurrencia o el paralelismo para mejorar el procesamiento de solicitudes. Sin embargo, si varios módulos compiten por los mismos recursos o realizan numerosas consultas a una base de datos compartida, pueden producirse cuellos de botella que afecten el rendimiento. Estas limitaciones dependen de la implementación y no son inevitables en todos los monolitos modulares.

**Conclusión**

El monolito modular permite organizar el sistema y facilita el mantenimiento, pero puede resultar menos conveniente cuando distintos módulos tienen necesidades de escalabilidad muy diferentes. En Trotamundos, el módulo de analítica podría requerir muchos recursos debido a las consultas pesadas del equipo de datos. Por eso, es necesario comparar esta alternativa con microservicios, que permiten escalar cada servicio de manera independiente, aunque introducen una mayor complejidad operativa y de comunicación.

### Alternativa 3: Microservicios

La arquitectura de microservicios es una alternativa para implementar Trotamundos mediante servicios independientes, cada uno responsable de una funcionalidad específica, como usuarios, reservas, itinerarios, interoperabilidad y analítica.

**QA-03: Escalabilidad**

Una ventaja es que cada microservicio puede escalarse de manera independiente. Por ejemplo, si el servicio de usuarios recibe muchas solicitudes, se pueden agregar instancias de ese servicio detrás de un balanceador de cargas sin desplegar toda la aplicación. Como desventaja, esta arquitectura introduce mayor complejidad operativa, ya que es necesario gestionar el despliegue, el monitoreo y la coordinación de múltiples servicios. Además, escalar un servicio no elimina los cuellos de botella que puedan existir en otros componentes, como una base de datos compartida.

**QA-04: Interoperabilidad**

Se pueden implementar microservicios específicos para gestionar las integraciones con proveedores externos, como aerolíneas, hoteles y servicios de correo. Esto permite aislar las particularidades de cada integración y reducir el impacto de los cambios en otros servicios. Sin embargo, la comunicación entre servicios y sistemas externos depende de la red y puede introducir latencia. Además, si un servicio necesario para completar una operación falla o tarda en responder, la operación puede demorarse o fallar.

**QA-01: Rendimiento y latencia**

Una ventaja es que se pueden asignar recursos y agregar instancias de manera independiente a los servicios que soportan una mayor carga, lo que puede mejorar sus tiempos de respuesta. Por ejemplo, se puede escalar el servicio de usuarios sin replicar los servicios de analítica o reservas. Como desventaja, las comunicaciones entre microservicios agregan latencia y pueden afectar el rendimiento, especialmente cuando una operación necesita respuestas de varios servicios. También pueden producirse cuellos de botella en las bases de datos u otros componentes compartidos.

**Conclusión**

Los microservicios ofrecen ventajas para Trotamundos porque permiten escalar y asignar recursos de manera independiente, algo especialmente útil ante los picos de tráfico y las consultas analíticas pesadas. Sin embargo, presentan una mayor complejidad operativa y requieren gestionar cuidadosamente las comunicaciones y las dependencias entre servicios. Por eso, la decisión debe considerar si las ventajas de escalabilidad y aislamiento justifican esa complejidad.


Luego de analizar las alternativas Cliente-Servidor, Monolito Modular y Microservicios, se selecciona el estilo **Monolito Modular** para la arquitectura de Trotamundos.

Esta decisión se fundamenta en la posibilidad de organizar el sistema en módulos con responsabilidades bien definidas, manteniendo una única unidad desplegable. Esto facilita la organización y el mantenimiento del código, y permite que la comunicación entre módulos se realice mediante llamadas internas, evitando la necesidad de comunicaciones de red entre servicios independientes.

Respecto de **QA-03 (Escalabilidad)**, se podrán desplegar varias instancias de la aplicación detrás de un balanceador de cargas para distribuir las solicitudes y aumentar la capacidad de atención. Si bien esta alternativa requiere replicar la aplicación completa, se considera una opción válida siempre que permita cumplir los objetivos de carga de Trotamundos.

Para **QA-04 (Interoperabilidad)**, se propone un módulo dedicado a gestionar la comunicación con las API de proveedores externos, como aerolíneas, hoteles y servicios de correo. Esta separación permite encapsular las integraciones y reducir el impacto de los cambios en los sistemas externos.

En relación con **QA-01 (Rendimiento y latencia)**, el estilo permite utilizar tácticas como caché, concurrencia y optimización de consultas para mejorar los tiempos de respuesta. Además, la comunicación interna entre módulos evita parte de la latencia que podría introducir la comunicación por red entre microservicios.

Se descarta la elección de microservicios en esta etapa porque, aunque permite escalar cada servicio de manera independiente, introduce una mayor complejidad operativa y comunicaciones adicionales entre servicios. Se considera que estos costos podrían no justificarse si el monolito modular logra satisfacer los objetivos de calidad establecidos.

Como limitación, se reconoce que replicar toda la aplicación para aumentar la capacidad de un módulo específico puede generar un uso ineficiente de recursos. También será necesario controlar posibles cuellos de botella en la base de datos y en otros recursos compartidos.

Por lo tanto, la elección del monolito modular queda condicionada a que el diseño y las tácticas implementadas permitan satisfacer los requisitos de escalabilidad, interoperabilidad y rendimiento de Trotamundos.


## Paso 5: Instanciar los elementos de la arquitectura, asignar responsabilidades y definir como se relacionan esas instancias 

## Paso 6: Dibujar las vistas arquitectonicas y registrar las decisiones arquitectonicas

## Paso 7: Analizar el diseño y el cumplimientos de los driver seleccionados en esta iteración



